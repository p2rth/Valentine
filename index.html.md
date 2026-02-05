<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <title>Be My Valentine 💖</title>  
  
  <!-- Confetti library -->  
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>  
  
  <style>  
    body {  
      height: 100vh;  
      margin: 0;  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      background: #ffe6ef;  
      font-family: Arial, sans-serif;  
      overflow: hidden;  
    }  
  
    /* Floating hearts */  
    .heart {  
      position: absolute;  
      bottom: -20px;  
      font-size: 24px;  
      animation: floatUp 6s linear infinite;  
      opacity: 0.8;  
    }  
  
    @keyframes floatUp {  
      0% {  
        transform: translateY(0) scale(1);  
        opacity: 0;  
      }  
      10% { opacity: 1; }  
      100% {  
        transform: translateY(-110vh) scale(1.5);  
        opacity: 0;  
      }  
    }  
  
    .card {  
      background: white;  
      padding: 30px 40px;  
      border-radius: 20px;  
      text-align: center;  
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);  
      position: relative;  
      width: 320px;  
      z-index: 2;  
    }  
  
    h2 {  
      margin-bottom: 30px;  
    }  
  
    .buttons {  
      position: relative;  
      height: 60px;  
    }  
  
    button {  
      padding: 12px 20px;  
      border: none;  
      border-radius: 25px;  
      font-size: 16px;  
      cursor: pointer;  
      transition: 0.2s;  
    }  
  
    #yes {  
      background: #ff4d79;  
      color: white;  
      margin-right: 10px;  
    }  
  
    #no {  
      background: #eee;  
      position: absolute;  
      right: 0;  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <h2>Ayra, will you be my Valentine? 💘</h2>  
  
    <div class="buttons">  
      <button id="yes" onclick="yesClicked()">Yes 💖</button>  
      <button id="no">No 🙈</button>  
    </div>  
  </div>  
  
  <script>  
    /* No button runs away */  
    const noBtn = document.getElementById("no");  
  
    noBtn.addEventListener("mouseenter", () => {  
      const card = document.querySelector(".card");  
      const maxX = card.clientWidth - noBtn.offsetWidth;  
      const maxY = card.clientHeight - noBtn.offsetHeight;  
  
      noBtn.style.left = Math.random() * maxX + "px";  
      noBtn.style.top = Math.random() * maxY + "px";  
    });  
  
    /* Floating hearts generator */  
    function createHeart() {  
      const heart = document.createElement("div");  
      heart.className = "heart";  
      heart.innerText = "💖";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.animationDuration = 4 + Math.random() * 4 + "s";  
      heart.style.fontSize = 20 + Math.random() * 20 + "px";  
      document.body.appendChild(heart);  
  
      setTimeout(() => heart.remove(), 8000);  
    }  
  
    setInterval(createHeart, 500);  
  
    /* Confetti + success screen */  
    function yesClicked() {  
      confetti({  
        particleCount: 150,  
        spread: 70,  
        origin: { y: 0.6 }  
      });  
  
      setTimeout(() => {  
        document.body.innerHTML = `  
          <div style="  
            height:100vh;  
            display:flex;  
            justify-content:center;  
            align-items:center;  
            background:#ffe6ef;  
            font-family:Arial;  
            text-align:center;  
          ">  
            <h1>YAYYY 💕<br>You just made my day 😍</h1>  
          </div>  
        `;  
      }, 800);  
    }  
  </script>  
  
</body>  
</html>  
