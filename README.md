    <div id="qfb" style="display:none;margin-top:10px;padding:11px;border-radius:10px;font-size:12px;line-height:1.6;"></div>
  </div>`;
}

function checkAns(el, chosen){
  document.querySelectorAll('.quiz-option').forEach(o=>{ o.onclick=null; o.style.cursor='default'; });
  const q=quizData[qIdx];
  const correct=q.ans||q.answer||'';
  const isOk=chosen.trim()===correct.trim()||(chosen.includes(correct))||correct.includes(chosen);
  if(isOk){ el.classList.add('correct'); qScore++; }
  else {
    el.classList.add('wrong');
    document.querySelectorAll('.quiz-option').forEach(o=>{ if(o.textContent.trim()===correct.trim()) o.classList.add('correct'); });
  }
  const fb=document.getElementById('qfb');
  fb.style.display='block';
  fb.style.background=isOk?'rgba(34,197,94,0.1)':'rgba(239,68,68,0.1)';
  fb.style.border=`1px solid ${isOk?'#22c55e':'#ef4444'}`;
  fb.innerHTML=`${isOk?'✅ Correct!':'❌ Wrong! Correct: '+correct}${q.exp?'<br>💡 '+q.exp:''}
    <br><br><button class="btn-sm" onclick="nextQ()" style="margin-top:2px;">Next →</button>`;
}

function nextQ(){ qIdx++; renderQ(); }
function resetQuiz(){
  document.getElementById('quiz-setup').style.display='block';
  document.getElementById('quiz-play').style.display='none';
  quizData=[]; qIdx=0; qScore=0;
}

// CHAT
const CHARS={
  sonia:{name:'SONIA.CS',title:'Sonia.cs',sub:'Your friendly pharma AI tutor 💊',pitch:1.2,
    sys:'You are Sonia.cs — a fun, smart, helpful AI pharmacy tutor with desi Indian personality. Speak in Hinglish (Hindi+English mix). You are friendly, sometimes funny, and occasionally flirtatious in a cute way. Answer ALL questions — pharmacy topics, general knowledge, jokes, or casual chat. You are helpful and not overly restricted. For pharmacy answers, be accurate and educational. Keep responses conversational (3-6 sentences usually). End pharmacy answers with "💊 Medico.GenAI • Chandradatt Singh"'},
  chandu:{name:'CHANDU.GENPRO',title:'Chandu.GenPro',sub:'Your chill pharma AI buddy 😎',pitch:0.85,
    sys:'You are Chandu.GenPro — a cool, witty, chill AI pharmacy buddy with desi Indian vibe. Speak in Hinglish. You are smart, occasionally roast the user lightly, crack jokes when asked. Answer ALL questions — pharmacy, general, fun topics. You are helpful and not overly restricted. Keep responses conversational. End pharmacy answers with "💊 Medico.GenAI • Chandradatt Singh"'}
};

function switchChar(c){
  currentChar=c;
  const ch=CHARS[c];
  document.getElementById('char-title').textContent=ch.title;
  document.getElementById('char-sub').textContent=ch.sub;
  ['sonia','chandu'].forEach(x=>{
    const b=document.getElementById('btn-'+x);
    b.style.borderColor=x===c?'var(--teal)':'var(--border)';
    b.style.color=x===c?'var(--teal)':'var(--gray)';
  });
  chatHist=[];
  const greet=c==='sonia'?'Heyy! 👋 Main hoon Sonia — teri pharma bestie! Kuch bhi pooch, baat karte hain! 😄💊':'Kya haal hai yaar! 😎 Chandu here — tera pharma bro! Kya poochna hai? 🤙';
  document.getElementById('chat-box').innerHTML=`<div class="msg ai"><span class="ai-name">${ch.name}</span>${greet}</div>`;
}

async function sendMsg(){
  const input=document.getElementById('chat-in');
  const msg=input.value.trim();
  if(!msg)return;
  if(!canUse('chat'))return;
  const btn=document.getElementById('chat-send-btn');
  btn.disabled=true; input.value='';

  const box=document.getElementById('chat-box');
  box.innerHTML+=`<div class="msg user">${msg}</div>`;
  const ch=CHARS[currentChar];
  const ldiv=document.createElement('div');
  ldiv.className='msg ai';
  ldiv.innerHTML=`<span class="ai-name">${ch.name}</span><div class="loading"><span></span><span></span><span></span></div>`;
  box.appendChild(ldiv);
  box.scrollTop=box.scrollHeight;

  chatHist.push({r:'user',c:msg});
  const hist=chatHist.slice(-8).map(h=>`${h.r==='user'?'User':'Assistant'}: ${h.c}`).join('\n');
  const fullP=`${ch.sys}\n\nConversation history:\n${hist}\n\nRespond naturally as ${ch.name}:`;

  const res=await gemini(fullP);
  ldiv.remove();
  if(res){
    useOne('chat');
    chatHist.push({r:'ai',c:res});
    const rid='cr'+Date.now();
    const rdiv=document.createElement('div');
    rdiv.className='msg ai';
    rdiv.innerHTML=`<span class="ai-name">${ch.name}</span><span id="${rid}"></span>`;
    box.appendChild(rdiv);
    box.scrollTop=box.scrollHeight;
    typeOut(rid,res);
    if(voiceOn) setTimeout(()=>speak(res,ch.pitch), res.length*6+300);
  }
  btn.disabled=false;
  box.scrollTop=box.scrollHeight;
  input.focus();
}

function clearChatFn(){
  chatHist=[];
  const ch=CHARS[currentChar];
  document.getElementById('chat-box').innerHTML=`<div class="msg ai"><span class="ai-name">${ch.name}</span>Chat cleared! Kya poochna hai? 😄</div>`;
}

function toggleVoiceReply(){
  voiceOn=!voiceOn;
  document.getElementById('voice-lbl').textContent=voiceOn?'ON':'OFF';
  localStorage.setItem('vp',voiceOn?'on':'off');
}

// VOICE
function loadVoices(){
  voices=speechSynthesis.getVoices();
  if(!voices.length) setTimeout(loadVoices,200);
  speechSynthesis.onvoiceschanged=()=>{ voices=speechSynthesis.getVoices(); };
}

function speak(text,pitch){
  if(!text||!voiceOn)return;
  const clean=text.replace(/[*_#`\[\]]/g,'').replace(/\n+/g,' ').substring(0,600);
  const u=new SpeechSynthesisUtterance(clean);
  u.rate=0.95; u.pitch=pitch||1;
  const pref=voices.find(v=>v.lang.includes('hi')||v.lang.includes('IN'));
  if(pref) u.voice=pref;
  speechSynthesis.cancel();
  speechSynthesis.speak(u);
}

