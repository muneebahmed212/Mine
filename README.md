<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Queen Anushaa ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --rose: #ff4d6d;
            --deep-love: #c9184a;
            --envelope-bg: #ffb703;
            --glass: rgba(255, 255, 255, 0.85);
        }

        body {
            margin: 0; padding: 0;
            font-family: 'Poppins', sans-serif;
            background: #fff0f3;
            height: 100vh; overflow: hidden;
            display: flex; justify-content: center; align-items: center;
        }

        /* Floating Hearts */
        .heart-particle {
            position: absolute; color: var(--rose); opacity: 0.6;
            animation: floatUp 5s linear infinite; z-index: 1;
        }
        @keyframes floatUp {
            0% { transform: translateY(100vh) scale(0); opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }
        }

        .card {
            background: var(--glass);
            backdrop-filter: blur(15px);
            padding: 40px 30px; border-radius: 40px;
            box-shadow: 0 25px 60px rgba(255, 77, 109, 0.2);
            z-index: 10; max-width: 480px; width: 90%;
            border: 2px solid white; text-align: center;
            position: relative;
        }

        h1 { color: var(--deep-love); font-family: 'Dancing Script', cursive; font-size: 2.8rem; margin: 10px 0; }
        p { color: #555; font-size: 1.1rem; }

        .btn {
            background: linear-gradient(45deg, var(--rose), var(--deep-love));
            color: white; border: none; padding: 15px 35px;
            font-size: 1.1rem; border-radius: 50px; cursor: pointer;
            transition: 0.4s ease; font-weight: 600; margin-top: 20px;
            box-shadow: 0 10px 20px rgba(201, 24, 74, 0.3);
        }

        /* Envelope Styling */
        .envelope-container { position: relative; width: 220px; height: 150px; margin: 40px auto; cursor: pointer; }
        .envelope { position: absolute; width: 100%; height: 100%; background: var(--envelope-bg); border-radius: 5px; z-index: 10; }
        .envelope::after {
            content: ''; position: absolute; top: 0; left: 0;
            border-left: 110px solid transparent; border-right: 110px solid transparent;
            border-top: 85px solid #e6a500; transition: 0.6s; z-index: 12;
        }
        .open-envelope::after { transform: rotateX(180deg); transform-origin: top; z-index: 5; }
        
        /* Rectangular Letter */
        .letter-content {
            position: absolute; bottom: 5px; left: 5%; width: 90%; height: 90%;
            background: white; border-radius: 0px; z-index: 8; transition: 0.8s;
            padding: 20px; font-family: 'Poppins', sans-serif; color: #333; text-align: left;
            box-shadow: 0 0 10px rgba(0,0,0,0.1); border: 1px solid #eee;
        }
        .open-envelope .letter-content { 
            transform: translateY(-140px); 
            height: 250px; 
            z-index: 15; 
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .kiss-text {
            position: absolute; width: 100%; top: 45%; left: 0; z-index: 13;
            font-weight: bold; color: white; text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
        }

        /* Final screen */
        #final-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(135deg, #ff4d6d 0%, #c9184a 100%);
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            z-index: 1000; color: white; opacity: 0; pointer-events: none; transition: 1.5s;
        }
        #final-overlay.visible { opacity: 1; pointer-events: auto; }
        .hidden { display: none; }
    </style>
</head>
<body>

    <div id="heart-container" style="position:fixed; width:100%; height:100%; pointer-events:none;"></div>

    <div id="step1" class="card">
        <h1>Hey Anushaa... ✨</h1>
        <p>Something special is coming for you <br><strong>From Muneeb</strong></p>
        <button class="btn" onclick="startBirthday()">Click Me ❤️</button>
    </div>

    <div id="step2" class="card hidden">
        <h1>Happy Birthday Anushaaa! 🥳</h1>
        <div style="font-size: 80px; animation: bounce 2s infinite;">🎂</div>
        <p>You make my life beautiful!</p>
        <button class="btn" onclick="next(2)">See My Message 💌</button>
    </div>

    <div id="step3" class="card hidden">
        <h1 style="font-size: 2rem;">A Message for You</h1>
        <div class="envelope-container" id="env" onclick="openLetter()">
            <div class="envelope"></div>
            <div class="kiss-text" id="kiss">Open me 💋</div>
            <div class="letter-content" id="letter">
                <p style="font-size: 0.9rem; margin-top: 0; color: var(--deep-love); font-weight: 600;">Dear Anusha,</p>
                <p style="font-size: 0.8rem; line-height: 1.4;">
                    Happy Birthday, Anusha. May this beautiful day bring you endless happiness, peace, and success. 
                    May your smile always shine as brightly as it does today, and may the year ahead be filled with 
                    love, laughter, and unforgettable memories. Stay blessed and keep shining always ✨
                </p>
                <p style="font-size: 0.8rem; font-family: 'Dancing Script', cursive; text-align: right;">With Love, Muneeb</p>
            </div>
        </div>
        <button class="btn hidden" id="specialBtn" onclick="next(3)">For a Special Question... ❤️</button>
    </div>

    <div id="step4" class="card hidden">
        <h1>Anushaa... ❤️</h1>
        <h2 style="color:var(--deep-love); font-family: 'Dancing Script';">Will you stay with me forever?</h2>
        <div style="height: 100px; position: relative; margin-top:20px;">
            <button id="yes-btn" class="btn" onclick="celebrate()">YES! 💍</button>
            <button id="no-btn" class="btn" style="background: #aaa; position: absolute; margin-left: 20px;" onmouseover="moveNo()">No</button>
        </div>
    </div>

    <div id="final-overlay">
        <h2 style="font-family: 'Dancing Script', cursive; font-size: 4rem;">YES! ❤️</h2>
        <p style="font-size: 1.6rem; text-align: center; width: 80%;">
            Thank you soo much Anusha, you make me the happiest person alive! <br>
            Please stay with me, I love you soo muchh! ❤️
        </p>
        <div style="font-size: 5rem;">✨💖✨</div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    <script>
        // Floating hearts
        setInterval(() => {
            const heart = document.createElement('div');
            heart.classList.add('heart-particle');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 2 + 3 + 's';
            document.getElementById('heart-container').appendChild(heart);
            setTimeout(() => heart.remove(), 5000);
        }, 400);

        function startBirthday() {
            next(1);
            // Instant Explosion
            confetti({ particleCount: 200, spread: 100, origin: { y: 0.6 } });
            var end = Date.now() + (3 * 1000);
            (function frame() {
                confetti({ particleCount: 3, angle: 60, spread: 55, origin: { x: 0 } });
                confetti({ particleCount: 3, angle: 120, spread: 55, origin: { x: 1 } });
                if (Date.now() < end) requestAnimationFrame(frame);
            }());
        }

        function next(curr) {
            document.getElementById(`step${curr}`).classList.add('hidden');
            document.getElementById(`step${curr+1}`).classList.remove('hidden');
        }

        function openLetter() {
            document.getElementById('env').classList.add('open-envelope');
            document.getElementById('kiss').style.display = 'none';
            // Wait for letter to slide out before showing button
            setTimeout(() => {
                document.getElementById('specialBtn').classList.remove('hidden');
            }, 1000);
        }

        function moveNo() {
            const btn = document.getElementById('no-btn');
            btn.style.position = 'fixed';
            btn.style.left = Math.random() * (window.innerWidth - 100) + 'px';
            btn.style.top = Math.random() * (window.innerHeight - 100) + 'px';
        }

        function celebrate() {
            document.getElementById('final-overlay').classList.add('visible');
            var end = Date.now() + (15 * 1000);
            (function frame() {
                confetti({ particleCount: 5, angle: 60, spread: 55, origin: { x: 0 } });
                confetti({ particleCount: 5, angle: 120, spread: 55, origin: { x: 1 } });
                if (Date.now() < end) requestAnimationFrame(frame);
            }());
        }
    </script>
</body>
</html>
