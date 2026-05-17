<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Calista!</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap');

        body {
            margin: 0;
            padding: 0;
            background-color: #1a1a2e;
            color: #fff;
            font-family: 'Poppins', sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
            text-align: center;
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3.5rem;
            color: #ff4d6d;
            text-shadow: 0 0 15px rgba(255, 77, 109, 0.7);
            margin-bottom: 0;
            z-index: 10;
        }

        .name-highlight {
            font-size: 1.5rem;
            font-weight: 600;
            color: #ffffff;
            letter-spacing: 3px;
            margin-top: 10px;
            margin-bottom: 10px;
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
            z-index: 10;
        }

        .flower-container {
            font-size: 60px;
            margin: 10px 0 20px 0;
            animation: float 3s ease-in-out infinite;
            z-index: 10;
        }

        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0px); }
        }

        .message {
            font-size: 1.1rem;
            max-width: 85%;
            line-height: 1.6;
            z-index: 10;
            min-height: 80px;
            color: #e0e0e0;
        }

        /* Efek bunga jatuh */
        .petal {
            position: absolute;
            font-size: 25px;
            user-select: none;
            animation: fall linear infinite;
            z-index: 1;
        }

        @keyframes fall {
            0% { transform: translateY(-10vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
        }

        .share-btn {
            margin-top: 35px;
            padding: 12px 30px;
            background-color: #ff4d6d;
            color: white;
            border: none;
            border-radius: 30px;
            font-size: 1rem;
            font-family: 'Poppins', sans-serif;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            z-index: 10;
        }

        .share-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 0 20px #ff4d6d;
        }
    </style>
</head>
<body>

    <h1>Happy Birthday</h1>
    <div class="name-highlight">CALISTA EKA SAPUTRI</div>
    <div class="flower-container">🌸💖🌸</div>
    <div class="message" id="text-container"></div>

    <button class="share-btn" onclick="sharePage()">Bagikan Momen Ini 💌</button>

    <script>
        // Pesan simple dan manis
        const text = "Selamat ulang tahun, sayang. Semoga di umur yang baru ini kamu selalu sehat, bahagia, dan senyum manismu nggak pernah hilang. I love you! ❤️";
        const textContainer = document.getElementById("text-container");
        let i = 0;

        // Efek mengetik otomatis
        function typeWriter() {
            if (i < text.length) {
                textContainer.innerHTML += text.charAt(i);
                i++;
                setTimeout(typeWriter, 60);
            }
        }
        
        // Mulai ngetik setelah 1.5 detik agar fokus ke nama dulu
        setTimeout(typeWriter, 1500);

        // Efek hujan bunga jatuh
        function createPetal() {
            const petal = document.createElement('div');
            petal.classList.add('petal');
            petal.innerHTML = ['🌸', '🌺', '🌹', '✨', '💖'][Math.floor(Math.random() * 5)];
            petal.style.left = Math.random() * 100 + 'vw';
            petal.style.animationDuration = Math.random() * 3 + 2 + 's'; 
            document.body.appendChild(petal);

            setTimeout(() => {
                petal.remove();
            }, 5000);
        }
        setInterval(createPetal, 300);

        // Fitur Share ke Aplikasi Lain
        async function sharePage() {
            if (navigator.share) {
                try {
                    await navigator.share({
                        title: 'Happy Birthday Calista!',
                        text: 'Terima kasih sudah jadi bagian terbaik hariku. 🌸',
                        url: window.location.href 
                    });
                } catch (err) {
                    console.log('Gagal membagikan: ', err);
                }
            } else {
                alert('Browser ini belum support fitur share otomatis. Kamu bisa copy link di atas ya! 💌');
            }
        }
    </script>
</body>
</html>
