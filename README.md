# SmartGT-Demo
SmartGT iOS demonstration
<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101820">
<title>SmartGT iOS</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;min-height:100vh;padding:20px;
  display:flex;align-items:center;justify-content:center;
  background:#101820;color:white;
  font-family:Arial,sans-serif
}
.panel{
  width:100%;max-width:760px;padding:30px;
  text-align:center;background:#1b2731;
  border:1px solid #354653;border-radius:24px
}
h1{font-size:42px;letter-spacing:5px;margin:10px}
.subtitle{color:#aab8c2;margin-bottom:28px}
.status{color:#7ed6a5;font-size:13px;margin:25px}
.buttons{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.nav{
  display:block;padding:28px 10px;border-radius:16px;
  color:white;text-decoration:none;font-size:20px;
  font-weight:bold
}
.waze{background:#087eb5}
.maps{background:#287b55}
.nav small{font-weight:normal;font-size:13px}
button{
  margin-top:25px;padding:12px 24px;
  border:1px solid #526574;border-radius:12px;
  background:#354653;color:white;font-size:15px
}
.footer{font-size:12px;color:#aab8c2;margin-top:28px}
@media(max-width:480px){
  .buttons{grid-template-columns:1fr}
  h1{font-size:32px}
  .panel{padding:22px}
}
</style>
</head>
<body>
<main class="panel">
  <h1>SMARTGT</h1>
  <div class="subtitle">Suzuki GSX-S1000GT 2025</div>
  <div class="status" id="status">
    SMARTGT SYSTEM · PROTOTYPE 01
  </div>

  <div class="buttons">
    <a class="nav waze" href="https://waze.com/ul">
      WAZE<br><small id="wazeText">Navigație</small>
    </a>
    <a class="nav maps"
       href="https://www.google.com/maps">
      GOOGLE MAPS<br><small id="mapsText">Navigație</small>
    </a>
  </div>

  <button onclick="changeLanguage()" id="language">
    ROMÂNĂ / ENGLISH
  </button>

  <div class="footer" id="footer">
    Interfață demonstrativă SmartGT iOS
  </div>
</main>

<script>
let english=false;

function changeLanguage(){
  english=!english;
  document.documentElement.lang=english?"en":"ro";

  document.getElementById("status").textContent=
    english?"SMARTGT SYSTEM · PROTOTYPE 01":
    "SMARTGT SYSTEM · PROTOTYPE 01";

  document.getElementById("wazeText").textContent=
    english?"Navigation":"Navigație";

  document.getElementById("mapsText").textContent=
    english?"Navigation":"Navigație";

  document.getElementById("footer").textContent=
    english?"SmartGT iOS demonstration interface":
    "Interfață demonstrativă SmartGT iOS";

  document.getElementById("language").textContent=
    english?"ENGLISH / ROMÂNĂ":"ROMÂNĂ / ENGLISH";
}
</script>
</body>
</html>
