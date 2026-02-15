<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Queen Anushaa ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --rose: #ff4d6d;
            --deep-love: #c9184a;
            --gold: #ffb703;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Poppins', sans-serif;
            background: #fff0f3;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            text-align: center;
        }

        .card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(255, 77, 109, 0.3);
            z-index: 10;
            max-width: 450px;
            width: 85%;
            border: 2px solid #fff;
        }

        h1 { color: var(--deep-love); font-family: 'Dancing Script', cursive; font-size: 3rem; margin: 10px 0; }
        p { color: #444; line-height: 1.6; font-size: 1.1rem; }

        /* Cake Animation */
        .cake {
            font-size: 80px;
            display: block;
            margin: 20px auto;
            animation: bounce 2s infinite ease-in-out;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-20px) scale(1.1); }
        }

        /* Buttons */
        .btn {
            background: linear-gradient(45deg, var(--rose), var(--deep-love));
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
            font-weight: 600;
            margin-top: 20px;
            box-shadow: 0 5px 15px rgba(201, 24, 74, 0.4);
        }

        #yes-btn { animation: pulse 1.5s infinite; }
        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 77, 109, 0.7); }
            70% { transform: scale(1.05); box-shadow: 0 0 0 15px rgba(255, 77, 109, 0); }
            100% { transform: scale(1); }
        }

        /* The Final Success Screen */
        #final-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(255, 77, 109, 0.95);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 100;
            color: white;
            opacity: 0;
            pointer-events: none;
            transition: opacity 1s ease;
        }

        #final-overlay.visible { opacity: 1; pointer-events: auto; }
        #final-overlay h2 { font-family: 'Dancing Script', cursive; font-size: 3.5rem; margin: 0; }
        #final-overlay p { color: white; font-size: 1.5rem; max-width: 80%; }

        .hidden { display: none; }
    </style>
</head>
<body>

    <div id="step1" class="card">
        <h1>Hi Anushaa... ✨</h1>
        <p>You clicked the link, and now something special is coming for you!</p>
        <button class="btn" onclick="next(1)">Reveal the Surprise</button>
    </div>

    <div id="step2" class="card hidden">
        <h1>Happy Birthday Anushaaa!</h1>
        <span class="cake">🎂</span>
        <p>Wishing you a day filled with love and magic!</p>
        <button class="btn" onclick="next(2)">Let's Celebrate!</button>
    </div>

    <div id="step3" class="card hidden">
        <div style="font-size: 2rem; margin-bottom: 10px;">🎈🎈🎈</div>
        <h1>For Anushaa's Birthday</h1>
        <p>"You are my favorite person, my greatest adventure, and my home. Thank you for being you. Happy Birthday, my love!"</p>
        <button class="btn" onclick="next(3)">One last thing...</button>
    </div>

    <div id="step4" class="card hidden">
        <h1>Anushaa... ❤️</h1>
        <p>I don't just want today; I want all your tomorrows too.</p>
        <h2 style="color:var(--deep-love)">Will you stay with me forever?</h2>
        <div style="height: 120px; position: relative; margin-top: 20px;">
            <button id="yes-btn" class="btn" onclick="celebrate()">YES!</button>
            <button id="no-btn" class="btn" style="background: #999; position: absolute; margin-left: 20px;" onmouseover="moveNo()">No</button>
        </div>
    </div>

    <div id="final-overlay">
        <h2>Forever Yours! 💍</h2>
        <p id="success-msg"></p>
        <div style="font-size: 5rem;">💖</div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    <script>
        function next(current) {
            document.getElementById(`step${current}`).classList.add('hidden');
            document.getElementById(`step${current + 1}`).classList.remove('hidden');
        }

        function moveNo() {
            const btn = document.getElementById('no-btn');
            const x = Math.random() * (window.innerWidth - btn.offsetWidth);
            const y = Math.random() * (window.innerHeight - btn.offsetHeight);
            btn.style.position = 'fixed';
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }

        function celebrate() {
            // Show the final message overlay
            const overlay = document.getElementById('final-overlay');
            const msg = document.getElementById('success-msg');
            msg.innerText = "Thank you soo much Anusha, you make me the happiest person alive! Please stay with me, I love you soo muchh!";
            overlay.classList.add('visible');

            // Continuous Fireworks
            var duration = 30 * 1000;
            var animationEnd = Date.now() + duration;
            var defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 101 };

            var interval = setInterval(function() {
                var timeLeft = animationEnd - Date.now();
                if (timeLeft <= 0) return clearInterval(interval);
                var particleCount = 50 * (timeLeft / duration);
                confetti(Object.assign({}, defaults, { particleCount, origin: { x: Math.random(), y: Math.random() - 0.2 } }));
            }, 250);
        }
    </script>
</body>
</html>
