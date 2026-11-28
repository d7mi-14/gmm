
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>رسالة صباحية لإسراء ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  font-family: Tahoma, Arial, sans-serif;
  color: white;
  background:
    radial-gradient(circle at 20% 20%, #ff9db633, transparent 35%),
    linear-gradient(145deg, #581326, #a9163a, #68152f);
}

.container {
  width: 100%;
  max-width: 500px;
  padding: 35px 20px;
  text-align: center;
  border: 1px solid #ffffff55;
  border-radius: 28px;
  background: rgba(255, 225, 233, 0.13);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  box-shadow: 0 20px 60px #25000c55;
}

.small-title {
  color: #ffd5df;
  font-size: 14px;
}

h1 {
  font-size: 28px;
  margin: 15px 0;
}

.description {
  color: #ffe8ee;
  line-height: 2;
  margin-bottom: 30px;
}

/* الظرف */

.envelope-button {
  background: none;
  border: none;
  cursor: pointer;
  width: 100%;
  max-width: 310px;
}

.envelope {
  position: relative;
  height: 190px;
  filter: drop-shadow(0 15px 20px #30001066);
  transition: transform .3s;
}

.envelope-button:hover .envelope {
  transform: translateY(-5px);
}

.envelope-back {
  position: absolute;
  inset: 20px 0 0;
  background: linear-gradient(145deg, #ffc1d0, #ff7096);
  border-radius: 13px;
}

.letter-preview {
  position: absolute;
  left: 8%;
  right: 8%;
  bottom: 12px;
  height: 145px;
  border-radius: 10px;
  background: #fff5f7;
  color: #a9163a;
  display: grid;
  place-items: center;
  font-size: 40px;
  transition: .8s;
}

.flap {
  position: absolute;
  top: 20px;
  height: 0;
  border-left: 155px solid transparent;
  border-right: 155px solid transparent;
  border-top: 100px solid #ffc1d0;
  transform-origin: top center;
  transition: transform .7s;
  z-index: 4;
}

.pocket {
  position: absolute;
  inset: 20px 0 0;
  border-radius: 13px;
  background: linear-gradient(145deg, #ff9db6, #ed557c);
  clip-path: polygon(0 0, 50% 58%, 100% 0, 100% 100%, 0 100%);
  z-index: 3;
}

.seal {
  position: absolute;
  top: 91px;
  left: 50%;
  transform: translateX(-50%);
  width: 43px;
  height: 43px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: #a9163a;
  color: white;
  font-size: 24px;
  z-index: 5;
  transition: .3s;
}

.hint {
  margin-top: 20px;
  color: #ffe4eb;
  animation: pulse 2s infinite;
}

/* الرسالة */

.letter {
  display: none;
  margin-top: 25px;
  padding: 25px 18px;
  border: 1px solid #ffffff55;
  border-radius: 20px;
  background: rgba(255, 239, 244, 0.13);
  animation: rise .8s ease;
}

.letter h2 {
  color: #ffe0e8;
  font-size: 19px;
  margin-bottom: 20px;
}

.message {
  font-size: 21px;
  font-weight: bold;
  line-height: 2.2;
  color: #fff9fb;
}

.signature {
  color: #ffd1dd;
  margin-top: 20px;
}

/* حالة فتح الظرف */

.opened .flap {
  transform: rotateX(180deg);
  z-index: 0;
}

.opened .letter-preview {
  transform: translateY(-105px);
  opacity: 0;
}

.opened .seal {
  opacity: 0;
}

.opened .hint {
  display: none;
}

.opened .letter {
  display: block;
}

/* القلوب المتحركة */

.heart {
  position: fixed;
  bottom: -30px;
  color: #ffd1dd;
  pointer-events: none;
  animation: floatUp 6s linear forwards;
}

.footer {
  margin-top: 25px;
  color: #ffe2ea;
  font-size: 13px;
}

@keyframes pulse {
  50% { opacity: .5; }
}

@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes floatUp {
  to {
    transform: translateY(-110vh) rotate(25deg);
    opacity: 0;
  }
}
</style>
</head>

<body>

<div class="container" id="card">

  <p class="small-title">
    رسالة صغيرة من عبدالرحمن ❤️
  </p>

  <h1>صباح الخير يا إسرائي</h1>

  <p class="description">
    وصلتك رسالة صغيرة من شخص يحبك...
    <br>
    اضغطي على الظرف وافتحيها.
  </p>

  <button class="envelope-button" id="openLetter">
    <div class="envelope">

      <div class="envelope-back"></div>

      <div class="letter-preview">
        ♥
      </div>

      <div class="flap"></div>

      <div class="pocket"></div>

      <div class="seal">
        ♥
      </div>

    </div>
  </button>

  <p class="hint">
    اضغطي هنا لفتح رسالتك ❤️
  </p>

  <section class="letter" id="letter">

    <h2>إلى إسراء، من قلبي ❤️</h2>

    <p class="message">
      صباح الخير يا أول من سكن قلبي وآخر منتهى غرامي
      <br>
      يا أجمل أقداري، ويا من له في خافقي حب ما تغيّره الأيام
    </p>

    <p class="signature">
      من عبدالرحمن، بكل الحب ❤️
    </p>

  </section>

  <p class="footer">
    صباحك حب، يا إسراء ✨
  </p>

</div>

<script>

const card = document.getElementById("card");
const button = document.getElementById("openLetter");

let opened = false;

button.addEventListener("click", () => {

  if (opened) return;

  opened = true;

  card.classList.add("opened");

  button.setAttribute("aria-expanded", "true");

  // قلوب متحركة عند فتح الرسالة

  for (let i = 0; i < 15; i++) {

    setTimeout(() => {

      const heart = document.createElement("span");

      heart.className = "heart";

      heart.textContent =
        Math.random() > 0.5 ? "♥" : "♡";

      heart.style.left =
        (8 + Math.random() * 84) + "%";

      heart.style.fontSize =
        (15 + Math.random() * 18) + "px";

      heart.style.animationDuration =
        (4 + Math.random() * 3) + "s";

      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 7500);

    }, i * 120);

  }

});

</script>

</body>
</html>
