<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f8e5e8">
<title>Will you be mine? ❤️</title>
<style>
  :root {
    --rose: #b85f78;
    --deep: #864357;
    --paper: #fffaf6;
    --pink: #f5dce2;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100svh;
    overflow-x: hidden;
    display: grid;
    place-items: center;
    padding: 24px 14px;
    color: var(--deep);
    background:
      radial-gradient(circle at 15% 15%, #fff8f3 0 2px, transparent 3px),
      radial-gradient(circle at 85% 80%, #fff8f3 0 2px, transparent 3px),
      linear-gradient(145deg, #fbecef, #f3d8df 55%, #fff4ed);
    font-family: Georgia, 'Times New Roman', serif;
  }
  .petal {
    position: fixed;
    top: -35px;
    z-index: 0;
    pointer-events: none;
    opacity: .55;
    animation: fall linear forwards;
  }
  @keyframes fall {
    to { transform: translateY(110svh) rotate(300deg); opacity: 0; }
  }
  .card {
    position: relative;
    z-index: 1;
    width: min(100%, 470px);
    padding: 36px 24px 32px;
    text-align: center;
    border: 1px solid rgba(255,255,255,.9);
    border-radius: 28px;
    background: rgba(255,250,246,.88);
    box-shadow: 0 22px 65px rgba(126, 65, 85, .14);
    backdrop-filter: blur(8px);
    animation: arrive .8s ease both;
  }
  @keyframes arrive {
    from { opacity: 0; transform: translateY(15px) scale(.98); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }
  .flower { font-size: 42px; margin-bottom: 12px; }
  .eyebrow {
    margin: 0 0 12px;
    color: #b47b89;
    font: 11px/1.4 Arial, sans-serif;
    letter-spacing: .22em;
    text-transform: uppercase;
  }
  h1 {
    margin: 0;
    color: var(--rose);
    font-size: clamp(34px, 9vw, 48px);
    line-height: 1.12;
    font-weight:  normal;
  }
  .intro {
    margin: 16px 0 27px;
    color: #9b7180;
    font: 14px/1.7 Arial, sans-serif;
  }
  .buttons { display: flex; justify-content: center; gap: 13px; }
  button {
    min-width: 112px;
    border: 0;
    border-radius: 999px;
    padding: 13px 22px;
    font: 600 14px Arial, sans-serif;
  }
  #yes {
    color: white;
    background: linear-gradient(135deg, #c76e89, #ad526f);
    box-shadow: 0 7px 18px rgba(173,82,111,.23);
    cursor: pointer;
    transition: transform .2s, box-shadow .2s;
  }
  #yes:hover { transform: translateY(-2px); box-shadow: 0 10px 22px rgba(173,82,111,.3); }
  #no { color: #b9a4aa; background: #eee7e6; cursor: not-allowed; }
  .tiny-note {
    margin: 22px 0 0;
    color: #bd9ca6;
    font: 11px Arial, sans-serif;
  }
  #letter {
    display: none;
    margin-top: 24px;
    padding: 22px 19px;
    text-align: left;
    border: 1px solid #f0dce0;
    border-radius: 18px;
    background: #fffdf9;
    animation: arrive .7s ease both;
  }
  #letter .letter-heading {
    margin: 0 0 15px;
    text-align: center;
    color: var(--rose);
    font-size: 24px;
    font-weight: normal;
  }
  #letter p {
    margin: 0;
    white-space: pre-wrap;
    color: #76535f;
    font: 14px/1.85 Arial, sans-serif;
    overflow-wrap: anywhere;
  }
  .signature { margin-top: 17px; text-align: center; color: #bd8192; font-size: 19px; }
  @media (max-width: 360px) {
    .card { padding: 30px 17px 26px; }
    #letter { padding: 18px 15px; }
    #letter p { font-size: 13px; }
  }
</style>
</head>
<body>
<main class="card">
  <div class="flower" aria-hidden="true">🌷</div>
  <p class="eyebrow">A little question, from me to you</p>
  <h1 id="question">Will you be mine? ❤️</h1>
  <p class="intro" id="intro">I wanted to ask you something...</p>

  <div class="buttons" id="buttons">
    <button id="yes" type="button">YES ❤️</button>
    <button id="no" type="button" disabled aria-disabled="true">NO 🙈</button>
  </div>
  <p class="tiny-note" id="note">Made with a little courage and a lot of heart.</p>

  <section id="letter" aria-live="polite">
    <h2 class="letter-heading">A little something from my heart 💌</h2>
    <p>okay look ngl im kinda nervous typing this out cuz you’re literally the first person i have ever actually tried doing this for 😭❤️  i know you already know i like you, and im not gonna say some  movie speech or fake promises cuz i get why you’re scared of things getting toxic or ending up hurt 
 i genuinely respect you for protecting your peace like that. i just really like what we have and don’t wanna rush  at all 🥺 you don’t have to figure everything  hoping you’ll give us a chance whenever you feel ready, even if we take it super slow. i’d way rather just keep being here and actually show you over time that im loyal, consistent, and safe to trust than just say words you’ve probably heard before no matter how much time you need, i’m not gonna switch up on you or make things weird—i’m just really glad i met you and can be real with you 🤧</p>
    <div class="signature">❤️</div>
  </section>
</main>

<script>
  const yes = document.getElementById('yes');
  yes.addEventListener('click', () => {
    document.getElementById('question').textContent = 'You just made me smile ❤️';
    document.getElementById('intro').style.display = 'none';
    document.getElementById('buttons').style.display = 'none';
    document.getElementById('note').style.display = 'none';
    document.getElementById('letter').style.display = 'block';
    window.scrollTo({ top: 0, behavior: 'smooth' });
  });

  const symbols = ['♡', '♥', '✿', '🌸'];
  function makePetal() {
    const el = document.createElement('span');
    el.className = 'petal';
    el.textContent = symbols[Math.floor(Math.random() * symbols.length)];
    el.style.left = Math.random() * 100 + 'vw';
    el.style.fontSize = (12 + Math.random() * 15) + 'px';
    el.style.animationDuration = (7 + Math.random() * 6) + 's';
    document.body.appendChild(el);
    setTimeout(() => el.remove(), 14000);
  }
  setInterval(makePetal, 850);
</script>
</body>
</html>
