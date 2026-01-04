<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Patok Anthem Coop</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Kanit:ital,wght@1,900&family=Montserrat:wght@400;700&display=swap');

        :root {
            --glow-red: #ff0000;
            --dark-bg: #050505;
            --card-bg: #111111;
            --text-main: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--text-main);
            font-family: 'Montserrat', sans-serif;
            overflow-x: hidden;
            min-height: 100vh;
            border-left: 6px solid var(--glow-red);
            border-right: 6px solid var(--glow-red);
            box-shadow: inset 0 0 100px rgba(255, 0, 0, 0.3);
        }

        /* --- TITLE DESIGN --- */
        .header-section {
            text-align: center;
            padding: 60px 20px 20px;
        }

        .main-title {
            font-family: 'Kanit', sans-serif;
            font-size: clamp(3rem, 10vw, 6.5rem);
            font-style: italic;
            font-weight: 900;
            text-transform: uppercase;
            color: #fff;
            letter-spacing: -3px;
            line-height: 0.85;
            display: inline-block;
            filter: drop-shadow(0 0 20px var(--glow-red));
            animation: flicker 4s infinite;
        }

        .main-title span {
            color: var(--glow-red);
            display: block;
            font-size: 0.6em;
            text-align: right;
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 4px;
        }

        @keyframes flicker {
            0%, 18%, 22%, 25%, 53%, 57%, 100% { opacity: 1; transform: skewX(-6deg); }
            20%, 24%, 55% { opacity: 0.8; transform: skewX(-4deg) scale(0.99); }
        }

        /* --- TIPS NI IDOL VINCE --- */
        .tips-container {
            display: flex;
            justify-content: center;
            margin-bottom: 30px;
        }

        .tip-card {
            background: rgba(20, 20, 20, 0.8);
            border: 2px solid var(--glow-red);
            padding: 20px 40px;
            text-align: center;
            box-shadow: 0 0 30px rgba(255, 0, 0, 0.5);
            animation: float 3.5s ease-in-out infinite;
            min-width: 350px;
            border-radius: 5px;
        }

        .tip-card h3 {
            font-family: 'Bebas Neue', sans-serif;
            color: var(--glow-red);
            font-size: 1.6rem;
            margin-bottom: 8px;
            text-transform: uppercase;
        }

        .tip-card p {
            font-weight: bold;
            font-style: italic;
            font-size: 1.2rem;
            color: #fff;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-15px) scale(1.02); }
        }

        /* --- CONTENT --- */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }

        .hero-desc {
            background: var(--card-bg);
            border: 1px solid #222;
            padding: 40px;
            margin-bottom: 40px;
            border-bottom: 5px solid var(--glow-red);
            line-height: 1.8;
        }

        .hero-desc h2 {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: var(--glow-red);
        }

        .about-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .card {
            background: var(--card-bg);
            border: 1px solid #1a1a1a;
            padding: 25px;
            border-top: 3px solid var(--glow-red);
            transition: 0.3s;
        }

        .card:hover {
            background: #1a1a1a;
            box-shadow: 0 0 15px rgba(255, 0, 0, 0.2);
            transform: translateY(-5px);
        }

        .card h4 {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.5rem;
            color: var(--glow-red);
            margin-bottom: 12px;
        }

        .card p {
            color: #bbb;
            font-size: 0.95rem;
            line-height: 1.5;
        }

        /* --- BUTTONS --- */
        .btn-box {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 50px 0;
        }

        .btn {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.8rem;
            padding: 15px 60px;
            border: 2px solid var(--glow-red);
            background: transparent;
            color: white;
            cursor: pointer;
            text-decoration: none;
            transition: 0.3s;
            text-transform: uppercase;
        }

        .btn:hover {
            background: var(--glow-red);
            box-shadow: 0 0 40px var(--glow-red);
            transform: skewX(-8deg);
        }

        /* --- FOOTER --- */
        footer {
            text-align: center;
            padding: 60px;
            font-family: 'Bebas Neue', sans-serif;
            color: #555;
            letter-spacing: 5px;
        }

        footer b { color: var(--glow-red); font-size: 2.2rem; }

        .hidden { display: none; }
        .fade-in { animation: fadeIn 0.8s ease forwards; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        @media (max-width: 600px) {
            .about-grid { grid-template-columns: 1fr; }
            .btn-box { flex-direction: column; align-items: center; }
            .btn { width: 90%; text-align: center; }
        }
    </style>
</head>
<body>

    <div id="home-page">
        <header class="header-section">
            <h1 class="main-title">PATOK<span>ANTHEM</span></h1>
        </header>

        <div class="tips-container">
            <div class="tip-card">
                <h3>Tips Ni Idol Vince:</h3>
                <p id="vince-tip">Barya lang sa umaga, bawal ang pabebe!</p>
            </div>
        </div>

        <main class="container">
            <section class="hero-desc">
                <h2>The Ultimate Jeepney Simulation</h2>
                <p>Welcome to <b>Patok Anthem Coop</b>, the premiere hub for Diesel n Steel players. Diesel n Steel is more than just a game—it's a high-fidelity tribute to the Philippine Jeepney culture. Whether you're navigating the tight streets of Manila or cruising the highway with a heavy load, our community ensures you do it with style and precision.</p>
                <br>
                <p>Our group focuses on <b>Realistic Roleplay (RP)</b>, where drivers manage passengers, handle realistic physics, and maintain the aesthetic of a "Patok" jeep. We emphasize customization, engine performance, and community etiquette. In this coop, we treat every trip as a mission to represent the King of the Road properly.</p>
            </section>

            <div class="btn-box">
                <button class="btn" onclick="showPage('about-page')">Continue</button>
                <a href="https://discord.gg/kShQh57t" target="_blank" class="btn">Join Discord</a>
            </div>
        </main>
    </div>

    <div id="about-page" class="hidden">
        <header class="header-section">
            <h1 class="main-title">ABOUT<span>COOP</span></h1>
        </header>

        <main class="container fade-in">
            <div class="about-grid">
                <div class="card"><h4>1. Driver Support</h4><p>We provide mentorship for new drivers to master the Diesel n Steel controls.</p></div>
                <div class="card"><h4>2. Livery Design</h4><p>Get help creating the most aggressive and beautiful "Patok" stickers and paints.</p></div>
                <div class="card"><h4>3. Engine Tuning</h4><p>Tips on how to optimize your jeepney for speed without sacrificing handling.</p></div>
                <div class="card"><h4>4. Convoy Events</h4><p>Join massive, organized convoys that dominate the game servers every week.</p></div>
                <div class="card"><h4>5. Priority: Studies</h4><p>Vince reminds everyone: Assignment muna bago laro! We value your education.</p></div>
                <div class="card"><h4>6. Passenger Etiquette</h4><p>Learn the best ways to interact with commuters in high-level roleplay scenarios.</p></div>
                <div class="card"><h4>7. Financial Tips</h4><p>Master the in-game economy to afford the most expensive jeepney upgrades quickly.</p></div>
                <div class="card"><h4>8. Road Discipline</h4><p>We follow traffic rules to maintain the coop's reputation as professional drivers.</p></div>
                <div class="card"><h4>9. Discord Community</h4><p>Access exclusive voice channels and chat rooms for 24/7 coordination.</p></div>
                <div class="card"><h4>10. Custom Horns</h4><p>Advice on using the best 'air-horns' to signal and add flavor to your drive.</p></div>
                <div class="card"><h4>11. Team Solidarity</h4><p>No member is left behind. If you're stuck or struggling, the Coop has your back.</p></div>
                <div class="card"><h4>12. Fair Play</h4><p>We maintain a cheat-free environment to keep the game fun and competitive for all.</p></div>
                <div class="card"><h4>13. Livery Contests</h4><p>Win rewards and recognition by showcasing your custom-built Patok Jeepneys.</p></div>
                <div class="card"><h4>14. Pro Techniques</h4><p>Advanced tips for "Singit" and "Hataw" driving styles within safe RP limits.</p></div>
                <div class="card"><h4>15. Game News</h4><p>Stay updated with the latest Diesel n Steel patches and leak information.</p></div>
                <div class="card"><h4>16. Roleplay Jobs</h4><p>Take on roles like Dispatcher, Conductor, or Fleet Manager within the group.</p></div>
                <div class="card"><h4>17. Sound System Setup</h4><p>Make sure your jeep has the loudest 'virtual' speakers on the road.</p></div>
                <div class="card"><h4>18. Cultural Pride</h4><p>We celebrate the Pinoy Jeepney legacy through high-quality simulation.</p></div>
                <div class="card"><h4>19. Active Moderation</h4><p>A toxic-free community managed by Vince and the dedicated admin team.</p></div>
                <div class="card"><h4>20. Lifetime Brotherhood</h4><p>More than a game, we are a family of friends bound by our love for the road.</p></div>
            </div>

            <div class="btn-box">
                <button class="btn" onclick="showPage('home-page')">Back Home</button>
            </div>
        </main>
    </div>

    <footer>
        SITE DESIGNED BY<br>
        <b>VINCE</b>
    </footer>

    <script>
        const vinceTips = [
            "Barya lang sa umaga, idol! Para 'di mainit ang ulo.",
            "Gawa gawa assignment bago laro, priorities muna paps!",
            "Make your jeep patok so it looks nice, bawal ang stock dito.",
            "Drive safely! 'Wag mong gawing spaceship ang jeep mo.",
            "Check ang langis, 'wag puro porma ang inaatupag!",
            "Ang hindi mag-discord, walang panukli sa pasahero!",
            "Respeto sa kapwa driver, 'wag kaskasero sa maling lugar.",
            "Bawal ang pabebe sa kalsada, hataw na!",
            "Assignment checked? Sige, larga na sa kalsada!",
            "Ingat sa traffic enforcer, 'wag kalimutan ang lisensya!"
        ];

        let tIdx = 0;
        const tipEl = document.getElementById('vince-tip');

        function nextTip() {
            tipEl.style.opacity = 0;
            setTimeout(() => {
                tIdx = (tIdx + 1) % vinceTips.length;
                tipEl.innerText = vinceTips[tIdx];
                tipEl.style.opacity = 1;
            }, 500);
        }

        setInterval(nextTip, 5000);

        function showPage(id) {
            document.getElementById('home-page').classList.add('hidden');
            document.getElementById('about-page').classList.add('hidden');
            const target = document.getElementById(id);
            target.classList.remove('hidden');
            target.classList.add('fade-in');
            window.scrollTo(0, 0);
        }
    </script>
</body>
</html>
