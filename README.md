<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=360, width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Patok Anthem Coop</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Kanit:ital,wght@1,900&family=Montserrat:wght@400;700&display=swap');

        :root {
            --glow-red: #ff0000;
            --dark-bg: #0a0a0a;
            --card-bg: #141414;
            --text-main: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--text-main);
            font-family: 'Montserrat', sans-serif;
            width: 360px;
            margin: 0 auto;
            border-left: 4px solid var(--glow-red);
            border-right: 4px solid var(--glow-red);
            min-height: 100vh;
            overflow-x: hidden;
            box-shadow: inset 0 0 50px rgba(255, 0, 0, 0.2);
        }

        /* --- RACING TITLE DESIGN --- */
        .header-section {
            text-align: center;
            padding: 40px 10px 20px;
        }

        .main-title {
            font-family: 'Kanit', sans-serif;
            font-size: 3.8rem;
            font-style: italic;
            font-weight: 900;
            text-transform: uppercase;
            color: #fff; /* Silver/White part */
            letter-spacing: -2px;
            line-height: 0.8;
            display: inline-block;
            filter: drop-shadow(0 0 10px var(--glow-red));
        }

        .main-title span {
            color: var(--glow-red); /* Red part */
            display: block;
            font-size: 0.5em;
            text-align: right;
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 4px;
            margin-top: -5px;
        }

        /* --- TIPS NI VINCE SECTION --- */
        .tips-label {
            font-family: 'Bebas Neue', sans-serif;
            color: var(--glow-red);
            text-align: center;
            font-size: 1.1rem;
            margin-bottom: 5px;
        }

        .tips-container {
            margin: 0 20px 30px;
            height: 70px;
            background: rgba(255, 0, 0, 0.05);
            border: 2px solid var(--glow-red);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 10px;
            text-align: center;
            box-shadow: 0 0 15px rgba(255, 0, 0, 0.3);
        }

        #tip-text {
            font-weight: bold;
            font-style: italic;
            font-size: 0.95rem;
            color: #fff;
            transition: opacity 0.4s ease;
        }

        /* --- CONTENT CARDS --- */
        .page-content {
            padding: 0 20px;
        }

        .card {
            background: var(--card-bg);
            border: 1px solid #222;
            padding: 20px;
            margin-bottom: 20px;
            border-left: 4px solid var(--glow-red);
        }

        .card h2, .card h4 {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.6rem;
            color: var(--glow-red);
            margin-bottom: 10px;
        }

        .card p {
            font-size: 0.85rem;
            line-height: 1.6;
            color: #ccc;
        }

        /* --- BUTTONS WITH ANIMATION --- */
        .btn-box {
            display: flex;
            flex-direction: column;
            gap: 15px;
            padding: 0 20px 30px;
        }

        .btn {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.8rem;
            padding: 12px;
            text-align: center;
            color: white;
            background: transparent;
            border: 2px solid var(--glow-red);
            text-decoration: none;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 0 10px rgba(255, 0, 0, 0.2);
        }

        /* Click Animation */
        .btn:active {
            background: var(--glow-red);
            transform: skewX(-10deg) scale(0.95);
            box-shadow: 0 0 30px var(--glow-red);
        }

        /* --- CREDITS --- */
        .credits {
            text-align: center;
            font-family: 'Bebas Neue', sans-serif;
            color: #444;
            padding: 20px 0;
            letter-spacing: 3px;
        }

        .credits b { color: var(--glow-red); font-size: 1.2rem; }

        /* --- NAVIGATION HELPERS --- */
        .hidden { display: none; }
        .fade-in { animation: fadeIn 0.5s ease-in forwards; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

    </style>
</head>
<body>

    <div id="home-page">
        <header class="header-section">
            <h1 class="main-title">PATOK<span>ANTHEM</span></h1>
        </header>

        <div class="tips-label">Tips ni Vince Para mas maayos:</div>
        <div class="tips-container">
            <p id="tip-text">Barya lang sa umaga, lodi!</p>
        </div>

        <main class="page-content">
            <div class="card">
                <h2>Diesel n Steel</h2>
                <p>Ang pinakamalupit na Jeepney simulation sa Roblox. Mula sa realistic engine sounds hanggang sa nagniningning na neon.</p>
            </div>
            <div class="card">
                <h2>Filipino Pride</h2>
                <p>Isinasabuhay ang haring kalsada roleplay. Teamwork, porma, at tunay na biyaheng Pinoy.</p>
            </div>
        </main>

        <div class="btn-box">
            <button class="btn" onclick="showAbout()">Continue</button>
            <a href="https://discord.gg/kShQh57t" class="btn">Join Discord</a>
        </div>

        <div class="credits">MAKER: <b>--VINCE--</b></div>
    </div>

    <div id="about-page" class="hidden">
        <header class="header-section">
            <h1 class="main-title" style="font-size: 3rem;">ABOUT<span>COOP</span></h1>
        </header>

        <main class="page-content" id="about-list">
            </main>

        <div class="btn-box">
            <button class="btn" onclick="showHome()">Go Back</button>
        </div>

        <div class="credits">MAKER: <b>--VINCE--</b></div>
    </div>

    <script>
        // Tips Data
        const tips = [
            "Pag di nagbayad si pasahero, RP na lang 😭",
            "Lag yan boss, di ko kasalanan",
            "Pag puno na jeep, wag na ipilit parang feelings",
            "Walang preno? Immersive experience",
            "Busina muna bago bangga",
            "Barya lang sa umaga, idol",
            "Wag mo masyadong hatawin, baka tumirik",
            "Gawa assignment bago laro, sabi ni Vince!"
        ];

        // About Data (20 Items)
        const aboutData = [
            ["What is Patok Anthem?", "Elite na organisasyon sa Diesel n Steel Roblox."],
            ["Our Purpose", "Pagbuklurin ang mga driver para sa masayang biyahe."],
            ["Technical Support", "Gabay sa engine tuning at livery design."],
            ["Immersion", "Naka-focus sa 100% roleplay experience."],
            ["Teamwork", "May kasangga ka sa bawat ruta ng biyahe."],
            ["Convoy Systems", "Organisadong pag-arangkada sa kalsada."],
            ["Coordination", "Tamang pag-manage ng mga NPCs at players."],
            ["Discipline", "Disiplinado sa kalsada pero palaban sa hatawan."],
            ["Newbie Friendly", "Welcome ang mga bago sa aming terminal."],
            ["Weekly Events", "Sali sa mga karera at livery contests."],
            ["Discord Hub", "Sentro ng komunikasyon at tawanan."],
            ["Good Vibes", "Bawal toxic, puro tawanan lang sa pasada."],
            ["Route Mastery", "Pag-aaral sa pinaka-efficient na mga ruta."],
            ["Coop Mindset", "Tulungan sa pyesa at tulungan sa biyahe."],
            ["Fun-First", "Haring kalsada nang may malaking ngiti."],
            ["Storytelling", "Bawat biyahe sa amin ay may kwento."],
            ["Friendships", "Higit sa laro, pamilya ang nabubuo dito."],
            ["Support Devs", "Suporta sa mga creators ng Diesel n Steel."],
            ["Pinoy Pride", "Pagpapakita ng galing ng driver na Pinoy."],
            ["Growing Together", "Walang iwanan hanggang dulo ng kalsada."]
        ];

        // Tip Rotator
        let tIdx = 0;
        setInterval(() => {
            const el = document.getElementById('tip-text');
            el.style.opacity = 0;
            setTimeout(() => {
                tIdx = (tIdx + 1) % tips.length;
                el.innerText = tips[tIdx];
                el.style.opacity = 1;
            }, 400);
        }, 4000);

        // Populate About Page
        const aboutList = document.getElementById('about-list');
        aboutData.forEach((item, i) => {
            aboutList.innerHTML += `
                <div class="card">
                    <h4>${i+1}. ${item[0]}</h4>
                    <p>${item[1]}</p>
                </div>`;
        });

        // Navigation Functions
        function showAbout() {
            document.getElementById('home-page').classList.add('hidden');
            document.getElementById('about-page').classList.remove('hidden');
            document.getElementById('about-page').classList.add('fade-in');
            window.scrollTo(0, 0);
        }

        function showHome() {
            document.getElementById('about-page').classList.add('hidden');
            document.getElementById('home-page').classList.remove('hidden');
            document.getElementById('home-page').classList.add('fade-in');
            window.scrollTo(0, 0);
        }
    </script>
</body>
</html>