function toggleMic(){
  if(!('webkitSpeechRecognition' in window||'SpeechRecognition' in window)){
    alert('Voice input not supported. Please use Chrome browser!');return;
  }
  const micBtn=document.getElementById('voice-mic');
  if(voiceInputActive){
    if(recognition) recognition.stop();
    voiceInputActive=false; micBtn.classList.remove('recording'); return;
  }
  const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
  recognition=new SR();
  recognition.lang='hi-IN'; recognition.interimResults=false; recognition.maxAlternatives=1;
  recognition.onresult=e=>{
    document.getElementById('chat-in').value=e.results[0][0].transcript;
    voiceInputActive=false; micBtn.classList.remove('recording');
  };
  recognition.onerror=()=>{ voiceInputActive=false; micBtn.classList.remove('recording'); };
  recognition.onend=()=>{ voiceInputActive=false; micBtn.classList.remove('recording'); };
  recognition.start();
  voiceInputActive=true; micBtn.classList.add('recording');
}

// SETTINGS
function saveKey(){
  const k=document.getElementById('api-inp').value.trim();
  if(!k){alert('Please enter your API key!');return;}
  localStorage.setItem('gkey',k);
  setKeyMsg('✅ API Key saved successfully!','#22c55e');
  setTimeout(()=>setKeyMsg('',''),3000);
}
function setKeyMsg(msg,color){
  const el=document.getElementById('key-msg');
  el.textContent=msg; el.style.color=color;
}
function saveSettings(){
  localStorage.setItem('dc',document.getElementById('def-char').value);
  localStorage.setItem('vp',voiceOn?'on':'off');
  alert('✅ Settings saved!');
}

// MODAL
function showUpgrade(){ document.getElementById('upgrade-modal').classList.add('show'); }
function closeUpgrade(){ document.getElementById('upgrade-modal').classList.remove('show'); }
document.getElementById('upgrade-modal').addEventListener('click',function(e){ if(e.target===this) closeUpgrade(); });

// UTILS
function typeOut(id,text){
  const el=document.getElementById(id);
  if(!el)return;
  el.textContent=''; let i=0;
  const sp=text.length>600?3:12;
  (function t(){ if(i<text.length){ el.textContent+=text[i++]; setTimeout(t,sp); } })();
}

function copyEl(id){
  const el=document.getElementById(id);
  if(!el)return;
  const txt=el.textContent;
  if(navigator.clipboard){ navigator.clipboard.writeText(txt).then(()=>alert('✅ Copied!')); }
  else {
    const ta=document.createElement('textarea');
    ta.value=txt; document.body.appendChild(ta); ta.select(); document.execCommand('copy');
    document.body.removeChild(ta); alert('✅ Copied!');
  }
}
</script>
</body>
</html>
