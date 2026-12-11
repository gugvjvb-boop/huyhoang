<!DOCTYPE html>
<html lang="vi" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>NEON ARCADE HUB - Cổng Game Kinh Điển</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Orbitron & Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Orbitron:wght@600;700;900&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --neon-cyan: #00f3ff;
            --neon-pink: #ff007f;
            --neon-purple: #b537f2;
            --neon-green: #00ff88;
            --neon-yellow: #ffe600;
            --bg-dark: #070913;
            --card-bg: #101426;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: #e2e8f0;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 15% 15%, rgba(181, 55, 242, 0.12) 0%, transparent 40%),
                radial-gradient(circle at 85% 85%, rgba(0, 243, 255, 0.12) 0%, transparent 40%),
                linear-gradient(rgba(16, 20, 38, 0.85) 1px, transparent 1px),
                linear-gradient(90deg, rgba(16, 20, 38, 0.85) 1px, transparent 1px);
            background-size: 100% 100%, 100% 100%, 40px 40px, 40px 40px;
            user-select: none;
            -webkit-user-select: none;
        }

        .font-arcade {
            font-family: 'Orbitron', sans-serif;
        }

        /* Neon Glow Effects */
        .neon-text-cyan {
            color: var(--neon-cyan);
            text-shadow: 0 0 8px rgba(0, 243, 255, 0.6), 0 0 20px rgba(0, 243, 255, 0.4);
        }

        .neon-text-pink {
            color: var(--neon-pink);
            text-shadow: 0 0 8px rgba(255, 0, 127, 0.6), 0 0 20px rgba(255, 0, 127, 0.4);
        }

        .neon-border-cyan {
            border: 1px solid rgba(0, 243, 255, 0.4);
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.15), inset 0 0 15px rgba(0, 243, 255, 0.05);
        }

        .game-card {
            background: linear-gradient(145deg, rgba(20, 25, 48, 0.9), rgba(11, 14, 28, 0.95));
            border: 1px solid rgba(255, 255, 255, 0.08);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .game-card:hover {
            transform: translateY(-6px);
            border-color: var(--neon-cyan);
            box-shadow: 0 10px 30px -5px rgba(0, 243, 255, 0.25);
        }

        .btn-neon {
            background: linear-gradient(90deg, #00f3ff, #b537f2);
            color: #05070e;
            font-weight: 700;
            transition: all 0.2s ease;
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.4);
        }

        .btn-neon:hover {
            filter: brightness(1.15);
            box-shadow: 0 0 25px rgba(0, 243, 255, 0.7);
            transform: scale(1.02);
        }

        .btn-neon:active {
            transform: scale(0.97);
        }

        /* Memory Card Flip Animation */
        .perspective-1000 {
            perspective: 1000px;
        }
        .transform-style-3d {
            transform-style: preserve-3d;
            transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        .backface-hidden {
            backface-visibility: hidden;
        }
        .rotate-y-180 {
            transform: rotateY(180deg);
        }

        /* Canvas Container */
        #game-canvas {
            background-color: #050711;
            border-radius: 0.75rem;
            box-shadow: inset 0 0 30px rgba(0, 0, 0, 0.9), 0 0 20px rgba(0, 243, 255, 0.2);
            touch-action: none;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #070913;
        }
        ::-webkit-scrollbar-thumb {
            background: #1e293b;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--neon-cyan);
        }

        /* Touch D-pad styling */
        .dpad-btn {
            background: rgba(30, 41, 59, 0.75);
            border: 1px solid rgba(0, 243, 255, 0.35);
            backdrop-filter: blur(4px);
            active:scale-95;
            transition: background 0.1s;
        }
        .dpad-btn:active {
            background: rgba(0, 243, 255, 0.35);
            box-shadow: 0 0 12px rgba(0, 243, 255, 0.6);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- HEADER / NAVBAR -->
    <header class="sticky top-0 z-40 bg-[#070913]/90 backdrop-blur-md border-b border-cyan-500/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between gap-4">
            <!-- Logo -->
            <div onclick="goHome()" class="flex items-center gap-3 cursor-pointer group">
                <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-cyan-400 to-purple-600 flex items-center justify-center shadow-lg shadow-cyan-500/30 group-hover:rotate-12 transition-transform">
                    <i class="fa-solid fa-gamepad text-slate-950 text-xl sm:text-2xl"></i>
                </div>
                <div>
                    <h1 class="font-arcade text-lg sm:text-2xl font-black tracking-wider neon-text-cyan leading-none">NEON<span class="neon-text-pink">HUB</span></h1>
                    <p class="text-[10px] sm:text-xs text-slate-400 tracking-widest uppercase">Arcade Portal</p>
                </div>
            </div>

            <!-- Stats & Sound Toggle -->
            <div class="flex items-center gap-2 sm:gap-5">
                <!-- Total Score Badge -->
                <div class="hidden md:flex items-center gap-3 bg-slate-900/90 border border-purple-500/30 px-4 py-1.5 rounded-xl">
                    <i class="fa-solid fa-trophy text-yellow-400"></i>
                    <div>
                        <div class="text-[10px] text-slate-400 uppercase font-semibold">Tổng điểm tích lũy</div>
                        <div id="header-total-score" class="font-arcade text-sm font-bold text-yellow-300">0</div>
                    </div>
                </div>

                <!-- Sound Toggle Button -->
                <button id="btn-sound-toggle" onclick="toggleSound()" class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-slate-900 border border-cyan-500/30 hover:border-cyan-400 flex items-center justify-center text-cyan-400 transition-all" title="Bật/Tắt âm thanh">
                    <i id="sound-icon" class="fa-solid fa-volume-high text-lg"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- MAIN CONTENT -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- VIEW 1: GAME HUB LOBBY -->
        <section id="hub-view" class="space-y-8 transition-opacity duration-300">
            
            <!-- Hero Banner & Mobile Total Score -->
            <div class="relative rounded-2xl overflow-hidden neon-border-cyan bg-gradient-to-r from-[#0d1226] via-[#151230] to-[#0d1226] p-6 sm:p-8 flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="space-y-3 text-center md:text-left max-w-xl">
                    <span class="inline-block px-3 py-1 rounded-full text-xs font-semibold bg-cyan-500/10 text-cyan-300 border border-cyan-500/30">
                        <i class="fa-solid fa-bolt mr-1"></i> CHƠI NGAY KHÔNG CẦN CÀI ĐẶT
                    </span>
                    <h2 class="font-arcade text-2xl sm:text-4xl font-black text-white leading-tight">
                        THẾ GIỚI GAME <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-fuchsia-400 to-yellow-300">RETRO NEON</span>
                    </h2>
                    <p class="text-slate-300 text-sm sm:text-base">
                        Trải nghiệm bộ sưu tập các tựa game arcade kinh điển được làm mới với đồ họa ánh sáng rực rỡ và âm thanh điện tử sống động.
                    </p>
                </div>

                <!-- Stats Summary Box -->
                <div class="flex gap-4 w-full md:w-auto justify-center">
                    <div class="bg-slate-950/70 border border-cyan-500/30 rounded-2xl p-4 text-center min-w-[130px]">
                        <div class="text-xs text-slate-400 mb-1">Tổng Điểm</div>
                        <div id="hero-total-score" class="font-arcade text-xl sm:text-2xl font-bold text-cyan-400">0</div>
                    </div>
                    <div class="bg-slate-950/70 border border-pink-500/30 rounded-2xl p-4 text-center min-w-[130px]">
                        <div class="text-xs text-slate-400 mb-1">Trò Chơi</div>
                        <div class="font-arcade text-xl sm:text-2xl font-bold text-pink-400">04</div>
                    </div>
                </div>
            </div>

            <!-- Search & Category Filter Bar -->
            <div class="flex flex-col sm:flex-row gap-4 justify-between items-center">
                <!-- Category Pills -->
                <div class="flex flex-wrap gap-2 w-full sm:w-auto justify-center sm:justify-start" id="category-filters">
                    <button onclick="filterCategory('all')" data-cat="all" class="cat-btn active px-4 py-2 rounded-xl text-sm font-semibold bg-cyan-500 text-slate-950 shadow-lg shadow-cyan-500/25 transition-all">
                        Tất cả
                    </button>
                    <button onclick="filterCategory('action')" data-cat="action" class="cat-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-900 text-slate-300 border border-slate-800 hover:border-cyan-500/40 transition-all">
                        Hành động
                    </button>
                    <button onclick="filterCategory('arcade')" data-cat="arcade" class="cat-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-900 text-slate-300 border border-slate-800 hover:border-cyan-500/40 transition-all">
                        Kinh điển
                    </button>
                    <button onclick="filterCategory('puzzle')" data-cat="puzzle" class="cat-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-900 text-slate-300 border border-slate-800 hover:border-cyan-500/40 transition-all">
                        Trí tuệ
                    </button>
                </div>

                <!-- Search Input -->
                <div class="relative w-full sm:w-72">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                    <input type="text" id="search-input" oninput="renderGameGrid()" placeholder="Tìm kiếm trò chơi..." 
                        class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-slate-900/90 border border-slate-700/80 focus:border-cyan-400 focus:outline-none text-sm text-white placeholder-slate-500">
                </div>
            </div>

            <!-- Game Cards Grid -->
            <div id="games-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Cards will be dynamically injected here -->
            </div>

        </section>

        <!-- VIEW 2: ACTIVE GAME ARENA -->
        <section id="arena-view" class="hidden space-y-5">
            <!-- Arena Top Bar -->
            <div class="flex flex-wrap items-center justify-between gap-3 bg-slate-900/90 border border-cyan-500/30 p-3 sm:p-4 rounded-2xl">
                <button onclick="goHome()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-sm font-semibold flex items-center gap-2 transition-colors">
                    <i class="fa-solid fa-arrow-left text-cyan-400"></i>
                    <span>Danh sách</span>
                </button>

                <div class="flex items-center gap-2.5">
                    <span id="arena-game-icon" class="text-xl"></span>
                    <h2 id="arena-game-title" class="font-arcade text-base sm:text-xl font-bold text-white tracking-wide">TÊN GAME</h2>
                </div>

                <div class="flex items-center gap-2">
                    <button id="btn-pause" onclick="togglePauseGame()" class="px-3.5 py-2 rounded-xl bg-amber-500/20 border border-amber-500/50 hover:bg-amber-500/30 text-amber-300 text-sm font-semibold flex items-center gap-1.5 transition-all">
                        <i id="pause-icon" class="fa-solid fa-pause"></i>
                        <span id="pause-text" class="hidden sm:inline">Tạm dừng</span>
                    </button>
                    <button onclick="restartCurrentGame()" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 border border-cyan-500/50 hover:bg-cyan-500/30 text-cyan-300 text-sm font-semibold flex items-center gap-1.5 transition-all">
                        <i class="fa-solid fa-rotate-right"></i>
                        <span class="hidden sm:inline">Chơi lại</span>
                    </button>
                </div>
            </div>

            <!-- Main Arena Layout: Canvas/Board + Info Sidebar -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                
                <!-- Game Stage (8 cols on lg) -->
                <div class="lg:col-span-8 flex flex-col items-center">
                    <!-- Score HUD above canvas -->
                    <div class="w-full max-w-[600px] flex justify-between items-center mb-3 px-2">
                        <div class="flex items-center gap-2 bg-slate-900/90 border border-slate-800 px-4 py-1.5 rounded-xl">
                            <span class="text-xs text-slate-400 uppercase">Điểm:</span>
                            <span id="hud-score" class="font-arcade text-lg font-bold text-cyan-400">0</span>
                        </div>
                        <div id="hud-extra" class="hidden items-center gap-2 bg-slate-900/90 border border-slate-800 px-4 py-1.5 rounded-xl">
                            <span id="hud-extra-label" class="text-xs text-slate-400 uppercase">Mạng:</span>
                            <span id="hud-extra-val" class="font-arcade text-lg font-bold text-pink-400">3</span>
                        </div>
                        <div class="flex items-center gap-2 bg-slate-900/90 border border-slate-800 px-4 py-1.5 rounded-xl">
                            <i class="fa-solid fa-crown text-yellow-400 text-xs"></i>
                            <span class="text-xs text-slate-400 uppercase">Kỷ lục:</span>
                            <span id="hud-highscore" class="font-arcade text-lg font-bold text-yellow-400">0</span>
                        </div>
                    </div>

                    <!-- Canvas Wrapper (for Canvas games) -->
                    <div id="canvas-wrapper" class="relative w-full max-w-[600px] aspect-[4/3] rounded-2xl overflow-hidden neon-border-cyan bg-[#050711]">
                        <canvas id="game-canvas" class="w-full h-full block"></canvas>

                        <!-- Overlay Screen (Start / Pause / Game Over) -->
                        <div id="game-overlay" class="absolute inset-0 bg-[#050711]/85 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center z-20">
                            <div id="overlay-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-pink-500/20 text-pink-400 border border-pink-500/40 mb-3">
                                SẴN SÀNG
                            </div>
                            <h3 id="overlay-title" class="font-arcade text-2xl sm:text-4xl font-black text-white mb-2 neon-text-cyan">
                                BẮT ĐẦU CHƠI
                            </h3>
                            <p id="overlay-subtitle" class="text-slate-300 text-sm sm:text-base max-w-md mb-6">
                                Nhấn nút bên dưới hoặc phím Space để bắt đầu thử thách!
                            </p>
                            <div id="overlay-score-box" class="hidden mb-6 bg-slate-900/90 border border-cyan-500/30 px-6 py-3 rounded-2xl">
                                <div class="text-xs text-slate-400 uppercase">Điểm đạt được</div>
                                <div id="overlay-final-score" class="font-arcade text-3xl font-black text-yellow-400">0</div>
                            </div>
                            <button id="overlay-action-btn" onclick="handleOverlayAction()" class="btn-neon px-8 py-3.5 rounded-xl font-arcade text-sm sm:text-base tracking-wider uppercase cursor-pointer">
                                CHƠI NGAY
                            </button>
                        </div>
                    </div>

                    <!-- Memory Game Board Container (Hidden for Canvas games) -->
                    <div id="memory-wrapper" class="hidden w-full max-w-[600px] rounded-2xl neon-border-cyan bg-[#080b1a] p-4 sm:p-6">
                        <!-- Difficulty & Stats Bar -->
                        <div class="flex flex-wrap items-center justify-between gap-3 mb-4 pb-3 border-b border-slate-800">
                            <div class="flex gap-1.5">
                                <button onclick="setMemoryDifficulty('easy')" id="mem-diff-easy" class="mem-diff-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-cyan-500 text-slate-950">Dễ (4x3)</button>
                                <button onclick="setMemoryDifficulty('medium')" id="mem-diff-medium" class="mem-diff-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300">Vừa (4x4)</button>
                                <button onclick="setMemoryDifficulty('hard')" id="mem-diff-hard" class="mem-diff-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300">Khó (5x4)</button>
                            </div>
                            <div class="flex items-center gap-4 text-xs sm:text-sm">
                                <span class="text-slate-400">Thời gian: <strong id="mem-timer" class="text-cyan-400 font-arcade">00:00</strong></span>
                                <span class="text-slate-400">Lượt lật: <strong id="mem-moves" class="text-pink-400 font-arcade">0</strong></span>
                            </div>
                        </div>

                        <!-- Cards Grid -->
                        <div id="memory-grid" class="grid grid-cols-4 gap-2.5 sm:gap-3.5">
                            <!-- Cards generated via JS -->
                        </div>

                        <!-- Memory Win Banner -->
                        <div id="memory-win-banner" class="hidden mt-5 p-4 rounded-xl bg-gradient-to-r from-cyan-500/20 to-purple-500/20 border border-cyan-400/50 text-center">
                            <h4 class="font-arcade text-lg font-bold text-yellow-300 mb-1">🎉 HOÀN THÀNH XUẤT SẮC!</h4>
                            <p id="memory-win-stats" class="text-xs sm:text-sm text-slate-200 mb-3"></p>
                            <button onclick="initMemoryGame()" class="btn-neon px-5 py-2 rounded-xl text-xs font-arcade uppercase">Chơi ván mới</button>
                        </div>
                    </div>

                    <!-- ON-SCREEN TOUCH CONTROLS (Adaptive per game) -->
                    <div id="touch-controls-container" class="w-full max-w-[600px] mt-4">
                        <!-- 4-Way D-Pad for Snake -->
                        <div id="touch-dpad" class="hidden flex-col items-center gap-2 select-none">
                            <button onpointerdown="triggerControl('UP')" class="dpad-btn w-16 h-14 rounded-xl flex items-center justify-center text-cyan-400 text-xl">
                                <i class="fa-solid fa-chevron-up"></i>
                            </button>
                            <div class="flex gap-3">
                                <button onpointerdown="triggerControl('LEFT')" class="dpad-btn w-16 h-14 rounded-xl flex items-center justify-center text-cyan-400 text-xl">
                                    <i class="fa-solid fa-chevron-left"></i>
                                </button>
                                <button onpointerdown="triggerControl('DOWN')" class="dpad-btn w-16 h-14 rounded-xl flex items-center justify-center text-cyan-400 text-xl">
                                    <i class="fa-solid fa-chevron-down"></i>
                                </button>
                                <button onpointerdown="triggerControl('RIGHT')" class="dpad-btn w-16 h-14 rounded-xl flex items-center justify-center text-cyan-400 text-xl">
                                    <i class="fa-solid fa-chevron-right"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Left / Right Controls for Breakout -->
                        <div id="touch-lr" class="hidden grid-cols-2 gap-4 select-none">
                            <button id="btn-touch-left" class="dpad-btn h-16 rounded-2xl flex items-center justify-center text-cyan-400 text-2xl gap-2 font-arcade text-sm">
                                <i class="fa-solid fa-arrow-left"></i> TRÁI
                            </button>
                            <button id="btn-touch-right" class="dpad-btn h-16 rounded-2xl flex items-center justify-center text-cyan-400 text-2xl gap-2 font-arcade text-sm">
                                PHẢI <i class="fa-solid fa-arrow-right"></i>
                            </button>
                        </div>

                        <!-- Flap / Jump Button for Flappy Cyber -->
                        <div id="touch-flap" class="hidden justify-center select-none">
                            <button onpointerdown="triggerControl('ACTION')" class="w-full h-16 rounded-2xl bg-gradient-to-r from-pink-600/40 to-purple-600/40 border border-pink-500/60 active:scale-95 text-pink-300 font-arcade text-base tracking-wider flex items-center justify-center gap-3 shadow-lg shadow-pink-500/20">
                                <i class="fa-solid fa-jet-fighter-up text-xl"></i> BAY LÊN (CHẠM)
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Right Sidebar: Instructions & Leaderboard (4 cols on lg) -->
                <div class="lg:col-span-4 space-y-5">
                    <!-- Controls Guide Card -->
                    <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5">
                        <h3 class="font-arcade text-sm font-bold text-cyan-400 uppercase tracking-wider mb-3 flex items-center gap-2">
                            <i class="fa-solid fa-circle-info"></i> Hướng dẫn cách chơi
                        </h3>
                        <p id="arena-instructions" class="text-sm text-slate-300 leading-relaxed mb-4">
                            Mô tả cách chơi sẽ hiển thị ở đây.
                        </p>
                        <div id="arena-keybinds" class="space-y-2 border-t border-slate-800 pt-3 text-xs text-slate-400">
                            <!-- Keybinds injected dynamically -->
                        </div>
                    </div>

                    <!-- Local Top Scores Card -->
                    <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5">
                        <h3 class="font-arcade text-sm font-bold text-yellow-400 uppercase tracking-wider mb-3 flex items-center gap-2">
                            <i class="fa-solid fa-ranking-star"></i> Bảng xếp hạng cá nhân
                        </h3>
                        <ul id="arena-leaderboard" class="space-y-2 text-sm">
                            <!-- Top 5 scores injected dynamically -->
                        </ul>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="border-t border-slate-800/80 py-6 mt-12 text-center text-xs text-slate-500">
        <p>NEON ARCADE HUB &copy; 2026 • Trải nghiệm giải trí Retro trực tiếp trên trình duyệt</p>
    </footer>

    <!-- JAVASCRIPT ENGINE -->
    <script>
        /* =========================================================================
           1. WEB AUDIO API SYNTHESIZER (Retro Arcade Sound Effects)
        ========================================================================= */
        class ArcadeAudio {
            constructor() {
                this.ctx = null;
                this.enabled = true;
            }

            init() {
                if (!this.ctx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    this.ctx = new AudioContext();
                }
                if (this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }

            playTone(freq, type = 'sine', duration = 0.1, vol = 0.15, slideFreq = null) {
                if (!this.enabled) return;
                this.init();
                try {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = type;
                    osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
                    if (slideFreq) {
                        osc.frequency.exponentialRampToValueAtTime(slideFreq, this.ctx.currentTime + duration);
                    }
                    gain.gain.setValueAtTime(vol, this.ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start();
                    osc.stop(this.ctx.currentTime + duration);
                } catch (e) {}
            }

            eat() {
                this.playTone(520, 'triangle', 0.08, 0.18, 880);
            }
            flap() {
                this.playTone(280, 'sine', 0.12, 0.15, 520);
            }
            paddle() {
                this.playTone(440, 'square', 0.06, 0.1, 600);
            }
            brick() {
                this.playTone(620, 'triangle', 0.08, 0.14, 320);
            }
            powerup() {
                this.playTone(400, 'sine', 0.1, 0.15, 600);
                setTimeout(() => this.playTone(600, 'sine', 0.15, 0.15, 950), 90);
            }
            flip() {
                this.playTone(480, 'sine', 0.05, 0.1, 680);
            }
            match() {
                this.playTone(523.25, 'triangle', 0.1, 0.15);
                setTimeout(() => this.playTone(659.25, 'triangle', 0.15, 0.15), 80);
            }
            gameover() {
                this.playTone(320, 'sawtooth', 0.18, 0.18, 220);
                setTimeout(() => this.playTone(210, 'sawtooth', 0.3, 0.18, 110), 170);
            }
            win() {
                const notes = [523.25, 659.25, 783.99, 1046.5];
                notes.forEach((n, idx) => {
                    setTimeout(() => this.playTone(n, 'triangle', 0.18, 0.16), idx * 100);
                });
            }
        }

        const sfx = new ArcadeAudio();

        function toggleSound() {
            sfx.enabled = !sfx.enabled;
            const icon = document.getElementById('sound-icon');
            if (sfx.enabled) {
                icon.className = 'fa-solid fa-volume-high text-lg text-cyan-400';
                sfx.flip();
            } else {
                icon.className = 'fa-solid fa-volume-xmark text-lg text-slate-500';
            }
        }

        /* =========================================================================
           2. STORAGE & GAME CATALOG DATA
        ========================================================================= */
        const STORAGE_KEY = 'neon_arcade_hub_data_v1';

        const GAMES_CATALOG = [
            {
                id: 'snake',
                title: 'Rắn Săn Mồi Neon',
                category: 'arcade',
                categoryLabel: 'Kinh điển',
                color: 'from-emerald-400 to-cyan-500',
                accent: '#00ff88',
                icon: '🐍',
                description: 'Điều khiển chú rắn phát sáng thu thập năng lượng neon, tăng tốc độ và né tránh va chạm vào thân mình.',
                instructions: 'Di chuyển rắn ăn các viên ngọc năng lượng phát sáng. Mỗi viên ngọc giúp rắn dài thêm, tăng tốc độ và cộng 10 điểm. Đừng đâm vào tường hoặc chính cơ thể rắn!',
                keybinds: [
                    { key: 'Phím Mũi Tên / WASD', desc: 'Điều khiển hướng di chuyển' },
                    { key: 'Vuốt màn hình / D-Pad', desc: 'Điều khiển trên điện thoại' },
                    { key: 'Phím Space', desc: 'Tạm dừng / Tiếp tục' }
                ]
            },
            {
                id: 'breakout',
                title: 'Hứng Bóng Phá Gạch',
                category: 'action',
                categoryLabel: 'Hành động',
                color: 'from-cyan-400 to-blue-600',
                accent: '#00f3ff',
                icon: '🧱',
                description: 'Phá hủy toàn bộ tường gạch neon rực rỡ. Hứng vật phẩm rơi ra để mở rộng thanh đỡ hoặc nhân đôi bóng!',
                instructions: 'Di chuyển thanh đỡ phía dưới để hứng bóng và phá vỡ tất cả các viên gạch. Thu thập các viên năng lượng rơi xuống: [M] Mở rộng thanh đỡ, [x2] Nhân đôi số bóng.',
                keybinds: [
                    { key: 'Mũi tên Trái / Phải', desc: 'Di chuyển thanh đỡ' },
                    { key: 'Chuột / Chạm kéo', desc: 'Điều khiển thanh đỡ trực tiếp' },
                    { key: 'Space / Nhấn nút', desc: 'Phóng bóng / Tạm dừng' }
                ]
            },
            {
                id: 'flappy',
                title: 'Flappy Cyber',
                category: 'action',
                categoryLabel: 'Hành động',
                color: 'from-pink-500 to-purple-600',
                accent: '#ff007f',
                icon: '🚀',
                description: 'Lái phi thuyền mini vượt qua các trụ laser giữa thành phố Cyberpunk ban đêm đầy ánh đèn neon.',
                instructions: 'Nhấn phím hoặc chạm vào màn hình để đẩy phi thuyền bay lên, giữ nhịp điệu ổn định để luồn lách qua khe hở giữa các cột laser.',
                keybinds: [
                    { key: 'Space / Mũi tên Lên', desc: 'Kích hoạt động cơ bay lên' },
                    { key: 'Click chuột / Chạm', desc: 'Bay lên trên mọi thiết bị' }
                ]
            },
            {
                id: 'memory',
                title: 'Lật Thẻ Trí Nhớ',
                category: 'puzzle',
                categoryLabel: 'Trí tuệ',
                color: 'from-amber-400 to-pink-500',
                accent: '#ffe600',
                icon: '🧠',
                description: 'Thử thách trí nhớ siêu phàm với các thẻ bài biểu tượng Cyberpunk. Hoàn thành nhanh nhất để đạt điểm tối đa!',
                instructions: 'Lật mở 2 thẻ mỗi lượt để tìm các cặp biểu tượng giống hệt nhau. Hoàn thành càng nhanh với ít lượt lật nhất sẽ nhận được điểm thưởng càng cao.',
                keybinds: [
                    { key: 'Click chuột / Chạm thẻ', desc: 'Lật mở thẻ bài' },
                    { key: 'Chọn cấp độ', desc: 'Dễ (12 thẻ), Vừa (16 thẻ), Khó (20 thẻ)' }
                ]
            }
        ];

        let userData = {
            totalScore: 0,
            highScores: { snake: 0, breakout: 0, flappy: 0, memory: 0 },
            leaderboards: { snake: [], breakout: [], flappy: [], memory: [] }
        };

        function loadUserData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    userData = { ...userData, ...parsed };
                }
            } catch (e) {}
            updateGlobalScoreUI();
        }

        function saveUserData() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(userData));
            } catch (e) {}
            updateGlobalScoreUI();
        }

        function recordGameScore(gameId, score) {
            if (score <= 0) return;
            userData.totalScore += score;
            if (score > (userData.highScores[gameId] || 0)) {
                userData.highScores[gameId] = score;
            }
            const board = userData.leaderboards[gameId] || [];
            const now = new Date();
            const dateStr = `${now.getDate()}/${now.getMonth() + 1} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
            board.push({ score, date: dateStr });
            board.sort((a, b) => b.score - a.score);
            userData.leaderboards[gameId] = board.slice(0, 5);
            saveUserData();
            updateArenaLeaderboard(gameId);
            document.getElementById('hud-highscore').textContent = userData.highScores[gameId];
        }

        function updateGlobalScoreUI() {
            document.getElementById('header-total-score').textContent = userData.totalScore.toLocaleString('vi-VN');
            document.getElementById('hero-total-score').textContent = userData.totalScore.toLocaleString('vi-VN');
        }

        /* =========================================================================
           3. PORTAL NAVIGATION & UI RENDERING
        ========================================================================= */
        let currentCategory = 'all';
        let activeGameId = null;
        let animationFrameId = null;
        let gameLoopInterval = null;
        let isPaused = false;
        let gameState = 'IDLE'; // IDLE, PLAYING, PAUSED, GAMEOVER

        function filterCategory(cat) {
            currentCategory = cat;
            document.querySelectorAll('.cat-btn').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.className = 'cat-btn active px-4 py-2 rounded-xl text-sm font-semibold bg-cyan-500 text-slate-950 shadow-lg shadow-cyan-500/25 transition-all';
                } else {
                    btn.className = 'cat-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-900 text-slate-300 border border-slate-800 hover:border-cyan-500/40 transition-all';
                }
            });
            renderGameGrid();
        }

        function renderGameGrid() {
            const query = document.getElementById('search-input').value.toLowerCase().trim();
            const grid = document.getElementById('games-grid');
            grid.innerHTML = '';

            const filtered = GAMES_CATALOG.filter(g => {
                const matchCat = currentCategory === 'all' || g.category === currentCategory;
                const matchSearch = g.title.toLowerCase().includes(query) || g.description.toLowerCase().includes(query);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full text-center py-12 bg-slate-900/50 rounded-2xl border border-slate-800">
                        <i class="fa-solid fa-ghost text-4xl text-slate-600 mb-3"></i>
                        <p class="text-slate-400">Không tìm thấy trò chơi phù hợp với từ khóa của bạn.</p>
                    </div>`;
                return;
            }

            filtered.forEach(game => {
                const best = userData.highScores[game.id] || 0;
                const card = document.createElement('div');
                card.className = 'game-card rounded-2xl overflow-hidden flex flex-col justify-between group';
                card.innerHTML = `
                    <div>
                        <!-- Card Banner Visual -->
                        <div class="relative h-40 bg-gradient-to-br ${game.color} p-5 flex items-center justify-center overflow-hidden">
                            <div class="absolute inset-0 bg-[#070913]/35"></div>
                            <div class="absolute -right-6 -bottom-6 w-28 h-28 rounded-full bg-white/10 blur-xl"></div>
                            <span class="relative text-6xl transform group-hover:scale-110 group-hover:rotate-6 transition-transform duration-300 drop-shadow-[0_0_15px_rgba(0,0,0,0.6)]">
                                ${game.icon}
                            </span>
                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-950/80 text-white border border-white/15 backdrop-blur-sm">
                                ${game.categoryLabel}
                            </span>
                            <div class="absolute top-3 right-3 px-2.5 py-1 rounded-lg text-[11px] font-arcade bg-slate-950/80 text-yellow-300 border border-yellow-400/30 flex items-center gap-1">
                                <i class="fa-solid fa-crown text-[10px]"></i> ${best}
                            </div>
                        </div>

                        <!-- Card Body -->
                        <div class="p-5">
                            <h3 class="font-arcade text-lg font-bold text-white group-hover:text-cyan-400 transition-colors mb-2">
                                ${game.title}
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-400 line-clamp-2 leading-relaxed">
                                ${game.description}
                            </p>
                        </div>
                    </div>

                    <div class="px-5 pb-5 pt-2">
                        <button onclick="launchGame('${game.id}')" class="w-full btn-neon py-2.5 rounded-xl font-arcade text-xs sm:text-sm tracking-wider uppercase flex items-center justify-center gap-2 cursor-pointer">
                            <i class="fa-solid fa-play"></i> Chơi ngay
                        </button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function stopAllLoops() {
            if (animationFrameId) {
                cancelAnimationFrame(animationFrameId);
                animationFrameId = null;
            }
            if (gameLoopInterval) {
                clearInterval(gameLoopInterval);
                gameLoopInterval = null;
            }
            if (memoryTimerInterval) {
                clearInterval(memoryTimerInterval);
                memoryTimerInterval = null;
            }
        }

        function goHome() {
            stopAllLoops();
            activeGameId = null;
            gameState = 'IDLE';
            document.getElementById('arena-view').classList.add('hidden');
            document.getElementById('hub-view').classList.remove('hidden');
            renderGameGrid();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function updateArenaLeaderboard(gameId) {
            const list = document.getElementById('arena-leaderboard');
            const scores = userData.leaderboards[gameId] || [];
            if (scores.length === 0) {
                list.innerHTML = `<li class="text-slate-500 text-xs italic py-2">Chưa có kỷ lục nào. Hãy là người đầu tiên ghi điểm!</li>`;
                return;
            }
            list.innerHTML = scores.map((item, idx) => {
                const rankColors = ['text-yellow-400', 'text-slate-300', 'text-amber-600', 'text-slate-500', 'text-slate-500'];
                return `
                    <li class="flex items-center justify-between bg-slate-950/60 px-3 py-2 rounded-xl border border-slate-800/80">
                        <div class="flex items-center gap-2.5">
                            <span class="font-arcade font-bold text-xs ${rankColors[idx]}">#${idx + 1}</span>
                            <span class="text-xs text-slate-400">${item.date}</span>
                        </div>
                        <span class="font-arcade font-bold text-cyan-400 text-sm">${item.score}</span>
                    </li>
                `;
            }).join('');
        }

        function launchGame(gameId) {
            stopAllLoops();
            sfx.flip();
            activeGameId = gameId;
            isPaused = false;
            updatePauseButtonUI();

            const gameMeta = GAMES_CATALOG.find(g => g.id === gameId);
            document.getElementById('hub-view').classList.add('hidden');
            document.getElementById('arena-view').classList.remove('hidden');

            // Populate Metadata
            document.getElementById('arena-game-icon').textContent = gameMeta.icon;
            document.getElementById('arena-game-title').textContent = gameMeta.title;
            document.getElementById('arena-instructions').textContent = gameMeta.instructions;
            document.getElementById('hud-score').textContent = '0';
            document.getElementById('hud-highscore').textContent = userData.highScores[gameId] || 0;

            const keybindsEl = document.getElementById('arena-keybinds');
            keybindsEl.innerHTML = gameMeta.keybinds.map(kb => `
                <div class="flex justify-between items-center gap-2">
                    <span class="px-2 py-0.5 rounded bg-slate-800 text-cyan-300 font-mono text-[11px]">${kb.key}</span>
                    <span class="text-right">${kb.desc}</span>
                </div>
            `).join('');

            updateArenaLeaderboard(gameId);

            // Reset UI visibility
            const canvasWrap = document.getElementById('canvas-wrapper');
            const memWrap = document.getElementById('memory-wrapper');
            const hudExtra = document.getElementById('hud-extra');
            const btnPause = document.getElementById('btn-pause');

            document.getElementById('touch-dpad').classList.add('hidden');
            document.getElementById('touch-dpad').classList.remove('flex');
            document.getElementById('touch-lr').classList.add('hidden');
            document.getElementById('touch-lr').classList.remove('grid');
            document.getElementById('touch-flap').classList.add('hidden');
            document.getElementById('touch-flap').classList.remove('flex');

            if (gameId === 'memory') {
                canvasWrap.classList.add('hidden');
                memWrap.classList.remove('hidden');
                hudExtra.classList.add('hidden');
                btnPause.classList.add('hidden');
                initMemoryGame();
            } else {
                canvasWrap.classList.remove('hidden');
                memWrap.classList.add('hidden');
                btnPause.classList.remove('hidden');
                setupCanvasResolution();

                if (gameId === 'snake') {
                    hudExtra.classList.add('hidden');
                    document.getElementById('touch-dpad').classList.remove('hidden');
                    document.getElementById('touch-dpad').classList.add('flex');
                    prepareSnake();
                } else if (gameId === 'breakout') {
                    hudExtra.classList.remove('hidden');
                    hudExtra.classList.add('flex');
                    document.getElementById('hud-extra-label').textContent = 'Mạng:';
                    document.getElementById('touch-lr').classList.remove('hidden');
                    document.getElementById('touch-lr').classList.add('grid');
                    prepareBreakout();
                } else if (gameId === 'flappy') {
                    hudExtra.classList.add('hidden');
                    document.getElementById('touch-flap').classList.remove('hidden');
                    document.getElementById('touch-flap').classList.add('flex');
                    prepareFlappy();
                }
            }
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function showOverlay(badge, title, subtitle, btnText, finalScore = null) {
            const ov = document.getElementById('game-overlay');
            ov.classList.remove('hidden');
            document.getElementById('overlay-badge').textContent = badge;
            document.getElementById('overlay-title').textContent = title;
            document.getElementById('overlay-subtitle').textContent = subtitle;
            document.getElementById('overlay-action-btn').textContent = btnText;

            const scoreBox = document.getElementById('overlay-score-box');
            if (finalScore !== null) {
                scoreBox.classList.remove('hidden');
                document.getElementById('overlay-final-score').textContent = finalScore;
            } else {
                scoreBox.classList.add('hidden');
            }
        }

        function hideOverlay() {
            document.getElementById('game-overlay').classList.add('hidden');
        }

        function handleOverlayAction() {
            sfx.init();
            if (gameState === 'PAUSED') {
                togglePauseGame();
                return;
            }
            hideOverlay();
            isPaused = false;
            updatePauseButtonUI();
            if (activeGameId === 'snake') startSnake();
            else if (activeGameId === 'breakout') startBreakout();
            else if (activeGameId === 'flappy') startFlappy();
        }

        function togglePauseGame() {
            if (!activeGameId || activeGameId === 'memory') return;
            if (gameState === 'PLAYING') {
                gameState = 'PAUSED';
                isPaused = true;
                updatePauseButtonUI();
                showOverlay('TẠM DỪNG', 'GAME ĐANG DỪNG', 'Nhấn Tiếp tục hoặc phím Space để quay lại trận đấu.', 'TIẾP TỤC');
            } else if (gameState === 'PAUSED') {
                gameState = 'PLAYING';
                isPaused = false;
                updatePauseButtonUI();
                hideOverlay();
                if (activeGameId === 'breakout') breakoutLoop();
                if (activeGameId === 'flappy') flappyLoop();
            }
        }

        function updatePauseButtonUI() {
            const icon = document.getElementById('pause-icon');
            const text = document.getElementById('pause-text');
            if (isPaused) {
                icon.className = 'fa-solid fa-play';
                text.textContent = 'Tiếp tục';
            } else {
                icon.className = 'fa-solid fa-pause';
                text.textContent = 'Tạm dừng';
            }
        }

        function restartCurrentGame() {
            if (!activeGameId) return;
            sfx.flip();
            launchGame(activeGameId);
            if (activeGameId !== 'memory') {
                handleOverlayAction();
            }
        }

        /* =========================================================================
           4. CANVAS SETUP & PARTICLE SYSTEM
        ========================================================================= */
        const canvas = document.getElementById('game-canvas');
        const ctx = canvas.getContext('2d');
        // Fixed logical resolution for crisp physics across all screens
        const LOGIC_W = 600;
        const LOGIC_H = 450;

        function setupCanvasResolution() {
            canvas.width = LOGIC_W;
            canvas.height = LOGIC_H;
        }

        let particles = [];
        function spawnParticles(x, y, color, count = 14) {
            for (let i = 0; i < count; i++) {
                const angle = Math.random() * Math.PI * 2;
                const speed = 1.5 + Math.random() * 4;
                particles.push({
                    x, y,
                    vx: Math.cos(angle) * speed,
                    vy: Math.sin(angle) * speed,
                    alpha: 1,
                    size: 2 + Math.random() * 3.5,
                    color
                });
            }
        }

        function updateAndDrawParticles() {
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.x += p.vx;
                p.y += p.vy;
                p.alpha -= 0.03;
                if (p.alpha <= 0) {
                    particles.splice(i, 1);
                    continue;
                }
                ctx.save();
                ctx.globalAlpha = p.alpha;
                ctx.fillStyle = p.color;
                ctx.shadowBlur = 10;
                ctx.shadowColor = p.color;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
        }

        /* =========================================================================
           5. GAME 1: NEON SNAKE (RẮN SĂN MỒI)
        ========================================================================= */
        const SNAKE_GRID = 20;
        const SNAKE_COLS = LOGIC_W / SNAKE_GRID; // 30
        const SNAKE_ROWS = LOGIC_H / SNAKE_GRID; // 22.5 -> 22
        let snakeBody = [];
        let snakeDir = { x: 1, y: 0 };
        let snakeNextDir = { x: 1, y: 0 };
        let snakeFood = { x: 15, y: 10, hue: 330 };
        let snakeScore = 0;
        let snakeSpeed = 120;

        function prepareSnake() {
            gameState = 'IDLE';
            snakeBody = [{ x: 8, y: 11 }, { x: 7, y: 11 }, { x: 6, y: 11 }];
            snakeDir = { x: 1, y: 0 };
            snakeNextDir = { x: 1, y: 0 };
            snakeScore = 0;
            snakeSpeed = 125;
            particles = [];
            placeSnakeFood();
            drawSnakeFrame();
            showOverlay('RẮN SĂN MỒI NEON', 'SẴN SÀNG SĂN MỒI', 'Thu thập năng lượng neon để phát triển chiều dài!', 'BẮT ĐẦU');
        }

        function startSnake() {
            gameState = 'PLAYING';
            runSnakeLoop();
        }

        function runSnakeLoop() {
            if (gameLoopInterval) clearInterval(gameLoopInterval);
            gameLoopInterval = setInterval(() => {
                if (gameState !== 'PLAYING') return;
                updateSnake();
                drawSnakeFrame();
            }, snakeSpeed);
        }

        function placeSnakeFood() {
            const maxR = Math.floor(LOGIC_H / SNAKE_GRID);
            let valid = false;
            while (!valid) {
                snakeFood.x = Math.floor(Math.random() * SNAKE_COLS);
                snakeFood.y = Math.floor(Math.random() * maxR);
                valid = !snakeBody.some(seg => seg.x === snakeFood.x && seg.y === snakeFood.y);
            }
            const colors = ['#ff007f', '#ffe600', '#00f3ff', '#b537f2'];
            snakeFood.color = colors[Math.floor(Math.random() * colors.length)];
        }

        function updateSnake() {
            snakeDir = { ...snakeNextDir };
            const head = { x: snakeBody[0].x + snakeDir.x, y: snakeBody[0].y + snakeDir.y };
            const maxR = Math.floor(LOGIC_H / SNAKE_GRID);

            // Wall collision
            if (head.x < 0 || head.x >= SNAKE_COLS || head.y < 0 || head.y >= maxR) {
                endSnakeGame();
                return;
            }
            // Self collision
            if (snakeBody.some(seg => seg.x === head.x && seg.y === head.y)) {
                endSnakeGame();
                return;
            }

            snakeBody.unshift(head);

            // Eat food
            if (head.x === snakeFood.x && head.y === snakeFood.y) {
                sfx.eat();
                snakeScore += 10;
                document.getElementById('hud-score').textContent = snakeScore;
                spawnParticles(
                    snakeFood.x * SNAKE_GRID + SNAKE_GRID / 2,
                    snakeFood.y * SNAKE_GRID + SNAKE_GRID / 2,
                    snakeFood.color,
                    18
                );
                placeSnakeFood();
                // Increase speed smoothly
                if (snakeSpeed > 55) {
                    snakeSpeed -= 3;
                    runSnakeLoop();
                }
            } else {
                snakeBody.pop();
            }
        }

        function drawSnakeFrame() {
            ctx.fillStyle = '#050711';
            ctx.fillRect(0, 0, LOGIC_W, LOGIC_H);

            // Subtle Grid
            ctx.strokeStyle = 'rgba(0, 243, 255, 0.05)';
            ctx.lineWidth = 1;
            for (let x = 0; x <= LOGIC_W; x += SNAKE_GRID) {
                ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, LOGIC_H); ctx.stroke();
            }
            for (let y = 0; y <= LOGIC_H; y += SNAKE_GRID) {
                ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(LOGIC_W, y); ctx.stroke();
            }

            // Draw Food with Pulse Glow
            const pulse = Math.sin(Date.now() / 150) * 2;
            ctx.save();
            ctx.fillStyle = snakeFood.color;
            ctx.shadowBlur = 16;
            ctx.shadowColor = snakeFood.color;
            ctx.beginPath();
            ctx.arc(
                snakeFood.x * SNAKE_GRID + SNAKE_GRID / 2,
                snakeFood.y * SNAKE_GRID + SNAKE_GRID / 2,
                SNAKE_GRID / 2.6 + pulse * 0.4,
                0, Math.PI * 2
            );
            ctx.fill();
            ctx.restore();

            // Draw Snake
            snakeBody.forEach((seg, index) => {
                const isHead = index === 0;
                ctx.save();
                ctx.fillStyle = isHead ? '#00ff88' : `rgba(0, 243, 255, ${Math.max(0.35, 1 - index * 0.025)})`;
                ctx.shadowBlur = isHead ? 15 : 8;
                ctx.shadowColor = isHead ? '#00ff88' : '#00f3ff';

                const pad = isHead ? 1 : 2;
                ctx.beginPath();
                ctx.roundRect(
                    seg.x * SNAKE_GRID + pad,
                    seg.y * SNAKE_GRID + pad,
                    SNAKE_GRID - pad * 2,
                    SNAKE_GRID - pad * 2,
                    isHead ? 6 : 4
                );
                ctx.fill();
                ctx.restore();
            });

            updateAndDrawParticles();
        }

        function endSnakeGame() {
            gameState = 'GAMEOVER';
            clearInterval(gameLoopInterval);
            sfx.gameover();
            recordGameScore('snake', snakeScore);
            showOverlay('KẾT THÚC', 'VA CHẠM RỒI!', 'Bạn đã điều khiển rắn rất cừ! Thử lại để phá kỷ lục nhé.', 'CHƠI LẠI', snakeScore);
        }

        /* =========================================================================
           6. GAME 2: NEON BREAKOUT (HỨNG BÓNG PHÁ GẠCH)
        ========================================================================= */
        let paddle = { x: 250, y: 415, w: 100, h: 14, speed: 8, expandTimer: 0 };
        let balls = [];
        let bricks = [];
        let powerups = [];
        let breakoutScore = 0;
        let breakoutLives = 3;
        let keysPressed = { Left: false, Right: false };

        function prepareBreakout() {
            gameState = 'IDLE';
            breakoutScore = 0;
            breakoutLives = 3;
            paddle = { x: LOGIC_W / 2 - 50, y: LOGIC_H - 32, w: 100, h: 14, speed: 8, expandTimer: 0 };
            balls = [{ x: LOGIC_W / 2, y: paddle.y - 10, r: 7, vx: 4, vy: -4 }];
            powerups = [];
            particles = [];
            document.getElementById('hud-score').textContent = '0';
            document.getElementById('hud-extra-val').textContent = '3';
            initBreakoutBricks();
            drawBreakoutFrame();
            showOverlay('HỨNG BÓNG PHÁ GẠCH', 'PHÁ VỠ TƯỜNG NEON', 'Hứng vật phẩm [M] để mở rộng thanh đỡ và [x2] để nhân đôi bóng!', 'BẮT ĐẦU');
        }

        function initBreakoutBricks() {
            bricks = [];
            const rows = 5;
            const cols = 8;
            const pad = 8;
            const offsetTop = 45;
            const offsetLeft = 24;
            const brickW = (LOGIC_W - offsetLeft * 2 - pad * (cols - 1)) / cols;
            const brickH = 22;
            const rowColors = ['#ff007f', '#b537f2', '#00f3ff', '#00ff88', '#ffe600'];

            for (let r = 0; r < rows; r++) {
                for (let c = 0; c < cols; c++) {
                    bricks.push({
                        x: offsetLeft + c * (brickW + pad),
                        y: offsetTop + r * (brickH + pad),
                        w: brickW,
                        h: brickH,
                        color: rowColors[r % rowColors.length],
                        alive: true
                    });
                }
            }
        }

        function startBreakout() {
            gameState = 'PLAYING';
            breakoutLoop();
        }

        function breakoutLoop() {
            if (gameState !== 'PLAYING') return;
            updateBreakout();
            drawBreakoutFrame();
            animationFrameId = requestAnimationFrame(breakoutLoop);
        }

        function updateBreakout() {
            // Paddle movement
            if (keysPressed.Left) paddle.x -= paddle.speed;
            if (keysPressed.Right) paddle.x += paddle.speed;
            paddle.x = Math.max(0, Math.min(LOGIC_W - paddle.w, paddle.x));

            if (paddle.expandTimer > 0) {
                paddle.expandTimer--;
                if (paddle.expandTimer === 0) paddle.w = 100;
            }

            // Update balls
            for (let i = balls.length - 1; i >= 0; i--) {
                const b = balls[i];
                b.x += b.vx;
                b.y += b.vy;

                // Wall bounce
                if (b.x - b.r < 0) { b.x = b.r; b.vx *= -1; sfx.paddle(); }
                if (b.x + b.r > LOGIC_W) { b.x = LOGIC_W - b.r; b.vx *= -1; sfx.paddle(); }
                if (b.y - b.r < 0) { b.y = b.r; b.vy *= -1; sfx.paddle(); }

                // Paddle bounce
                if (b.vy > 0 && b.y + b.r >= paddle.y && b.y - b.r <= paddle.y + paddle.h &&
                    b.x >= paddle.x && b.x <= paddle.x + paddle.w) {
                    const hitRatio = (b.x - (paddle.x + paddle.w / 2)) / (paddle.w / 2);
                    const speed = Math.hypot(b.vx, b.vy);
                    const angle = hitRatio * (Math.PI / 3);
                    b.vx = speed * Math.sin(angle);
                    b.vy = -Math.abs(speed * Math.cos(angle));
                    b.y = paddle.y - b.r;
                    sfx.paddle();
                }

                // Brick collision
                for (let br of bricks) {
                    if (!br.alive) continue;
                    if (b.x + b.r > br.x && b.x - b.r < br.x + br.w &&
                        b.y + b.r > br.y && b.y - b.r < br.y + br.h) {
                        br.alive = false;
                        b.vy *= -1;
                        breakoutScore += 15;
                        document.getElementById('hud-score').textContent = breakoutScore;
                        sfx.brick();
                        spawnParticles(br.x + br.w / 2, br.y + br.h / 2, br.color, 12);

                        // 22% chance to drop powerup
                        if (Math.random() < 0.22) {
                            const type = Math.random() < 0.5 ? 'EXPAND' : 'MULTI';
                            powerups.push({ x: br.x + br.w / 2, y: br.y + br.h / 2, vy: 2.5, type });
                        }
                        break;
                    }
                }

                // Ball falls below
                if (b.y - b.r > LOGIC_H) {
                    balls.splice(i, 1);
                }
            }

            // Check if all balls lost
            if (balls.length === 0) {
                breakoutLives--;
                document.getElementById('hud-extra-val').textContent = breakoutLives;
                if (breakoutLives <= 0) {
                    gameState = 'GAMEOVER';
                    sfx.gameover();
                    recordGameScore('breakout', breakoutScore);
                    showOverlay('HẾT MẠNG', 'TRÒ CHƠI KẾT THÚC', 'Bạn đã phá được rất nhiều gạch! Thử lại ngay nhé.', 'CHƠI LẠI', breakoutScore);
                    return;
                } else {
                    sfx.gameover();
                    paddle.w = 100;
                    paddle.x = LOGIC_W / 2 - 50;
                    balls = [{ x: LOGIC_W / 2, y: paddle.y - 12, r: 7, vx: 3.8 * (Math.random() > 0.5 ? 1 : -1), vy: -4.2 }];
                }
            }

            // Update Powerups
            for (let i = powerups.length - 1; i >= 0; i--) {
                const p = powerups[i];
                p.y += p.vy;
                if (p.y + 10 >= paddle.y && p.y - 10 <= paddle.y + paddle.h &&
                    p.x >= paddle.x && p.x <= paddle.x + paddle.w) {
                    sfx.powerup();
                    if (p.type === 'EXPAND') {
                        paddle.w = 155;
                        paddle.expandTimer = 600;
                    } else if (p.type === 'MULTI' && balls.length < 6) {
                        const base = balls[0];
                        balls.push({ x: base.x, y: base.y, r: 7, vx: -base.vx, vy: base.vy });
                    }
                    powerups.splice(i, 1);
                } else if (p.y > LOGIC_H) {
                    powerups.splice(i, 1);
                }
            }

            // Next Wave if all bricks cleared
            if (bricks.every(b => !b.alive)) {
                sfx.win();
                breakoutScore += 100;
                document.getElementById('hud-score').textContent = breakoutScore;
                initBreakoutBricks();
                balls.forEach(b => { b.vx *= 1.08; b.vy *= 1.08; });
            }
        }

        function drawBreakoutFrame() {
            ctx.fillStyle = '#050711';
            ctx.fillRect(0, 0, LOGIC_W, LOGIC_H);

            // Bricks
            bricks.forEach(br => {
                if (!br.alive) return;
                ctx.save();
                ctx.fillStyle = br.color;
                ctx.shadowBlur = 10;
                ctx.shadowColor = br.color;
                ctx.beginPath();
                ctx.roundRect(br.x, br.y, br.w, br.h, 5);
                ctx.fill();
                ctx.restore();
            });

            // Powerups
            powerups.forEach(p => {
                ctx.save();
                const col = p.type === 'EXPAND' ? '#00ff88' : '#ffe600';
                ctx.fillStyle = col;
                ctx.shadowBlur = 12;
                ctx.shadowColor = col;
                ctx.beginPath();
                ctx.roundRect(p.x - 14, p.y - 9, 28, 18, 6);
                ctx.fill();
                ctx.fillStyle = '#050711';
                ctx.font = 'bold 11px Orbitron';
                ctx.textAlign = 'center';
                ctx.fillText(p.type === 'EXPAND' ? 'M' : 'x2', p.x, p.y + 4);
                ctx.restore();
            });

            // Paddle
            ctx.save();
            ctx.fillStyle = '#00f3ff';
            ctx.shadowBlur = 15;
            ctx.shadowColor = '#00f3ff';
            ctx.beginPath();
            ctx.roundRect(paddle.x, paddle.y, paddle.w, paddle.h, 7);
            ctx.fill();
            ctx.restore();

            // Balls
            balls.forEach(b => {
                ctx.save();
                ctx.fillStyle = '#ffffff';
                ctx.shadowBlur = 14;
                ctx.shadowColor = '#ff007f';
                ctx.beginPath();
                ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            });

            updateAndDrawParticles();
        }

        /* =========================================================================
           7. GAME 3: FLAPPY CYBER
        ========================================================================= */
        let ship = { x: 130, y: 210, vy: 0, r: 14 };
        let pipes = [];
        let flappyScore = 0;
        let bgStars = [];
        let cityBuildings = [];
        let pipeTimer = 0;

        function prepareFlappy() {
            gameState = 'IDLE';
            ship = { x: 130, y: 210, vy: 0, r: 14 };
            pipes = [];
            flappyScore = 0;
            pipeTimer = 0;
            particles = [];
            document.getElementById('hud-score').textContent = '0';

            // Init Parallax Background
            bgStars = Array.from({ length: 40 }, () => ({
                x: Math.random() * LOGIC_W,
                y: Math.random() * (LOGIC_H - 80),
                size: 1 + Math.random() * 2,
                speed: 0.4 + Math.random() * 0.6
            }));
            cityBuildings = Array.from({ length: 14 }, (_, i) => ({
                x: i * 50,
                w: 46,
                h: 60 + Math.random() * 110
            }));

            drawFlappyFrame();
            showOverlay('FLAPPY CYBER', 'BAY QUA THÀNH PHỐ LASER', 'Chạm màn hình hoặc nhấn Space để điều khiển phi thuyền!', 'CẤT CÁNH');
        }

        function startFlappy() {
            gameState = 'PLAYING';
            shipFlap();
            flappyLoop();
        }

        function shipFlap() {
            if (gameState !== 'PLAYING') return;
            ship.vy = -6.4;
            sfx.flap();
            spawnParticles(ship.x - 10, ship.y + 4, '#ff007f', 6);
        }

        function flappyLoop() {
            if (gameState !== 'PLAYING') return;
            updateFlappy();
            drawFlappyFrame();
            animationFrameId = requestAnimationFrame(flappyLoop);
        }

        function updateFlappy() {
            // Parallax updates
            bgStars.forEach(s => {
                s.x -= s.speed;
                if (s.x < 0) s.x = LOGIC_W;
            });
            cityBuildings.forEach(b => {
                b.x -= 1.2;
                if (b.x + b.w < 0) b.x = LOGIC_W;
            });

            // Physics
            ship.vy += 0.34;
            ship.y += ship.vy;

            // Spawn pipes
            pipeTimer++;
            if (pipeTimer >= 95) {
                pipeTimer = 0;
                const gap = 128;
                const minTop = 55;
                const maxTop = LOGIC_H - gap - 65;
                const topH = minTop + Math.random() * (maxTop - minTop);
                pipes.push({ x: LOGIC_W + 20, w: 52, topH, gap, passed: false });
            }

            // Update pipes & check collisions
            for (let i = pipes.length - 1; i >= 0; i--) {
                const p = pipes[i];
                p.x -= 3.2;

                // Score check
                if (!p.passed && p.x + p.w < ship.x) {
                    p.passed = true;
                    flappyScore++;
                    document.getElementById('hud-score').textContent = flappyScore;
                    sfx.eat();
                }

                // Collision check
                const hitX = ship.x + ship.r - 3 > p.x && ship.x - ship.r + 3 < p.x + p.w;
                const hitTop = ship.y - ship.r + 3 < p.topH;
                const hitBottom = ship.y + ship.r - 3 > p.topH + p.gap;

                if (hitX && (hitTop || hitBottom)) {
                    endFlappyGame();
                    return;
                }

                if (p.x + p.w < -20) pipes.splice(i, 1);
            }

            // Floor & Ceiling collision
            if (ship.y + ship.r > LOGIC_H - 12 || ship.y - ship.r < 0) {
                endFlappyGame();
            }
        }

        function drawFlappyFrame() {
            // Sky gradient
            const grad = ctx.createLinearGradient(0, 0, 0, LOGIC_H);
            grad.addColorStop(0, '#050714');
            grad.addColorStop(1, '#140b29');
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, LOGIC_W, LOGIC_H);

            // Stars
            ctx.fillStyle = '#00f3ff';
            bgStars.forEach(s => {
                ctx.globalAlpha = 0.6;
                ctx.fillRect(s.x, s.y, s.size, s.size);
            });
            ctx.globalAlpha = 1;

            // Parallax Cyberpunk Skyline
            cityBuildings.forEach(b => {
                ctx.fillStyle = '#0d132b';
                ctx.fillRect(b.x, LOGIC_H - b.h, b.w, b.h);
                ctx.strokeStyle = 'rgba(181, 55, 242, 0.25)';
                ctx.strokeRect(b.x, LOGIC_H - b.h, b.w, b.h);
            });

            // Laser Pipes
            pipes.forEach(p => {
                ctx.save();
                ctx.fillStyle = '#151936';
                ctx.strokeStyle = '#ff007f';
                ctx.lineWidth = 2.5;
                ctx.shadowBlur = 12;
                ctx.shadowColor = '#ff007f';

                // Top pipe
                ctx.fillRect(p.x, 0, p.w, p.topH);
                ctx.strokeRect(p.x, -2, p.w, p.topH + 2);

                // Bottom pipe
                const botY = p.topH + p.gap;
                const botH = LOGIC_H - botY;
                ctx.fillRect(p.x, botY, p.w, botH);
                ctx.strokeRect(p.x, botY, p.w, botH + 2);
                ctx.restore();
            });

            // Neon Ground Line
            ctx.save();
            ctx.fillStyle = '#00f3ff';
            ctx.shadowBlur = 12;
            ctx.shadowColor = '#00f3ff';
            ctx.fillRect(0, LOGIC_H - 10, LOGIC_W, 10);
            ctx.restore();

            // Cyber Ship
            ctx.save();
            ctx.translate(ship.x, ship.y);
            const angle = Math.max(-0.5, Math.min(0.6, ship.vy * 0.06));
            ctx.rotate(angle);

            ctx.fillStyle = '#00f3ff';
            ctx.shadowBlur = 16;
            ctx.shadowColor = '#00f3ff';
            ctx.beginPath();
            ctx.moveTo(16, 0);
            ctx.lineTo(-12, -11);
            ctx.lineTo(-7, 0);
            ctx.lineTo(-12, 11);
            ctx.closePath();
            ctx.fill();

            // Cockpit core
            ctx.fillStyle = '#ffe600';
            ctx.beginPath();
            ctx.arc(2, 0, 4, 0, Math.PI * 2);
            ctx.fill();
            ctx.restore();

            updateAndDrawParticles();
        }

        function endFlappyGame() {
            gameState = 'GAMEOVER';
            sfx.gameover();
            spawnParticles(ship.x, ship.y, '#ff007f', 25);
            drawFlappyFrame();
            recordGameScore('flappy', flappyScore);
            showOverlay('RƠI PHI THUYỀN', 'VA CHẠM LASER!', 'Cố gắng giữ nhịp bay đều hơn ở lượt tiếp theo nhé!', 'BAY LẠI', flappyScore);
        }

        /* =========================================================================
           8. GAME 4: MEMORY MATCH (LẬT THẺ TRÍ NHỚ)
        ========================================================================= */
        const MEMORY_ICONS = ['🚀', '👾', '⚡', '💎', '🔥', '🛸', '🕹️', '🔮', '🧬', '🤖'];
        let memDifficulty = 'easy'; // easy: 12, medium: 16, hard: 20
        let memCards = [];
        let flippedIndices = [];
        let matchedPairs = 0;
        let memMoves = 0;
        let memSeconds = 0;
        let memoryTimerInterval = null;
        let memLockBoard = false;

        function setMemoryDifficulty(diff) {
            memDifficulty = diff;
            ['easy', 'medium', 'hard'].forEach(d => {
                const btn = document.getElementById(`mem-diff-${d}`);
                if (d === diff) {
                    btn.className = 'mem-diff-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-cyan-500 text-slate-950';
                } else {
                    btn.className = 'mem-diff-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300';
                }
            });
            initMemoryGame();
        }

        function initMemoryGame() {
            if (memoryTimerInterval) clearInterval(memoryTimerInterval);
            flippedIndices = [];
            matchedPairs = 0;
            memMoves = 0;
            memSeconds = 0;
            memLockBoard = false;

            document.getElementById('mem-moves').textContent = '0';
            document.getElementById('mem-timer').textContent = '00:00';
            document.getElementById('hud-score').textContent = '0';
            document.getElementById('memory-win-banner').classList.add('hidden');

            const pairCount = memDifficulty === 'easy' ? 6 : (memDifficulty === 'medium' ? 8 : 10);
            const selectedIcons = MEMORY_ICONS.slice(0, pairCount);
            const deck = [...selectedIcons, ...selectedIcons].sort(() => Math.random() - 0.5);

            const grid = document.getElementById('memory-grid');
            grid.className = memDifficulty === 'hard'
                ? 'grid grid-cols-5 gap-2 sm:gap-3'
                : 'grid grid-cols-4 gap-2.5 sm:gap-3.5';

            grid.innerHTML = '';
            memCards = deck.map((icon, idx) => {
                const cardEl = document.createElement('div');
                cardEl.className = 'perspective-1000 h-20 sm:h-24 cursor-pointer';
                cardEl.innerHTML = `
                    <div id="mem-card-${idx}" class="relative w-full h-full transform-style-3d">
                        <!-- Front (Hidden Back of Card) -->
                        <div class="absolute inset-0 backface-hidden rounded-xl bg-gradient-to-br from-slate-800 to-slate-900 border border-cyan-500/30 hover:border-cyan-400 flex items-center justify-center shadow-md">
                            <i class="fa-solid fa-microchip text-cyan-500/40 text-2xl"></i>
                        </div>
                        <!-- Back (Revealed Icon) -->
                        <div class="absolute inset-0 backface-hidden rotate-y-180 rounded-xl bg-gradient-to-br from-purple-900/80 to-cyan-900/80 border-2 border-cyan-400 flex items-center justify-center text-3xl sm:text-4xl shadow-[0_0_15px_rgba(0,243,255,0.3)]">
                            ${icon}
                        </div>
                    </div>
                `;
                cardEl.onclick = () => handleMemoryCardClick(idx);
                grid.appendChild(cardEl);
                return { icon, matched: false };
            });

            memoryTimerInterval = setInterval(() => {
                memSeconds++;
                const mins = String(Math.floor(memSeconds / 60)).padStart(2, '0');
                const secs = String(memSeconds % 60).padStart(2, '0');
                document.getElementById('mem-timer').textContent = `${mins}:${secs}`;
            }, 1000);
        }

        function handleMemoryCardClick(idx) {
            if (memLockBoard || memCards[idx].matched || flippedIndices.includes(idx)) return;

            sfx.flip();
            document.getElementById(`mem-card-${idx}`).classList.add('rotate-y-180');
            flippedIndices.push(idx);

            if (flippedIndices.length === 2) {
                memMoves++;
                document.getElementById('mem-moves').textContent = memMoves;
                const [first, second] = flippedIndices;

                if (memCards[first].icon === memCards[second].icon) {
                    sfx.match();
                    memCards[first].matched = true;
                    memCards[second].matched = true;
                    matchedPairs++;
                    flippedIndices = [];

                    const currentPoints = matchedPairs * 50;
                    document.getElementById('hud-score').textContent = currentPoints;

                    if (matchedPairs === memCards.length / 2) {
                        clearInterval(memoryTimerInterval);
                        sfx.win();
                        const diffBonus = memDifficulty === 'easy' ? 100 : (memDifficulty === 'medium' ? 250 : 500);
                        const timeBonus = Math.max(0, 300 - memSeconds * 3);
                        const totalFinal = currentPoints + diffBonus + timeBonus;
                        document.getElementById('hud-score').textContent = totalFinal;
                        recordGameScore('memory', totalFinal);

                        document.getElementById('memory-win-stats').textContent =
                            `Thời gian: ${memSeconds} giây • Số lượt lật: ${memMoves} • Tổng điểm: ${totalFinal}`;
                        document.getElementById('memory-win-banner').classList.remove('hidden');
                    }
                } else {
                    memLockBoard = true;
                    setTimeout(() => {
                        document.getElementById(`mem-card-${first}`).classList.remove('rotate-y-180');
                        document.getElementById(`mem-card-${second}`).classList.remove('rotate-y-180');
                        flippedIndices = [];
                        memLockBoard = false;
                    }, 700);
                }
            }
        }

        /* =========================================================================
           9. UNIFIED INPUT HANDLING (KEYBOARD, MOUSE, TOUCH)
        ========================================================================= */
        function triggerControl(action) {
            if (activeGameId === 'snake' && gameState === 'PLAYING') {
                if (action === 'UP' && snakeDir.y !== 1) snakeNextDir = { x: 0, y: -1 };
                if (action === 'DOWN' && snakeDir.y !== -1) snakeNextDir = { x: 0, y: 1 };
                if (action === 'LEFT' && snakeDir.x !== 1) snakeNextDir = { x: -1, y: 0 };
                if (action === 'RIGHT' && snakeDir.x !== -1) snakeNextDir = { x: 1, y: 0 };
            } else if (activeGameId === 'flappy') {
                if (gameState === 'PLAYING') shipFlap();
            }
        }

        window.addEventListener('keydown', (e) => {
            if (!activeGameId || activeGameId === 'memory') return;

            if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(e.key)) {
                e.preventDefault();
            }

            if (e.key === ' ') {
                if (gameState === 'IDLE' || gameState === 'GAMEOVER') {
                    handleOverlayAction();
                } else if (activeGameId === 'flappy' && gameState === 'PLAYING') {
                    shipFlap();
                } else {
                    togglePauseGame();
                }
                return;
            }

            if (activeGameId === 'snake') {
                if (e.key === 'ArrowUp' || e.key.toLowerCase() === 'w') triggerControl('UP');
                if (e.key === 'ArrowDown' || e.key.toLowerCase() === 's') triggerControl('DOWN');
                if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') triggerControl('LEFT');
                if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') triggerControl('RIGHT');
            }

            if (activeGameId === 'breakout') {
                if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') keysPressed.Left = true;
                if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') keysPressed.Right = true;
            }

            if (activeGameId === 'flappy') {
                if (e.key === 'ArrowUp' || e.key.toLowerCase() === 'w') triggerControl('ACTION');
            }
        });

        window.addEventListener('keyup', (e) => {
            if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') keysPressed.Left = false;
            if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') keysPressed.Right = false;
        });

        // Breakout On-Screen Left/Right Hold Buttons
        const btnLeft = document.getElementById('btn-touch-left');
        const btnRight = document.getElementById('btn-touch-right');
        ['pointerdown', 'touchstart'].forEach(evt => {
            btnLeft.addEventListener(evt, (e) => { e.preventDefault(); keysPressed.Left = true; });
            btnRight.addEventListener(evt, (e) => { e.preventDefault(); keysPressed.Right = true; });
        });
        ['pointerup', 'pointerleave', 'touchend'].forEach(evt => {
            btnLeft.addEventListener(evt, () => keysPressed.Left = false);
            btnRight.addEventListener(evt, () => keysPressed.Right = false);
        });

        // Canvas Pointer / Touch Direct Interactions
        let touchStartX = 0;
        let touchStartY = 0;

        canvas.addEventListener('pointerdown', (e) => {
            touchStartX = e.clientX;
            touchStartY = e.clientY;
            if (activeGameId === 'flappy' && gameState === 'PLAYING') {
                shipFlap();
            }
            if (activeGameId === 'breakout' && gameState === 'PLAYING') {
                movePaddleToPointer(e.clientX);
            }
        });

        canvas.addEventListener('pointermove', (e) => {
            if (activeGameId === 'breakout' && gameState === 'PLAYING') {
                movePaddleToPointer(e.clientX);
            }
        });

        canvas.addEventListener('touchmove', (e) => {
            if (activeGameId === 'snake' && gameState === 'PLAYING' && e.touches.length > 0) {
                const dx = e.touches[0].clientX - touchStartX;
                const dy = e.touches[0].clientY - touchStartY;
                if (Math.abs(dx) > 25 || Math.abs(dy) > 25) {
                    if (Math.abs(dx) > Math.abs(dy)) {
                        triggerControl(dx > 0 ? 'RIGHT' : 'LEFT');
                    } else {
                        triggerControl(dy > 0 ? 'DOWN' : 'UP');
                    }
                    touchStartX = e.touches[0].clientX;
                    touchStartY = e.touches[0].clientY;
                }
            }
        }, { passive: true });

        function movePaddleToPointer(clientX) {
            const rect = canvas.getBoundingClientRect();
            const scaleX = LOGIC_W / rect.width;
            const canvasX = (clientX - rect.left) * scaleX;
            paddle.x = Math.max(0, Math.min(LOGIC_W - paddle.w, canvasX - paddle.w / 2));
        }

        /* =========================================================================
           10. INITIALIZATION
        ========================================================================= */
        window.onload = function() {
            loadUserData();
            renderGameGrid();
        };
    </script>
</body>
</html>
