<!DOCTYPE html>
<html lang="ne">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Christmas Invitation - Salvation Church</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Mountains+of+Christmas:700&family=Noto+Sans+Devanagari:wght@400;700&family=Quicksand:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body {
            background-color: #0f172a;
            font-family: 'Quicksand', 'Noto Sans Devanagari', sans-serif;
            overflow-x: hidden;
        }
        .holiday-font {
            font-family: 'Mountains of Christmas', cursive;
        }
        .nepali-text {
            font-family: 'Noto Sans Devanagari', sans-serif;
            line-height: 1.6;
        }
        .snow-canvas {
            position: fixed;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 0;
        }
        .glass-panel {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }
        .gold-gradient-text {
            background: linear-gradient(to right, #fde68a, #fbbf24, #d97706);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .floating {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0px); }
        }
        .social-btn {
            transition: all 0.3s ease;
        }
        .social-btn:hover {
            transform: translateY(-3px);
            filter: brightness(1.2);
        }
        .location-link:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-2px);
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen p-4">
    <canvas id="snow" class="snow-canvas"></canvas>

    <div class="relative z-10 w-full max-w-2xl my-8">
        <div class="glass-panel rounded-3xl overflow-hidden p-8 md:p-12 border-t border-white/20 text-center">
            
            <header class="mb-10">
                <div class="inline-block mb-4 floating">
                    <svg class="w-20 h-20 text-yellow-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
                    </svg>
                </div>
                <h2 class="text-white text-lg uppercase tracking-[0.3em] mb-2 opacity-70">You're Cordially Invited</h2>
                <h1 class="holiday-font text-6xl md:text-7xl gold-gradient-text mb-1">Salvation Church</h1>
                <p class="text-red-400 font-bold tracking-widest uppercase text-sm mb-4">Christmas Celebration 2025</p>
            </header>

            <!-- Bible Verse Section -->
            <div class="bg-white/5 rounded-2xl p-8 mb-10 border border-white/10 italic">
                <p class="nepali-text text-2xl text-gray-100 mb-4">
                    "किनभने आज दाऊदको शहरमा तिमीहरूका निम्ति एक जना मुक्तिदाता जन्मनुभएको छ, जो ख्रीष्ट प्रभु हुनुहुन्छ।"
                </p>
                <p class="text-yellow-500 font-semibold text-base">— लूका २:११</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-white/90">
                <div class="flex items-center justify-center md:justify-start space-x-5 bg-white/5 p-5 rounded-2xl border border-white/5">
                    <div class="text-red-400">
                        <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    </div>
                    <div class="text-left">
                        <p class="text-xs opacity-60 uppercase mb-1">Time</p>
                        <p class="font-bold text-xl leading-tight">10:00 AM</p>
                        <p class="text-sm">Thursday, Dec 25</p>
                    </div>
                </div>

                <a href="https://maps.app.goo.gl/ZrwJCWmwdcDiigWE8" target="_blank" class="location-link flex items-center justify-center md:justify-start space-x-5 bg-white/10 p-5 rounded-2xl transition-all border border-white/10">
                    <div class="text-green-400">
                        <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                    </div>
                    <div class="text-left">
                        <p class="text-xs opacity-60 uppercase mb-1">Location (Tap Map)</p>
                        <p class="font-bold text-xl leading-tight">Salvation Church</p>
                        <p class="text-sm">Kohalpur, Nepal</p>
                    </div>
                </a>
            </div>

            <div class="mt-12 min-h-[160px] flex flex-col items-center justify-center">
                <button id="rsvp-btn" class="bg-white text-blue-900 font-bold py-4 px-14 rounded-full transition-all hover:bg-yellow-500 hover:text-white shadow-2xl text-lg">
                    Join Us in Celebration
                </button>
                
                <div id="post-rsvp" class="hidden animate-in fade-in zoom-in duration-500">
                    <p class="text-yellow-400 font-medium text-xl mb-8">See you there! 🙌</p>
                    
                    <div class="flex space-x-5 justify-center">
                        <a href="#" target="_blank" class="social-btn flex items-center bg-[#FF0000] text-white px-6 py-3 rounded-xl font-bold text-base shadow-lg">
                            <svg class="w-6 h-6 mr-2" fill="currentColor" viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
                            YouTube
                        </a>
                        
                        <a href="#" target="_blank" class="social-btn flex items-center bg-[#1877F2] text-white px-6 py-3 rounded-xl font-bold text-base shadow-lg">
                            <svg class="w-6 h-6 mr-2" fill="currentColor" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                            Facebook
                        </a>
                    </div>
                </div>
            </div>

            <footer class="mt-14 pt-8 border-t border-white/10 opacity-40 text-sm">
                &copy; 2025 Salvation Church Family • All are welcome
            </footer>
        </div>
    </div>

    <script>
        // Snow Effect
        const canvas = document.getElementById('snow');
        const ctx = canvas.getContext('2d');
        let width, height, flakes = [];

        function init() {
            width = window.innerWidth;
            height = window.innerHeight;
            canvas.width = width;
            canvas.height = height;
            flakes = [];
            for (let i = 0; i < 100; i++) {
                flakes.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    r: Math.random() * 2 + 1,
                    d: Math.random() * 0.5 + 0.5
                });
            }
        }

        function draw() {
            ctx.clearRect(0, 0, width, height);
            ctx.fillStyle = "rgba(255, 255, 255, 0.4)";
            ctx.beginPath();
            for (let i = 0; i < flakes.length; i++) {
                let f = flakes[i];
                ctx.moveTo(f.x, f.y);
                ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2, true);
            }
            ctx.fill();
            update();
        }

        function update() {
            for (let i = 0; i < flakes.length; i++) {
                let f = flakes[i];
                f.y += f.d;
                f.x += Math.sin(f.y / 80) * 0.5;
                if (f.y > height) {
                    flakes[i] = { x: Math.random() * width, y: 0, r: f.r, d: f.d };
                }
            }
        }

        window.addEventListener('resize', init);
        init();
        function animate() {
            draw();
            requestAnimationFrame(animate);
        }
        animate();

        // Interaction
        const rsvpBtn = document.getElementById('rsvp-btn');
        const postRsvp = document.getElementById('post-rsvp');
        
        rsvpBtn.addEventListener('click', () => {
            rsvpBtn.style.display = 'none';
            postRsvp.classList.remove('hidden');
        });
    </script>
</body>
</html>

