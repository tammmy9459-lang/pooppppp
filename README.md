<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>PottyMotivator — A Silly Site to Nudge Nature</title>
<style>
  :root{
    --bg:#f6f9fb;
    --card:#ffffff;
    --accent:#ff8c42;
    --muted:#6b7280;
    --green:#10b981;
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background: linear-gradient(180deg,#eaf4ff 0%,var(--bg) 50%);
    color:#0f172a;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:32px;
  }
  .wrap{
    width:100%;
    max-width:980px;
    background:var(--card);
    border-radius:16px;
    box-shadow:0 10px 30px rgba(2,6,23,0.08);
    padding:28px;
    display:grid;
    grid-template-columns: 1fr 360px;
    gap:22px;
    align-items:start;
  }

  header h1{margin:0 0 6px 0;font-size:20px;}
  header p{margin:0;color:var(--muted);font-size:13px}

  .left{
    padding-right:6px;
  }

  .controls{
    display:flex;
    gap:10px;
    margin:18px 0 12px 0;
    flex-wrap:wrap;
  }
  .btn{
    background:linear-gradient(180deg,#fff,#fffbf6);
    border:1px solid #f1e6dd;
    padding:10px 14px;
    border-radius:10px;
    font-weight:600;
    cursor:pointer;
    display:inline-flex;
    gap:10px;
    align-items:center;
    user-select:none;
    transition:transform .12s ease, box-shadow .12s ease;
  }
  .btn:active{transform:translateY(1px)}
  .btn.primary{
    background:linear-gradient(180deg,var(--accent),#ff7a2b);
    color:#fff;
    border:0;
    box-shadow:0 6px 18px rgba(255,124,43,0.18);
  }
  .note{color:var(--muted); font-size:13px}

  .scene{
    margin-top:6px;
    display:flex;
    gap:18px;
    align-items:center;
  }

  /* coffee cup */
  .coffee{
    width:160px;
    height:160px;
    position:relative;
    display:flex;
    align-items:center;
    justify-content:center;
    border-radius:16px;
    background:linear-gradient(180deg,#fff,#fffaf2);
    box-shadow:0 6px 18px rgba(2,6,23,0.06);
  }
  .cup{
    width:100px;
    height:80px;
    position:relative;
    transform-origin:center;
  }
  .cup .body{
    fill:#fff;
    stroke:#e6e6e6;
    stroke-width:2;
  }
  .steam{
    position:absolute;
    top:10px;
    left:32%;
    width:40px;height:64px;
    opacity:0.85;
    pointer-events:none;
  }
  .steam path{fill:none;stroke:#aaa;stroke-width:3;stroke-linecap:round;opacity:0.18}
  .steam.animate path{animation:steam 2s infinite ease-in-out}
  @keyframes steam{
    0%{transform:translateY(6px) scale(0.9);opacity:0.15}
    50%{transform:translateY(-8px) scale(1.05);opacity:0.35}
    100%{transform:translateY(6px) scale(0.9);opacity:0.15}
  }

  /* toilet */
  .toilet{
    width:160px;height:160px;
    display:flex;align-items:center;justify-content:center;
    position:relative;
    border-radius:16px;
    background:linear-gradient(180deg,#fff,#f2fbff);
    box-shadow:0 6px 18px rgba(2,6,23,0.06);
  }
  .toilet svg{width:110px;height:110px}
  .toilet .bowl{fill:#f8fafc;stroke:#cbd5e1;stroke-width:2}
  .toilet .water{fill:#d9f1ff}
  .toilet .water.spin{animation:spinWater 0.9s linear}
  @keyframes spinWater{
    0% { transform:translateY(0) rotate(0deg) }
    100% { transform:translateY(0) rotate(360deg) }
  }

  .result{
    margin-top:12px;
    padding:12px 14px;
    border-radius:10px;
    background:#fbfbff;
    border:1px dashed #e6e9ef;
    color:var(--muted);
    font-size:14px;
  }

  .right{
    display:flex;
    flex-direction:column;
    gap:12px;
  }

  .timeline{
    padding:12px;border-radius:12px;background:linear-gradient(180deg,#fff,#fbfbff);
    box-shadow:inset 0 1px 0 rgba(255,255,255,0.6);
    font-size:14px;
  }

  footer{
    grid-column:1/-1;
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-top:14px;
    gap:12px;
  }
  .disclaimer{
    color:#7c8696;
    font-size:12px;
  }

  .big{
    font-weight:700;color:var(--accent);font-size:32px;line-height:1;
  }

  /* small responsive */
  @media (max-width:900px){
    .wrap{grid-template-columns:1fr}
    .right{order:2}
  }

</style>
</head>
<body>
<div class="wrap" role="main" aria-labelledby="title">
  <div class="left">
    <header>
      <h1 id="title">PottyMotivator</h1>
      <p>Playful site that nudges "nature's call" with animations & sounds. For laughs — not medical advice.</p>
    </header>

    <div class="controls" role="toolbar" aria-label="Actions">
      <button class="btn primary" id="brew">Brew Coffee ☕</button>
      <button class="btn" id="prune">Eat a Prune 🥧</button>
      <button class="btn" id="fiber">Have a Fiber Snack 🥗</button>
      <button class="btn" id="surprise">Surprise Me 🎲</button>
    </div>

    <div class="scene" aria-hidden="false">
      <div class="coffee" title="Coffee">
        <div class="cup" id="cup">
          <!-- simple stylized cup using SVG -->
          <svg viewBox="0 0 120 100" xmlns="http://www.w3.org/2000/svg">
            <g transform="translate(10,6)">
              <rect x="6" y="28" width="72" height="46" rx="10" class="body" />
              <ellipse cx="42" cy="28" rx="36" ry="10" fill="#6b3b1a" />
              <path d="M80 38c6 0 12-6 12-14s-6-14-12-14" fill="none" stroke="#e6e6e6" stroke-width="4" stroke-linecap="round"/>
            </g>
          </svg>
        </div>
        <div class="steam" id="steam" aria-hidden="true">
          <svg viewBox="0 0 40 64" xmlns="http://www.w3.org/2000/svg">
            <path d="M8 48 C 6 36, 14 28, 12 18" />
            <path d="M20 48 C 18 36, 26 28, 24 18" />
            <path d="M32 48 C 30 36, 38 28, 36 18" />
          </svg>
        </div>
      </div>

      <div class="toilet" title="Toilet">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
          <!-- tank -->
          <rect x="14" y="6" width="92" height="34" rx="6" fill="#ffffff" stroke="#cbd5e1"/>
          <!-- bowl -->
          <path d="M22 54 q20 36 38 36 q18 0 38 -36 z" class="bowl"/>
          <!-- water -->
          <g id="waterGroup" transform="translate(0,0)">
            <circle cx="60" cy="74" r="16" class="water" id="water" />
            <g id="swirl" transform="translate(60,74)">
              <path d="M -8 0 q 8 -12 16 0" stroke="#a0d8ff" stroke-width="3" fill="none" stroke-linecap="round" opacity="0.9"/>
            </g>
          </g>
        </svg>
      </div>
    </div>

    <div class="result" id="result" role="status" aria-live="polite">
      Click an action above — effects may vary. This is purely for fun. If you have persistent digestion problems, consult a healthcare professional.
    </div>

  </div>

  <aside class="right">
    <div class="timeline">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div>
          <div class="note">Estimated Reaction Time</div>
          <div class="big" id="eta">—</div>
        </div>
        <div style="text-align:right">
          <div class="note">Mood</div>
          <div id="mood">🙂</div>
        </div>
      </div>
      <hr style="border:none;border-top:1px dashed #eef2f7;margin:12px 0">
      <div style="font-size:13px;color:var(--muted)">
        Tips (non-medical, lighthearted): stay hydrated, move around, try warm drinks, and eat fiber-rich foods. Not a replacement for medical advice.
      </div>
    </div>

    <div style="padding:10px;border-radius:12px;background:linear-gradient(180deg,#fff,#fffaf2);box-shadow:inset 0 1px 0 rgba(255,255,255,0.6);font-size:13px">
      <strong>Quick actions</strong>
      <ul style="margin:8px 0 0 18px;color:var(--muted)">
        <li>Click "Brew Coffee" to animate steam and a cheeky alert</li>
        <li>"Eat a Prune" shows a slow, friendly nudge</li>
        <li>"Surprise Me" picks one at random</li>
      </ul>
    </div>
  </aside>

  <footer>
    <div class="disclaimer">Not medical advice — for entertainment only.</div>
    <div style="font-size:12px;color:var(--muted)">Made with ☕ and 😄</div>
  </footer>

</div>

<script>
  // Utility: speak a line (if allowed)
  function speak(text, opts={}) {
    if ('speechSynthesis' in window) {
      try {
        const u = new SpeechSynthesisUtterance(text);
        if(opts.lang) u.lang = opts.lang;
        if(opts.rate) u.rate = opts.rate;
        window.speechSynthesis.cancel();
        window.speechSynthesis.speak(u);
      } catch(e){}
    }
  }

  // Tiny "flush" sound using WebAudio (gentle whoosh)
  function playFlush() {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      const o = ctx.createOscillator();
      const g = ctx.createGain();
      o.type = 'sine';
      o.frequency.setValueAtTime(220, ctx.currentTime);
      o.frequency.exponentialRampToValueAtTime(80, ctx.currentTime + 0.5);
      g.gain.setValueAtTime(0.001, ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.12, ctx.currentTime + 0.02);
      g.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 0.9);
      o.connect(g); g.connect(ctx.destination);
      o.start(); o.stop(ctx.currentTime + 0.9);
    } catch(e){}
  }

  // Elements
  const steam = document.getElementById('steam');
  const water = document.getElementById('water');
  const result = document.getElementById('result');
  const etaEl = document.getElementById('eta');
  const moodEl = document.getElementById('mood');

  function animateSteam(on=true){
    if(on) steam.classList.add('animate');
    else steam.classList.remove('animate');
  }
  function spinWaterOnce(){
    water.classList.add('spin');
    setTimeout(()=> water.classList.remove('spin'), 900);
  }

  function setStatus(text){
    result.textContent = text;
  }

  function setETA(minutes){
    if(minutes === null) etaEl.textContent = '—';
    else if(minutes < 1) etaEl.textContent = 'Now-ish';
    else etaEl.textContent = minutes + ' min';
  }

  function setMood(m){
    moodEl.textContent = m;
  }

  // Actions
  function doBrew(){
    animateSteam(true);
    setStatus('You brewed a hot cup. Warm drinks can sometimes nudge digestion... (fun mode)');
    setETA('5–20');
    setMood('☕');
    // playful timing
    const delay = 1000 + Math.random()*7000;
    setTimeout(()=> {
      playFlush();
      spinWaterOnce();
      speak("Nature calls!", {rate:0.9});
      setStatus("Nature calls! You might feel the urge soon — don't forget the toilet paper. 🚽");
      animateSteam(false);
      setETA('<30');
      setMood('😅');
    }, delay);
  }

  function doPrune(){
    setStatus('Eating a prune in the imaginary snacking corner...');
    setETA('30–90');
    setMood('🥧');
    const delay = 2000 + Math.random()*5000;
    setTimeout(()=>{
      playFlush();
      spinWaterOnce();
      speak("There you go!", {rate:0.95});
      setStatus("Prune power! Sometimes a fiber-rich snack helps over time. Results vary.");
      setMood('😌');
    }, delay);
  }

  function doFiber(){
    setStatus('Munching on fiber - wholesome & cozy.');
    setETA('30–180');
    setMood('🥗');
    setTimeout(()=>{
      setStatus("Fiber is great for long-term regularity. This site is for laughs, not medical advice.");
      setMood('😊');
    }, 1200 + Math.random()*3000);
  }

  function doSurprise(){
    const actions = [doBrew, doPrune, doFiber];
    actions[Math.floor(Math.random()*actions.length)]();
  }

  // Event wiring
  document.getElementById('brew').addEventListener('click', doBrew);
  document.getElementById('prune').addEventListener('click', doPrune);
  document.getElementById('fiber').addEventListener('click', doFiber);
  document.getElementById('surprise').addEventListener('click', doSurprise);

  // Friendly initial animation
  (function init(){
    setETA(null);
    setMood('🙂');
    // small intro voice (optional)
    setTimeout(()=> speak("Welcome to PottyMotivator."), 600);
  })();
</script>
</body>
</html>
