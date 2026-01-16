<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hello Cintana</title>

<meta property="og:title" content="Hello Cintana">
<meta property="og:description" content="A small birthday note, made just for you.">
<meta property="og:url" content="https://hellocintana.edgeone.app/">

<style>
/* CSS unchanged */
</style>
</head>

<body>

<audio id="bgm" loop>
  <source src="love-wave-to-earth.mp3" type="audio/mpeg">
</audio>

<div class="overlay" id="overlay">
  <div class="open-box">
    <h1>Hi Cintana 🤍</h1>
    <p>
      This is just a small message,<br>
      made slowly and with care.<br>
      Click it, okay?
    </p>
    <button class="open-btn" onclick="openPage()">Open</button>
  </div>
</div>

<script>
function openPage(){
  document.getElementById("overlay").style.display="none";
  const music = document.getElementById("bgm");
  music.volume = 0;
  music.play();

  let v = 0;
  const fade = setInterval(()=>{
    if(v < 0.5){
      v += 0.02;
      music.volume = v;
    } else {
      clearInterval(fade);
    }
  }, 200);
}

const items = ["❤","🌸","🌹","🧸","💗"];
for(let i=0;i<30;i++){
  const el = document.createElement("div");
  el.className = "fall";
  el.innerHTML = items[Math.floor(Math.random()*items.length)];
  el.style.left = Math.random()*100+"vw";
  el.style.fontSize = 14 + Math.random()*22 + "px";
  el.style.animationDuration = 10 + Math.random()*10 + "s";
  document.body.appendChild(el);
}

function sayThanks(){
  alert("Yess 🤍 Thank you for reading until the end.");
}
</script>

<div class="container">
  <div class="screen">
    <div class="card">
      <h2>Hello, Cintana</h2>

      <p>
        Happy Birthday 🤍  
        Today may arrive like any ordinary day,  
        but I hope it feels a little warmer than usual.
      </p>

      <p>
        I hope you’re always healthy,  
        don’t get grumpy too often,  
        and get enough rest  
        (even though you sometimes forget to rest).
      </p>

      <p>
        May small things come to you often:  
        sudden laughter,  
        unexpected good news,  
        and days that pass without too many troubles.
      </p>

      <p>
        Happy growing older.  
        May whatever you’re fighting for  
        slowly find its way to success,  
        without you having to be too tired.
      </p>

      <div class="name">— With love, Admin Buah</div>
      <div class="site">hellocintana.edgeone.app</div>

      <button class="thanks-btn" onclick="sayThanks()">Thank You 🤍</button>
    </div>
  </div>
</div>

</body>
</html>
