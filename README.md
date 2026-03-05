# Meli.htlm[novia.html](https://github.com/user-attachments/files/25753850/novia.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Una pregunta importante 💕</title>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Nunito:wght@400;700;900&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --pink: #ff6b9d;
      --pink-light: #ffb3cc;
      --pink-dark: #e0457a;
      --cream: #fff5f8;
      --yes: #ff4d88;
      --no: #b0b0b0;
    }

    body {
      min-height: 100vh;
      background: var(--cream);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Nunito', sans-serif;
      overflow: hidden;
      position: relative;
    }

    /* Floating hearts background */
    .heart-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .heart-bg span {
      position: absolute;
      bottom: -60px;
      font-size: 1.5rem;
      opacity: 0;
      animation: floatUp linear infinite;
    }

    @keyframes floatUp {
      0%   { transform: translateY(0) rotate(0deg); opacity: 0.6; }
      100% { transform: translateY(-110vh) rotate(20deg); opacity: 0; }
    }

    /* Card */
    .card {
      position: relative;
      z-index: 1;
      background: white;
      border-radius: 32px;
      padding: 52px 60px 48px;
      box-shadow: 0 20px 80px rgba(255, 107, 157, 0.25), 0 4px 16px rgba(255,107,157,0.1);
      text-align: center;
      max-width: 460px;
      width: 90vw;
      border: 2px solid #ffe0ec;
    }

    .emoji-top {
      font-size: 3.6rem;
      display: block;
      margin-bottom: 16px;
      animation: pulse 1.8s ease-in-out infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50%       { transform: scale(1.12); }
    }

    h1 {
      font-family: 'Pacifico', cursive;
      font-size: 2.2rem;
      color: var(--pink-dark);
      margin-bottom: 12px;
      line-height: 1.2;
    }

    .subtitle {
      color: #c47fa0;
      font-size: 1rem;
      margin-bottom: 40px;
      font-weight: 700;
    }

    .buttons {
      display: flex;
      gap: 18px;
      justify-content: center;
      align-items: center;
      flex-wrap: wrap;
      min-height: 80px;
    }

    button {
      border: none;
      cursor: pointer;
      font-family: 'Nunito', sans-serif;
      font-weight: 900;
      border-radius: 50px;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    #btn-yes {
      background: linear-gradient(135deg, var(--pink), var(--pink-dark));
      color: white;
      font-size: 1.1rem;
      padding: 14px 32px;
      box-shadow: 0 6px 24px rgba(255, 77, 136, 0.4);
      transform-origin: center;
    }

    #btn-yes:hover {
      box-shadow: 0 10px 32px rgba(255, 77, 136, 0.55);
      transform: scale(1.06) !important;
    }

    #btn-no {
      background: #f0f0f0;
      color: #999;
      font-size: 1rem;
      padding: 12px 26px;
    }

    #btn-no:hover { background: #e5e5e5; }

    /* Success screen */
    .success {
      display: none;
      flex-direction: column;
      align-items: center;
      gap: 16px;
      animation: popIn 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    .success.show { display: flex; }

    @keyframes popIn {
      0%   { transform: scale(0.6); opacity: 0; }
      100% { transform: scale(1);   opacity: 1; }
    }

    .success-emoji { font-size: 4.5rem; }

    .success-text {
      font-family: 'Pacifico', cursive;
      font-size: 2.6rem;
      color: var(--pink-dark);
    }

    .success-sub {
      font-size: 1rem;
      color: #c47fa0;
      font-weight: 700;
    }

    /* Confetti */
    .confetti-piece {
      position: fixed;
      width: 10px;
      height: 10px;
      border-radius: 2px;
      opacity: 0;
      pointer-events: none;
      z-index: 999;
      animation: confettiFall 1.5s ease-in forwards;
    }

    @keyframes confettiFall {
      0%   { opacity: 1; transform: translateY(0) rotateZ(0deg); }
      100% { opacity: 0; transform: translateY(80vh) rotateZ(720deg); }
    }
  </style>
</head>
<body>

  <!-- Floating hearts -->
  <div class="heart-bg" id="heartBg"></div>

  <div class="card" id="mainCard">
    <span class="emoji-top">🥺</span>

    <!-- Question view -->
    <div id="question">
      <h1>¿Querés ser<br/>mi novia?</h1>
      <p class="subtitle">Pensalo bien... 💕</p>
      <div class="buttons">
        <button id="btn-yes" onclick="onYes()">Sí 💖</button>
        <button id="btn-no"  onclick="onNo()">No</button>
      </div>
    </div>

    <!-- Success view -->
    <div class="success" id="successView">
      <span class="success-emoji">🥰</span>
      <div class="success-text">¡Yo también!</div>
      <p class="success-sub">Sabía que ibas a decir que sí 💕✨</p>
    </div>
  </div>

  <script>
    // --- Floating hearts background ---
    const heartBg = document.getElementById('heartBg');
    const emojis = ['💕','💗','💖','💓','🌸','✨','💞','🩷'];
    for (let i = 0; i < 22; i++) {
      const s = document.createElement('span');
      s.textContent = emojis[Math.floor(Math.random() * emojis.length)];
      s.style.left = Math.random() * 100 + 'vw';
      s.style.animationDuration = (4 + Math.random() * 6) + 's';
      s.style.animationDelay = (Math.random() * 8) + 's';
      s.style.fontSize = (1 + Math.random() * 1.2) + 'rem';
      heartBg.appendChild(s);
    }

    // --- "No" button: grow "Sí" button ---
    let noCount = 0;
    const btnYes = document.getElementById('btn-yes');
    const btnNo  = document.getElementById('btn-no');

    function onNo() {
      noCount++;
      const scale = 1 + noCount * 0.18;
      const fontSize = 1.1 + noCount * 0.12;
      btnYes.style.transform = `scale(${scale})`;
      btnYes.style.fontSize  = fontSize + 'rem';
      btnYes.style.padding   = (14 + noCount * 2) + 'px ' + (32 + noCount * 4) + 'px';

      // Shrink "No" progressively
      const noScale = Math.max(0.55, 1 - noCount * 0.08);
      btnNo.style.transform = `scale(${noScale})`;
      btnNo.style.opacity   = Math.max(0.3, 1 - noCount * 0.08);

      if (noCount >= 7) {
        btnNo.style.display = 'none';
      }
    }

    // --- "Sí" button ---
    function onYes() {
      document.getElementById('question').style.display = 'none';
      document.querySelector('.emoji-top').textContent = '🥰';
      const sv = document.getElementById('successView');
      sv.classList.add('show');
      launchConfetti();
    }

    // --- Confetti ---
    function launchConfetti() {
      const colors = ['#ff6b9d','#ffb3cc','#ff4d88','#ffd6e7','#ff8fb8','#ffe0ec','#c084fc','#f9a8d4'];
      for (let i = 0; i < 90; i++) {
        setTimeout(() => {
          const el = document.createElement('div');
          el.className = 'confetti-piece';
          el.style.left = (10 + Math.random() * 80) + 'vw';
          el.style.top  = (10 + Math.random() * 30) + 'vh';
          el.style.background = colors[Math.floor(Math.random() * colors.length)];
          el.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
          el.style.width  = (6 + Math.random() * 8) + 'px';
          el.style.height = (6 + Math.random() * 8) + 'px';
          el.style.animationDuration = (1.2 + Math.random() * 1) + 's';
          document.body.appendChild(el);
          setTimeout(() => el.remove(), 2500);
        }, i * 18);
      }
    }
  </script>
</body>
</html>
