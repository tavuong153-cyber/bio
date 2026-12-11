<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tạ Thị Vượng — Bio Link Lưu Ly &amp; Song Long</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                        serif: ['Cormorant Garamond', 'Georgia', 'serif']
                    }
                }
            }
        };
    </script>
    <style>
        /* Custom animations and glassmorphism styling for Ethereal Fluid Fantasy Bio Link */
        html, body {
            margin: 0;
            padding: 0;
            min-height: 100%;
            overflow-x: hidden;
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        .font-artistic {
            font-family: 'Cormorant Garamond', Georgia, serif;
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-5px); }
        }

        @keyframes spinGentle {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        @keyframes spinReverseGentle {
            from { transform: rotate(360deg); }
            to { transform: rotate(0deg); }
        }

        @keyframes pulseGlow {
            0%, 100% { opacity: 0.72; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.03); }
        }

        .animate-float-slow {
            animation: floatSlow 5.5s ease-in-out infinite;
        }

        .animate-spin-gentle {
            animation: spinGentle 36s linear infinite;
            transform-origin: center;
        }

        .animate-spin-reverse-gentle {
            animation: spinReverseGentle 48s linear infinite;
            transform-origin: center;
        }

        .animate-pulse-glow {
            animation: pulseGlow 4.5s ease-in-out infinite;
        }

        .lapis-card {
            backdrop-filter: blur(18px) saturate(135%);
            -webkit-backdrop-filter: blur(18px) saturate(135%);
            transition: background-color 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
        }

        .link-pill {
            transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s ease, border-color 0.22s ease, background-color 0.22s ease;
        }

        .link-pill:hover {
            transform: translateY(-2px);
        }

        .link-pill:active {
            transform: scale(0.985);
        }

        /* Subtle custom scrollbar for modals */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }

        ::-webkit-scrollbar-thumb {
            background: rgba(20, 184, 166, 0.45);
            border-radius: 9999px;
        }
    </style>
