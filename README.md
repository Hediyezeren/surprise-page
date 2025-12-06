# ...existing code...
# create_surprise.py
# Python ile surprise.html oluşturur ve varsayılan tarayıcıda açar.

import json
from pathlib import Path
import webbrowser

# ====== KİŞİSELLEŞTİRME ======
recipient = "Süleyman"
message = (
    "Seninle birlikte olduğum için çok mutluyum. "
    "Bugün kod denemesi yapmak istedim ve sebebi sen oldun. "
    "Attığım adımda bana bu kadar güzel bir sebep olduğun için "
    "ve gelişimime yardımcı olduğun için çok mutluyum kocam. "
    "İyi ki varsın."
)
# =============================

recipient_js = json.dumps(recipient, ensure_ascii=False)
message_js = json.dumps(message, ensure_ascii=False)

html_template = """<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Sürpriz Mesaj</title>
<style>
  :root{
    --bg1:#fff7fb;
    --bg2:#fff0f5;
    --accent:#ff4d8a;
    --muted:#6b6b6b;
  }
  *{box-sizing:border-box;font-family: "Segoe UI", Roboto, "Helvetica Neue", Arial;}
  html,body{height:100%;margin:0;background:linear-gradient(135deg,var(--bg1),var(--bg2));}
  .wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:24px;}
  .card{width:100%;max-width:720px;background:linear-gradient(180deg,rgba(255,255,255,0.9),rgba(255,255,255,0.75));
    border-radius:18px;padding:36px;text-align:center;box-shadow:0 10px 30px rgba(0,0,0,0.08);position:relative;overflow:hidden;}
  h1{margin:0 0 8px;font-size:24px;color:var(--accent);letter-spacing:0.4px}
  p.lead{margin:0 0 20px;color:var(--muted)}
  .surprise-btn{background:linear-gradient(90deg,#ff7aa2,#ff4d8a);color:white;border:0;padding:16px 22px;border-radius:12px;
    font-size:16px;cursor:pointer;box-shadow:0 6px 18px rgba(255,77,138,0.28);transition:transform .12s ease,box-shadow .12s ease;}
  .surprise-btn:active{transform:translateY(2px);box-shadow:0 4px 12px rgba(0,0,0,0.08)}
  .small{font-size:13px;padding:10px 14px;border-radius:10px}
  .overlay{position:fixed;inset:0;background:rgba(10,10,10,0.45);display:flex;align-items:center;justify-content:center;opacity:0;pointer-events:none;transition:opacity .25s ease}
  .overlay.show{opacity:1;pointer-events:auto}
  .modal{width:min(720px,94%);background:white;border-radius:16px;padding:28px;transform:translateY(18px) scale(.98);transition:transform .28s cubic-bezier(.2,.9,.3,1),opacity .2s;
    box-shadow:0 30px 60px rgba(0,0,0,0.12);text-align:center;position:relative;overflow:visible;}
  .overlay.show .modal{transform:translateY(0) scale(1)}
  .modal h2{margin:0 0 6px;font-size:20px;color:var(--accent)}
  .message{min-height:84px;margin:8px 0 18px;color:#333;font-size:18px;line-height:1.45}
  .close{position:absolute;right:12px;top:12px;border:0;background:transparent;font-size:18px;cursor:pointer;color:#999}
  .heart{font-size:54px;opacity:0;transform:scale(.6);transition:transform .4s cubic-bezier(.2,.9,.3,1),opacity .35s;margin-top:8px;}
  .heart.pop{opacity:1;transform:scale(1.08);text-shadow:0 6px 20px rgba(255,77,138,0.18)}
  .confetti-piece{position:fixed;width:10px;height:14px;z-index:9999;pointer-events:none;opacity:0;transform:translateY(-10px) rotate(0deg);animation:fall linear forwards;}
  @keyframes fall{to{transform:translateY(120vh) rotate(600deg);opacity:1}}
  .typed::after{content:'|';display:inline-block;margin-left:6px;opacity:1;animation:blink .8s steps(1) infinite;color:var(--accent)}
  @keyframes blink{50%{opacity:0}}
  footer{margin-top:20px;color:var(--muted);font-size:13px}
  .small-note{margin-top:12px;color:#8a8a8a;font-size:13px}
  @media (max-width:420px){.modal h2{font-size:18px} .message{font-size:16px}}
</style>
</head>
<body>
<div class="wrap">
  <div class="card">
    <h1>Bir küçük sürpriz hazırladım</h1>
    <p class="lead">Daha yakın, daha sıcak—tıklayın bakalım ne var 💌</p>
    <button id="openBtn" class="surprise-btn">Sana söylemek istediğim bir şey var</button>
    <div class="small-note">  kocam seninle ögrenecegim her şeye açıgım umarım bu yaptıgım sey hosuna gider😏</div>
    <footer>— Küçük ama kalpten</footer>
  </div>
</div>

<div id="overlay" class="overlay" aria-hidden="true">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <button class="close" id="closeBtn" aria-label="Kapat">✕</button>
    <h2 id="modalTitle">Sana bir şey söyleyeceğim...</h2>
    <div id="message" class="message typed" aria-live="polite"></div>
    <div id="heart" class="heart">💖</div>
    <button id="revealBtn" class="surprise-btn small" style="margin-top:12px">Mesajı hızlıca göster</button>
  </div>
</div>

<script>
  const RECIPIENT = _RECIPIENT_JS_;
  const MESSAGE = _MESSAGE_JS_;
  const TYPE_SPEED = 28;

  const openBtn = document.getElementById('openBtn');
  const overlay = document.getElementById('overlay');
  const closeBtn = document.getElementById('closeBtn');
  const messageEl = document.getElementById('message');
  const heartEl = document.getElementById('heart');
  const revealBtn = document.getElementById('revealBtn');

  function openModal(){
    overlay.classList.add('show');
    overlay.setAttribute('aria-hidden','false');
    messageEl.textContent = "";
    messageEl.classList.add('typed');
    heartEl.classList.remove('pop');
    // Mesajı tip yazdırmaya başla (alıcı ve mesaj arasında boş satır)
    startTypewriter(RECIPIENT + "\\n\\n" + MESSAGE);
    setTimeout(()=> spawnConfetti(32), 600);
    setTimeout(()=> heartEl.classList.add('pop'), 900);
  }

  function closeModal(){
    overlay.classList.remove('show');
    overlay.setAttribute('aria-hidden','true');
    removeConfettiAll();
  }

  openBtn.addEventListener('click', openModal);
  closeBtn.addEventListener('click', closeModal);
  overlay.addEventListener('click', (e)=>{ if(e.target===overlay) closeModal(); });
  revealBtn.addEventListener('click', ()=>{ finishTypingImmediately(); });

  let typingTimer = null;
  let currentIndex = 0;
  let fullText = "";

  function startTypewriter(text){
    fullText = text;
    currentIndex = 0;
    if(typingTimer) clearInterval(typingTimer);
    typingTimer = setInterval(()=> {
      currentIndex++;
      messageEl.textContent = fullText.slice(0,currentIndex);
      if(currentIndex >= fullText.length){
        clearInterval(typingTimer);
        typingTimer = null;
        messageEl.classList.remove('typed');
      }
    }, TYPE_SPEED);
  }

  function finishTypingImmediately(){
    if(typingTimer) clearInterval(typingTimer);
    typingTimer = null;
    messageEl.textContent = fullText;
    messageEl.classList.remove('typed');
  }

  const confettiColors = ["#ff4d8a","#ffd166","#9be15d","#6ec6ff","#b388ff"];
  let confettiNodes = [];

  function spawnConfetti(count){
    for(let i=0;i<count;i++){
      const w = 8 + Math.random()*10;
      const h = 10 + Math.random()*12;
      const el = document.createElement('div');
      el.className = 'confetti-piece';
      el.style.width = w + 'px';
      el.style.height = h + 'px';
      el.style.left = (Math.random()*100) + 'vw';
      el.style.top = '-10vh';
      el.style.background = confettiColors[Math.floor(Math.random()*confettiColors.length)];
      el.style.borderRadius = (Math.random()>0.5? '2px':'50%');
      const duration = 1400 + Math.random()*1200;
      el.style.animationDuration = duration + 'ms';
      document.body.appendChild(el);
      confettiNodes.push(el);
      setTimeout(()=> {
        if(el && el.parentNode) el.parentNode.removeChild(el);
      }, duration + 250);
    }
  }

  function removeConfettiAll(){
    confettiNodes.forEach(n=> n.remove());
    confettiNodes = [];
  }

  window.addEventListener('keydown', (e)=> {
    if(e.key === 'Escape' && overlay.classList.contains('show')) closeModal();
  });

  document.addEventListener('DOMContentLoaded', ()=>{
    openBtn.animate([{transform:'scale(0.98)'},{transform:'scale(1)'}],{duration:300, easing:'ease-out'});
  });
</script>
</body>
</html>
"""

html_content = (
    html_template
    .replace("_RECIPIENT_JS_", recipient_js)
    .replace("_MESSAGE_JS_", message_js)
)

out_path = Path("surprise.html")
out_path.write_text(html_content, encoding="utf-8")
print(f"'{out_path}' oluşturuldu → {out_path.resolve()}")

webbrowser.open(out_path.resolve().as_uri())
print("Varsayılan tarayıcıda açılıyor...")
# ...existing code...
