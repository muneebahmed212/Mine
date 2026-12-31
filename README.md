
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Muneeb ❤️ Anusha | New Year Surprise</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background: radial-gradient(circle at top, #15366b, #07152e 65%, #020817);
    color: #ff80b5;
    font-family: Georgia, serif;
    text-align: center;
    min-height: 100vh;
    overflow-x: hidden;
}

.screen {
    display: none;
    min-height: 100vh;
    padding: 35px 18px;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    animation: appear 0.8s ease;
}

.screen.active { display: flex; }

@keyframes appear {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

h1 {
    color: #ff70ad;
    font-size: clamp(29px, 7vw, 43px);
    text-shadow: 0 0 15px #ff1680, 0 0 35px #ff1680;
    margin: 15px 0;
}

h2 {
    color: #ff91c2;
    margin: 15px 0;
    text-shadow: 0 0 12px #ff4c9b;
}

p {
    color: #ffe0ef;
    font-size: 17px;
    line-height: 1.8;
    max-width: 600px;
}

button {
    border: 1px solid #ffb0d1;
    padding: 14px 25px;
    border-radius: 30px;
    background: linear-gradient(135deg, #ff4b99, #d41476);
    color: white;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    margin: 15px 5px;
    box-shadow: 0 0 18px #ff278c;
}

button:active { transform: scale(.95); }

.glow {
    animation: glow 2s infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 10px #ff4c9b; }
    to { text-shadow: 0 0 30px #ff1680, 0 0 50px #ff1680; }
}

.names {
    font-size: clamp(25px, 7vw, 39px);
    font-weight: bold;
    color: #ff91c2;
    text-shadow: 0 0 20px #ff1680;
    margin: 20px 0;
}

.heart {
    font-size: 65px;
    animation: heartbeat 1s infinite;
    margin: 15px;
}

@keyframes heartbeat {
    50% { transform: scale(1.2); }
}

.candle {
    font-size: 95px;
    margin: 25px;
    cursor: pointer;
    filter: drop-shadow(0 0 20px #ffb347);
    animation: float 2s infinite ease-in-out;
}

@keyframes float {
    50% { transform: translateY(-10px); }
}

.flame {
    display: inline-block;
    animation: flicker .3s infinite alternate;
}

@keyframes flicker {
    from { opacity: .6; transform: scale(.9); }
    to { opacity: 1; transform: scale(1.1); }
}

canvas {
    background: rgba(255,255,255,.04);
    border: 2px solid #ff69aa;
    border-radius: 18px;
    width: min(90vw, 420px);
    height: min(90vw, 420px);
    touch-action: none;
    box-shadow: 0 0 25px rgba(255,70,150,.3);
}

input {
    padding: 15px;
    width: 210px;
    border-radius: 12px;
    border: 2px solid #ff70ad;
    background: #10294e;
    color: white;
    font-size: 23px;
    text-align: center;
    letter-spacing: 8px;
    outline: none;
    margin: 20px;
}

.letter {
    max-width: 650px;
    max-height: 53vh;
    overflow-y: auto;
    background: rgba(20,50,95,.85);
    border: 1px solid #ff70ad;
    border-radius: 20px;
    padding: 24px;
    text-align: left;
    box-shadow: 0 0 25px rgba(255,70,150,.25);
}

.letter p {
    white-space: pre-line;
    font-size: 16px;
}

.small {
    font-size: 13px;
    color: #a9d9ff;
    margin-top: 12px;
}

.stars, .floating-hearts {
    position: fixed;
    inset: 0;
    pointer-events: none;
    overflow: hidden;
    z-index: 0;
}

.star {
    position: absolute;
    color: #ff8fbe;
    animation: twinkle 3s infinite alternate;
}

@keyframes twinkle {
    from { opacity: .2; }
    to { opacity: 1; }
}

.floating-heart {
    position: absolute;
    bottom: -40px;
    color: #ff75b5;
    animation: rise linear forwards;
    opacity: .8;
}

@keyframes rise {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

.screen {
    position: relative;
    z-index: 1;
}

#finalPopup {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.88);
    z-index: 10;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.popup {
    background: linear-gradient(145deg, #102b57, #07152e);
    border: 2px solid #ff70ad;
    box-shadow: 0 0 35px #ff1680;
    border-radius: 25px;
    padding: 30px 20px;
    width: min(100%, 410px);
    animation: appear .7s ease;
}

.popup h1 { font-size: 30px; }

.signature {
    color: #ff91c2;
    font-style: italic;
    margin-top: 20px;
    font-size: 17px;
}

#fireworks {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 20;
    display: none;
}

</style>
</head>

<body>

<div class="stars" id="stars"></div>
<div class="floating-hearts" id="floatingHearts"></div>
<canvas id="fireworks"></canvas>


<!-- 1. WELCOME -->

<section class="screen active" id="welcome">

<p class="small">A SPECIAL SURPRISE CREATED WITH LOVE</p>

<h1 class="glow">Happy New Year 2027 ✨</h1>

<div class="names">
MUNEEB <span style="color:white;">❤️</span> ANUSHA
</div>

<div class="heart">💗</div>

<h2>My Beautiful Anusha</h2>

<p>
This little website is not just a New Year wish.
It's a small piece of my heart, made especially
for the most special girl in my life.
</p>

<p style="margin-top:18px;">
I have a few surprises waiting for you.
Are you ready, my love? 💕
</p>

<button onclick="showScreen('candleScreen')">
Begin Our Little Surprise 💌
</button>

<p class="signature">With love, Muneeb ❤️</p>

</section>


<!-- 2. CANDLE -->

<section class="screen" id="candleScreen">

<p class="small">A WISH FROM MY HEART TO YOURS</p>

<h1>Make A Wish, Anusha ✨</h1>

<p>
Close your eyes, think of something beautiful
and make a wish for this new year.
</p>

<div class="candle" id="candle" onclick="blowCandle()">
<span class="flame" id="flame">🔥</span><br>
🕯️
</div>

<p id="candleText">Tap the candle to blow it out 💨</p>

<button id="candleButton" onclick="blowCandle()">
Blow The Candle 💨
</button>

<button id="heartNext" style="display:none;"
onclick="showScreen('heartScreen')">
Continue, My Love ❤️
</button>

</section>


<!-- 3. HEART -->

<section class="screen" id="heartScreen">

<p class="small">A LITTLE PIECE OF MY HEART</p>

<h1>Draw Our Heart ❤️</h1>

<p>
Anusha, this heart represents my love.
Trace the little pink dots with your finger.
</p>

<br>

<canvas id="heartCanvas" width="420" height="420"></canvas>

<p class="small">
Every little dot is a reminder of my love for you.
</p>

<button onclick="clearDrawing()">Draw Again ↻</button>

<button onclick="showScreen('pinScreen')">
My Heart Is Complete ❤️
</button>

</section>


<!-- 4. PIN -->

<section class="screen" id="pinScreen">

<p class="small">ONLY YOU KNOW THIS LITTLE SECRET</p>

<h1>A Secret For You 🔐</h1>

<div class="heart">💌</div>

<p>
There is something special waiting behind
this little secret. Unlock it, my girl!
</p>

<h2>Enter Your Secret PIN</h2>

<input
type="password"
id="pinInput"
placeholder="••••"
maxlength="4"
inputmode="numeric"
autocomplete="off"
>

<br>

<button onclick="checkPIN()">
Unlock My Heart 🔓
</button>

<p id="pinMessage"></p>

</section>


<!-- 5. LOVE LETTER -->

<section class="screen" id="letterScreen">

<p class="small">A LETTER FROM MUNEEB TO ANUSHA</p>

<h1 class="glow">My Love, Anusha ❤️</h1>

<div class="heart">💗</div>

<div class="letter">

<h2 style="text-align:center;">
To My Favourite Girl
</h2>

<p>
My Dearest Anusha ❤️

Happy New Year, my beautiful girl!

As we step into another year, I just want you to know how incredibly special you are to me. I have so many feelings in my heart for you, and sometimes I genuinely struggle to find the right words to express them.

You have brought so much happiness, peace, love and beautiful moments into my life. Every little conversation, every smile, every laugh and every moment we spend together becomes something precious to me.

Anusha, I want this year to be beautiful for you. I wish you endless happiness, good health, success, peace of mind and countless reasons to smile. May all your dreams come closer to reality and may you always find strength during difficult days.

I want to keep supporting you, caring for you, making you smile and reminding you how important you are. I want you to feel appreciated, respected and loved. Even when words are not enough, I hope my actions always remind you that you mean so much to me.

Thank you for every little thing you do. Thank you for your patience, your beautiful smile, your care, your love and all the moments that have made my life more special.

I don't know everything this new year has planned for us, but I genuinely wish for more laughter, more beautiful memories, more understanding and more happiness together.

If I could make one wish for this new year, it would be to see you happy. Your smile means so much to me, and I hope this year gives you every reason to keep smiling.

Anusha, you are not just someone I love. You are someone I deeply appreciate, someone whose happiness matters to me and someone who holds a very special place in my heart.

Thank you for being part of my life.

I LOVE YOU SO MUCH, ANUSHA! ❤️

May your 2027 be as beautiful as your heart.

HAPPY NEW YEAR, MY LOVE! 🎉

Forever sending you love,

Yours,
Muneeb ❤️
</p>

</div>

<button onclick="showFinal()">
One Last Thing, Anusha 💗
</button>

</section>


<!-- 6. FINAL POPUP -->

<div id="finalPopup">

<div class="popup">

<div class="heart">💗</div>

<h1>Thank You, Anusha!</h1>

<h2>For Everything ❤️</h2>

<p>
Thank you for being you.

Thank you for every smile,
every beautiful moment,
every bit of love and care.

Thank you for making my world
a little more beautiful.

I hope you always remember
how special you are to me.
</p>

<div class="names" style="font-size:25px;">
MUNEEB ❤️ ANUSHA
</div>

<h2>HAPPY NEW YEAR 2027 🎉</h2>

<p class="signature">
Made with endless love by Muneeb.
</p>

<button onclick="closeFinal()">
One More Hug 🤗
</button>

</div>

</div>


<script>

// STARS

const stars = document.getElementById("stars");

for (let i = 0; i < 55; i++) {
    const star = document.createElement("span");
    star.className = "star";
    star.innerHTML = "✦";
    star.style.left = Math.random() * 100 + "%";
    star.style.top = Math.random() * 100 + "%";
    star.style.animationDelay = Math.random() * 3 + "s";
    star.style.fontSize = (8 + Math.random() * 13) + "px";
    stars.appendChild(star);
}


// FLOATING HEARTS

function createHeart() {
    const heart = document.createElement("span");
    heart.className = "floating-heart";
    heart.innerHTML = ["♥", "♡", "💗", "💕"][
        Math.floor(Math.random() * 4)
    ];

    heart.style.left = Math.random() * 100 + "%";
    heart.style.fontSize = (15 + Math.random() * 22) + "px";
    heart.style.animationDuration = (5 + Math.random() * 5) + "s";

    document.getElementById("floatingHearts").appendChild(heart);

    setTimeout(() => heart.remove(), 10000);
}

setInterval(createHeart, 700);


// NAVIGATION

function showScreen(id) {
    document.querySelectorAll(".screen").forEach(screen => {
        screen.classList.remove("active");
    });

    document.getElementById(id).classList.add("active");

    if (id === "heartScreen") {
        setTimeout(drawDottedHeart, 100);
    }

    window.scrollTo(0, 0);
}


// CANDLE

let candleBlown = false;

function blowCandle() {
    if (candleBlown) return;

    candleBlown = true;

    document.getElementById("flame").style.display = "none";

    document.getElementById("candleText").innerText =
        "Your wish is now in the stars! ✨❤️";

    document.getElementById("candleButton").style.display = "none";

    document.getElementById("heartNext").style.display = "inline-block";
}


// HEART DRAWING

const canvas = document.getElementById("heartCanvas");
const ctx = canvas.getContext("2d");

let drawing = false;
let lastPoint = null;

function heartPoint(t) {
    const x = 16 * Math.pow(Math.sin(t), 3);

    const y = 13 * Math.cos(t)
        - 5 * Math.cos(2*t)
        - 2 * Math.cos(3*t)
        - Math.cos(4*t);

    return {
        x: 210 + x * 9,
        y: 210 - y * 9
    };
}

function drawDottedHeart() {
    ctx.clearRect(0, 0, 420, 420);

    ctx.fillStyle = "#ff70ad";
    ctx.shadowColor = "#ff1680";
    ctx.shadowBlur = 8;

    for (let i = 0; i < 180; i++) {
        const point = heartPoint(i * Math.PI * 2 / 180);

        ctx.beginPath();
        ctx.arc(point.x, point.y, 2.5, 0, Math.PI * 2);
        ctx.fill();
    }

    ctx.shadowBlur = 0;
}

function getPosition(event) {
    const rect = canvas.getBoundingClientRect();

    return {
        x: (event.clientX - rect.left) * 420 / rect.width,
        y: (event.clientY - rect.top) * 420 / rect.height
    };
}

canvas.addEventListener("pointerdown", function(event) {
    event.preventDefault();

    drawing = true;
    lastPoint = getPosition(event);

    canvas.setPointerCapture(event.pointerId);
});

canvas.addEventListener("pointermove", function(event) {
    if (!drawing) return;

    event.preventDefault();

    const point = getPosition(event);

    ctx.beginPath();
    ctx.moveTo(lastPoint.x, lastPoint.y);
    ctx.lineTo(point.x, point.y);

    ctx.strokeStyle = "#ff4b99";
    ctx.lineWidth = 5;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.stroke();

    lastPoint = point;
});

function stopDrawing() {
    drawing = false;
    lastPoint = null;
}

canvas.addEventListener("pointerup", stopDrawing);
canvas.addEventListener("pointercancel", stopDrawing);

function clearDrawing() {
    drawDottedHeart();
}


// PIN

function checkPIN() {
    const pin = document.getElementById("pinInput").value;
    const message = document.getElementById("pinMessage");

    if (pin === "2498") {
        message.style.color = "#ff91c2";
        message.innerText = "You unlocked my heart! ❤️";

        setTimeout(() => showScreen("letterScreen"), 800);

    } else {
        message.style.color = "#ff5555";
        message.innerText = "Not quite, my love! Try again 💗";

        document.getElementById("pinInput").value = "";
    }
}

document.getElementById("pinInput").addEventListener(
    "keydown",
    function(event) {
        if (event.key === "Enter") checkPIN();
    }
);


// FIREWORKS

const fireCanvas = document.getElementById("fireworks");
const fireCtx = fireCanvas.getContext("2d");

let particles = [];
let fireAnimation = null;

function launchFireworks() {

    fireCanvas.width = window.innerWidth;
    fireCanvas.height = window.innerHeight;
    fireCanvas.style.display = "block";

    particles = [];

    for (let burst = 0; burst < 8; burst++) {
        const cx = Math.random() * fireCanvas.width;
        const cy = Math.random() * fireCanvas.height * 0.7;

        for (let i = 0; i < 35; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 1 + Math.random() * 4;

            particles.push({
                x: cx,
                y: cy,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                life: 60,
                color: Math.random() > 0.5
                    ? "#ff70ad" : "#75d5ff"
            });
        }
    }

    function animate() {
        fireCtx.clearRect(
            0, 0, fireCanvas.width, fireCanvas.height
        );

        particles.forEach(p => {
            fireCtx.globalAlpha = p.life / 60;
            fireCtx.fillStyle = p.color;

            fireCtx.beginPath();
            fireCtx.arc(p.x, p.y, 3, 0, Math.PI * 2);
            fireCtx.fill();

            p.x += p.vx;
            p.y += p.vy;
            p.vy += 0.025;
            p.life--;
        });

        fireCtx.globalAlpha = 1;

        particles = particles.filter(p => p.life > 0);

        if (particles.length > 0) {
            fireAnimation = requestAnimationFrame(animate);
        } else {
            fireCanvas.style.display = "none";
        }
    }

    if (fireAnimation) cancelAnimationFrame(fireAnimation);

    animate();
}


// FINAL POPUP

function showFinal() {
    document.getElementById("finalPopup").style.display = "flex";
    launchFireworks();
}

function closeFinal() {
    document.getElementById("finalPopup").style.display = "none";

    if (fireAnimation) {
        cancelAnimationFrame(fireAnimation);
    }

    fireCanvas.style.display = "none";

    showScreen("welcome");
}

</script>

</body>
</html>


