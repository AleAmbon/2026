# 2026
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cyber New Year 2026</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            background: radial-gradient(circle at center, #001233, #000000);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: white;
            padding: 20px;
            overflow-x: hidden;
        }

        .container {
            text-align: center;
            padding: 30px;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 30px;
            box-shadow: 0 25px 45px rgba(0,0,0,0.5);
            width: 100%;
            max-width: 550px;
        }

        .glitch {
            font-size: clamp(3.5rem, 12vw, 5.5rem);
            font-weight: bold;
            text-transform: uppercase;
            text-shadow: 0.05em 0 0 #ff0077, -0.05em -0.025em 0 #00f2ff;
            animation: glitch 1.5s infinite;
        }

        @keyframes glitch {
            0% { text-shadow: 0.05em 0 0 #ff0077, -0.05em -0.025em 0 #00f2ff; }
            50% { text-shadow: -0.05em -0.025em 0 #ff0077, 0.025em 0.025em 0 #00f2ff; }
            100% { text-shadow: 0.025em 0.05em 0 #ff0077, -0.05em -0.05em 0 #00f2ff; }
        }

        .btn-neon {
            padding: 15px 40px;
            color: #00f2ff;
            border: 2px solid #00f2ff;
            background: transparent;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
            transition: 0.5s;
            border-radius: 50px;
            letter-spacing: 3px;
            text-transform: uppercase;
        }

        .btn-neon:hover {
            background: #00f2ff;
            color: black;
            box-shadow: 0 0 40px #00f2ff;
        }

        #wish-card {
            display: none;
            margin-top: 10px;
            animation: slideUp 1.2s ease-out;
        }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .photo-frame {
            width: 100%;
            border: 2px solid #ff0077;
            border-radius: 20px;
            margin: 20px 0;
            box-shadow: 0 0 25px rgba(255, 0, 119, 0.4);
        }

        .caption-sabar {
            font-style: italic;
            color: #ff0077;
            font-weight: bold;
            font-size: 1.1rem;
            margin-bottom: 10px;
            display: block;
        }

        .caption-harapan {
            color: #ffffff;
            font-size: 1rem;
            line-height: 1.6;
            letter-spacing: 1px;
            margin-bottom: 25px;
            padding: 0 10px;
            border-bottom: 1px solid rgba(0, 242, 255, 0.3);
            padding-bottom: 15px;
        }

        .u-alert {
            background: rgba(255, 255, 0, 0.1);
            border: 2px dashed #ffff00;
            padding: 15px;
            color: #ffff00;
            font-size: 0.9rem;
            border-radius: 15px;
            font-weight: bold;
        }

        .gradient-text {
            background: linear-gradient(to right, #00f2ff, #ff0077);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1 class="glitch">2026</h1>
        <p style="letter-spacing: 5px; font-size: 0.7rem; color: #00f2ff; margin-bottom: 10px;">LOADING NEW CHAPTER...</p>

        <button class="btn-neon" onclick="showCelebration()">Buka Episode Baru</button>

        <div id="wish-card">
            <h2 class="gradient-text" style="font-size: 1.8rem;">HAPPY NEW YEAR!</h2>
            
            <img src="01.png" class="photo-frame" alt="Momen Kita">
            
            <span class="caption-sabar">"Tuhan bersama orang-orang sabar.."</span>
            
            <p class="caption-harapan">
                BESAR HARAPAN PADA EPESODE PERJALANAN KALI INI, <br>
                SEMOGA LANGIT MENGANTARKAN BANYAK <br>
                <span style="color: #00f2ff; font-weight: bold;">KABAR-KABAR BAIK YAAA,,</span>
            </p>

            <div class="u-alert">
                ⚠️ JANGAN LUPA KAWAN! <br>
                Tanggal <span style="font-size: 1.2rem;">05-12</span> kita UAS. <br>
                Siapkan tugasmu dari sekarang yaaa!
            </div>
            
            <p style="margin-top: 20px; font-size: 0.8rem; opacity: 0.6;">Created for our journey 2026</p>
        </div>
    </div>

    <script>
        function showCelebration() {
            document.getElementById('wish-card').style.display = 'block';
            document.querySelector('.btn-neon').style.display = 'none';
            
            // Efek kembang api otomatis saat dibuka
            var end = Date.now() + (4 * 1000);
            var colors = ['#ff0077', '#00f2ff', '#ffffff', '#ffff00'];

            (function frame() {
              confetti({
                particleCount: 4,
                angle: 60,
                spread: 55,
                origin: { x: 0 },
                colors: colors
              });
              confetti({
                particleCount: 4,
                angle: 120,
                spread: 55,
                origin: { x: 1 },
                colors: colors
              });

              if (Date.now() < end) {
                requestAnimationFrame(frame);
              }
            }());
        }
    </script>
</body>
</html>
