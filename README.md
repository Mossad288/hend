<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>12:12 • 2026 ❤️ مفاجأة خاصة</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Aref+Ruqaa:wght@400;700&family=Cairo:wght@400;600;700;800&family=Cinzel+Decorative:wght@700;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-deep: #040312;
      --bg-mid: #0d1130;
      --gold: #ffd700;
      --gold-bright: #fff7cc;
      --gold-soft: #ffe885;
      --champagne: #f6c453;
      --blue-glow: #38bdf8;
      --blue-soft: #bae6fd;
      --rose: #ff3b7f;
      --rose-light: #ff85b3;
      --glass: rgba(11, 14, 38, 0.68);
      --glass-border: rgba(125, 211, 252, 0.28);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 25%, #17103b 0%, #090821 52%, #02020a 100%);
      font-family: 'Cairo', sans-serif;
      color: #fff;
      user-select: none;
    }

    canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }

    #sky-canvas { z-index: 1; }
    #celebration-canvas { z-index: 25; }

    /* ================= الصفحة الأولى (شاشة الدخول) ================= */
    #page-intro {
      position: fixed;
      inset: 0;
      z-index: 10;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      text-align: center;
      transition: opacity 1.6s ease, transform 1.8s cubic-bezier(0.22, 1, 0.36, 1);
    }

    #page-intro.fade-out {
      opacity: 0;
      transform: scale(1.05);
      pointer-events: none;
    }

    .aurora-orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(80px);
      opacity: 0.4;
      pointer-events: none;
      animation: floatOrb 10s ease-in-out infinite alternate;
    }

    .orb-1 {
      width: 300px;
      height: 300px;
      background: radial-gradient(circle, rgba(255, 215, 0, 0.42), transparent 70%);
      top: 8%;
      right: 12%;
    }

    .orb-2 {
      width: 340px;
      height: 340px;
      background: radial-gradient(circle, rgba(56, 189, 248, 0.35), transparent 70%);
      bottom: 10%;
      left: 10%;
      animation-delay: -4s;
    }

    @keyframes floatOrb {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(22px, -28px) scale(1.15); }
    }

    .hero-1212-wrapper {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      margin-bottom: 18px;
      padding: 10px 24px;
    }

    .halo-ring {
      position: absolute;
      width: 310px;
      height: 310px;
      border-radius: 50%;
      border: 1px dashed rgba(255, 226, 122, 0.42);
      box-shadow:
        0 0 65px rgba(255, 215, 0, 0.18),
        inset 0 0 38px rgba(255, 235, 160, 0.1);
      animation: spinSlow 24s linear infinite;
      pointer-events: none;
    }

    .halo-ring::before {
      content: '✦';
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      color: var(--gold-bright);
      font-size: 16px;
      text-shadow: 0 0 14px var(--gold);
    }

    .halo-ring::after {
      content: '✦';
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      color: var(--champagne);
      font-size: 15px;
      text-shadow: 0 0 14px var(--gold);
    }

    .halo-ring-inner {
      position: absolute;
      width: 245px;
      height: 245px;
      border-radius: 50%;
      border: 1px solid rgba(255, 247, 204, 0.25);
      animation: spinReverse 18s linear infinite;
      pointer-events: none;
    }

    .light-rays {
      position: absolute;
      width: 360px;
      height: 360px;
      background: conic-gradient(
        from 0deg,
        transparent 0deg,
        rgba(255, 236, 153, 0.15) 18deg,
        transparent 40deg,
        rgba(255, 215, 0, 0.11) 85deg,
        transparent 115deg,
        rgba(255, 247, 204, 0.15) 165deg,
        transparent 198deg,
        rgba(255, 215, 0, 0.11) 250deg,
        transparent 285deg,
        rgba(255, 236, 153, 0.15) 330deg,
        transparent 360deg
      );
      border-radius: 50%;
      filter: blur(14px);
      animation: spinSlow 30s linear infinite;
      pointer-events: none;
    }

    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    @keyframes spinReverse {
      from { transform: rotate(360deg); }
      to { transform: rotate(0deg); }
    }

    .magic-1212 {
      position: relative;
      z-index: 3;
      font-family: 'Cinzel Decorative', serif;
      font-weight: 900;
      font-size: clamp(4.2rem, 15vw, 7.6rem);
      line-height: 1;
      letter-spacing: 6px;
      direction: ltr;
      background: linear-gradient(
        180deg,
        #ffffff 0%,
        #fff6c7 30%,
        #ffd700 66%,
        #e8a825 100%
      );
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 18px rgba(255, 215, 0, 0.65))
              drop-shadow(0 0 42px rgba(246, 196, 83, 0.45));
      animation: pulse1212 3.2s ease-in-out infinite alternate;
    }

    .magic-1212 .colon {
      display: inline-block;
      margin: 0 2px;
      animation: blinkColon 1.6s ease-in-out infinite;
    }

    @keyframes pulse1212 {
      0% {
        transform: scale(0.98);
        filter: drop-shadow(0 0 16px rgba(255, 215, 0, 0.55))
                drop-shadow(0 0 34px rgba(246, 196, 83, 0.35));
      }
      100% {
        transform: scale(1.03);
        filter: drop-shadow(0 0 28px rgba(255, 247, 204, 0.95))
                drop-shadow(0 0 56px rgba(255, 215, 0, 0.7));
      }
    }

    @keyframes blinkColon {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(0.9); }
    }

    .year-pill {
      position: relative;
      z-index: 3;
      margin-top: 8px;
      padding: 4px 20px;
      border-radius: 999px;
      background: rgba(255, 215, 0, 0.12);
      border: 1px solid rgba(255, 215, 0, 0.42);
      font-family: 'Cinzel Decorative', serif;
      font-size: clamp(1.05rem, 3.5vw, 1.35rem);
      font-weight: 700;
      letter-spacing: 5px;
      color: var(--gold-bright);
      text-shadow: 0 0 14px rgba(255, 215, 0, 0.85);
      box-shadow: 0 0 20px rgba(255, 215, 0, 0.2);
    }

    .intro-subtitle {
      position: relative;
      z-index: 3;
      font-family: 'Aref Ruqaa', serif;
      font-size: clamp(1.45rem, 4.8vw, 2.2rem);
      color: #fff8e7;
      margin-top: 14px;
      margin-bottom: 30px;
      text-shadow: 0 0 20px rgba(255, 215, 0, 0.45);
    }

    .enter-btn {
      position: relative;
      z-index: 3;
      background: linear-gradient(135deg, #ff2e74 0%, #c81d66 48%, #e69d00 100%);
      background-size: 200% 200%;
      animation: gradientFlow 4s ease infinite, pulseBtn 2.3s infinite;
      border: 1.5px solid rgba(255, 235, 150, 0.8);
      color: #fff;
      font-family: 'Cairo', sans-serif;
      font-weight: 800;
      font-size: clamp(1.15rem, 4vw, 1.42rem);
      padding: 16px 38px;
      border-radius: 999px;
      cursor: pointer;
      box-shadow:
        0 10px 35px rgba(255, 46, 116, 0.55),
        0 0 28px rgba(255, 215, 0, 0.4);
      transition: transform 0.25s ease;
    }

    .enter-btn:hover {
      transform: scale(1.06);
    }

    .enter-btn:active {
      transform: scale(0.95);
    }

    @keyframes gradientFlow {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    @keyframes pulseBtn {
      0%, 100% { box-shadow: 0 10px 35px rgba(255, 46, 116, 0.5), 0 0 20px rgba(255, 215, 0, 0.35); }
      50% { box-shadow: 0 14px 45px rgba(255, 46, 116, 0.85), 0 0 38px rgba(255, 215, 0, 0.7); }
    }

    /* ================= الصفحة الثانية (تأثير الستارة الهادية) ================= */
    #page-curtain {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 20;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 18px;
      background:
        radial-gradient(circle at 50% 18%, rgba(56, 189, 248, 0.14), transparent 58%),
        radial-gradient(circle at 50% 85%, rgba(255, 215, 0, 0.08), transparent 60%),
        linear-gradient(180deg, rgba(6, 10, 28, 0.76) 0%, rgba(4, 7, 22, 0.72) 100%);
      backdrop-filter: blur(3px);
      -webkit-backdrop-filter: blur(3px);
      clip-path: inset(0 0 100% 0);
      transition: clip-path 3.6s cubic-bezier(0.22, 1, 0.36, 1);
      pointer-events: none;
    }

    #page-curtain.open {
      clip-path: inset(0 0 0% 0);
      pointer-events: auto;
    }

    .curtain-hem {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 4px;
      z-index: 22;
      background: linear-gradient(90deg, transparent, var(--blue-glow), var(--gold), var(--blue-glow), transparent);
      box-shadow: 0 0 20px var(--blue-glow), 0 0 28px var(--gold);
      opacity: 0;
      transform: translateY(0);
      transition: transform 3.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.5s ease;
      pointer-events: none;
    }

    .curtain-hem.dropping {
      opacity: 1;
      transform: translateY(100vh);
    }

    .message-card {
      position: relative;
      width: 100%;
      max-width: 680px;
      max-height: 88vh;
      overflow-y: auto;
      background: var(--glass);
      border: 1px solid var(--glass-border);
      border-radius: 28px;
      padding: clamp(24px, 5vw, 42px);
      box-shadow:
        0 20px 55px rgba(0, 0, 0, 0.65),
        inset 0 0 30px rgba(56, 189, 248, 0.07);
      text-align: center;
      opacity: 0;
      transform: translateY(-20px);
      transition: opacity 1.8s ease 1.4s, transform 1.8s ease 1.4s;
    }

    #page-curtain.open .message-card {
      opacity: 1;
      transform: translateY(0);
    }

    .message-card::-webkit-scrollbar {
      width: 5px;
    }
    .message-card::-webkit-scrollbar-thumb {
      background: rgba(125, 211, 252, 0.3);
      border-radius: 10px;
    }

    .card-date-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 18px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(125, 211, 252, 0.32);
      color: var(--blue-soft);
      font-family: 'Cinzel Decorative', serif;
      font-size: 0.95rem;
      letter-spacing: 2px;
      margin-bottom: 14px;
    }

    .card-heading {
      font-family: 'Aref Ruqaa', serif;
      font-size: clamp(1.7rem, 5vw, 2.35rem);
      color: var(--gold-bright);
      margin-bottom: 18px;
      text-shadow: 0 0 18px rgba(56, 189, 248, 0.4), 0 0 14px rgba(255, 215, 0, 0.35);
    }

    .divider {
      width: 150px;
      height: 2px;
      margin: 0 auto 24px;
      background: linear-gradient(90deg, transparent, var(--blue-glow), var(--gold-soft), var(--blue-glow), transparent);
    }

    .love-letter {
      font-family: 'Amiri', serif;
      font-size: clamp(1.24rem, 3.8vw, 1.54rem);
      line-height: 2.1;
      color: #f8fbff;
      text-align: center;
      padding: 0 6px;
      min-height: 220px;
      text-shadow: 0 2px 12px rgba(0, 0, 0, 0.65);
    }

    .word-reveal {
      display: inline-block;
      opacity: 0;
      transform: translateY(-8px);
      filter: blur(4px);
      transition: opacity 0.9s ease, transform 0.9s ease, filter 0.9s ease;
    }

    .word-reveal.visible {
      opacity: 1;
      transform: translateY(0);
      filter: blur(0);
    }

    .word-reveal.highlight {
      color: var(--gold-soft);
      font-weight: 700;
      text-shadow: 0 0 14px rgba(255, 215, 0, 0.35);
    }

    /* التوقيع النهائي الراقي */
    .signature-footer {
      margin-top: 26px;
      padding-top: 16px;
      border-top: 1px solid rgba(125, 211, 252, 0.2);
      font-family: 'Aref Ruqaa', serif;
      font-size: clamp(1.45rem, 4.5vw, 1.95rem);
      color: var(--gold-bright);
      text-shadow:
        0 0 16px rgba(255, 215, 0, 0.55),
        0 0 26px rgba(56, 189, 248, 0.45);
      opacity: 0;
      transform: translateY(10px);
      transition: opacity 1.5s ease, transform 1.5s ease;
    }

    .signature-footer.visible {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>

  <!-- ملف الأغنية: ضع ملف الأغنية بجانب هذا الملف وسمّه song.mp3 -->
  <audio id="bg-music" loop preload="auto">
    <source src="song.mp3" type="audio/mpeg" />
  </audio>

  <!-- خلفيات الكانفاس للنجوم والشلال الضوئي والاحتفال الهادي -->
  <canvas id="sky-canvas"></canvas>
  <canvas id="celebration-canvas"></canvas>

  <!-- ================= الصفحة الأولى: شاشة الدخول ================= -->
  <section id="page-intro">
    <div class="aurora-orb orb-1"></div>
    <div class="aurora-orb orb-2"></div>

    <div class="hero-1212-wrapper" id="hero-1212-box">
      <div class="light-rays"></div>
      <div class="halo-ring"></div>
      <div class="halo-ring-inner"></div>
      <div class="magic-1212" id="magic-1212-text">12<span class="colon">:</span>12</div>
      <div class="year-pill">✦ 2026 ✦</div>
    </div>

    <h1 class="intro-subtitle">في يوم مميز زيك… في حاجة مستنياكي ✨</h1>

    <button class="enter-btn" id="open-curtain-btn">
      اضغطي ينور عيني ❤️
    </button>
  </section>

  <!-- حافة الستارة المضيئة أثناء النزول -->
  <div class="curtain-hem" id="curtain-hem"></div>

  <!-- ================= الصفحة الثانية: ستارة الرسالة ================= -->
  <section id="page-curtain">
    <div class="message-card">
      <div class="card-date-badge">✨ 12 : 12 : 2026 ✨</div>
      <h2 class="card-heading">إلى أغلى ما ليا في الدنيا ❤️</h2>
      <div class="divider"></div>

      <!-- النص هيتكون وينزل كلمة بكلمة على الهادي -->
      <p class="love-letter" id="love-letter-box"></p>

      <!-- التوقيع النهائي -->
      <div class="signature-footer" id="signature-footer">
        ل هنودتـي نـور عيني ❤️
      </div>
    </div>
  </section>

  <script>
    /* =====================================================================
       1. كانفاس النجوم (بما فيها النجوم الزرقاء المتلألئة) + الشهب + شلال 12:12
       ===================================================================== */
    const skyCanvas = document.getElementById('sky-canvas');
    const skyCtx = skyCanvas.getContext('2d');
    const hero1212El = document.getElementById('magic-1212-text');

    let w = (skyCanvas.width = window.innerWidth);
    let h = (skyCanvas.height = window.innerHeight);

    const stars = [];
    const shootingStars = [];
    const cascadeParticles = [];
    let isIntroActive = true;
    let isCalmMode = false;

    function initStars() {
      stars.length = 0;
      const count = Math.min(220, Math.floor((w * h) / 5600));
      for (let i = 0; i < count; i++) {
        const rand = Math.random();
        let color = '#ffffff';
        let isBlue = false;
        if (rand > 0.58) {
          color = Math.random() > 0.45 ? '#38bdf8' : '#7dd3fc';
          isBlue = true;
        } else if (rand > 0.35) {
          color = '#ffd700';
        }

        stars.push({
          x: Math.random() * w,
          y: Math.random() * h,
          r: isBlue ? (Math.random() * 2.1 + 0.6) : (Math.random() * 1.7 + 0.4),
          alpha: Math.random(),
          speed: (Math.random() * 0.016 + 0.004) * (Math.random() < 0.5 ? 1 : -1),
          color,
          isBlue,
          twinkleCross: isBlue && Math.random() > 0.55
        });
      }
    }

    function spawnShootingStar() {
      shootingStars.push({
        x: Math.random() * w * 0.85 + w * 0.1,
        y: Math.random() * h * 0.35,
        len: Math.random() * 90 + 60,
        speed: Math.random() * 7 + 5,
        angle: Math.PI * 0.76,
        alpha: 0.85
      });
    }

    function spawnCascadeFrom1212() {
      if (!isIntroActive || !hero1212El) return;
      const rect = hero1212El.getBoundingClientRect();
      if (rect.width === 0) return;

      const types = ['spark', 'star', 'heart', 'orb'];
      const type = types[Math.floor(Math.random() * types.length)];
      const colors = ['#ffd700', '#fff7cc', '#f6c453', '#7dd3fc', '#ffffff'];

      cascadeParticles.push({
        x: rect.left + Math.random() * rect.width,
        y: rect.bottom - 14 + (Math.random() * 10 - 5),
        vx: (Math.random() - 0.5) * 1.2,
        vy: Math.random() * 1.8 + 1.0,
        size: type === 'heart' ? (Math.random() * 5.5 + 5.5) : (Math.random() * 3.2 + 1.6),
        alpha: 1,
        decay: Math.random() * 0.007 + 0.004,
        wobble: Math.random() * Math.PI * 2,
        wobbleSpeed: Math.random() * 0.05 + 0.02,
        rotation: Math.random() * Math.PI * 2,
        rotSpeed: (Math.random() - 0.5) * 0.05,
        type,
        color: colors[Math.floor(Math.random() * colors.length)]
      });
    }

    function drawMiniHeart(ctx, x, y, size, color, alpha, rot) {
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(rot);
      ctx.globalAlpha = Math.max(0, alpha);
      ctx.fillStyle = color;
      ctx.shadowColor = color;
      ctx.shadowBlur = 8;
      ctx.beginPath();
      const s = size * 0.5;
      ctx.moveTo(0, s * 0.4);
      ctx.bezierCurveTo(0, -s * 0.3, -s, -s * 0.3, -s, s * 0.25);
      ctx.bezierCurveTo(-s, s * 0.75, 0, s * 1.1, 0, s * 1.4);
      ctx.bezierCurveTo(0, s * 1.1, s, s * 0.75, s, s * 0.25);
      ctx.bezierCurveTo(s, -s * 0.3, 0, -s * 0.3, 0, s * 0.4);
      ctx.fill();
      ctx.restore();
    }

    function drawSparkStar(ctx, x, y, size, color, alpha, rot) {
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(rot);
      ctx.globalAlpha = Math.max(0, alpha);
      ctx.fillStyle = color;
      ctx.shadowColor = color;
      ctx.shadowBlur = 12;
      ctx.beginPath();
      for (let i = 0; i < 4; i++) {
        ctx.lineTo(0, -size * 1.7);
        ctx.lineTo(size * 0.35, -size * 0.35);
        ctx.rotate(Math.PI / 2);
      }
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }

    function animateSky() {
      skyCtx.clearRect(0, 0, w, h);

      for (const s of stars) {
        s.alpha += s.speed;
        if (s.alpha >= 1 || s.alpha <= 0.15) s.speed *= -1;
        const currentAlpha = Math.max(0.1, Math.min(1, s.alpha));

        if (s.twinkleCross && currentAlpha > 0.55) {
          drawSparkStar(skyCtx, s.x, s.y, s.r * 1.4, s.color, currentAlpha, 0);
        } else {
          skyCtx.save();
          skyCtx.globalAlpha = currentAlpha;
          skyCtx.fillStyle = s.color;
          skyCtx.shadowColor = s.color;
          skyCtx.shadowBlur = s.isBlue ? s.r * 6 : s.r * 4;
          skyCtx.beginPath();
          skyCtx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          skyCtx.fill();
          skyCtx.restore();
        }
      }

      if (isIntroActive && Math.random() < 0.7) {
        spawnCascadeFrom1212();
      }

      for (let i = cascadeParticles.length - 1; i >= 0; i--) {
        const p = cascadeParticles[i];
        p.wobble += p.wobbleSpeed;
        p.x += p.vx + Math.sin(p.wobble) * 0.45;
        p.y += p.vy;
        p.rotation += p.rotSpeed;
        p.alpha -= p.decay;

        if (p.alpha <= 0 || p.y > h + 20) {
          cascadeParticles.splice(i, 1);
          continue;
        }

        if (p.type === 'heart') {
          drawMiniHeart(skyCtx, p.x, p.y, p.size, p.color, p.alpha, p.rotation);
        } else if (p.type === 'star') {
          drawSparkStar(skyCtx, p.x, p.y, p.size, p.color, p.alpha, p.rotation);
        } else {
          skyCtx.save();
          skyCtx.globalAlpha = Math.max(0, p.alpha);
          skyCtx.fillStyle = p.color;
          skyCtx.shadowColor = p.color;
          skyCtx.shadowBlur = 12;
          skyCtx.beginPath();
          skyCtx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
          skyCtx.fill();
          skyCtx.restore();
        }
      }

      if (Math.random() < (isCalmMode ? 0.008 : 0.014)) spawnShootingStar();

      for (let i = shootingStars.length - 1; i >= 0; i--) {
        const st = shootingStars[i];
        const endX = st.x + Math.cos(st.angle) * st.len;
        const endY = st.y + Math.sin(st.angle) * st.len;

        const grad = skyCtx.createLinearGradient(st.x, st.y, endX, endY);
        grad.addColorStop(0, `rgba(186, 230, 253, ${st.alpha})`);
        grad.addColorStop(1, 'rgba(255, 255, 255, 0)');

        skyCtx.strokeStyle = grad;
        skyCtx.lineWidth = 2;
        skyCtx.beginPath();
        skyCtx.moveTo(st.x, st.y);
        skyCtx.lineTo(endX, endY);
        skyCtx.stroke();

        st.x += Math.cos(st.angle) * st.speed;
        st.y += Math.sin(st.angle) * st.speed;
        st.alpha -= 0.014;

        if (st.alpha <= 0) shootingStars.splice(i, 1);
      }

      requestAnimationFrame(animateSky);
    }

    initStars();
    animateSky();

    /* =====================================================================
       2. كانفاس القلوب والنجوم الهادية في الخلفية
       ===================================================================== */
    const celebCanvas = document.getElementById('celebration-canvas');
    const celebCtx = celebCanvas.getContext('2d');
    celebCanvas.width = w;
    celebCanvas.height = h;

    const particles = [];

    function createGentleBurst(x, y, count = 16) {
      const colors = ['#7dd3fc', '#38bdf8', '#ffd700', '#ff85b3', '#ffffff'];
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const velocity = Math.random() * 2.5 + 0.8;
        particles.push({
          x,
          y,
          vx: Math.cos(angle) * velocity,
          vy: Math.sin(angle) * velocity - 0.8,
          size: Math.random() * 5.5 + 3.5,
          color: colors[Math.floor(Math.random() * colors.length)],
          alpha: 0.85,
          decay: Math.random() * 0.008 + 0.005,
          type: Math.random() > 0.45 ? 'star' : 'heart',
          rotation: Math.random() * Math.PI * 2,
          rotSpeed: (Math.random() - 0.5) * 0.04
        });
      }
    }

    function spawnCalmAmbientParticle() {
      const isStar = Math.random() > 0.45;
      particles.push({
        x: Math.random() * w,
        y: h + 15,
        vx: (Math.random() - 0.5) * 0.6,
        vy: -(Math.random() * 0.9 + 0.45),
        size: isStar ? (Math.random() * 4.5 + 3) : (Math.random() * 6.5 + 5),
        color: isStar ? (Math.random() > 0.35 ? '#38bdf8' : '#7dd3fc') : (Math.random() > 0.5 ? '#ff85b3' : '#ffd700'),
        alpha: 0.65,
        decay: 0.0022,
        type: isStar ? 'star' : 'heart',
        rotation: (Math.random() - 0.5) * 0.4,
        rotSpeed: (Math.random() - 0.5) * 0.015
      });
    }

    let celebrationActive = false;

    function animateCelebration() {
      celebCtx.clearRect(0, 0, w, h);

      if (celebrationActive && Math.random() < 0.065) {
        spawnCalmAmbientParticle();
      }

      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.x += p.vx;
        p.y += p.vy;
        p.rotation += p.rotSpeed;
        p.alpha -= p.decay;

        if (p.alpha <= 0) {
          particles.splice(i, 1);
          continue;
        }

        if (p.type === 'heart') {
          drawMiniHeart(celebCtx, p.x, p.y, p.size, p.color, p.alpha, p.rotation);
        } else {
          drawSparkStar(celebCtx, p.x, p.y, p.size, p.color, p.alpha, p.rotation);
        }
      }

      requestAnimationFrame(animateCelebration);
    }

    animateCelebration();

    window.addEventListener('resize', () => {
      w = skyCanvas.width = celebCanvas.width = window.innerWidth;
      h = skyCanvas.height = celebCanvas.height = window.innerHeight;
      initStars();
    });

    /* =====================================================================
       3. تجهيز الكلام عشان ينزل على الهادي كلمة بكلمة بعد نزول الستارة
       ===================================================================== */
    const letterSegments = [
      { text: 'بمناسبه اليوم داا حبيت اعملك المفاجاه دي واقولك اني ', highlight: false },
      { text: 'بحبك اكتر من اي حاجه وكل حاجه', highlight: true },
      { text: ' وعايز اقول اني مهما شوفت غيرك ولو مبقتيش من نصيبي انا فعلاا هضايق موت ومش هعرف ابقي مع غيرك بس يعني الي عايز حاجه بياخدها ويحاول عشانها ', highlight: false },
      { text: 'وانتي يتحاول عشانك العمر كلو عموما', highlight: true },
      { text: ' وانا فعلا مهما اقول ينور عيني مش هعرف اوفي حقكك ب اي كلام بس انا حقيقي بحبك اكتر من نفسي وربنا يخليكي ليا يهنودتي مع اني زعلان منك بس يلا مش مهم ع تبقي مبسوطه بس ', highlight: false },
      { text: 'وربنا يديمك ليا يستي واشوفك احلي واحده زي م انا شايفك دلوقتي يست البنات ❤️', highlight: true }
    ];

    const letterBox = document.getElementById('love-letter-box');
    const wordElements = [];

    function prepareLetterWords() {
      letterBox.innerHTML = '';
      wordElements.length = 0;

      letterSegments.forEach(seg => {
        const words = seg.text.split(' ');
        words.forEach((word, idx) => {
          if (!word) return;
          const span = document.createElement('span');
          span.textContent = word;
          span.className = 'word-reveal' + (seg.highlight ? ' highlight' : '');
          letterBox.appendChild(span);
          wordElements.push(span);

          if (idx < words.length - 1 || seg.text.endsWith(' ')) {
            letterBox.appendChild(document.createTextNode(' '));
          }
        });
      });
    }

    prepareLetterWords();

    function revealLetterSlowly() {
      let index = 0;
      const interval = setInterval(() => {
        if (index < wordElements.length) {
          wordElements[index].classList.add('visible');
          index++;
        } else {
          clearInterval(interval);
          setTimeout(() => {
            document.getElementById('signature-footer').classList.add('visible');
          }, 450);
        }
      }, 155);
    }

    /* =====================================================================
       4. الانتقال بين الصفحتين ونزول الستارة وتشغيل الأغنية تلقائياً
       ===================================================================== */
    const openBtn = document.getElementById('open-curtain-btn');
    const pageIntro = document.getElementById('page-intro');
    const pageCurtain = document.getElementById('page-curtain');
    const curtainHem = document.getElementById('curtain-hem');
    const bgMusic = document.getElementById('bg-music');

    openBtn.addEventListener('click', () => {
      bgMusic.volume = 0.85;
      bgMusic.play().catch(() => {});

      pageIntro.classList.add('fade-out');
      setTimeout(() => {
        isIntroActive = false;
        isCalmMode = true;
      }, 1400);

      curtainHem.classList.add('dropping');
      pageCurtain.classList.add('open');

      celebrationActive = true;

      setTimeout(() => {
        revealLetterSlowly();
      }, 2400);
    });

    document.addEventListener('click', (e) => {
      if (e.target.closest('button') || !celebrationActive) return;
      createGentleBurst(e.clientX, e.clientY, 14);
    });
  </script>
</body>
</html>