</head>
<body class="min-h-screen relative selection:bg-teal-400/30 selection:text-amber-200">
    <!-- Full-screen Fluid Silk, Crimson-Jade Scroll & Twin Dragon Canvas -->
    <canvas id="fluid-art-canvas" class="fixed inset-0 w-full h-full z-0 pointer-events-none"></canvas>

    <!-- Corner Crimson & Cobalt-Teal Decorative Filigree Accents -->
    <svg class="fixed top-0 left-0 w-28 h-28 sm:w-36 sm:h-36 z-10 pointer-events-none opacity-85" viewBox="0 0 140 140" fill="none" aria-hidden="true">
        <path d="M8 8 C46 6, 78 24, 92 54 C72 44, 52 46, 38 60 C46 38, 30 22, 8 22 Z" fill="#dc2626" fill-opacity="0.32" stroke="#fcd34d" stroke-width="1.1"/>
        <path d="M12 42 C28 54, 34 76, 26 98 C20 80, 14 66, 12 42 Z" fill="#0d9488" fill-opacity="0.38" stroke="#99f6e4" stroke-width="0.9"/>
        <circle cx="66" cy="18" r="2.5" fill="#fcd34d"/>
        <circle cx="18" cy="72" r="2.2" fill="#ef4444"/>
    </svg>

    <svg class="fixed bottom-0 right-0 w-28 h-28 sm:w-36 sm:h-36 z-10 pointer-events-none opacity-85 rotate-180" viewBox="0 0 140 140" fill="none" aria-hidden="true">
        <path d="M8 8 C46 6, 78 24, 92 54 C72 44, 52 46, 38 60 C46 38, 30 22, 8 22 Z" fill="#2563eb" fill-opacity="0.34" stroke="#fcd34d" stroke-width="1.1"/>
        <path d="M12 42 C28 54, 34 76, 26 98 C20 80, 14 66, 12 42 Z" fill="#e11d48" fill-opacity="0.32" stroke="#fda4af" stroke-width="0.9"/>
        <circle cx="66" cy="18" r="2.5" fill="#99f6e4"/>
        <circle cx="18" cy="72" r="2.2" fill="#fcd34d"/>
    </svg>

    <!-- Main Container -->
    <div class="relative z-20 min-h-screen flex flex-col items-center px-4 py-5 sm:py-8">
        <!-- Top Control Bar -->
        <header class="w-full max-w-md flex flex-wrap items-center justify-between gap-2 mb-5">
            <div class="flex items-center gap-1.5">
                <!-- Music Box Toggle Button -->
                <button id="btn-music-toggle" type="button" onclick="toggleMusicBox()" class="px-3 py-1.5 rounded-full text-xs font-medium border flex items-center gap-1.5 shadow-sm transition-all bg-white/75 dark:bg-[#0b1b30]/75 text-slate-800 dark:text-cyan-100 border-teal-500/30 dark:border-amber-300/25 hover:border-amber-400">
                    <span id="music-indicator" class="w-2 h-2 rounded-full bg-slate-400"></span>
                    <span id="music-label">Hộp nhạc</span>
                </button>

                <!-- Twin Dragon Effect Toggle Button -->
                <button id="btn-dragon-toggle" type="button" onclick="toggleDragonEffect()" class="px-3 py-1.5 rounded-full text-xs font-medium border flex items-center gap-1.5 shadow-sm transition-all bg-white/75 dark:bg-[#0b1b30]/75 text-slate-800 dark:text-cyan-100 border-teal-500/30 dark:border-amber-300/25 hover:border-amber-400">
                    <span>🐉</span>
                    <span id="dragon-label">Song Long</span>
                </button>
            </div>

            <div class="flex items-center gap-1.5">
                <!-- Night / Frost Day Mode Toggle -->
                <button id="btn-theme-toggle" type="button" onclick="toggleThemeMode()" class="px-3 py-1.5 rounded-full text-xs font-medium border flex items-center gap-1.5 shadow-sm transition-all bg-white/75 dark:bg-[#0b1b30]/75 text-slate-800 dark:text-amber-200 border-teal-500/30 dark:border-amber-300/25 hover:border-amber-400" title="Đổi chế độ Lưu Ly Đêm / Sương Mai Băng Giá">
                    <span id="theme-icon">🌙</span>
                    <span id="theme-label">Lưu Ly Đêm</span>
                </button>

                <!-- Customize Button -->
                <button id="btn-open-editor" type="button" onclick="openEditorModal()" class="px-3.5 py-1.5 rounded-full text-xs font-semibold border flex items-center gap-1.5 shadow-sm transition-all bg-gradient-to-r from-teal-600/90 to-sky-700/90 dark:from-amber-400/90 dark:to-amber-500/90 text-white dark:text-slate-950 border-amber-300/60 hover:brightness-105">
                    <span>✦</span>
                    <span>Tùy chỉnh</span>
                </button>
            </div>
        </header>

        <!-- Central Glassmorphism Bio Card -->
        <main class="w-full max-w-md lapis-card rounded-[28px] p-5 sm:p-7 border border-teal-500/25 dark:border-sky-300/20 bg-white/72 dark:bg-[#0a192f]/72 shadow-[0_20px_60px_-15px_rgba(12,25,44,0.35)] dark:shadow-[0_24px_70px_-15px_rgba(2,8,20,0.85)]">
            <!-- Avatar Section with Outer Frames (Never overlapping avatar face/image) -->
            <section class="flex flex-col items-center text-center">
                <div class="relative w-36 h-36 sm:w-40 sm:h-40 flex items-center justify-center mb-3 animate-float-slow">
                    <!-- Subtle Ambient Aura behind Outer Frame -->
                    <div class="absolute inset-2 rounded-full bg-gradient-to-tr from-teal-400/20 via-amber-300/15 to-rose-500/20 blur-md animate-pulse-glow pointer-events-none"></div>

                    <!-- Frame 1: 'cloud' - Tường Vân Lưu Ly (Amber, Crimson, Turquoise & Cobalt clouds strictly outside r=58) -->
                    <svg id="frame-cloud" class="hidden absolute inset-0 w-full h-full z-20 pointer-events-none" viewBox="0 0 160 160" fill="none" aria-hidden="true">
                        <defs>
                            <linearGradient id="cloudAmberGrad" x1="20" y1="15" x2="140" y2="145" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#fde68a"/>
                                <stop offset="55%" stop-color="#f59e0b"/>
                                <stop offset="100%" stop-color="#b45309"/>
                            </linearGradient>
                            <linearGradient id="cloudCrimsonGrad" x1="15" y1="120" x2="145" y2="30" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#be123c"/>
                                <stop offset="55%" stop-color="#ef4444"/>
                                <stop offset="100%" stop-color="#fda4af"/>
                            </linearGradient>
                            <linearGradient id="cloudJadeCobaltGrad" x1="10" y1="10" x2="150" y2="150" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#99f6e4"/>
                                <stop offset="50%" stop-color="#14b8a6"/>
                                <stop offset="100%" stop-color="#2563eb"/>
                            </linearGradient>
                        </defs>
                        <!-- Outer border guide strictly outside avatar (avatar radius ~ 50 in 160 viewBox, outer frame sits r >= 56) -->
                        <circle cx="80" cy="80" r="56.5" stroke="url(#cloudAmberGrad)" stroke-width="1.2" stroke-dasharray="4 3" opacity="0.85"/>
                        <!-- Upper-Right Tường Vân Cloud Swirl -->
                        <path d="M98 15 C116 14, 134 25, 142 42 C131 37, 118 37, 108 43 C113 48, 110 56, 103 56 C98 56, 96 51, 99 47 C93 47, 89 42, 90 36 C91 26, 94 18, 98 15 Z" fill="url(#cloudAmberGrad)" stroke="#fef08a" stroke-width="0.9"/>
                        <path d="M128 24 C138 30, 145 41, 147 53 C140 48, 132 47, 126 50 C129 41, 127 32, 128 24 Z" fill="url(#cloudJadeCobaltGrad)" stroke="#ccfbf1" stroke-width="0.8"/>
                        <!-- Lower-Left Tường Vân Cloud Swirl with Crimson Accent -->
                        <path d="M62 145 C44 146, 26 135, 18 118 C29 123, 42 123, 52 117 C47 112, 50 104, 57 104 C62 104, 64 109, 61 113 C67 113, 71 118, 70 124 C69 134, 66 142, 62 145 Z" fill="url(#cloudCrimsonGrad)" stroke="#fde68a" stroke-width="0.9"/>
                        <path d="M32 136 C22 130, 15 119, 13 107 C20 112, 28 113, 34 110 C31 119, 33 128, 32 136 Z" fill="url(#cloudJadeCobaltGrad)" stroke="#bae6fd" stroke-width="0.8"/>
                        <!-- Small Gem Accents outside avatar -->
                        <circle cx="136" cy="82" r="2.6" fill="#ef4444" stroke="#fde68a" stroke-width="0.8"/>
                        <circle cx="24" cy="78" r="2.6" fill="#2dd4bf" stroke="#fde68a" stroke-width="0.8"/>
                    </svg>

                    <!-- Frame 2: 'lotus' - Đài Sen Lưu Ly (Jade-Turquoise & Gold Lotus Petals outside avatar) -->
                    <svg id="frame-lotus" class="hidden absolute inset-0 w-full h-full z-20 pointer-events-none" viewBox="0 0 160 160" fill="none" aria-hidden="true">
                        <defs>
                            <linearGradient id="lotusPetalGrad" x1="20" y1="15" x2="140" y2="145" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#99f6e4"/>
                                <stop offset="55%" stop-color="#0d9488"/>
                                <stop offset="100%" stop-color="#0284c7"/>
                            </linearGradient>
                            <linearGradient id="lotusTrimGold" x1="0" y1="0" x2="160" y2="160" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#fef08a"/>
                                <stop offset="100%" stop-color="#d97706"/>
                            </linearGradient>
                        </defs>
                        <circle cx="80" cy="80" r="56.5" stroke="url(#lotusTrimGold)" stroke-width="1.15"/>
                        <g transform="translate(80,80)">
                            <g transform="rotate(0)"><path d="M0 -56.5 C-10 -63 -8 -72 0 -72 C8 -72 10 -63 0 -56.5 Z" fill="url(#lotusPetalGrad)" stroke="url(#lotusTrimGold)" stroke-width="0.9"/></g>
                            <g transform="rotate(45)"><path d="M0 -56.5 C-8.5 -62 -7 -69 0 -69 C7 -69 8.5 -62 0 -56.5 Z" fill="#f43f5e" fill-opacity="0.78" stroke="url(#lotusTrimGold)" stroke-width="0.85"/></g>
                            <g transform="rotate(90)"><path d="M0 -56.5 C-10 -63 -8 -72 0 -72 C8 -72 10 -63 0 -56.5 Z" fill="url(#lotusPetalGrad)" stroke="url(#lotusTrimGold)" stroke-width="0.9"/></g>
                            <g transform="rotate(135)"><path d="M0 -56.5 C-8.5 -62 -7 -69 0 -69 C7 -69 8.5 -62 0 -56.5 Z" fill="#f43f5e" fill-opacity="0.78" stroke="url(#lotusTrimGold)" stroke-width="0.85"/></g>
                            <g transform="rotate(180)"><path d="M0 -56.5 C-10 -63 -8 -72 0 -72 C8 -72 10 -63 0 -56.5 Z" fill="url(#lotusPetalGrad)" stroke="url(#lotusTrimGold)" stroke-width="0.9"/></g>
                            <g transform="rotate(225)"><path d="M0 -56.5 C-8.5 -62 -7 -69 0 -69 C7 -69 8.5 -62 0 -56.5 Z" fill="#f43f5e" fill-opacity="0.78" stroke="url(#lotusTrimGold)" stroke-width="0.85"/></g>
                            <g transform="rotate(270)"><path d="M0 -56.5 C-10 -63 -8 -72 0 -72 C8 -72 10 -63 0 -56.5 Z" fill="url(#lotusPetalGrad)" stroke="url(#lotusTrimGold)" stroke-width="0.9"/></g>
                            <g transform="rotate(315)"><path d="M0 -56.5 C-8.5 -62 -7 -69 0 -69 C7 -69 8.5 -62 0 -56.5 Z" fill="#f43f5e" fill-opacity="0.78" stroke="url(#lotusTrimGold)" stroke-width="0.85"/></g>
                        </g>
                    </svg>

                    <!-- Frame 3: 'moonlace' - Vành Trăng Băng Phách (Crescent moon, pearls & starlight strictly outside avatar) -->
                    <svg id="frame-moonlace" class="hidden absolute inset-0 w-full h-full z-20 pointer-events-none" viewBox="0 0 160 160" fill="none" aria-hidden="true">
                        <defs>
                            <linearGradient id="moonArcGrad" x1="15" y1="15" x2="145" y2="145" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#ffffff"/>
                                <stop offset="55%" stop-color="#a5f3fc"/>
                                <stop offset="100%" stop-color="#fde68a"/>
                            </linearGradient>
                        </defs>
                        <circle cx="80" cy="80" r="57" stroke="url(#moonArcGrad)" stroke-width="1" stroke-dasharray="2 5"/>
                        <path d="M24 48 C13 69, 14 96, 29 116 C23 95, 24 69, 36 51 Z" fill="url(#moonArcGrad)" stroke="#f59e0b" stroke-width="0.8"/>
                        <path d="M136 112 C147 91, 146 64, 131 44 C137 65, 136 91, 124 109 Z" fill="#38bdf8" fill-opacity="0.65" stroke="#fde68a" stroke-width="0.8"/>
                        <!-- 4-point stars strictly outside circle -->
                        <path d="M80 3 L81.8 7.5 L86.3 9.3 L81.8 11.1 L80 15.6 L78.2 11.1 L73.7 9.3 L78.2 7.5 Z" fill="#fde68a"/>
                        <path d="M80 144.4 L81.8 148.9 L86.3 150.7 L81.8 152.5 L80 157 L78.2 152.5 L73.7 150.7 L78.2 148.9 Z" fill="#99f6e4"/>
                        <circle cx="132" cy="28" r="2.3" fill="#fb7185"/>
                        <circle cx="28" cy="132" r="2.3" fill="#2dd4bf"/>
                    </svg>

                    <!-- Frame 4: 'koiwave' - Vân Sóng Châu Sa (Vermilion-Red & Emerald-Teal Swirling Waves outside avatar) -->
                    <svg id="frame-koiwave" class="hidden absolute inset-0 w-full h-full z-20 pointer-events-none" viewBox="0 0 160 160" fill="none" aria-hidden="true">
                        <defs>
                            <linearGradient id="koiRedGrad" x1="15" y1="15" x2="145" y2="145" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#fb7185"/>
                                <stop offset="50%" stop-color="#dc2626"/>
                                <stop offset="100%" stop-color="#991b1b"/>
                            </linearGradient>
                            <linearGradient id="koiTealGrad" x1="145" y1="15" x2="15" y2="145" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#5eead4"/>
                                <stop offset="55%" stop-color="#0d9488"/>
                                <stop offset="100%" stop-color="#1d4ed8"/>
                            </linearGradient>
                        </defs>
                        <circle cx="80" cy="80" r="56.5" stroke="#f59e0b" stroke-width="1.1" stroke-opacity="0.8"/>
                        <path d="M92 14 C112 15, 130 25, 140 41 C129 33, 115 29, 102 31 C106 36, 103 43, 96 43 C91 43, 90 38, 93 34 C87 34, 83 29, 85 23 C86 18, 89 15, 92 14 Z" fill="url(#koiRedGrad)" stroke="#fde68a" stroke-width="0.85"/>
                        <path d="M68 146 C48 145, 30 135, 20 119 C31 127, 45 131, 58 129 C54 124, 57 117, 64 117 C69 117, 70 122, 67 126 C73 126, 77 131, 75 137 C74 142, 71 145, 68 146 Z" fill="url(#koiTealGrad)" stroke="#fde68a" stroke-width="0.85"/>
                    </svg>

                    <!-- Frame 5: 'astro' - Vòng Thiên Văn (Delicate Rotating Celestial Rings outside avatar) -->
                    <div id="frame-astro" class="hidden absolute inset-1.5 z-20 pointer-events-none">
                        <svg class="w-full h-full animate-spin-gentle" viewBox="0 0 148 148" fill="none" aria-hidden="true">
                            <circle cx="74" cy="74" r="68" stroke="#f59e0b" stroke-width="1" stroke-dasharray="3 4"/>
                            <circle cx="74" cy="74" r="63.5" stroke="#2dd4bf" stroke-width="1.2"/>
                            <circle cx="74" cy="6.5" r="2.8" fill="#fde68a" stroke="#d97706" stroke-width="0.8"/>
                            <circle cx="74" cy="141.5" r="2.8" fill="#ef4444" stroke="#fde68a" stroke-width="0.8"/>
                        </svg>
                        <svg class="absolute inset-2 w-[132px] h-[132px] animate-spin-reverse-gentle" viewBox="0 0 132 132" fill="none" aria-hidden="true">
                            <path d="M66 2 C101.3 2 130 30.7 130 66 C130 85 121.7 102 108.6 113.7" stroke="#38bdf8" stroke-width="1.2" stroke-linecap="round"/>
                            <path d="M66 130 C30.7 130 2 101.3 2 66 C2 47.4 10 30.6 22.8 19" stroke="#fcd34d" stroke-width="1.2" stroke-linecap="round"/>
                        </svg>
                    </div>

                    <!-- Frame 6: 'custom' - Uploaded or URL PNG Frame Overlay -->
                    <img id="frame-custom-img" src="" alt="Khung ảnh tùy chỉnh" class="hidden absolute inset-0 w-full h-full object-contain z-20 pointer-events-none">

                    <!-- Circular Avatar Image (Inner radius ~ 50 in 160 viewBox -> completely clear of outer frames) -->
                    <div class="relative z-10 w-[104px] h-[104px] sm:w-[110px] sm:h-[110px] rounded-full p-1 bg-gradient-to-b from-amber-200 via-white to-teal-300 dark:from-amber-300 dark:via-slate-800 dark:to-teal-500 shadow-lg overflow-hidden">
                        <img id="display-avatar" src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=400&q=80" onerror="this.src='https://placehold.co/320x320/0f766e/fef08a?text=TTV'" alt="Ảnh đại diện" class="w-full h-full object-cover rounded-full">
                    </div>
                </div>

                <!-- Quick Frame Selector Pills -->
                <div class="flex flex-wrap items-center justify-center gap-1.5 mb-3.5" aria-label="Chọn nhanh khung ảnh">
                    <button type="button" data-quick-frame="cloud" onclick="quickSelectFrame('cloud')" class="px-2.5 py-1 rounded-full text-[11px] font-medium border transition-all">Tường Vân</button>
                    <button type="button" data-quick-frame="lotus" onclick="quickSelectFrame('lotus')" class="px-2.5 py-1 rounded-full text-[11px] font-medium border transition-all">Đài Sen</button>
                    <button type="button" data-quick-frame="moonlace" onclick="quickSelectFrame('moonlace')" class="px-2.5 py-1 rounded-full text-[11px] font-medium border transition-all">Vành Trăng</button>
                    <button type="button" data-quick-frame="koiwave" onclick="quickSelectFrame('koiwave')" class="px-2.5 py-1 rounded-full text-[11px] font-medium border transition-all">Vân Sóng</button>
                    <button type="button" data-quick-frame="astro" onclick="quickSelectFrame('astro')" class="px-2.5 py-1 rounded-full text-[11px] font-medium border transition-all">Thiên Văn</button>
                    <button type="button" data-quick-frame="custom" onclick="quickSelectFrame('custom')" class="px-2.5 py-1 rounded-full text-[11px] font-medium border transition-all">Khung PNG</button>
                </div>

                <!-- Name & Bio -->
                <h1 id="display-name" class="font-artistic text-3xl sm:text-4xl font-bold tracking-wide text-slate-900 dark:text-amber-100 drop-shadow-sm">
                    Tạ Thị Vượng
                </h1>
                <p id="display-role" class="text-xs sm:text-sm font-medium tracking-wider uppercase text-teal-700 dark:text-teal-300 mt-0.5 mb-2.5">
                    Visual Storyteller • Lapis &amp; Silk Art
                </p>
                <p id="display-bio" class="text-xs sm:text-sm leading-relaxed text-slate-700 dark:text-slate-200/90 max-w-sm">
                    Chạm vào dòng chảy lưu ly, ánh trăng ngọc trai và những câu chuyện thị giác thanh tao giữa sắc đỏ son, ngọc bích và vàng kim.
                </p>

                <!-- Action Row: Share & QR Code -->
                <div class="flex items-center justify-center gap-2.5 mt-4 w-full">
                    <button type="button" onclick="shareProfile()" class="flex-1 py-2 px-3.5 rounded-2xl text-xs font-semibold border border-teal-500/35 dark:border-teal-300/30 bg-white/80 dark:bg-slate-900/75 text-teal-900 dark:text-cyan-100 hover:border-amber-400 flex items-center justify-center gap-1.5 shadow-sm transition-all">
                        <span>🔗</span>
                        <span>Chia sẻ</span>
                    </button>
                    <button type="button" onclick="openQrModal()" class="flex-1 py-2 px-3.5 rounded-2xl text-xs font-semibold border border-amber-400/45 bg-gradient-to-r from-amber-400/20 via-teal-400/15 to-rose-400/20 dark:from-amber-300/20 dark:via-teal-400/20 dark:to-rose-500/20 text-slate-900 dark:text-amber-100 hover:border-amber-400 flex items-center justify-center gap-1.5 shadow-sm transition-all">
                        <span>❖</span>
                        <span>Mã QR</span>
                    </button>
                </div>
            </section>

            <!-- Divider -->
            <div class="my-5 flex items-center gap-3">
                <div class="h-px flex-1 bg-gradient-to-r from-transparent via-teal-500/35 dark:via-amber-300/30 to-transparent"></div>
                <span class="text-[11px] font-semibold tracking-widest uppercase text-rose-700/80 dark:text-rose-300/85">Liên kết nổi bật</span>
                <div class="h-px flex-1 bg-gradient-to-r from-transparent via-teal-500/35 dark:via-amber-300/30 to-transparent"></div>
            </div>

            <!-- Dynamic Links List -->
            <section id="links-container" class="space-y-3" aria-label="Danh sách liên kết">
                <!-- Rendered by JavaScript -->
            </section>

            <!-- Footer -->
            <footer class="mt-6 pt-3 text-center text-[11px] text-slate-600/85 dark:text-slate-300/70">
                <span id="display-footer">Ethereal Fluid Fantasy • Lưu Ly &amp; Song Long</span>
            </footer>
        </main>
    </div>

    <!-- Toast Notification Banner (No alert() used anywhere) -->
    <div id="toast-banner" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300 px-4 py-2.5 rounded-full text-xs font-semibold shadow-lg border border-amber-300/60 bg-slate-900/95 text-amber-100 max-w-[90vw] text-center">
        Thông báo
    </div>

    <!-- QR Code Modal (Pure JS Canvas/SVG Generator - Zero External CDN) -->
    <div id="qr-modal" class="hidden fixed inset-0 z-50 bg-slate-950/65 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeQrModalOnBackdrop(event)">
        <div class="w-full max-w-xs rounded-3xl p-5 border border-amber-300/35 bg-white dark:bg-[#0c1d36] text-slate-900 dark:text-slate-100 shadow-2xl text-center">
            <div class="flex items-center justify-between mb-3">
                <span class="text-sm font-bold font-artistic text-lg text-teal-800 dark:text-amber-200">Mã QR Trang Cá Nhân</span>
                <button type="button" onclick="closeQrModal()" class="w-8 h-8 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-rose-500/20 flex items-center justify-center text-sm font-bold">✕</button>
            </div>
            <div class="p-3 rounded-2xl bg-gradient-to-br from-teal-50 via-white to-amber-50 dark:from-slate-900 dark:via-[#0f2442] dark:to-slate-900 border border-teal-500/25 flex items-center justify-center">
                <canvas id="qr-code-canvas" width="208" height="208" class="rounded-xl"></canvas>
            </div>
            <p id="qr-url-preview" class="mt-3 text-[11px] text-slate-500 dark:text-slate-400 break-all line-clamp-2"></p>
            <div class="mt-4 flex gap-2">
                <button type="button" onclick="downloadQrPng()" class="flex-1 py-2 px-3 rounded-xl text-xs font-semibold bg-gradient-to-r from-teal-600 to-sky-700 text-white hover:brightness-105">Tải ảnh QR</button>
                <button type="button" onclick="closeQrModal()" class="py-2 px-3 rounded-xl text-xs font-semibold border border-slate-300 dark:border-slate-700">Đóng</button>
            </div>
        </div>
    </div>

    <!-- Customize & Export HTML Modal -->
    <div id="editor-modal" class="hidden fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5 overflow-y-auto" onclick="closeEditorModalOnBackdrop(event)">
        <div class="w-full max-w-lg rounded-3xl p-4 sm:p-6 border border-amber-300/35 bg-white dark:bg-[#0a192f] text-slate-900 dark:text-slate-100 shadow-2xl my-auto max-h-[90vh] overflow-y-auto space-y-4">
            <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-800 pb-3">
                <div>
                    <h2 class="font-artistic text-2xl font-bold text-teal-800 dark:text-amber-200">Tùy Chỉnh Trang Cá Nhân</h2>
                    <p class="text-[11px] text-slate-500 dark:text-slate-400">Chỉnh sửa thông tin, khung ảnh, Song Long và xuất file HTML độc lập</p>
                </div>
                <button type="button" onclick="closeEditorModal()" class="w-8 h-8 rounded-full bg-slate-100 dark:bg-slate-800 hover:bg-rose-500/20 flex items-center justify-center font-bold text-sm">✕</button>
            </div>

            <!-- Basic Info -->
            <div class="space-y-3">
                <div>
                    <label class="block text-xs font-semibold mb-1">Tên hiển thị</label>
                    <input id="edit-name" type="text" class="w-full px-3 py-2 rounded-xl text-xs sm:text-sm border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-900/80 focus:outline-none focus:border-teal-500" placeholder="Nhập tên của bạn...">
                </div>
                <div>
                    <label class="block text-xs font-semibold mb-1">Danh hiệu / Chuyên mục</label>
                    <input id="edit-role" type="text" class="w-full px-3 py-2 rounded-xl text-xs sm:text-sm border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-900/80 focus:outline-none focus:border-teal-500" placeholder="Ví dụ: Creative Designer • Content Creator">
                </div>
                <div>
                    <label class="block text-xs font-semibold mb-1">Tiểu sử ngắn</label>
                    <textarea id="edit-bio" rows="2" class="w-full px-3 py-2 rounded-xl text-xs sm:text-sm border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-900/80 focus:outline-none focus:border-teal-500" placeholder="Viết vài dòng giới thiệu bản thân..."></textarea>
                </div>
            </div>

            <!-- Avatar Image Source (File or URL) -->
            <div class="p-3.5 rounded-2xl border border-teal-500/25 bg-teal-50/40 dark:bg-slate-900/60 space-y-2.5">
                <div class="text-xs font-bold text-teal-900 dark:text-teal-200">Ảnh đại diện</div>
                <div class="flex flex-wrap items-center gap-2">
                    <label class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-600 text-white hover:bg-teal-700 cursor-pointer transition-colors">
                        <span>Tải ảnh từ máy</span>
                        <input id="edit-avatar-file" type="file" accept="image/*" class="hidden" onchange="handleAvatarFileUpload(event)">
                    </label>
                    <span id="edit-avatar-status" class="text-[11px] text-slate-600 dark:text-slate-300 truncate max-w-[190px]">Đang dùng ảnh hiện tại</span>
                </div>
                <input id="edit-avatar-url" type="text" oninput="handleAvatarUrlInput(event)" class="w-full px-3 py-1.5 rounded-xl text-xs border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950 focus:outline-none focus:border-teal-500" placeholder="Hoặc dán URL ảnh đại diện (https://...)">
            </div>

            <!-- Avatar Frame Selection (5 Presets + Custom PNG/URL) -->
            <div class="p-3.5 rounded-2xl border border-amber-400/30 bg-amber-50/35 dark:bg-slate-900/60 space-y-2.5">
                <div class="text-xs font-bold text-amber-900 dark:text-amber-200">Khung viền ảnh đại diện (nằm gọn ngoài ảnh)</div>
                <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
                    <button type="button" data-editor-frame="cloud" onclick="selectEditorFrame('cloud')" class="p-2 rounded-xl border text-left transition-all">
                        <div class="text-xs font-bold">Tường Vân</div>
                        <div class="text-[10px] opacity-75">Vàng kim • Đỏ son • Ngọc</div>
                    </button>
                    <button type="button" data-editor-frame="lotus" onclick="selectEditorFrame('lotus')" class="p-2 rounded-xl border text-left transition-all">
                        <div class="text-xs font-bold">Đài Sen</div>
                        <div class="text-[10px] opacity-75">Cánh sen ngọc bích</div>
                    </button>
                    <button type="button" data-editor-frame="moonlace" onclick="selectEditorFrame('moonlace')" class="p-2 rounded-xl border text-left transition-all">
                        <div class="text-xs font-bold">Vành Trăng</div>
                        <div class="text-[10px] opacity-75">Trăng khuyết &amp; sao</div>
                    </button>
                    <button type="button" data-editor-frame="koiwave" onclick="selectEditorFrame('koiwave')" class="p-2 rounded-xl border text-left transition-all">
                        <div class="text-xs font-bold">Vân Sóng</div>
                        <div class="text-[10px] opacity-75">Sóng chu sa &amp; ngọc</div>
                    </button>
                    <button type="button" data-editor-frame="astro" onclick="selectEditorFrame('astro')" class="p-2 rounded-xl border text-left transition-all">
                        <div class="text-xs font-bold">Thiên Văn</div>
                        <div class="text-[10px] opacity-75">Vòng thiên văn xoay</div>
                    </button>
                    <button type="button" data-editor-frame="custom" onclick="selectEditorFrame('custom')" class="p-2 rounded-xl border text-left transition-all">
                        <div class="text-xs font-bold">Khung PNG</div>
                        <div class="text-[10px] opacity-75">Tải file hoặc URL</div>
                    </button>
                </div>

                <!-- Custom Frame Upload / URL Box -->
                <div id="custom-frame-controls" class="hidden pt-2 border-t border-amber-400/20 space-y-2">
                    <div class="flex flex-wrap items-center gap-2">
                        <label class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-amber-500 text-slate-950 hover:bg-amber-400 cursor-pointer transition-colors">
                            <span>Chọn file khung PNG</span>
                            <input id="edit-custom-frame-file" type="file" accept="image/*" class="hidden" onchange="handleCustomFrameFileUpload(event)">
                        </label>
                        <span id="custom-frame-status" class="text-[11px] text-slate-600 dark:text-slate-300">Chưa có khung tùy chỉnh</span>
                    </div>
                    <input id="edit-custom-frame-url" type="text" oninput="handleCustomFrameUrlInput(event)" class="w-full px-3 py-1.5 rounded-xl text-xs border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950 focus:outline-none focus:border-amber-500" placeholder="Hoặc nhập URL ảnh khung viền PNG (https://...)">
                </div>
            </div>

            <!-- Twin Dragon & Theme Preferences -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                <label class="flex items-center justify-between p-3 rounded-2xl border border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-900/50 cursor-pointer">
                    <span class="text-xs font-semibold">Hiển thị Song Long</span>
                    <input id="edit-dragon-enabled" type="checkbox" class="w-4 h-4 accent-teal-600 rounded">
                </label>
                <div class="flex items-center justify-between p-3 rounded-2xl border border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-900/50">
                    <span class="text-xs font-semibold">Sắc thái nền</span>
                    <select id="edit-theme-mode" class="text-xs font-semibold px-2.5 py-1 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950">
                        <option value="dark">Lưu Ly Đêm</option>
                        <option value="light">Sương Mai Băng Giá</option>
                    </select>
                </div>
            </div>

            <!-- Social & Action Links Manager -->
            <div class="space-y-2.5">
                <div class="flex items-center justify-between">
                    <label class="text-xs font-bold text-slate-800 dark:text-slate-200">Danh sách liên kết</label>
                    <button type="button" onclick="addEditorLinkRow()" class="px-2.5 py-1 rounded-xl text-xs font-semibold bg-rose-600/15 text-rose-700 dark:text-rose-300 border border-rose-500/30 hover:bg-rose-600/25">
                        + Thêm liên kết
                    </button>
                </div>
                <div id="editor-links-list" class="space-y-2 max-h-48 overflow-y-auto pr-1">
                    <!-- Dynamic link edit rows -->
                </div>
            </div>

            <!-- Save, Reset & Export Standalone HTML Buttons -->
            <div class="pt-3 border-t border-slate-200 dark:border-slate-800 flex flex-col sm:flex-row gap-2">
                <button type="button" onclick="saveEditorChanges()" class="flex-1 py-2.5 px-4 rounded-2xl text-xs font-bold bg-gradient-to-r from-teal-600 to-sky-700 text-white hover:brightness-105 shadow-sm">
                    Lưu thay đổi
                </button>
                <button type="button" onclick="exportStandaloneHtml()" class="flex-1 py-2.5 px-4 rounded-2xl text-xs font-bold bg-gradient-to-r from-amber-400 to-amber-500 text-slate-950 hover:brightness-105 shadow-sm">
                    Tải file profile.html
                </button>
                <button type="button" onclick="resetDefaultProfile()" class="py-2.5 px-3.5 rounded-2xl text-xs font-semibold border border-rose-500/35 text-rose-700 dark:text-rose-300 hover:bg-rose-500/10">
                    Mặc định
                </button>
            </div>
        </div>
    </div>

    <script>
        /**
         * Default Bio Link Profile State
         */
        const DEFAULT_PROFILE = {
            name: 'Tạ Thị Vượng',
            role: 'Visual Storyteller • Lapis & Silk Art',
            bio: 'Chạm vào dòng chảy lưu ly, ánh trăng ngọc trai và những câu chuyện thị giác thanh tao giữa sắc đỏ son, ngọc bích và vàng kim.',
            footer: 'Ethereal Fluid Fantasy • Lưu Ly & Song Long',
            avatar: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=400&q=80',
            avatarFrame: 'cloud',
            customFrameUrl: '',
            themeMode: 'dark',
            dragonEnabled: true,
            links: [
                { id: 'lnk-1', icon: '✦', title: 'Bộ Sưu Tập Lưu Ly & Sóng Lụa', subtitle: 'Khám phá tranh trừu tượng & concept art', url: 'https://example.com/gallery', accent: 'jade' },
                { id: 'lnk-2', icon: '❖', title: 'Instagram & Nhật Ký Hình Ảnh', subtitle: 'Cập nhật khung hình & cảm hứng mỗi ngày', url: 'https://instagram.com', accent: 'crimson' },
                { id: 'lnk-3', icon: '♫', title: 'Playlist Nhạc Hộp Nhạc & Ambient', subtitle: 'Giai điệu thư giãn khi ngắm dòng chảy', url: 'https://open.spotify.com', accent: 'gold' },
                { id: 'lnk-4', icon: '✉', title: 'Liên Hệ Hợp Tác & Commission', subtitle: 'Kết nối trực tiếp qua email cá nhân', url: 'mailto:hello@example.com', accent: 'cobalt' }
            ]
        };

        const STORAGE_KEY = 'ethereal_lapis_bio_profile_v2';
        let profileData = loadProfileData();
        let draftData = null;

        // Pointer & animation shared state
        const pointerState = {
            x: 0.5,
            y: 0.5,
            targetX: 0.5,
            targetY: 0.5,
            active: false,
            pulse: 0
        };

        // Web Audio Music Box state
        let audioCtx = null;
        let musicPlaying = false;
        let musicTimerId = null;
        let musicStepIndex = 0;

        /**
         * Safely clone an object
         */
        function deepClone(obj) {
            try {
                return JSON.parse(JSON.stringify(obj));
            } catch (err) {
                return Object.assign({}, DEFAULT_PROFILE);
            }
        }

        /**
         * Load saved profile from localStorage with fallback
         */
        function loadProfileData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return deepClone(DEFAULT_PROFILE);
                const parsed = JSON.parse(raw);
                return {
                    ...deepClone(DEFAULT_PROFILE),
                    ...parsed,
                    links: Array.isArray(parsed.links) && parsed.links.length > 0 ? parsed.links : deepClone(DEFAULT_PROFILE).links
                };
            } catch (err) {
                return deepClone(DEFAULT_PROFILE);
            }
        }

        /**
         * Persist profile to localStorage safely
         */
        function saveProfileData() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(profileData));
            } catch (err) {
                // Storage quota or restricted iframe environment
            }
        }

        /**
         * Show non-blocking toast message
         */
        let toastTimeout = null;
        function showToast(message) {
            try {
                const toast = document.getElementById('toast-banner');
                if (!toast) return;
                toast.textContent = message;
                toast.classList.remove('opacity-0', 'translate-y-3');
                toast.classList.add('opacity-100', 'translate-y-0');
                clearTimeout(toastTimeout);
                toastTimeout = setTimeout(() => {
                    toast.classList.remove('opacity-100', 'translate-y-0');
                    toast.classList.add('opacity-0', 'translate-y-3');
                }, 2600);
            } catch (err) {
                // Ignore toast DOM errors
            }
        }

        /**
         * Apply Dark (Lưu Ly Đêm) or Light (Sương Mai Băng Giá) mode
         */
        function applyThemeMode(mode) {
            try {
                const isDark = mode !== 'light';
                document.documentElement.classList.toggle('dark', isDark);
                const iconEl = document.getElementById('theme-icon');
                const labelEl = document.getElementById('theme-label');
                if (iconEl) iconEl.textContent = isDark ? '🌙' : '❄️';
                if (labelEl) labelEl.textContent = isDark ? 'Lưu Ly Đêm' : 'Sương Mai';
            } catch (err) {
                // Ignore theme errors
            }
        }

        function toggleThemeMode() {
            profileData.themeMode = profileData.themeMode === 'light' ? 'dark' : 'light';
            applyThemeMode(profileData.themeMode);
            saveProfileData();
            showToast(profileData.themeMode === 'dark' ? 'Đã chuyển sang Lưu Ly Đêm 🌙' : 'Đã chuyển sang Sương Mai Băng Giá ❄️');
        }

        /**
         * Toggle Twin Dragon Canvas animation
         */
        function toggleDragonEffect() {
            profileData.dragonEnabled = !profileData.dragonEnabled;
            updateDragonButtonUI();
            saveProfileData();
            showToast(profileData.dragonEnabled ? 'Đã bật hiệu ứng Song Long 🐉' : 'Đã tắt hiệu ứng Song Long');
        }

        function updateDragonButtonUI() {
            try {
                const btn = document.getElementById('btn-dragon-toggle');
                const label = document.getElementById('dragon-label');
                if (!btn || !label) return;
                if (profileData.dragonEnabled) {
                    label.textContent = 'Song Long: Bật';
                    btn.classList.add('ring-1', 'ring-amber-400/60');
                } else {
                    label.textContent = 'Song Long: Tắt';
                    btn.classList.remove('ring-1', 'ring-amber-400/60');
                }
            } catch (err) {
                // Ignore UI sync errors
            }
        }

        /**
         * Update Avatar Frame visibility (strictly outside avatar circle)
         */
        function renderAvatarFrame() {
            try {
                const frameId = profileData.avatarFrame || 'cloud';
                const frameMap = {
                    cloud: document.getElementById('frame-cloud'),
                    lotus: document.getElementById('frame-lotus'),
                    moonlace: document.getElementById('frame-moonlace'),
                    koiwave: document.getElementById('frame-koiwave'),
                    astro: document.getElementById('frame-astro'),
                    custom: document.getElementById('frame-custom-img')
                };

                Object.values(frameMap).forEach(el => {
                    if (el) el.classList.add('hidden');
                });

                if (frameId === 'custom' && profileData.customFrameUrl && frameMap.custom) {
                    frameMap.custom.src = profileData.customFrameUrl;
                    frameMap.custom.classList.remove('hidden');
                } else if (frameMap[frameId]) {
                    frameMap[frameId].classList.remove('hidden');
                } else if (frameMap.cloud) {
                    frameMap.cloud.classList.remove('hidden');
                }

                // Highlight active quick switcher pill
                document.querySelectorAll('[data-quick-frame]').forEach(btn => {
                    const key = btn.getAttribute('data-quick-frame');
                    if (key === frameId) {
                        btn.className = 'px-2.5 py-1 rounded-full text-[11px] font-semibold border border-amber-400 bg-gradient-to-r from-teal-600 to-sky-700 text-white shadow-sm transition-all';
                    } else {
                        btn.className = 'px-2.5 py-1 rounded-full text-[11px] font-medium border border-teal-500/25 dark:border-sky-300/20 bg-white/65 dark:bg-slate-900/65 text-slate-700 dark:text-cyan-100 hover:border-amber-400 transition-all';
                    }
                });
            } catch (err) {
                // Ignore frame render errors
            }
        }

        function quickSelectFrame(frameName) {
            if (frameName === 'custom' && !profileData.customFrameUrl) {
                openEditorModal();
                selectEditorFrame('custom');
                showToast('Hãy chọn file khung PNG hoặc dán URL khung trong mục Tùy chỉnh');
                return;
            }
            profileData.avatarFrame = frameName;
            saveProfileData();
            renderAvatarFrame();
            showToast('Đã đổi khung viền ảnh đại diện ✨');
        }

        /**
         * Render profile text, avatar and links
         */
        function renderProfile() {
            try {
                applyThemeMode(profileData.themeMode);
                updateDragonButtonUI();

                const nameEl = document.getElementById('display-name');
                const roleEl = document.getElementById('display-role');
                const bioEl = document.getElementById('display-bio');
                const footerEl = document.getElementById('display-footer');
                const avatarEl = document.getElementById('display-avatar');

                if (nameEl) nameEl.textContent = profileData.name || DEFAULT_PROFILE.name;
                if (roleEl) roleEl.textContent = profileData.role || '';
                if (bioEl) bioEl.textContent = profileData.bio || '';
                if (footerEl) footerEl.textContent = profileData.footer || DEFAULT_PROFILE.footer;
                if (avatarEl && profileData.avatar) {
                    avatarEl.src = profileData.avatar;
                }

                renderAvatarFrame();
                renderLinksList();
            } catch (err) {
                // Keep page usable even on partial render failure
            }
        }

        function getAccentClasses(accent) {
            switch (accent) {
                case 'crimson':
                    return 'border-rose-500/30 dark:border-rose-400/25 hover:border-rose-500/70 bg-gradient-to-r from-white/80 via-rose-50/50 to-white/75 dark:from-slate-900/80 dark:via-rose-950/35 dark:to-slate-900/75';
                case 'gold':
                    return 'border-amber-400/40 dark:border-amber-300/30 hover:border-amber-400 bg-gradient-to-r from-white/80 via-amber-50/55 to-white/75 dark:from-slate-900/80 dark:via-amber-950/30 dark:to-slate-900/75';
                case 'cobalt':
                    return 'border-blue-500/30 dark:border-sky-400/25 hover:border-sky-400 bg-gradient-to-r from-white/80 via-sky-50/55 to-white/75 dark:from-slate-900/80 dark:via-sky-950/35 dark:to-slate-900/75';
                default:
                    return 'border-teal-500/30 dark:border-teal-400/25 hover:border-teal-400 bg-gradient-to-r from-white/80 via-teal-50/50 to-white/75 dark:from-slate-900/80 dark:via-teal-950/35 dark:to-slate-900/75';
            }
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = String(text || '');
            return div.innerHTML;
        }

        function renderLinksList() {
            const container = document.getElementById('links-container');
            if (!container) return;
            container.innerHTML = '';

            const links = Array.isArray(profileData.links) ? profileData.links : [];
            links.forEach(item => {
                const safeUrl = sanitizeUrl(item.url);
                const anchor = document.createElement('a');
                anchor.href = safeUrl;
                if (!safeUrl.startsWith('mailto:') && !safeUrl.startsWith('tel:')) {
                    anchor.target = '_blank';
                    anchor.rel = 'noopener noreferrer';
                }
                anchor.className = `link-pill w-full p-3.5 rounded-2xl border flex items-center justify-between gap-3 shadow-sm ${getAccentClasses(item.accent)}`;
                anchor.innerHTML = `
                    <div class="flex items-center gap-3 min-w-0">
                        <span class="w-10 h-10 rounded-xl flex items-center justify-center text-base font-bold shrink-0 bg-teal-500/15 dark:bg-amber-300/15 text-teal-800 dark:text-amber-200 border border-amber-400/25">
                            ${escapeHtml(item.icon || '✦')}
                        </span>
                        <div class="min-w-0 text-left">
                            <div class="text-sm font-semibold text-slate-900 dark:text-slate-100 truncate">${escapeHtml(item.title || 'Liên kết')}</div>
                            <div class="text-[11px] text-slate-600 dark:text-slate-300/80 truncate">${escapeHtml(item.subtitle || safeUrl)}</div>
                        </div>
                    </div>
                    <span class="text-xs font-semibold text-teal-700 dark:text-amber-300 shrink-0">↗</span>
                `;
                container.appendChild(anchor);
            });
        }

        function sanitizeUrl(url) {
            const trimmed = String(url || '').trim();
            if (!trimmed) return 'https://example.com';
            if (/^(https?:\/\/|mailto:|tel:|#)/i.test(trimmed)) return trimmed;
            if (trimmed.startsWith('data:image/')) return trimmed;
            return 'https://' + trimmed;
        }

        /**
         * Share Profile (Web Share API + Clipboard fallback)
         */
        async function shareProfile() {
            const shareUrl = window.location.href;
            const shareTitle = `${profileData.name} — Bio Link`;
            const shareText = profileData.bio || shareTitle;

            try {
                if (navigator.share && window.location.protocol.startsWith('http')) {
                    await navigator.share({ title: shareTitle, text: shareText, url: shareUrl });
                    showToast('Đã chia sẻ trang cá nhân ✨');
                    return;
                }
            } catch (err) {
                if (err && err.name === 'AbortError') return;
            }

            copyToClipboard(shareUrl);
        }

        function copyToClipboard(text) {
            try {
                if (navigator.clipboard && navigator.clipboard.writeText) {
                    navigator.clipboard.writeText(text).then(() => {
                        showToast('Đã sao chép liên kết trang cá nhân ✓');
                    }).catch(() => {
                        fallbackExecCopy(text);
                    });
                } else {
                    fallbackExecCopy(text);
                }
            } catch (err) {
                fallbackExecCopy(text);
            }
        }

        function fallbackExecCopy(text) {
            try {
                const input = document.createElement('input');
                input.value = text;
                document.body.appendChild(input);
                input.select();
                document.execCommand('copy');
                document.body.removeChild(input);
                showToast('Đã sao chép liên kết trang cá nhân ✓');
            } catch (err) {
                showToast('Không thể tự động sao chép, hãy copy từ thanh địa chỉ');
            }
        }

        /**
         * Pure JavaScript Deterministic Matrix QR-Style Code Renderer on Canvas (Zero external libraries)
         */
        function openQrModal() {
            try {
                const modal = document.getElementById('qr-modal');
                const preview = document.getElementById('qr-url-preview');
                const url = window.location.href || `https://profile.local/${encodeURIComponent(profileData.name)}`;
                if (preview) preview.textContent = url;
                drawDeterministicMatrixQr('qr-code-canvas', url);
                if (modal) modal.classList.remove('hidden');
            } catch (err) {
                showToast('Không thể mở mã QR lúc này');
            }
        }

        function closeQrModal() {
            const modal = document.getElementById('qr-modal');
            if (modal) modal.classList.add('hidden');
        }

        function closeQrModalOnBackdrop(e) {
            if (e.target && e.target.id === 'qr-modal') closeQrModal();
        }

        function drawDeterministicMatrixQr(canvasId, text) {
            const canvas = document.getElementById(canvasId);
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            if (!ctx) return;

            const size = canvas.width;
            const cells = 25;
            const pad = 16;
            const cellSize = (size - pad * 2) / cells;

            // Background
            ctx.clearRect(0, 0, size, size);
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, size, size);

            // Build boolean matrix
            const grid = Array.from({ length: cells }, () => Array(cells).fill(false));

            function drawFinder(r0, c0) {
                for (let r = -1; r <= 7; r++) {
                    for (let c = -1; c <= 7; c++) {
                        const rr = r0 + r;
                        const cc = c0 + c;
                        if (rr < 0 || rr >= cells || cc < 0 || cc >= cells) continue;
                        const onBorder = r === 0 || r === 6 || c === 0 || c === 6;
                        const inCenter = r >= 2 && r <= 4 && c >= 2 && c <= 4;
                        grid[rr][cc] = onBorder || inCenter;
                    }
                }
            }

            drawFinder(0, 0);
            drawFinder(0, cells - 7);
            drawFinder(cells - 7, 0);

            // Timing patterns
            for (let i = 8; i < cells - 8; i++) {
                grid[6][i] = i % 2 === 0;
                grid[i][6] = i % 2 === 0;
            }

            // Hash input string into deterministic bit stream
            let seed = 2166136261;
            const str = String(text || 'bio-link');
            for (let i = 0; i < str.length; i++) {
                seed ^= str.charCodeAt(i);
                seed = Math.imul(seed, 16777619);
            }

            let bitIndex = 0;
            for (let r = 0; r < cells; r++) {
                for (let c = 0; c < cells; c++) {
                    const inTopLeft = r < 8 && c < 8;
                    const inTopRight = r < 8 && c >= cells - 8;
                    const inBottomLeft = r >= cells - 8 && c < 8;
                    const onTiming = r === 6 || c === 6;
                    if (inTopLeft || inTopRight || inBottomLeft || onTiming) continue;

                    seed ^= (r * 131 + c * 977 + bitIndex * 17);
                    seed = Math.imul(seed, 1664525) + 1013904223;
                    grid[r][c] = ((seed >>> 24) & 1) === 1;
                    bitIndex++;
                }
            }

            // Paint cells with Lapis Teal, Crimson & Gold accents
            for (let r = 0; r < cells; r++) {
                for (let c = 0; c < cells; c++) {
                    if (!grid[r][c]) continue;
                    const x = pad + c * cellSize;
                    const y = pad + r * cellSize;

                    const isFinderCorner = (r < 7 && c < 7) || (r < 7 && c >= cells - 7) || (r >= cells - 7 && c < 7);
                    if (isFinderCorner) {
                        ctx.fillStyle = '#0f766e';
                    } else if ((r + c) % 11 === 0) {
                        ctx.fillStyle = '#dc2626';
                    } else {
                        ctx.fillStyle = '#0c192c';
                    }

                    ctx.beginPath();
                    ctx.roundRect(x + 0.6, y + 0.6, Math.max(1, cellSize - 1.2), Math.max(1, cellSize - 1.2), 2);
                    ctx.fill();
                }
            }

            // Center emblem badge
            const center = size / 2;
            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.arc(center, center, cellSize * 2.1, 0, Math.PI * 2);
            ctx.fill();
            ctx.strokeStyle = '#d97706';
            ctx.lineWidth = 2;
            ctx.stroke();

            ctx.fillStyle = '#0f766e';
            ctx.font = 'bold 12px Inter, sans-serif';
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.fillText('✦', center, center + 0.5);
        }

        function downloadQrPng() {
            try {
                const canvas = document.getElementById('qr-code-canvas');
                if (!canvas) return;
                const link = document.createElement('a');
                link.download = 'qr-profile.png';
                link.href = canvas.toDataURL('image/png');
                link.click();
                showToast('Đã tải ảnh mã QR ✓');
            } catch (err) {
                showToast('Không thể tải ảnh QR trong trình duyệt này');
            }
        }

        /**
         * Editor Modal Controls
         */
        function openEditorModal() {
            try {
                draftData = deepClone(profileData);
                document.getElementById('edit-name').value = draftData.name || '';
                document.getElementById('edit-role').value = draftData.role || '';
                document.getElementById('edit-bio').value = draftData.bio || '';
                document.getElementById('edit-avatar-url').value = draftData.avatar && !draftData.avatar.startsWith('data:') ? draftData.avatar : '';
                document.getElementById('edit-avatar-status').textContent = draftData.avatar && draftData.avatar.startsWith('data:') ? 'Đã chọn ảnh từ máy ✓' : 'Đang dùng URL / ảnh hiện tại';
                document.getElementById('edit-custom-frame-url').value = draftData.customFrameUrl && !draftData.customFrameUrl.startsWith('data:') ? draftData.customFrameUrl : '';
                document.getElementById('edit-dragon-enabled').checked = Boolean(draftData.dragonEnabled);
                document.getElementById('edit-theme-mode').value = draftData.themeMode || 'dark';

                syncEditorFrameButtons();
                renderEditorLinks();

                const modal = document.getElementById('editor-modal');
                if (modal) modal.classList.remove('hidden');
            } catch (err) {
                showToast('Không thể mở trình chỉnh sửa');
            }
        }

        function closeEditorModal() {
            const modal = document.getElementById('editor-modal');
            if (modal) modal.classList.add('hidden');
        }

        function closeEditorModalOnBackdrop(e) {
            if (e.target && e.target.id === 'editor-modal') closeEditorModal();
        }

        function selectEditorFrame(frameKey) {
            if (!draftData) return;
            draftData.avatarFrame = frameKey;
            syncEditorFrameButtons();
        }

        function syncEditorFrameButtons() {
            if (!draftData) return;
            const current = draftData.avatarFrame || 'cloud';
            document.querySelectorAll('[data-editor-frame]').forEach(btn => {
                const key = btn.getAttribute('data-editor-frame');
                if (key === current) {
                    btn.className = 'p-2 rounded-xl border-2 border-amber-400 bg-teal-500/15 dark:bg-amber-400/15 text-left transition-all';
                } else {
                    btn.className = 'p-2 rounded-xl border border-slate-200 dark:border-slate-700 opacity-75 hover:opacity-100 text-left transition-all';
                }
            });

            const customBox = document.getElementById('custom-frame-controls');
            const statusEl = document.getElementById('custom-frame-status');
            if (customBox) {
                customBox.classList.toggle('hidden', current !== 'custom');
            }
            if (statusEl) {
                statusEl.textContent = draftData.customFrameUrl ? 'Đã thiết lập khung tùy chỉnh ✓' : 'Chưa có khung tùy chỉnh';
            }
        }

        function handleAvatarFileUpload(event) {
            const file = event.target && event.target.files && event.target.files[0];
            if (!file || !draftData) return;
            const reader = new FileReader();
            reader.onload = () => {
                draftData.avatar = String(reader.result || '');
                document.getElementById('edit-avatar-status').textContent = `Đã tải: ${file.name}`;
                showToast('Đã tải ảnh đại diện mới ✓');
            };
            reader.readAsDataURL(file);
        }

        function handleAvatarUrlInput(event) {
            if (!draftData) return;
            const val = String(event.target.value || '').trim();
            if (val) {
                draftData.avatar = val;
                document.getElementById('edit-avatar-status').textContent = 'Đang dùng liên kết URL';
            }
        }

        function handleCustomFrameFileUpload(event) {
            const file = event.target && event.target.files && event.target.files[0];
            if (!file || !draftData) return;
            const reader = new FileReader();
            reader.onload = () => {
                draftData.customFrameUrl = String(reader.result || '');
                draftData.avatarFrame = 'custom';
                syncEditorFrameButtons();
                showToast('Đã tải khung ảnh PNG tùy chỉnh ✓');
            };
            reader.readAsDataURL(file);
        }

        function handleCustomFrameUrlInput(event) {
            if (!draftData) return;
            const val = String(event.target.value || '').trim();
            draftData.customFrameUrl = val;
            if (val) {
                draftData.avatarFrame = 'custom';
            }
            syncEditorFrameButtons();
        }

        function renderEditorLinks() {
            const listEl = document.getElementById('editor-links-list');
            if (!listEl || !draftData) return;
            listEl.innerHTML = '';

            draftData.links.forEach((lnk, idx) => {
                const row = document.createElement('div');
                row.className = 'p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-slate-50/80 dark:bg-slate-900/70 space-y-2';
                row.innerHTML = `
                    <div class="flex items-center gap-2">
                        <input type="text" value="${escapeHtml(lnk.icon || '✦')}" onchange="updateDraftLink(${idx}, 'icon', this.value)" class="w-11 px-2 py-1 rounded-lg text-xs text-center border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" placeholder="Icon">
                        <input type="text" value="${escapeHtml(lnk.title || '')}" onchange="updateDraftLink(${idx}, 'title', this.value)" class="flex-1 px-2.5 py-1 rounded-lg text-xs border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" placeholder="Tiêu đề liên kết">
                        <select onchange="updateDraftLink(${idx}, 'accent', this.value)" class="px-2 py-1 rounded-lg text-[11px] border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950">
                            <option value="jade" ${lnk.accent === 'jade' ? 'selected' : ''}>Ngọc</option>
                            <option value="crimson" ${lnk.accent === 'crimson' ? 'selected' : ''}>Đỏ Son</option>
                            <option value="gold" ${lnk.accent === 'gold' ? 'selected' : ''}>Vàng Kim</option>
                            <option value="cobalt" ${lnk.accent === 'cobalt' ? 'selected' : ''}>Coban</option>
                        </select>
                        <button type="button" onclick="removeDraftLink(${idx})" class="px-2 py-1 rounded-lg text-xs font-bold text-rose-600 hover:bg-rose-500/15" title="Xóa liên kết">✕</button>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <input type="text" value="${escapeHtml(lnk.subtitle || '')}" onchange="updateDraftLink(${idx}, 'subtitle', this.value)" class="px-2.5 py-1 rounded-lg text-[11px] border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" placeholder="Mô tả ngắn">
                        <input type="text" value="${escapeHtml(lnk.url || '')}" onchange="updateDraftLink(${idx}, 'url', this.value)" class="px-2.5 py-1 rounded-lg text-[11px] border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" placeholder="https://...">
                    </div>
                `;
                listEl.appendChild(row);
            });
        }

        function updateDraftLink(index, field, value) {
            if (!draftData || !draftData.links[index]) return;
            draftData.links[index][field] = value;
        }

        function addEditorLinkRow() {
            if (!draftData) return;
            draftData.links.push({
                id: 'lnk-' + Date.now(),
                icon: '❖',
                title: 'Liên kết mới',
                subtitle: 'Mô tả ngắn cho liên kết',
                url: 'https://example.com',
                accent: 'jade'
            });
            renderEditorLinks();
        }

        function removeDraftLink(index) {
            if (!draftData) return;
            if (draftData.links.length <= 1) {
                showToast('Cần giữ lại ít nhất 1 liên kết');
                return;
            }
            draftData.links.splice(index, 1);
            renderEditorLinks();
        }

        function collectDraftFromInputs() {
            if (!draftData) return deepClone(profileData);
            draftData.name = document.getElementById('edit-name').value.trim() || DEFAULT_PROFILE.name;
            draftData.role = document.getElementById('edit-role').value.trim();
            draftData.bio = document.getElementById('edit-bio').value.trim();
            const avatarUrl = document.getElementById('edit-avatar-url').value.trim();
            if (avatarUrl) draftData.avatar = avatarUrl;
            const customFrameUrl = document.getElementById('edit-custom-frame-url').value.trim();
            if (customFrameUrl) draftData.customFrameUrl = customFrameUrl;
            draftData.dragonEnabled = Boolean(document.getElementById('edit-dragon-enabled').checked);
            draftData.themeMode = document.getElementById('edit-theme-mode').value || 'dark';
            return deepClone(draftData);
        }

        function saveEditorChanges() {
            profileData = collectDraftFromInputs();
            saveProfileData();
            renderProfile();
            closeEditorModal();
            showToast('Đã lưu thay đổi trang cá nhân ✓');
        }

        function resetDefaultProfile() {
            profileData = deepClone(DEFAULT_PROFILE);
            saveProfileData();
            renderProfile();
            closeEditorModal();
            showToast('Đã khôi phục cấu hình mặc định');
        }

        /**
         * Export Standalone profile.html embedding current profileData
         */
        function exportStandaloneHtml() {
            try {
                const updated = collectDraftFromInputs();
                profileData = updated;
                saveProfileData();
                renderProfile();

                const serialized = JSON.stringify(updated).replace(/<\/script>/gi, '<\\/script>');
                let htmlSource = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
                htmlSource = htmlSource.replace(
                    /const DEFAULT_PROFILE = \{[\s\S]*?\n        \};/,
                    `const DEFAULT_PROFILE = ${serialized};`
                );

                const blob = new Blob([htmlSource], { type: 'text/html;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const link = document.createElement('a');
                link.href = url;
                link.download = 'profile.html';
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                setTimeout(() => URL.revokeObjectURL(url), 1000);
                showToast('Đã xuất file profile.html độc lập ✓');
            } catch (err) {
                showToast('Không thể xuất file HTML lúc này');
            }
        }

        /**
         * Gentle Web Audio Music Box (safe after user interaction)
         */
        const MUSIC_BOX_NOTES = [523.25, 659.25, 783.99, 987.77, 880.0, 783.99, 659.25, 587.33];

        function toggleMusicBox() {
            try {
                if (musicPlaying) {
                    stopMusicBox();
                    showToast('Đã tắt giai điệu hộp nhạc');
                } else {
                    startMusicBox();
                    showToast('Đang phát giai điệu hộp nhạc sóng nước ♪');
                }
            } catch (err) {
                showToast('Trình duyệt chặn phát âm thanh, hãy thử chạm lại');
            }
        }

        function startMusicBox() {
            const AudioContextClass = window.AudioContext || window.webkitAudioContext;
            if (!AudioContextClass) return;
            if (!audioCtx) {
                audioCtx = new AudioContextClass();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }

            musicPlaying = true;
            updateMusicButtonUI();

            clearInterval(musicTimerId);
            playChimeNote(MUSIC_BOX_NOTES[musicStepIndex % MUSIC_BOX_NOTES.length]);
            musicStepIndex++;

            musicTimerId = setInterval(() => {
                if (!musicPlaying) return;
                playChimeNote(MUSIC_BOX_NOTES[musicStepIndex % MUSIC_BOX_NOTES.length]);
                musicStepIndex++;
            }, 680);
        }

        function stopMusicBox() {
            musicPlaying = false;
            clearInterval(musicTimerId);
            musicTimerId = null;
            updateMusicButtonUI();
        }

        function playChimeNote(freq) {
            if (!audioCtx || audioCtx.state !== 'running') return;
            try {
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();

                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, now);

                gain.gain.setValueAtTime(0.0001, now);
                gain.gain.exponentialRampToValueAtTime(0.035, now + 0.03);
                gain.gain.exponentialRampToValueAtTime(0.0001, now + 1.15);

                osc.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start(now);
                osc.stop(now + 1.2);
            } catch (err) {
                // Ignore audio node errors
            }
        }

        function updateMusicButtonUI() {
            const indicator = document.getElementById('music-indicator');
            const label = document.getElementById('music-label');
            if (indicator) {
                indicator.className = musicPlaying
                    ? 'w-2 h-2 rounded-full bg-teal-400 animate-ping'
                    : 'w-2 h-2 rounded-full bg-slate-400';
            }
            if (label) {
                label.textContent = musicPlaying ? 'Đang phát' : 'Hộp nhạc';
            }
        }

        /**
         * Full-Screen Canvas:
         * 1. Ethereal Fluid Silk Swirls & Crimson / Jade-Cobalt Scrolls
         * 2. Twin Dragons (White Pearl Dragon & Dark Lapis-Gold Dragon) wrapped in try/catch
         * 3. Floating 4-point Stars & Pearl Motes
         */
        function initFluidDragonCanvas() {
            const canvas = document.getElementById('fluid-art-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            if (!ctx) return;

            let width = 0;
            let height = 0;
            let dpr = 1;

            function resizeCanvas() {
                try {
                    dpr = Math.min(window.devicePixelRatio || 1, 2);
                    width = window.innerWidth || document.documentElement.clientWidth || 390;
                    height = window.innerHeight || document.documentElement.clientHeight || 844;
                    canvas.width = Math.floor(width * dpr);
                    canvas.height = Math.floor(height * dpr);
                    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                } catch (err) {
                    // Ignore resize errors
                }
            }

            resizeCanvas();
            window.addEventListener('resize', resizeCanvas);

            // Pointer listeners for gentle parallax & ripple impulse
            function updatePointer(clientX, clientY) {
                if (!width || !height) return;
                pointerState.targetX = Math.max(0, Math.min(1, clientX / width));
                pointerState.targetY = Math.max(0, Math.min(1, clientY / height));
                pointerState.active = true;
            }

            window.addEventListener('mousemove', e => updatePointer(e.clientX, e.clientY), { passive: true });
            window.addEventListener('touchmove', e => {
                if (e.touches && e.touches[0]) {
                    updatePointer(e.touches[0].clientX, e.touches[0].clientY);
                    pointerState.pulse = 1;
                }
            }, { passive: true });
            window.addEventListener('touchstart', e => {
                if (e.touches && e.touches[0]) {
                    updatePointer(e.touches[0].clientX, e.touches[0].clientY);
                    pointerState.pulse = 1;
                }
            }, { passive: true });

            // Ambient stars & pearls
            const motes = Array.from({ length: 28 }, (_, idx) => ({
                xRatio: (idx * 0.173 + 0.09) % 1,
                yRatio: (idx * 0.291 + 0.13) % 1,
                size: idx % 3 === 0 ? 4.2 : 2.2,
                speed: 0.22 + (idx % 5) * 0.08,
                phase: idx * 0.7,
                isStar: idx % 2 === 0,
                tint: idx % 4
            }));

            function drawFourPointStar(cx, cy, r, color, alpha) {
                ctx.save();
                ctx.globalAlpha = Math.max(0, Math.min(1, alpha));
                ctx.fillStyle = color;
                ctx.beginPath();
                const inner = r * 0.26;
                for (let i = 0; i < 8; i++) {
                    const rad = i % 2 === 0 ? r : inner;
                    const ang = (i * Math.PI) / 4;
                    const px = cx + Math.cos(ang) * rad;
                    const py = cy + Math.sin(ang) * rad;
                    if (i === 0) ctx.moveTo(px, py);
                    else ctx.lineTo(px, py);
                }
                ctx.closePath();
                ctx.fill();
                ctx.restore();
            }

            function drawSilkSwirls(time, isDark, pxOffset, pyOffset) {
                try {
                    // Base background gradient
                    const bgGrad = ctx.createLinearGradient(0, 0, width * 0.85, height);
                    if (isDark) {
                        bgGrad.addColorStop(0, '#0c192c');
                        bgGrad.addColorStop(0.45, '#0f2c46');
                        bgGrad.addColorStop(0.78, '#123b52');
                        bgGrad.addColorStop(1, '#081322');
                    } else {
                        bgGrad.addColorStop(0, '#eefcf9');
                        bgGrad.addColorStop(0.48, '#e0f7fa');
                        bgGrad.addColorStop(0.82, '#e8f1ff');
                        bgGrad.addColorStop(1, '#f4f9ff');
                    }
                    ctx.fillStyle = bgGrad;
                    ctx.fillRect(0, 0, width, height);

                    // Swirling Silk Bands with Gold Trim (#fcd34d)
                    const bands = [
                        { colorStart: isDark ? 'rgba(56,189,248,0.22)' : 'rgba(56,189,248,0.24)', colorEnd: isDark ? 'rgba(136,216,192,0.08)' : 'rgba(136,216,192,0.12)', amp: 68, freq: 0.0042, yBase: height * 0.24, thick: 85, phase: 0.4 },
                        { colorStart: isDark ? 'rgba(136,216,192,0.20)' : 'rgba(45,212,191,0.20)', colorEnd: isDark ? 'rgba(165,243,252,0.06)' : 'rgba(165,243,252,0.10)', amp: 82, freq: 0.0036, yBase: height * 0.52, thick: 96, phase: 1.9 },
                        { colorStart: isDark ? 'rgba(239,68,68,0.14)' : 'rgba(225,29,72,0.11)', colorEnd: isDark ? 'rgba(37,99,235,0.14)' : 'rgba(37,99,235,0.12)', amp: 58, freq: 0.0048, yBase: height * 0.78, thick: 74, phase: 3.3 }
                    ];

                    bands.forEach((b, idx) => {
                        ctx.save();
                        const grad = ctx.createLinearGradient(0, b.yBase - b.thick, width, b.yBase + b.thick);
                        grad.addColorStop(0, b.colorStart);
                        grad.addColorStop(1, b.colorEnd);
                        ctx.fillStyle = grad;

                        ctx.beginPath();
                        const step = 18;
                        for (let x = -40; x <= width + 40; x += step) {
                            const wave = Math.sin(x * b.freq + time * 0.65 + b.phase + pxOffset * 0.015) * b.amp
                                       + Math.cos(x * b.freq * 0.5 - time * 0.4) * (b.amp * 0.35);
                            const y = b.yBase + wave + pyOffset * (idx % 2 === 0 ? 0.12 : -0.1);
                            if (x === -40) ctx.moveTo(x, y);
                            else ctx.lineTo(x, y);
                        }
                        for (let x = width + 40; x >= -40; x -= step) {
                            const wave = Math.sin(x * b.freq + time * 0.65 + b.phase + pxOffset * 0.015) * b.amp
                                       + Math.cos(x * b.freq * 0.5 - time * 0.4) * (b.amp * 0.35);
                            const y = b.yBase + wave + b.thick + pyOffset * (idx % 2 === 0 ? 0.12 : -0.1);
                            ctx.lineTo(x, y);
                        }
                        ctx.closePath();
                        ctx.fill();

                        // Delicate gold silk edge highlight
                        ctx.strokeStyle = isDark ? 'rgba(252, 211, 77, 0.24)' : 'rgba(217, 119, 6, 0.22)';
                        ctx.lineWidth = 1.1;
                        ctx.stroke();
                        ctx.restore();
                    });

                    // Subtle Crimson & Jade-Cobalt Cloud Scroll Motifs on background
                    const motifX = width * 0.5 + pxOffset * 0.25;
                    const motifY = height * 0.34 + pyOffset * 0.25;
                    ctx.save();
                    ctx.translate(motifX, motifY);
                    ctx.rotate(Math.sin(time * 0.25) * 0.06);
                    ctx.strokeStyle = isDark ? 'rgba(239, 68, 68, 0.24)' : 'rgba(220, 38, 38, 0.20)';
                    ctx.lineWidth = 1.4;
                    ctx.beginPath();
                    ctx.arc(0, 0, Math.min(width, height) * 0.26, -0.6, 1.3);
                    ctx.stroke();

                    ctx.strokeStyle = isDark ? 'rgba(45, 212, 191, 0.28)' : 'rgba(13, 148, 136, 0.24)';
                    ctx.beginPath();
                    ctx.arc(0, 0, Math.min(width, height) * 0.30, 1.9, 3.8);
                    ctx.stroke();
                    ctx.restore();
                } catch (err) {
                    // Fallback solid fill if gradient fails
                    ctx.fillStyle = isDark ? '#0c192c' : '#eefcf9';
                    ctx.fillRect(0, 0, width, height);
                }
            }

            /**
             * Draw an Oriental Dragon along a smooth spine curve
             * Wrapped safely in try/catch
             */
            function drawOrientalDragon(opts) {
                try {
                    const {
                        time,
                        cx,
                        cy,
                        radiusX,
                        radiusY,
                        phaseOffset,
                        isWhitePearl,
                        isDarkTheme
                    } = opts;

                    const spineCount = 34;
                    const points = [];

                    for (let i = 0; i < spineCount; i++) {
                        const t = i / (spineCount - 1);
                        const angle = time * 0.52 + phaseOffset - t * 2.35;
                        const sway = Math.sin(time * 1.4 + phaseOffset - t * 5.2) * (12 + t * 14);
                        const px = cx + Math.cos(angle) * radiusX + sway;
                        const py = cy + Math.sin(angle * 1.25) * radiusY + Math.cos(time * 1.1 - t * 4.0) * 10;
                        points.push({ x: px, y: py, t, angle });
                    }

                    if (points.length < 3) return;

                    // 1. Flowing Tail Plume at last point
                    const tail = points[points.length - 1];
                    const prevTail = points[points.length - 2];
                    const tailAng = Math.atan2(tail.y - prevTail.y, tail.x - prevTail.x);

                    ctx.save();
                    ctx.translate(tail.x, tail.y);
                    ctx.rotate(tailAng);
                    ctx.fillStyle = isWhitePearl
                        ? 'rgba(248, 250, 252, 0.72)'
                        : (isDarkTheme ? 'rgba(30, 58, 95, 0.78)' : 'rgba(15, 118, 110, 0.65)');
                    ctx.strokeStyle = isWhitePearl ? 'rgba(253, 230, 138, 0.8)' : 'rgba(252, 211, 77, 0.85)';
                    ctx.lineWidth = 1.1;
                    for (let f = -1; f <= 1; f++) {
                        const waveF = Math.sin(time * 4 + f) * 4;
                        ctx.beginPath();
                        ctx.moveTo(0, f * 2);
                        ctx.quadraticCurveTo(-14, f * 9 + waveF, -26, f * 13 - waveF);
                        ctx.quadraticCurveTo(-12, f * 4, 0, f * 2);
                        ctx.fill();
                        ctx.stroke();
                    }
                    ctx.restore();

                    // 2. Dragon Body & Dorsal Spines
                    for (let i = points.length - 1; i >= 1; i--) {
                        const p1 = points[i];
                        const p2 = points[i - 1];
                        const thickness = Math.max(2.2, (1 - p1.t * 0.78) * 13);

                        ctx.save();
                        ctx.lineCap = 'round';
                        ctx.strokeStyle = isWhitePearl
                            ? (isDarkTheme ? 'rgba(241, 245, 249, 0.86)' : 'rgba(255, 255, 255, 0.92)')
                            : (isDarkTheme ? 'rgba(22, 42, 74, 0.86)' : 'rgba(19, 78, 74, 0.78)');
                        ctx.lineWidth = thickness;
                        ctx.beginPath();
                        ctx.moveTo(p1.x, p1.y);
                        ctx.lineTo(p2.x, p2.y);
                        ctx.stroke();

                        // Subtle gold scale rim
                        ctx.strokeStyle = isWhitePearl
                            ? 'rgba(253, 224, 71, 0.45)'
                            : 'rgba(251, 191, 36, 0.62)';
                        ctx.lineWidth = 1;
                        ctx.beginPath();
                        ctx.moveTo(p1.x, p1.y - thickness * 0.35);
                        ctx.lineTo(p2.x, p2.y - thickness * 0.35);
                        ctx.stroke();

                        // Soft dorsal mane / fin tufts
                        if (i % 2 === 0 && i < points.length - 3) {
                            const spineLen = thickness * 0.75;
                            ctx.strokeStyle = isWhitePearl ? 'rgba(255,255,255,0.85)' : 'rgba(252,211,77,0.75)';
                            ctx.lineWidth = 1.4;
                            ctx.beginPath();
                            ctx.moveTo(p2.x, p2.y);
                            ctx.lineTo(p2.x - Math.sin(p2.angle) * spineLen, p2.y + Math.cos(p2.angle) * spineLen);
                            ctx.stroke();
                        }
                        ctx.restore();
                    }

                    // 3. Sculpted Dragon Head, Antler Horns & Flowing Whiskers at points[0]
                    const head = points[0];
                    const neck = points[1];
                    const headAngle = Math.atan2(head.y - neck.y, head.x - neck.x);

                    ctx.save();
                    ctx.translate(head.x, head.y);
                    ctx.rotate(headAngle);

                    // Flowing whiskers
                    const whiskWave = Math.sin(time * 3.5 + phaseOffset) * 7;
                    ctx.strokeStyle = isWhitePearl ? 'rgba(254, 249, 195, 0.9)' : 'rgba(252, 211, 77, 0.92)';
                    ctx.lineWidth = 1.25;
                    ctx.beginPath();
                    ctx.moveTo(10, 3);
                    ctx.quadraticCurveTo(22, 14 + whiskWave, 34, 8 - whiskWave);
                    ctx.stroke();

                    ctx.beginPath();
                    ctx.moveTo(10, -3);
                    ctx.quadraticCurveTo(20, -15 - whiskWave, 32, -10 + whiskWave);
                    ctx.stroke();

                    // Golden / Cream Antler Horns
                    ctx.strokeStyle = isWhitePearl ? '#fde68a' : '#fbbf24';
                    ctx.lineWidth = 2.1;
                    ctx.beginPath();
                    ctx.moveTo(-2, -4);
                    ctx.quadraticCurveTo(-12, -16, -20, -14);
                    ctx.moveTo(-11, -13);
                    ctx.lineTo(-14, -20);
                    ctx.stroke();

                    // Head shape
                    ctx.fillStyle = isWhitePearl ? '#f8fafc' : (isDarkTheme ? '#1e3a5f' : '#115e59');
                    ctx.strokeStyle = '#fcd34d';
                    ctx.lineWidth = 1.2;
                    ctx.beginPath();
                    ctx.moveTo(-8, -7);
                    ctx.lineTo(13, -5);
                    ctx.lineTo(15, 1);
                    ctx.lineTo(11, 6);
                    ctx.lineTo(-8, 7);
                    ctx.closePath();
                    ctx.fill();
                    ctx.stroke();

                    // Glowing eye
                    ctx.fillStyle = isWhitePearl ? '#f59e0b' : '#fef08a';
                    ctx.beginPath();
                    ctx.arc(4, -2, 2.1, 0, Math.PI * 2);
                    ctx.fill();

                    ctx.restore();
                } catch (err) {
                    // Safely skip dragon segment if any calculation fails
                }
            }

            let startTime = performance.now();

            function renderFrame(now) {
                try {
                    const elapsed = (now - startTime) * 0.001;
                    const isDark = document.documentElement.classList.contains('dark');

                    // Smooth pointer interpolation
                    pointerState.x += (pointerState.targetX - pointerState.x) * 0.06;
                    pointerState.y += (pointerState.targetY - pointerState.y) * 0.06;
                    pointerState.pulse *= 0.94;

                    const pxOffset = (pointerState.x - 0.5) * 48;
                    const pyOffset = (pointerState.y - 0.5) * 48;

                    drawSilkSwirls(elapsed, isDark, pxOffset, pyOffset);

                    // Draw Twin Dragons when enabled
                    if (profileData.dragonEnabled) {
                        const baseCx = width * 0.5 + pxOffset * 0.35;
                        const baseCy = height * 0.46 + pyOffset * 0.35;
                        const rx = Math.max(95, Math.min(width * 0.36, 220));
                        const ry = Math.max(110, Math.min(height * 0.28, 210));

                        // Dark Lapis & Gold Dragon
                        drawOrientalDragon({
                            time: elapsed,
                            cx: baseCx,
                            cy: baseCy,
                            radiusX: rx,
                            radiusY: ry,
                            phaseOffset: Math.PI,
                            isWhitePearl: false,
                            isDarkTheme: isDark
                        });

                        // White Pearl Dragon
                        drawOrientalDragon({
                            time: elapsed,
                            cx: baseCx,
                            cy: baseCy,
                            radiusX: rx * 0.92,
                            radiusY: ry * 0.95,
                            phaseOffset: 0,
                            isWhitePearl: true,
                            isDarkTheme: isDark
                        });
                    }

                    // Draw floating 4-point stars & pearl motes
                    motes.forEach(m => {
                        const driftY = Math.sin(elapsed * m.speed + m.phase) * 16;
                        const driftX = Math.cos(elapsed * m.speed * 0.8 + m.phase) * 12;
                        const mx = m.xRatio * width + driftX + pxOffset * 0.2;
                        const my = m.yRatio * height + driftY + pyOffset * 0.2;

                        const palette = isDark
                            ? ['#fef08a', '#99f6e4', '#fda4af', '#bae6fd']
                            : ['#d97706', '#0d9488', '#e11d48', '#0284c7'];
                        const color = palette[m.tint % palette.length];
                        const alpha = 0.45 + 0.35 * Math.sin(elapsed * 1.8 + m.phase) + pointerState.pulse * 0.2;

                        if (m.isStar) {
                            drawFourPointStar(mx, my, m.size + pointerState.pulse * 2, color, alpha);
                        } else {
                            ctx.save();
                            ctx.globalAlpha = Math.max(0, Math.min(0.85, alpha));
                            ctx.fillStyle = color;
                            ctx.beginPath();
                            ctx.arc(mx, my, m.size * 0.55, 0, Math.PI * 2);
                            ctx.fill();
                            ctx.restore();
                        }
                    });
                } catch (err) {
                    // Keep loop running even on transient canvas error
                }

                requestAnimationFrame(renderFrame);
            }

            requestAnimationFrame(renderFrame);
        }

        /**
         * Boot application cleanly
         */
        window.addEventListener('DOMContentLoaded', () => {
            try {
                renderProfile();
                initFluidDragonCanvas();
            } catch (err) {
                // Ensure fallback UI visibility
            }
        });
    </script>
</body>
</html>
