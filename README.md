# princessekraa
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>For my khadoos princess 💞</title>
  <style>
    :root{--bg:#fff0f6;--card:#fff;--accent:#ff2d95;--muted:#7a6b7a}
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;color:#2b2130;background:linear-gradient(180deg,var(--bg),#fff);display:flex;align-items:center;justify-content:center;padding:24px}

    .stage{max-width:520px;width:100%;text-align:center}

    .hero{padding:28px;border-radius:18px;background:linear-gradient(180deg,#fff,#ffeef6);box-shadow:0 10px 30px rgba(203,96,150,0.12);}
    .title{font-size:20px;margin:0 0 10px;color:#3a2434;font-weight:700}
    .subtitle{font-size:15px;margin:0 0 18px;color:var(--muted)}

    .open-btn{display:inline-block;background:transparent;border:2px solid rgba(255,45,149,0.18);padding:12px 18px;border-radius:999px;font-weight:700;cursor:pointer;user-select:none;transition:transform .18s ease,box-shadow .18s;}
    .open-btn:active{transform:translateY(2px)}

    /* floating hearts */
    .hearts{position:relative;height:120px;margin-bottom:10px}
    .heart{position:absolute;left:50%;transform:translateX(-50%) translateY(0);font-size:28px;opacity:0;animation:floatUp 3s ease-in forwards}
    .heart.h1{animation-delay:.1s}
    .heart.h2{animation-delay:.4s;font-size:22px;left:30%}
    .heart.h3{animation-delay:.7s;font-size:20px;left:70%}
    @keyframes floatUp{0%{opacity:0;transform:translateX(-50%) translateY(8px) scale(.9)}40%{opacity:1}100%{opacity:0;transform:translateX(-50%) translateY(-70px) scale(1.06)}}

    /* letter container */
    .letter-wrap{margin-top:50px;display:flex;justify-content:center}
    .envelope{width:340px;height:400px;position:relative;perspective:1200px}

    .env-body{position:absolute;left:0;right:0;top:40px;height:160px;background:var(--card);border-radius:12px;box-shadow:0 6px 20px rgba(128,80,120,0.12);overflow:hidden;padding:18px}
    .env-flap{position:absolute;left:0;right:0;top:0;height:80px;background:linear-gradient(180deg,#fff0f6,#ffd6ec);border-radius:12px 12px 0 0;transform-origin:top center;transition:transform .9s cubic-bezier(.2,.9,.2,1),opacity .6s}

    .env-flap.open{transform:rotateX(-180deg);opacity:0}

    .letter{width:280px;height:400px;background:#fff;border-radius:8px;position:absolute;left:50%;transform:translateX(-50%) translateY(10px);top:60px;padding:18px;box-shadow:0 8px 30px rgba(60,20,40,0.06);transition:transform .9s cubic-bezier(.2,.9,.2,1)}
    .letter.hidden{transform:translateX(-50%) translateY(6px) scale(.98);opacity:0}

    .to{font-size:13px;color:var(--muted);margin-bottom:8px}
    .name{font-size:18px;font-weight:800;margin:0 0 8px}
    .msg{font-size:14px;color:#3b2a3a;line-height:1.4;text-align:left}

    .controls{margin-top:18px;display:flex;gap:10px;justify-content:center}
    .control-btn{padding:8px 12px;border-radius:999px;border:0;background:var(--accent);color:#fff;font-weight:700;cursor:pointer}
    .control-btn.ghost{background:transparent;border:2px solid rgba(60,20,40,0.06);color:#3b2a3a}

    .footer{margin-top:16px;font-size:12px;color:var(--muted)}

    /* open state */
    .opened .env-flap{transform:rotateX(-180deg);opacity:0}
    .opened .letter{transform:translateX(-50%) translateY(-40px);opacity:1}

    /* responsive */
    @media (max-width:420px){.envelope{width:90%;height:200px}.env-body{padding:14px}.letter{width:86%}}
  </style>
</head>
<body>
  <div class="stage">
    <div class="hero">
      <div class="hearts" aria-hidden>
        <div class="heart h1">💞</div>
        <div class="heart h2">😒</div>
        <div class="heart h3">😭</div>
      </div>

      <h1 class="title">For my khadoos princess💞😒😭</h1>
      <p class="subtitle">Tap the button and open the letter — ek surprise message inside ✨</p>

      <button class="open-btn" id="openBtn">Tap to open 💌</button>

      <div class="letter-wrap">
        <div class="envelope" id="envelope">
          <div class="env-flap" id="flap"></div>
          <div class="env-body"></div>

          <div class="letter hidden" id="letter">
            <div class="to">To <strong>Ekraa</strong></div>
            <h2 class="name">Meri Khadoos Princess 💞</h2>
            <p class="msg" id="letter-content">
              <!-- MESSAGE: change this text to your real message -->
              Meri cutuu piee ka gussa to hamesha naak pe hi rehta hai hainaa guchuuu muchuuu babyyyy gurlllll, HAPPYYY PRINCESSS DAYYYY merii KHADOOSS PRINCESS💞😒!!!
Chalo ab jldi jldi se mujhe kissiii dena ye dekh kr and mujheee bohot saara pyaar dena asli princess to mai hun na kyuki 🤗!!

I LOVEEE YOUUUU SOOO MUCHHH MYYY PRINCESSSS❤️💞💖💌!!!!

Once again HAPPYYY PRINCESSSS DAYYY WORLD KI SABSEE BESTTT PRINCESSS💌💘💗
            </p>
          </div>
        </div>
      </div>

      <div class="controls">
        <button class="control-btn" id="openNow">Open Letter</button>
        <button class="control-btn ghost" id="reset">Reset</button>
      </div>

      <div class="footer">Tip: To personalise, edit the text inside &lt;!-- MESSAGE --&gt; in the code.</div>
    </div>
  </div>

  <script>
    const openBtn = document.getElementById('openBtn');
    const openNow = document.getElementById('openNow');
    const resetBtn = document.getElementById('reset');
    const envelope = document.getElementById('envelope');
    const flap = document.getElementById('flap');
    const letter = document.getElementById('letter');

    function openLetter(){
      envelope.classList.add('opened');
      flap.classList.add('open');
      letter.classList.remove('hidden');
      // little confetti hearts animation (simple)
      for(let i=0;i<6;i++){
        const h=document.createElement('div');
        h.textContent = ['💞','❤️','😘','🌸'][Math.floor(Math.random()*4)];
        h.style.position='fixed';
        h.style.left=(20+Math.random()*60)+'%';
        h.style.top=(40+Math.random()*40)+'%';
        h.style.fontSize=(12+Math.random()*26)+'px';
        h.style.opacity='0.9';
        document.body.appendChild(h);
        setTimeout(()=>{h.style.transition='transform 1.2s ease,opacity 1.2s';h.style.transform='translateY(-180px) rotate('+ (Math.random()*120-60) +'deg)';h.style.opacity='0';},20);
        setTimeout(()=>h.remove(),1400);
      }
    }

    function reset(){
      envelope.classList.remove('opened');
      flap.classList.remove('open');
      letter.classList.add('hidden');
    }

    openBtn.addEventListener('click',openLetter);
    openNow.addEventListener('click',openLetter);
    resetBtn.addEventListener('click',reset);

    // accessibility: open with Enter key when focused
    openBtn.addEventListener('keyup',e=>{if(e.key=== 'Enter') openLetter()});
  </script>
</body>
</html>
