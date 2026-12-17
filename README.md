<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>PENDEKAR SIBER KL: AMUK PURBA — EDISI KERIS SAKTI 4 ELEMEN</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Black+Ops+One&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }
        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #06040d;
            font-family: 'Rajdhani', sans-serif;
            color: #f8fafc;
        }
        .font-display {
            font-family: 'Black Ops One', cursive;
        }
        #gameCanvas {
            display: block;
            width: 100vw;
            height: 100vh;
            cursor: crosshair;
        }
        .glow-gold { text-shadow: 0 0 12px rgba(251, 191, 36, 0.9), 0 0 26px rgba(245, 158, 11, 0.65); }
        .glow-cyan { text-shadow: 0 0 10px rgba(34, 211, 238, 0.9), 0 0 22px rgba(6, 182, 212, 0.6); }
        .glow-red  { text-shadow: 0 0 12px rgba(248, 113, 113, 0.95), 0 0 26px rgba(220, 38, 38, 0.75); }

        .btn-cyber {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 50%, #b45309 100%);
            border: 2px solid #fef08a;
            box-shadow: 0 0 22px rgba(245, 158, 11, 0.55), inset 0 1px 1px rgba(255,255,255,0.65);
            transition: all 0.15s ease;
        }
        .btn-cyber:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 0 32px rgba(251, 191, 36, 0.95), inset 0 1px 2px rgba(255,255,255,0.85);
        }
        .btn-cyber:active { transform: translateY(1px) scale(0.98); }

        .slot-btn {
            transition: all 0.14s ease;
            background: rgba(10, 15, 30, 0.84);
            border: 1.5px solid rgba(148, 163, 184, 0.3);
            backdrop-filter: blur(5px);
        }
        .slot-btn.active-weapon {
            background: rgba(245, 158, 11, 0.25);
            border-color: #fbbf24;
            box-shadow: 0 0 15px rgba(251, 191, 36, 0.65);
            transform: translateY(-3px);
        }
        .elem-btn {
            transition: all 0.15s ease;
            background: rgba(10, 15, 30, 0.86);
            border: 1.5px solid rgba(148, 163, 184, 0.35);
        }
        .elem-btn.active-api   { background: rgba(239, 68, 68, 0.3); border-color: #f87171; box-shadow: 0 0 16px rgba(239, 68, 68, 0.8); transform: scale(1.06); }
        .elem-btn.active-air   { background: rgba(6, 182, 212, 0.3); border-color: #22d3ee; box-shadow: 0 0 16px rgba(34, 211, 238, 0.8); transform: scale(1.06); }
        .elem-btn.active-tanah { background: rgba(217, 119, 6, 0.32); border-color: #fbbf24; box-shadow: 0 0 16px rgba(245, 158, 11, 0.8); transform: scale(1.06); }
        .elem-btn.active-angin { background: rgba(16, 185, 129, 0.3); border-color: #34d399; box-shadow: 0 0 16px rgba(52, 211, 153, 0.8); transform: scale(1.06); }

        .skill-btn {
            transition: all 0.15s ease;
            background: rgba(10, 15, 30, 0.88);
            border: 2px solid rgba(148, 163, 184, 0.35);
        }
        .skill-btn.ready-elem   { border-color: #f472b6; box-shadow: 0 0 14px rgba(244, 114, 182, 0.7); }
        .skill-btn.ready-cyan   { border-color: #22d3ee; box-shadow: 0 0 14px rgba(34, 211, 238, 0.7); }
        .skill-btn.ready-orange { border-color: #f97316; box-shadow: 0 0 14px rgba(249, 115, 22, 0.7); }
        .skill-btn.ready-gold   { border-color: #fde047; animation: pulseRage 0.75s infinite; }

        @keyframes pulseRage {
            0%, 100% { box-shadow: 0 0 10px #f59e0b, 0 0 22px #ef4444; transform: scale(1); }
            50% { box-shadow: 0 0 24px #fde047, 0 0 38px #f97316; transform: scale(1.05); }
        }
        .rage-ready { animation: pulseRage 0.8s infinite; }

        .touch-btn {
            background: rgba(15, 23, 42, 0.72);
            border: 2px solid rgba(56, 189, 248, 0.55);
            backdrop-filter: blur(4px);
        }
        .touch-btn:active { background: rgba(56, 189, 248, 0.45); transform: scale(0.92); }
    </style>
</head>
<body class="relative w-screen h-screen overflow-hidden">

    <!-- Main Game Canvas -->
    <canvas id="gameCanvas"></canvas>

    <!-- IN-GAME HUD -->
    <div id="hud" class="hidden fixed inset-0 pointer-events-none z-10 flex flex-col justify-between p-2 sm:p-3.5">
        <!-- TOP ROW -->
        <div class="flex flex-wrap items-start justify-between gap-2 w-full">
            <!-- Left: HP, Tenaga Sakti, Bar Amuk -->
            <div class="bg-slate-950/85 backdrop-blur-md border border-amber-500/45 rounded-xl p-2.5 w-60 sm:w-72 shadow-xl pointer-events-auto">
                <!-- HP -->
                <div class="flex items-center justify-between mb-0.5">
                    <span class="font-bold text-amber-400 text-xs tracking-wider">PENDEKAR SIBER KL</span>
                    <span id="hpText" class="text-[11px] font-bold text-emerald-400">100 / 100</span>
                </div>
                <div class="w-full h-3 bg-slate-800 rounded-full overflow-hidden border border-slate-700 mb-1.5">
                    <div id="hpBar" class="h-full bg-gradient-to-r from-emerald-500 via-lime-400 to-emerald-300 transition-all duration-100" style="width: 100%;"></div>
                </div>
                <!-- Tenaga Sakti -->
                <div class="flex items-center justify-between mb-0.5">
                    <span class="font-bold text-cyan-300 text-[10px] tracking-wider">TENAGA SAKTI (JURUS [R])</span>
                    <span id="energyText" class="text-[10px] font-bold text-cyan-300">100%</span>
                </div>
                <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden border border-slate-700 mb-1.5">
                    <div id="energyBar" class="h-full bg-gradient-to-r from-cyan-500 via-sky-400 to-indigo-400 transition-all duration-100" style="width: 100%;"></div>
                </div>
                <!-- Bar Amuk -->
                <div class="flex items-center justify-between mb-0.5">
                    <span class="font-bold text-orange-400 text-[10px] tracking-wider">BAR AMUK [U / KLIK KANAN]</span>
                    <span id="rageText" class="text-[10px] font-bold text-amber-300">0%</span>
                </div>
                <div id="rageContainer" class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden border border-slate-700">
                    <div id="rageBar" class="h-full bg-gradient-to-r from-amber-500 via-orange-500 to-red-500 transition-all duration-100" style="width: 0%;"></div>
                </div>
                <!-- Active Amuk Mode Timer -->
                <div id="amukActiveHud" class="hidden mt-1 text-center text-[11px] font-display text-yellow-300 glow-gold tracking-wider">
                    🔥 MOD AMUK MUKTAMAD: <span id="amukTimerText">8.0s</span>
                </div>
            </div>

            <!-- Center: Boss Health Bar -->
            <div id="bossHud" class="hidden flex-1 max-w-md mx-auto bg-red-950/90 backdrop-blur-md border-2 border-red-500/80 rounded-xl p-2.5 shadow-2xl">
                <div class="flex items-center justify-between mb-1">
                    <span class="font-display text-red-400 text-xs sm:text-sm tracking-widest glow-red">🦖 RAJA T-REX PURBA</span>
                    <span id="bossHpText" class="text-xs font-bold text-amber-300">1200 / 1200</span>
                </div>
                <div class="w-full h-3.5 bg-slate-900 rounded-full overflow-hidden border border-red-700">
                    <div id="bossHpBar" class="h-full bg-gradient-to-r from-red-600 via-orange-500 to-yellow-400 transition-all duration-100" style="width: 100%;"></div>
                </div>
            </div>

            <!-- Right: Wave, Score, Combo & Controls -->
            <div class="flex flex-col items-end gap-1.5 pointer-events-auto">
                <div class="flex items-center gap-1.5">
                    <div class="bg-slate-950/85 backdrop-blur-md border border-cyan-500/45 rounded-xl px-3 py-1.5 text-right">
                        <div id="waveText" class="font-display text-cyan-400 text-xs sm:text-sm tracking-wider">GELOMBANG 1</div>
                        <div class="text-xs sm:text-sm font-bold text-white">SKOR: <span id="scoreText" class="text-amber-400">0</span></div>
                    </div>
                    <button id="muteBtn" title="Bunyi" class="bg-slate-900/90 hover:bg-slate-800 border border-slate-600 rounded-xl p-2 text-base leading-none cursor-pointer">🔊</button>
                    <button id="pauseBtn" title="Jeda [P]" class="bg-slate-900/90 hover:bg-slate-800 border border-slate-600 rounded-xl p-2 text-base leading-none cursor-pointer">⏸️</button>
                </div>
                <div id="comboBox" class="hidden bg-gradient-to-r from-amber-600/90 to-red-600/90 border border-yellow-300 rounded-lg px-3 py-0.5 shadow-lg">
                    <span id="comboText" class="font-display text-sm text-yellow-100 tracking-wider">KOMBO x2!</span>
                </div>
            </div>
        </div>

        <!-- BOTTOM ROW: Banner + Element Selector + Weapons + Special Skills -->
        <div class="flex flex-col items-center gap-1.5 mb-0.5">
            <div id="waveBanner" class="hidden font-display text-xl sm:text-4xl text-amber-400 glow-gold tracking-widest uppercase text-center">
                GELOMBANG 1 BERMULA!
            </div>

            <!-- 4 ELEMENT SELECTOR (KERIS SAKTI) -->
            <div class="flex items-center gap-1.5 bg-slate-950/80 border border-slate-700/80 rounded-2xl px-2 py-1 pointer-events-auto shadow-lg">
                <span class="hidden sm:inline text-[10px] font-bold text-amber-300 tracking-wider px-1">KERIS SAKTI:</span>
                <button onclick="selectElement('api')" id="elBtnApi" class="elem-btn active-api rounded-xl px-2.5 py-1 flex items-center gap-1 cursor-pointer">
                    <span class="text-sm">🔥</span>
                    <div class="text-left leading-tight">
                        <div class="text-[10px] font-bold text-red-300">[Z] API</div>
                        <div class="text-[8px] text-red-200/80 hidden sm:block">Bakar</div>
                    </div>
                </button>
                <button onclick="selectElement('air')" id="elBtnAir" class="elem-btn rounded-xl px-2.5 py-1 flex items-center gap-1 cursor-pointer">
                    <span class="text-sm">🌊</span>
                    <div class="text-left leading-tight">
                        <div class="text-[10px] font-bold text-cyan-300">[X] AIR</div>
                        <div class="text-[8px] text-cyan-200/80 hidden sm:block">Perlahankan+HP</div>
                    </div>
                </button>
                <button onclick="selectElement('tanah')" id="elBtnTanah" class="elem-btn rounded-xl px-2.5 py-1 flex items-center gap-1 cursor-pointer">
                    <span class="text-sm">🪨</span>
                    <div class="text-left leading-tight">
                        <div class="text-[10px] font-bold text-amber-300">[C] TANAH</div>
                        <div class="text-[8px] text-amber-200/80 hidden sm:block">Pecah Perisai</div>
                    </div>
                </button>
                <button onclick="selectElement('angin')" id="elBtnAngin" class="elem-btn rounded-xl px-2.5 py-1 flex items-center gap-1 cursor-pointer">
                    <span class="text-sm">🌪️</span>
                    <div class="text-left leading-tight">
                        <div class="text-[10px] font-bold text-emerald-300">[V] ANGIN</div>
                        <div class="text-[8px] text-emerald-200/80 hidden sm:block">Sabit Laju</div>
                    </div>
                </button>
            </div>

            <!-- WEAPONS [1-5] & SPECIAL SKILLS [R/F/G/U] -->
            <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-3 pointer-events-auto">
                <!-- 5 Primary Weapons -->
                <div class="flex items-center gap-1 sm:gap-1.5">
                    <button onclick="selectWeapon(0)" id="wSlot0" class="slot-btn active-weapon rounded-xl px-2 py-1 sm:px-2.5 sm:py-1.5 flex flex-col items-center min-w-[54px] sm:min-w-[70px] cursor-pointer">
                        <span class="text-[9px] text-amber-300 font-bold">[1]</span>
                        <span class="text-sm sm:text-base leading-none">🗡️</span>
                        <span class="text-[9px] sm:text-[10px] font-bold text-white">Keris Sakti</span>
                    </button>
                    <button onclick="selectWeapon(1)" id="wSlot1" class="slot-btn rounded-xl px-2 py-1 sm:px-2.5 sm:py-1.5 flex flex-col items-center min-w-[54px] sm:min-w-[70px] cursor-pointer">
                        <span class="text-[9px] text-cyan-300 font-bold">[2]</span>
                        <span class="text-sm sm:text-base leading-none">🔦</span>
                        <span class="text-[9px] sm:text-[10px] font-bold text-white">Lazer</span>
                    </button>
                    <button onclick="selectWeapon(2)" id="wSlot2" class="slot-btn rounded-xl px-2 py-1 sm:px-2.5 sm:py-1.5 flex flex-col items-center min-w-[54px] sm:min-w-[70px] cursor-pointer">
                        <span class="text-[9px] text-orange-300 font-bold">[3]</span>
                        <span class="text-sm sm:text-base leading-none">💣</span>
                        <span class="text-[9px] sm:text-[10px] font-bold text-white">Kluster</span>
                    </button>
                    <button onclick="selectWeapon(3)" id="wSlot3" class="slot-btn rounded-xl px-2 py-1 sm:px-2.5 sm:py-1.5 flex flex-col items-center min-w-[54px] sm:min-w-[70px] cursor-pointer">
                        <span class="text-[9px] text-emerald-300 font-bold">[4]</span>
                        <span class="text-sm sm:text-base leading-none">⚡</span>
                        <span class="text-[9px] sm:text-[10px] font-bold text-white">Railgun</span>
                    </button>
                    <button onclick="selectWeapon(4)" id="wSlot4" class="slot-btn rounded-xl px-2 py-1 sm:px-2.5 sm:py-1.5 flex flex-col items-center min-w-[54px] sm:min-w-[70px] cursor-pointer">
                        <span class="text-[9px] text-rose-300 font-bold">[5]</span>
                        <span class="text-sm sm:text-base leading-none">🚀</span>
                        <span class="text-[9px] sm:text-[10px] font-bold text-white">Roket</span>
                    </button>
                </div>

                <div class="hidden md:block w-px h-10 bg-slate-700/80"></div>

                <!-- 4 Special Abilities [R, F, G, U] -->
                <div class="flex items-center gap-1 sm:gap-1.5">
                    <button onclick="triggerJurusSakti()" id="btnSkillJurus" class="skill-btn ready-elem rounded-xl px-2 py-1 sm:px-3 sm:py-1.5 flex flex-col items-center min-w-[66px] sm:min-w-[84px] cursor-pointer">
                        <span class="text-[9px] text-pink-300 font-bold">[R] JURUS</span>
                        <span id="jurusIcon" class="text-sm sm:text-base leading-none">🔥</span>
                        <span id="cdJurusText" class="text-[9px] font-bold text-pink-300">SEDIA!</span>
                    </button>
                    <button onclick="triggerMegaLaser()" id="btnSkillLaser" class="skill-btn ready-cyan rounded-xl px-2 py-1 sm:px-3 sm:py-1.5 flex flex-col items-center min-w-[66px] sm:min-w-[84px] cursor-pointer">
                        <span class="text-[9px] text-cyan-300 font-bold">[F] LAZER</span>
                        <span class="text-sm sm:text-base leading-none">🐉</span>
                        <span id="cdLaserText" class="text-[9px] font-bold text-cyan-300">SEDIA!</span>
                    </button>
                    <button onclick="triggerCarpetBomb()" id="btnSkillBomb" class="skill-btn ready-orange rounded-xl px-2 py-1 sm:px-3 sm:py-1.5 flex flex-col items-center min-w-[66px] sm:min-w-[84px] cursor-pointer">
                        <span class="text-[9px] text-orange-300 font-bold">[G] BOM</span>
                        <span class="text-sm sm:text-base leading-none">☢️</span>
                        <span id="cdBombText" class="text-[9px] font-bold text-orange-300">SEDIA!</span>
                    </button>
                    <button onclick="triggerUltimate()" id="btnSkillAmuk" class="skill-btn rounded-xl px-2 py-1 sm:px-3 sm:py-1.5 flex flex-col items-center min-w-[66px] sm:min-w-[84px] cursor-pointer">
                        <span class="text-[9px] text-amber-300 font-bold">[U] AMUK</span>
                        <span class="text-sm sm:text-base leading-none">⚡</span>
                        <span id="cdAmukText" class="text-[9px] font-bold text-slate-400">0%</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- MOBILE / TOUCH CONTROLS -->
    <div id="touchControls" class="hidden fixed inset-x-0 bottom-28 z-20 px-4 flex justify-between items-end pointer-events-none">
        <div class="flex gap-2 pointer-events-auto">
            <button id="tLeft" class="touch-btn w-13 h-13 p-3 rounded-2xl text-xl flex items-center justify-center text-cyan-300">◀</button>
            <button id="tRight" class="touch-btn w-13 h-13 p-3 rounded-2xl text-xl flex items-center justify-center text-cyan-300">▶</button>
        </div>
        <div class="flex flex-col items-end gap-2 pointer-events-auto">
            <div class="flex gap-2">
                <button id="tDash" class="touch-btn w-12 h-12 rounded-full text-[11px] font-bold text-cyan-300">ELAK</button>
                <button id="tJump" class="touch-btn w-14 h-12 rounded-2xl text-[11px] font-bold text-emerald-300">LOMPAT</button>
            </div>
            <button id="tAttack" class="touch-btn w-20 h-14 rounded-2xl text-sm font-bold text-red-300 border-red-400">SERANG</button>
        </div>
    </div>

    <!-- TITLE SCREEN -->
    <div id="titleScreen" class="fixed inset-0 z-30 flex items-center justify-center bg-slate-950/88 backdrop-blur-sm p-3 overflow-y-auto">
        <div class="max-w-3xl w-full bg-gradient-to-b from-slate-900/95 to-slate-950/95 border-2 border-amber-500/75 rounded-3xl p-5 sm:p-7 shadow-2xl text-center my-auto">
            <div class="inline-block px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/60 text-amber-300 text-xs font-bold tracking-widest mb-2">
                EDISI KERIS SAKTI 4 ELEMEN • KUALA LUMPUR NEON
            </div>
            <h1 class="font-display text-3xl sm:text-5xl text-amber-400 glow-gold tracking-wider mb-1">
                PENDEKAR SIBER KL
            </h1>
            <h2 class="font-display text-lg sm:text-2xl text-red-500 glow-red tracking-widest mb-3">
                AMUK PURBA
            </h2>
            <p class="text-slate-300 text-xs sm:text-sm mb-4 max-w-2xl mx-auto">
                Kuasai <strong class="text-amber-300">Keris Sakti 4 Elemen (Api, Air, Tanah, Angin)</strong> bersama 5 senjata siber canggih untuk mempertahankan KLCC daripada serangan binatang purba dan Raja T-Rex!
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-left bg-slate-900/90 border border-slate-700/80 rounded-2xl p-4 mb-5 text-xs">
                <div>
                    <h3 class="font-bold text-amber-400 mb-1.5 tracking-wider">🗡️ KERIS SAKTI 4 ELEMEN & JURUS [R]</h3>
                    <ul class="space-y-1 text-slate-300">
                        <li>🔥 <strong class="text-red-400">[Z] API</strong>: Membakar musuh | Jurus: <em>Letusan Api Naga</em></li>
                        <li>🌊 <strong class="text-cyan-400">[X] AIR</strong>: Perlahankan + Pulih HP | Jurus: <em>Tsunami Keris</em></li>
                        <li>🪨 <strong class="text-amber-300">[C] TANAH</strong>: Pecah Perisai + Stun | Jurus: <em>Gempa Paku Bumi</em></li>
                        <li>🌪️ <strong class="text-emerald-400">[V] ANGIN</strong>: Sabit Angin Laju | Jurus: <em>Puting Beliung Keris</em></li>
                    </ul>
                </div>
                <div>
                    <h3 class="font-bold text-cyan-400 mb-1.5 tracking-wider">🎮 KAWALAN & KUASA KHAS</h3>
                    <ul class="space-y-1 text-slate-300">
                        <li><span class="text-amber-300 font-bold">A/D</span>: Gerak | <span class="text-amber-300 font-bold">W/Space</span>: Lompat (2x) | <span class="text-amber-300 font-bold">Shift/K</span>: Elak Silat</li>
                        <li><span class="text-amber-300 font-bold">J / Klik Kiri</span>: Serang | <span class="text-amber-300 font-bold">1-5 / Q,E</span>: Tukar 5 Senjata</li>
                        <li><span class="text-pink-300 font-bold">R</span>: Jurus Elemen Aktif | <span class="text-cyan-300 font-bold">F</span>: Pancaran Lazer Naga</li>
                        <li><span class="text-orange-300 font-bold">G</span>: Hujan Bom Nuklear | <span class="text-yellow-300 font-bold">U / Klik Kanan</span>: Mod Amuk (8s)</li>
                    </ul>
                </div>
            </div>

            <button id="startBtn" class="btn-cyber font-display text-lg sm:text-xl text-slate-950 px-8 py-3.5 rounded-2xl tracking-wider cursor-pointer w-full sm:w-auto">
                ⚔️ MULA PERTEMPURAN
            </button>
        </div>
    </div>

    <!-- PAUSE MODAL -->
    <div id="pauseScreen" class="hidden fixed inset-0 z-30 flex items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4">
        <div class="max-w-sm w-full bg-slate-900 border-2 border-cyan-500/60 rounded-3xl p-6 text-center shadow-2xl">
            <h2 class="font-display text-3xl text-cyan-400 glow-cyan mb-4">PERMAINAN DIJEDA</h2>
            <div class="flex flex-col gap-3">
                <button id="resumeBtn" class="btn-cyber font-display text-lg text-slate-950 py-3 rounded-xl cursor-pointer">SAMBUNG</button>
                <button id="restartFromPauseBtn" class="bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white font-bold py-3 rounded-xl cursor-pointer">MULA SEMULA</button>
            </div>
        </div>
    </div>

    <!-- GAME OVER MODAL -->
    <div id="gameOverScreen" class="hidden fixed inset-0 z-30 flex items-center justify-center bg-slate-950/85 backdrop-blur-md p-4">
        <div class="max-w-md w-full bg-gradient-to-b from-red-950/90 to-slate-950/95 border-2 border-red-500/75 rounded-3xl p-6 sm:p-8 text-center shadow-2xl">
            <h2 class="font-display text-3xl sm:text-4xl text-red-500 glow-red mb-2">PENDEKAR GUGUR!</h2>
            <p class="text-slate-300 text-sm mb-5">Kuala Lumpur masih memerlukan kuasa Keris Sakti 4 Elemen anda.</p>
            <div class="grid grid-cols-2 gap-3 bg-slate-900/80 border border-slate-700 rounded-2xl p-4 mb-6 text-sm">
                <div class="p-2 bg-slate-800/60 rounded-xl">
                    <div class="text-slate-400 text-xs">SKOR AKHIR</div>
                    <div id="finalScore" class="font-display text-xl text-amber-400">0</div>
                </div>
                <div class="p-2 bg-slate-800/60 rounded-xl">
                    <div class="text-slate-400 text-xs">GELOMBANG</div>
                    <div id="finalWave" class="font-display text-xl text-cyan-400">1</div>
                </div>
                <div class="p-2 bg-slate-800/60 rounded-xl">
                    <div class="text-slate-400 text-xs">BINATANG DITUMPASKAN</div>
                    <div id="finalKills" class="font-display text-xl text-emerald-400">0</div>
                </div>
                <div class="p-2 bg-slate-800/60 rounded-xl">
                    <div class="text-slate-400 text-xs">KOMBO TERTINGGI</div>
                    <div id="finalCombo" class="font-display text-xl text-orange-400">0</div>
                </div>
            </div>
            <button id="restartBtn" class="btn-cyber font-display text-lg text-slate-950 px-8 py-3.5 rounded-2xl tracking-wider cursor-pointer w-full">
                🔥 MAIN SEMULA
            </button>
        </div>
    </div>

    <script>
        /**
         * PENDEKAR SIBER KL: AMUK PURBA — EDISI KERIS SAKTI 4 ELEMEN
         * Enjin 2D HTML5 Canvas + Web Audio API Synthesizer
         */
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // UI Elements
        const hudEl = document.getElementById('hud');
        const titleScreen = document.getElementById('titleScreen');
        const pauseScreen = document.getElementById('pauseScreen');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const bossHud = document.getElementById('bossHud');
        const waveBanner = document.getElementById('waveBanner');
        const touchControls = document.getElementById('touchControls');

        // ==========================================
        // WEB AUDIO API SYNTHESIZER
        // ==========================================
        let audioCtx = null;
        let isMuted = false;

        function initAudio() {
            if (!audioCtx) {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContext();
            }
            if (audioCtx.state === 'suspended') audioCtx.resume();
        }

        function playSound(type) {
            if (isMuted || !audioCtx) return;
            try {
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);

                if (type === 'keris') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(560, now);
                    osc.frequency.exponentialRampToValueAtTime(130, now + 0.11);
                    gain.gain.setValueAtTime(0.15, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
                    osc.start(now); osc.stop(now + 0.12);
                } else if (type === 'fire') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(180, now);
                    osc.frequency.linearRampToValueAtTime(90, now + 0.35);
                    gain.gain.setValueAtTime(0.24, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.36);
                    osc.start(now); osc.stop(now + 0.36);
                } else if (type === 'water') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(320, now);
                    osc.frequency.exponentialRampToValueAtTime(680, now + 0.18);
                    osc.frequency.exponentialRampToValueAtTime(220, now + 0.45);
                    gain.gain.setValueAtTime(0.22, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.46);
                    osc.start(now); osc.stop(now + 0.46);
                } else if (type === 'earth') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(110, now);
                    osc.frequency.exponentialRampToValueAtTime(38, now + 0.42);
                    gain.gain.setValueAtTime(0.35, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.44);
                    osc.start(now); osc.stop(now + 0.44);
                } else if (type === 'wind') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(620, now);
                    osc.frequency.exponentialRampToValueAtTime(980, now + 0.16);
                    osc.frequency.exponentialRampToValueAtTime(340, now + 0.32);
                    gain.gain.setValueAtTime(0.18, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.34);
                    osc.start(now); osc.stop(now + 0.34);
                } else if (type === 'laser') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(360, now);
                    osc.frequency.linearRampToValueAtTime(460, now + 0.08);
                    gain.gain.setValueAtTime(0.1, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
                    osc.start(now); osc.stop(now + 0.09);
                } else if (type === 'megalaser') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(120, now);
                    osc.frequency.exponentialRampToValueAtTime(290, now + 0.3);
                    osc.frequency.linearRampToValueAtTime(90, now + 1.25);
                    gain.gain.setValueAtTime(0.28, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 1.3);
                    osc.start(now); osc.stop(now + 1.3);
                } else if (type === 'railgun') {
                    osc.type = 'square';
                    osc.frequency.setValueAtTime(1100, now);
                    osc.frequency.exponentialRampToValueAtTime(130, now + 0.22);
                    gain.gain.setValueAtTime(0.22, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.23);
                    osc.start(now); osc.stop(now + 0.23);
                } else if (type === 'bombLaunch') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(270, now);
                    osc.frequency.exponentialRampToValueAtTime(85, now + 0.18);
                    gain.gain.setValueAtTime(0.18, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.19);
                    osc.start(now); osc.stop(now + 0.19);
                } else if (type === 'explosion') {
                    const bufferSize = audioCtx.sampleRate * 0.42;
                    const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
                    const data = buffer.getChannelData(0);
                    for (let i = 0; i < bufferSize; i++) data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (bufferSize * 0.26));
                    const noise = audioCtx.createBufferSource();
                    noise.buffer = buffer;
                    const filter = audioCtx.createBiquadFilter();
                    filter.type = 'lowpass';
                    filter.frequency.setValueAtTime(520, now);
                    noise.connect(filter);
                    filter.connect(gain);
                    gain.gain.setValueAtTime(0.38, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.42);
                    noise.start(now);
                } else if (type === 'hit') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(195, now);
                    osc.frequency.exponentialRampToValueAtTime(55, now + 0.07);
                    gain.gain.setValueAtTime(0.15, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
                    osc.start(now); osc.stop(now + 0.08);
                } else if (type === 'roar') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(140, now);
                    osc.frequency.linearRampToValueAtTime(62, now + 0.55);
                    gain.gain.setValueAtTime(0.28, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.58);
                    osc.start(now); osc.stop(now + 0.58);
                } else if (type === 'amukGong') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(115, now);
                    osc.frequency.exponentialRampToValueAtTime(52, now + 1.15);
                    gain.gain.setValueAtTime(0.4, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 1.2);
                    osc.start(now); osc.stop(now + 1.2);
                    playSound('explosion');
                } else if (type === 'pickup') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(540, now);
                    osc.frequency.setValueAtTime(840, now + 0.06);
                    gain.gain.setValueAtTime(0.15, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
                    osc.start(now); osc.stop(now + 0.16);
                }
            } catch (e) {}
        }

        // ==========================================
        // GAME CONSTANTS & STATE
        // ==========================================
        let W = window.innerWidth;
        let H = window.innerHeight;
        let GROUND_Y = H - 105;

        function resizeCanvas() {
            W = window.innerWidth;
            H = window.innerHeight;
            canvas.width = W;
            canvas.height = H;
            GROUND_Y = Math.max(H - 108, H * 0.78);
            if (player && player.y > GROUND_Y) player.y = GROUND_Y;
        }
        window.addEventListener('resize', resizeCanvas);

        const ELEMENTS = {
            api:   { name: 'API',   icon: '🔥', color: '#ef4444', glow: '#f97316', core: '#fef08a', jurus: 'LETUSAN API NAGA' },
            air:   { name: 'AIR',   icon: '🌊', color: '#06b6d4', glow: '#22d3ee', core: '#e0f2fe', jurus: 'TSUNAMI KERIS SAKTI' },
            tanah: { name: 'TANAH', icon: '🪨', color: '#d97706', glow: '#fbbf24', core: '#fef3c7', jurus: 'GEMPA PAKU BUMI' },
            angin: { name: 'ANGIN', icon: '🌪️', color: '#10b981', glow: '#34d399', core: '#ecfdf5', jurus: 'PUTING BELIUNG KERIS' }
        };

        const WEAPONS = [
            { name: 'Keris Sakti',  cooldown: 13, type: 'keris' },
            { name: 'Lazer Siber',  cooldown: 4,  type: 'laser' },
            { name: 'Bom Kluster',  cooldown: 34, type: 'cluster' },
            { name: 'Railgun',      cooldown: 28, type: 'railgun' },
            { name: 'Roket Plasma', cooldown: 30, type: 'rocket' }
        ];

        const keys = {};
        const mouse = { x: W / 2, y: H / 2, down: false };

        let gameState = 'title';
        let score = 0;
        let wave = 1;
        let kills = 0;
        let combo = 0;
        let maxCombo = 0;
        let comboTimer = 0;
        let shakeTime = 0;
        let shakeIntensity = 0;
        let hitstop = 0;
        let ultFlash = 0;
        let lightningTimer = 0;
        let frameCount = 0;

        // Entities
        let player = null;
        let enemies = [];
        let projectiles = [];
        let elementalEffects = []; // Fire walls, Tsunamis, Earth Spikes, Tornadoes
        let particles = [];
        let shockwaves = [];
        let floatingTexts = [];
        let pickups = [];
        let slashArcs = [];
        let ultBlades = [];
        let activeLaserBeam = null;
        let embers = [];
        let drones = [];

        let waveEnemiesToSpawn = 0;
        let spawnTimer = 0;
        let bossActive = null;

        function initAtmosphere() {
            embers = [];
            for (let i = 0; i < 45; i++) {
                embers.push({
                    x: Math.random() * W,
                    y: Math.random() * H,
                    vx: -0.4 - Math.random() * 1.1,
                    vy: 0.6 + Math.random() * 1.5, // Cyber rain/embers
                    size: 1.5 + Math.random() * 2,
                    alpha: 0.25 + Math.random() * 0.65,
                    color: Math.random() > 0.5 ? '#38bdf8' : '#fb923c'
                });
            }
            drones = [];
            for (let i = 0; i < 4; i++) {
                drones.push({
                    x: Math.random() * W,
                    y: 65 + Math.random() * 120,
                    vx: (Math.random() > 0.5 ? 1 : -1) * (0.6 + Math.random() * 0.8),
                    blink: Math.random() * 100
                });
            }
        }

        function createPlayer() {
            return {
                x: W * 0.25,
                y: GROUND_Y,
                vx: 0, vy: 0,
                w: 44, h: 76,
                facing: 1,
                hp: 100, maxHp: 100,
                energy: 100, maxEnergy: 100, // Tenaga Sakti for [R] Jurus
                rage: 0, maxRage: 100,
                weapon: 0,
                element: 'api',
                attackCd: 0,
                comboStep: 0,
                comboResetTimer: 0,
                jumpsLeft: 2,
                jumpPressed: false,
                dashCd: 0, dashTimer: 0,
                invincible: 0,
                onGround: true,
                animTimer: 0,
                afterimages: [],
                recoil: 0,
                // Cooldowns & Active Timers (60fps)
                jurusCd: 0, jurusMaxCd: 240,       // 4s
                megaLaserCd: 0, megaLaserMaxCd: 600, // 10s
                megaLaserActive: 0,
                carpetBombCd: 0, carpetBombMaxCd: 720, // 12s
                amukTimer: 0
            };
        }

        function startGame() {
            initAudio();
            resizeCanvas();
            initAtmosphere();
            player = createPlayer();
            enemies = [];
            projectiles = [];
            elementalEffects = [];
            particles = [];
            shockwaves = [];
            floatingTexts = [];
            pickups = [];
            slashArcs = [];
            ultBlades = [];
            activeLaserBeam = null;
            score = 0; wave = 1; kills = 0; combo = 0; maxCombo = 0; comboTimer = 0;
            bossActive = null;
            gameState = 'playing';

            titleScreen.classList.add('hidden');
            pauseScreen.classList.add('hidden');
            gameOverScreen.classList.add('hidden');
            hudEl.classList.remove('hidden');
            bossHud.classList.add('hidden');

            if ('ontouchstart' in window || navigator.maxTouchPoints > 0) {
                touchControls.classList.remove('hidden');
            }

            selectWeapon(0);
            selectElement('api');
            startWave(1);
            updateHUD();
        }

        function startWave(waveNum) {
            wave = waveNum;
            const isBossWave = (wave % 3 === 0);
            waveEnemiesToSpawn = isBossWave ? 5 + wave : 6 + wave * 2;
            spawnTimer = 35;
            showWaveBanner(isBossWave ? `AMARAN: RAJA T-REX PURBA! (GELOMBANG ${wave})` : `GELOMBANG ${wave} BERMULA!`);
            if (isBossWave) {
                playSound('roar');
                spawnEnemy('trex');
            }
            updateHUD();
        }

        function showWaveBanner(text) {
            waveBanner.textContent = text;
            waveBanner.classList.remove('hidden');
            setTimeout(() => waveBanner.classList.add('hidden'), 2600);
        }

        window.selectWeapon = function(idx) {
            if (!player) return;
            player.weapon = idx;
            for (let i = 0; i < 5; i++) {
                const el = document.getElementById('wSlot' + i);
                if (el) el.classList.toggle('active-weapon', i === idx);
            }
        };

        window.selectElement = function(elKey) {
            if (!player || !ELEMENTS[elKey]) return;
            player.element = elKey;
            const elData = ELEMENTS[elKey];
            const map = { api: 'elBtnApi', air: 'elBtnAir', tanah: 'elBtnTanah', angin: 'elBtnAngin' };
            for (const k in map) {
                const btn = document.getElementById(map[k]);
                btn.classList.remove('active-api', 'active-air', 'active-tanah', 'active-angin');
                if (k === elKey) btn.classList.add('active-' + k);
            }
            document.getElementById('jurusIcon').textContent = elData.icon;
            spawnParticles(player.x, player.y - 45, elData.glow, 10, 4, 3);
            addFloatingText(player.x, player.y - 92, `${elData.icon} KERIS ${elData.name}`, elData.glow, 17);
        };

        function addShake(intensity, duration) {
            shakeIntensity = Math.max(shakeIntensity, intensity);
            shakeTime = Math.max(shakeTime, duration);
        }

        function addShockwave(x, y, maxRadius, color = '#f97316', lineWidth = 6) {
            shockwaves.push({ x, y, radius: 10, maxRadius, color, lineWidth, alpha: 1 });
        }

        function addFloatingText(x, y, text, color, size = 18) {
            floatingTexts.push({ x, y, text, color, size, vy: -1.8 - Math.random() * 0.7, life: 45, maxLife: 45 });
        }

        function spawnParticles(x, y, color, count = 12, speed = 5, size = 4) {
            for (let i = 0; i < count; i++) {
                const angle = Math.random() * Math.PI * 2;
                const spd = (0.3 + Math.random() * 0.9) * speed;
                particles.push({
                    x, y,
                    vx: Math.cos(angle) * spd,
                    vy: Math.sin(angle) * spd - 1.4,
                    color, size: size * (0.5 + Math.random() * 0.8),
                    life: 18 + Math.random() * 20, maxLife: 38, gravity: 0.18
                });
            }
        }

        // ==========================================
        // ENEMY SPAWNER (5 BINATANG PURBA)
        // ==========================================
        function spawnEnemy(forcedType = null) {
            const side = Math.random() > 0.5 ? 1 : -1;
            const spawnX = side === 1 ? W + 75 : -75;
            let type = forcedType;
            if (!type) {
                const r = Math.random();
                if (wave >= 2 && r < 0.22) type = 'triceratops';
                else if (wave >= 2 && r < 0.44) type = 'pterodactyl';
                else if (r < 0.72) type = 'raptor';
                else type = 'sabertooth';
            }

            const hpScale = 1 + (wave - 1) * 0.22;
            const baseStatus = { burnTimer: 0, slowTimer: 0, freezeTimer: 0, stunTimer: 0, armorBroken: false };

            if (type === 'raptor') {
                enemies.push({
                    ...baseStatus, type: 'raptor', name: 'Velociraptor Ganas',
                    x: spawnX, y: GROUND_Y, vx: 0, vy: 0, w: 58, h: 52, facing: -side,
                    hp: Math.round(70 * hpScale), maxHp: Math.round(70 * hpScale),
                    speed: 3.6 + Math.random() * 1.0, damage: 10, attackCd: 0, anim: 0, hitFlash: 0, scoreVal: 120
                });
            } else if (type === 'sabertooth') {
                enemies.push({
                    ...baseStatus, type: 'sabertooth', name: 'Harimau Bertaring',
                    x: spawnX, y: GROUND_Y, vx: 0, vy: 0, w: 68, h: 48, facing: -side,
                    hp: Math.round(100 * hpScale), maxHp: Math.round(100 * hpScale),
                    speed: 3.1 + Math.random() * 0.8, damage: 14, attackCd: 0, pounceCd: 60, anim: 0, hitFlash: 0, scoreVal: 180
                });
            } else if (type === 'triceratops') {
                enemies.push({
                    ...baseStatus, type: 'triceratops', name: 'Triceratops Perisai',
                    x: spawnX, y: GROUND_Y, vx: 0, vy: 0, w: 96, h: 66, facing: -side,
                    hp: Math.round(170 * hpScale), maxHp: Math.round(170 * hpScale),
                    speed: 2.1, chargeSpeed: 8.6, chargeTimer: 0, chargeCd: 110,
                    damage: 20, attackCd: 0, anim: 0, hitFlash: 0, scoreVal: 280
                });
            } else if (type === 'pterodactyl') {
                enemies.push({
                    ...baseStatus, type: 'pterodactyl', name: 'Pterodactyl Siber',
                    x: spawnX, y: 110 + Math.random() * 105, vx: 0, vy: 0, w: 70, h: 40, facing: -side,
                    hp: Math.round(62 * hpScale), maxHp: Math.round(62 * hpScale),
                    speed: 3.4, damage: 12, attackCd: 85, baseY: 110 + Math.random() * 100,
                    anim: 0, hitFlash: 0, scoreVal: 160
                });
            } else if (type === 'trex') {
                const bossHp = Math.round(1200 * (1 + (wave / 3 - 1) * 0.45));
                const boss = {
                    ...baseStatus, type: 'trex', name: 'RAJA T-REX PURBA',
                    x: W + 140, y: GROUND_Y, vx: 0, vy: 0, w: 158, h: 172, facing: -1,
                    hp: bossHp, maxHp: bossHp, speed: 2.0, damage: 24,
                    attackCd: 75, specialCd: 145, stompCd: 210,
                    anim: 0, hitFlash: 0, scoreVal: 2000, isBoss: true
                };
                enemies.push(boss);
                bossActive = boss;
                bossHud.classList.remove('hidden');
            }
        }

        // ==========================================
        // PRIMARY WEAPONS ATTACK [1-5]
        // ==========================================
        function performAttack() {
            if (player.attackCd > 0 || player.megaLaserActive > 0) return;
            const w = WEAPONS[player.weapon];
            const amukMult = player.amukTimer > 0 ? 2 : 1;

            let aimAngle = player.facing === 1 ? 0 : Math.PI;
            if (mouse.down) {
                const dx = mouse.x - player.x;
                const dy = mouse.y - (player.y - player.h * 0.55);
                player.facing = dx >= 0 ? 1 : -1;
                aimAngle = Math.atan2(dy, dx);
            }

            if (w.type === 'keris') {
                // [1] KERIS SAKTI 4 ELEMEN
                const el = player.element;
                const elData = ELEMENTS[el];
                const speedBonus = el === 'angin' ? 0.68 : 1;
                player.attackCd = Math.max(6, Math.round(w.cooldown * speedBonus / (player.amukTimer > 0 ? 1.35 : 1)));
                player.comboStep = (player.comboStep % 3) + 1;
                player.comboResetTimer = 45;
                playSound('keris');
                player.vx += player.facing * 5.2;

                slashArcs.push({
                    x: player.x + player.facing * 36,
                    y: player.y - player.h * 0.55,
                    facing: player.facing,
                    step: player.comboStep,
                    color: elData.glow,
                    isAmuk: player.amukTimer > 0,
                    life: 12, maxLife: 12
                });

                // ANGIN: Every Keris slash fires a fast piercing Wind Slash!
                if (el === 'angin') {
                    playSound('wind');
                    projectiles.push({
                        type: 'windSlash', fromPlayer: true,
                        x: player.x + player.facing * 42,
                        y: player.y - player.h * 0.55,
                        vx: player.facing * 18, vy: 0,
                        facing: player.facing,
                        damage: Math.round(28 * amukMult),
                        pierce: 4, hitIds: new Set(),
                        life: 38, color: '#34d399', elem: 'angin'
                    });
                }

                // MOD AMUK: Fires giant golden crescent wave
                if (player.amukTimer > 0) {
                    projectiles.push({
                        type: 'crescent', fromPlayer: true,
                        x: player.x + player.facing * 45,
                        y: player.y - player.h * 0.55,
                        vx: player.facing * 17, vy: 0,
                        facing: player.facing,
                        damage: 65, pierce: 6, hitIds: new Set(),
                        life: 45, color: '#fde047', elem: el
                    });
                }

                const range = el === 'api' ? 128 : (player.comboStep === 3 ? 118 : 96);
                let hitAny = false;
                for (let e of enemies) {
                    const dx = e.x - (player.x + player.facing * 20);
                    const dy = (e.y - e.h / 2) - (player.y - player.h / 2);
                    if (Math.abs(dx) < range + e.w / 2 && Math.abs(dy) < 78 + e.h / 2 && (dx * player.facing > -35)) {
                        const isCrit = Math.random() < (player.comboStep === 3 ? 0.55 : 0.28);
                        const baseDmg = (el === 'tanah' ? 32 : 25) + (player.comboStep === 3 ? 16 : 0);
                        const dmg = Math.round(baseDmg * (isCrit ? 1.65 : 1) * amukMult);
                        const armorBreak = (el === 'tanah');
                        damageEnemy(e, dmg, isCrit, player.facing * (el === 'tanah' ? 11 : 5), armorBreak);
                        hitAny = true;

                        // Apply 4 Element Passives
                        if (el === 'api') {
                            e.burnTimer = 180; // 3s burn DoT
                            spawnParticles(e.x, e.y - e.h / 2, '#f97316', 10, 5, 4);
                        } else if (el === 'air') {
                            e.slowTimer = 150; // 2.5s slow
                            player.hp = Math.min(player.maxHp, player.hp + 3); // Lifesteal
                            spawnParticles(e.x, e.y - e.h / 2, '#22d3ee', 10, 5, 4);
                        } else if (el === 'tanah') {
                            if (!e.isBoss) e.stunTimer = 50; // Short stun
                            addShake(6, 8);
                            spawnParticles(e.x, e.y - e.h / 2, '#fbbf24', 12, 6, 4);
                        } else if (el === 'angin') {
                            spawnParticles(e.x, e.y - e.h / 2, '#34d399', 8, 6, 3);
                        }

                        player.rage = Math.min(player.maxRage, player.rage + 7);
                        player.energy = Math.min(player.maxEnergy, player.energy + 6);
                    }
                }
                if (hitAny) {
                    hitstop = player.comboStep === 3 ? 4 : 2;
                    addShake(player.comboStep === 3 ? 7 : 3, 8);
                }
            } else if (w.type === 'laser') {
                // [2] SENAPANG LAZER SIBER
                player.attackCd = w.cooldown;
                player.recoil = 2.5;
                if (frameCount % 6 === 0) playSound('laser');
                addShake(2.2, 4);

                const startX = player.x + Math.cos(aimAngle) * 32;
                const startY = player.y - player.h * 0.55 + Math.sin(aimAngle) * 32;
                const beamLen = W * 1.1;
                const endX = startX + Math.cos(aimAngle) * beamLen;
                const endY = startY + Math.sin(aimAngle) * beamLen;

                activeLaserBeam = { x1: startX, y1: startY, x2: endX, y2: endY, life: 5 };

                for (let e of enemies) {
                    const ex = e.x, ey = e.y - e.h * 0.5;
                    const t = ((ex - startX) * (endX - startX) + (ey - startY) * (endY - startY)) / (beamLen * beamLen);
                    if (t >= 0 && t <= 1) {
                        const px = startX + t * (endX - startX);
                        const py = startY + t * (endY - startY);
                        if (Math.hypot(ex - px, ey - py) < Math.max(e.w, e.h) * 0.52) {
                            damageEnemy(e, Math.round(9 * amukMult), false, Math.cos(aimAngle) * 1.5, false);
                            spawnParticles(ex, ey, '#22d3ee', 3, 4, 3);
                        }
                    }
                }
            } else if (w.type === 'cluster') {
                // [3] PELANCAR BOM KLUSTER
                player.attackCd = w.cooldown;
                player.recoil = 10;
                playSound('bombLaunch');
                addShake(5, 8);

                projectiles.push({
                    type: 'clusterMain', fromPlayer: true,
                    x: player.x + player.facing * 26,
                    y: player.y - player.h * 0.65,
                    vx: Math.cos(aimAngle) * 13.5,
                    vy: Math.sin(aimAngle) * 13.5 - 5.5,
                    gravity: 0.36,
                    damage: Math.round(75 * amukMult),
                    radius: 115, life: 110, color: '#f97316'
                });
            } else if (w.type === 'railgun') {
                // [4] MERIAM RAILGUN
                player.attackCd = w.cooldown;
                player.recoil = 12;
                playSound('railgun');
                addShake(6, 8);

                projectiles.push({
                    type: 'railgun', fromPlayer: true,
                    x: player.x + Math.cos(aimAngle) * 32,
                    y: player.y - player.h * 0.55 + Math.sin(aimAngle) * 32,
                    vx: Math.cos(aimAngle) * 32,
                    vy: Math.sin(aimAngle) * 32,
                    angle: aimAngle,
                    damage: Math.round(72 * amukMult),
                    pierce: 6, hitIds: new Set(),
                    life: 40, color: '#34d399', armorBreak: true
                });
            } else if (w.type === 'rocket') {
                // [5] PELANCAR ROKET PLASMA
                player.attackCd = w.cooldown;
                player.recoil = 11;
                playSound('bombLaunch');
                addShake(6, 8);

                projectiles.push({
                    type: 'rocket', fromPlayer: true,
                    x: player.x + Math.cos(aimAngle) * 30,
                    y: player.y - player.h * 0.55 + Math.sin(aimAngle) * 30,
                    vx: Math.cos(aimAngle) * 16,
                    vy: Math.sin(aimAngle) * 16,
                    angle: aimAngle,
                    damage: Math.round(95 * amukMult),
                    radius: 135, life: 85, color: '#fb7185'
                });
            }
        }

        // ==========================================
        // 4 KUASA KHAS: [R] JURUS SAKTI, [F] LAZER, [G] BOM, [U] AMUK
        // ==========================================

        // [R] JURUS KERIS SAKTI (4 ELEMEN)
        window.triggerJurusSakti = function() {
            if (!player || gameState !== 'playing') return;
            if (player.jurusCd > 0 || player.energy < 40) return;

            player.jurusCd = player.jurusMaxCd;
            player.energy = Math.max(0, player.energy - 40);
            const el = player.element;
            const elData = ELEMENTS[el];
            const amukMult = player.amukTimer > 0 ? 2 : 1;

            addFloatingText(player.x, player.y - 110, `${elData.icon} ${elData.jurus}!`, elData.glow, 25);

            if (el === 'api') {
                // LETUSAN API NAGA: Giant Fire Wall sweeping across the road
                playSound('fire');
                playSound('explosion');
                addShake(12, 22);
                elementalEffects.push({
                    type: 'fireWall',
                    x: player.x + player.facing * 40,
                    y: GROUND_Y,
                    vx: player.facing * 12,
                    w: 110, h: 170,
                    damage: Math.round(48 * amukMult),
                    life: 70, maxLife: 70
                });
            } else if (el === 'air') {
                // TSUNAMI KERIS SAKTI: Screen-wide giant wave, pushback, freeze, +20% HP
                playSound('water');
                addShake(10, 25);
                player.hp = Math.min(player.maxHp, player.hp + Math.round(player.maxHp * 0.2));
                addFloatingText(player.x, player.y - 75, '+20% NYAWA!', '#34d399', 20);
                elementalEffects.push({
                    type: 'tsunami',
                    x: player.facing === 1 ? -120 : W + 120,
                    y: GROUND_Y,
                    vx: player.facing * 16,
                    w: 180, h: 240,
                    damage: Math.round(75 * amukMult),
                    hitIds: new Set(),
                    life: 95, maxLife: 95
                });
            } else if (el === 'tanah') {
                // GEMPA PAKU BUMI: Erupting row of giant rock spikes
                playSound('earth');
                playSound('explosion');
                addShake(16, 28);
                addShockwave(player.x, GROUND_Y, 220, '#fbbf24', 8);
                for (let i = 1; i <= 7; i++) {
                    elementalEffects.push({
                        type: 'earthSpike',
                        x: player.x + player.facing * (i * 85),
                        y: GROUND_Y,
                        w: 44, h: 0, maxH: 135 + (i % 2) * 35,
                        delay: i * 4,
                        damage: Math.round(95 * amukMult),
                        hitIds: new Set(),
                        life: 55, maxLife: 55
                    });
                }
            } else if (el === 'angin') {
                // PUTING BELIUNG KERIS: Moving tornado sucking enemies in & shredding
                playSound('wind');
                addShake(9, 25);
                elementalEffects.push({
                    type: 'tornado',
                    x: player.x + player.facing * 75,
                    y: GROUND_Y,
                    vx: player.facing * 5.2,
                    w: 115, h: 250,
                    damage: Math.round(22 * amukMult),
                    life: 165, maxLife: 165
                });
            }
        };

        // [F] PANCARAN LAZER NAGA
        window.triggerMegaLaser = function() {
            if (!player || gameState !== 'playing' || player.megaLaserCd > 0) return;
            player.megaLaserCd = player.megaLaserMaxCd;
            player.megaLaserActive = 150; // 2.5s
            player.invincible = Math.max(player.invincible, 40);
            playSound('megalaser');
            addShake(14, 150);
            addFloatingText(player.x, player.y - 108, '🐉 PANCARAN LAZER NAGA!', '#22d3ee', 26);
        };

        // [G] HUJAN BOM NUKLEAR MINI
        window.triggerCarpetBomb = function() {
            if (!player || gameState !== 'playing' || player.carpetBombCd > 0) return;
            player.carpetBombCd = player.carpetBombMaxCd;
            playSound('bombLaunch');
            addFloatingText(player.x, player.y - 108, '☢️ HUJAN BOM NUKLEAR MINI!', '#fb923c', 26);

            const spacing = W / 7;
            for (let i = 1; i <= 6; i++) {
                projectiles.push({
                    type: 'carpetBomb', fromPlayer: true,
                    x: spacing * i + (Math.random() - 0.5) * 40,
                    y: -70 - i * 55,
                    vx: (Math.random() - 0.5) * 1.2,
                    vy: 13.5 + Math.random() * 2.5,
                    gravity: 0.22,
                    damage: Math.round(140 * (player.amukTimer > 0 ? 2 : 1)),
                    radius: 155, life: 160, color: '#f97316'
                });
            }
        };

        // [U / Right-Click] MOD AMUK PENDEKAR MUKTAMAD
        window.triggerUltimate = function() {
            if (!player || gameState !== 'playing' || player.rage < player.maxRage) return;
            player.rage = 0;
            player.amukTimer = 480; // 8s
            player.invincible = 95;
            ultFlash = 32;
            lightningTimer = 26;
            hitstop = 6;
            addShake(18, 36);
            playSound('amukGong');
            addShockwave(player.x, player.y - 40, 340, '#fde047', 10);
            addFloatingText(player.x, player.y - 115, '🔥 MOD AMUK PENDEKAR MUKTAMAD! 🔥', '#fde047', 28);

            const elemColors = ['#ef4444', '#22d3ee', '#fbbf24', '#34d399'];
            for (let i = 0; i < 16; i++) {
                ultBlades.push({
                    x: (W / 16) * i + 25 + (Math.random() - 0.5) * 35,
                    y: -120 - Math.random() * 280,
                    vy: 25 + Math.random() * 10,
                    angle: Math.PI / 2 + (Math.random() - 0.5) * 0.2,
                    color: elemColors[i % 4],
                    life: 48
                });
            }

            for (let e of enemies) {
                damageEnemy(e, 220, true, (e.x > player.x ? 1 : -1) * 14, true);
                spawnParticles(e.x, e.y - e.h / 2, '#fbbf24', 18, 9, 5);
            }
            updateHUD();
        };

        function triggerDash() {
            if (!player || player.dashCd > 0) return;
            player.dashCd = 36;
            player.dashTimer = 11;
            player.invincible = Math.max(player.invincible, 18);
            player.vx = player.facing * (player.amukTimer > 0 ? 19 : 15);
            playSound('keris');
            spawnParticles(player.x, player.y - 30, ELEMENTS[player.element].glow, 12, 4, 3);
        }

        function explodeArea(x, y, radius, damage, isNuclear = false) {
            playSound('explosion');
            addShake(isNuclear ? 16 : 10, isNuclear ? 22 : 12);
            addShockwave(x, y, radius * 1.15, isNuclear ? '#fde047' : '#f97316', isNuclear ? 9 : 5);
            spawnParticles(x, y, '#f97316', isNuclear ? 34 : 20, isNuclear ? 12 : 8, isNuclear ? 6 : 4);
            spawnParticles(x, y, '#fde047', isNuclear ? 22 : 12, isNuclear ? 8 : 6, 4);

            for (let e of enemies) {
                const dist = Math.hypot(e.x - x, (e.y - e.h / 2) - y);
                if (dist < radius + e.w / 2) {
                    damageEnemy(e, damage, true, (e.x > x ? 1 : -1) * (isNuclear ? 12 : 8), true);
                }
            }
        }

        function damageEnemy(e, dmg, isCrit = false, knockback = 0, armorBreak = false) {
            // Triceratops front armor reduces non-armor-breaking attacks unless broken by Tanah/Explosions
            let finalDmg = dmg;
            if (e.type === 'triceratops' && !e.armorBroken) {
                if (armorBreak) {
                    e.armorBroken = true;
                    addFloatingText(e.x, e.y - e.h - 26, '🛡️ PERISAI PECAH!', '#fbbf24', 18);
                } else {
                    finalDmg = Math.max(4, Math.round(dmg * 0.35));
                }
            }

            e.hp -= finalDmg;
            e.hitFlash = 7;
            if (!e.isBoss) e.vx += knockback;
            playSound('hit');

            combo++;
            if (combo > maxCombo) maxCombo = combo;
            comboTimer = 150;

            if (player.amukTimer <= 0) {
                player.rage = Math.min(player.maxRage, player.rage + (isCrit ? 5 : 2.5));
            }

            addFloatingText(
                e.x + (Math.random() - 0.5) * 24,
                e.y - e.h - 10,
                isCrit ? `KRITIKAL! -${finalDmg}` : `-${finalDmg}`,
                isCrit ? '#fde047' : '#ffffff',
                isCrit ? 22 : 16
            );
            spawnParticles(e.x, e.y - e.h / 2, isCrit ? '#fbbf24' : '#ef4444', isCrit ? 12 : 7, 6, 4);

            if (e.hp <= 0) killEnemy(e);
        }

        function killEnemy(e) {
            kills++;
            score += e.scoreVal + combo * 10;
            spawnParticles(e.x, e.y - e.h / 2, '#ef4444', 22, 8, 5);
            spawnParticles(e.x, e.y - e.h / 2, '#f97316', 14, 6, 4);

            if (e.isBoss) {
                playSound('explosion');
                addShake(20, 35);
                addShockwave(e.x, e.y - 80, 260, '#ef4444', 10);
                bossActive = null;
                bossHud.classList.add('hidden');
                addFloatingText(e.x, e.y - 130, 'RAJA T-REX TUMBANG! +2000', '#fde047', 28);
            }

            if (Math.random() < 0.3 || e.isBoss) {
                const pType = Math.random() < 0.55 ? 'hp' : 'rage';
                pickups.push({ x: e.x, y: Math.min(e.y - 20, GROUND_Y - 15), vy: -5, type: pType, life: 450 });
            }
        }

        function damagePlayer(dmg) {
            if (player.invincible > 0 || gameState !== 'playing') return;
            player.hp -= dmg;
            player.invincible = 40;
            combo = 0;
            addShake(9, 12);
            playSound('hit');
            addFloatingText(player.x, player.y - player.h - 10, `-${dmg}`, '#f87171', 20);
            spawnParticles(player.x, player.y - player.h / 2, '#ef4444', 12, 5, 4);
            if (player.hp <= 0) { player.hp = 0; gameOver(); }
            updateHUD();
        }

        function gameOver() {
            gameState = 'gameover';
            document.getElementById('finalScore').textContent = score;
            document.getElementById('finalWave').textContent = wave;
            document.getElementById('finalKills').textContent = kills;
            document.getElementById('finalCombo').textContent = maxCombo;
            gameOverScreen.classList.remove('hidden');
            touchControls.classList.add('hidden');
        }

        // ==========================================
        // MAIN UPDATE LOOP
        // ==========================================
        function update() {
            if (gameState !== 'playing') return;
            frameCount++;

            if (hitstop > 0) { hitstop--; return; }
            if (shakeTime > 0) shakeTime--;
            if (ultFlash > 0) ultFlash--;
            if (lightningTimer > 0) lightningTimer--;
            if (comboTimer > 0) { comboTimer--; if (comboTimer === 0) combo = 0; }

            // Atmosphere
            for (let emb of embers) {
                emb.x += emb.vx; emb.y += emb.vy;
                if (emb.y > H + 10) { emb.y = -10; emb.x = Math.random() * W; }
                if (emb.x < -10) emb.x = W + 10;
            }
            for (let d of drones) {
                d.x += d.vx; d.blink += 0.1;
                if (d.x < -60) d.x = W + 60;
                if (d.x > W + 60) d.x = -60;
            }

            // Player Timers & Energy Regen
            if (player.attackCd > 0) player.attackCd--;
            if (player.dashCd > 0) player.dashCd--;
            if (player.invincible > 0) player.invincible--;
            if (player.recoil > 0) player.recoil *= 0.8;
            if (player.jurusCd > 0) player.jurusCd--;
            if (player.megaLaserCd > 0) player.megaLaserCd--;
            if (player.carpetBombCd > 0) player.carpetBombCd--;
            if (player.energy < player.maxEnergy) player.energy = Math.min(player.maxEnergy, player.energy + 0.16);

            if (player.amukTimer > 0) {
                player.amukTimer--;
                if (frameCount % 3 === 0) {
                    spawnParticles(player.x + (Math.random() - 0.5) * 30, player.y - Math.random() * 65, '#fbbf24', 1, 2.5, 4);
                }
                if (Math.random() < 0.03) lightningTimer = 6;
            }
            if (player.comboResetTimer > 0) {
                player.comboResetTimer--;
                if (player.comboResetTimer === 0) player.comboStep = 0;
            }

            // Active Mega Laser
            if (player.megaLaserActive > 0) {
                player.megaLaserActive--;
                const beamY = player.y - player.h * 0.55;
                if (frameCount % 4 === 0) {
                    const amukMult = player.amukTimer > 0 ? 2 : 1;
                    for (let e of enemies) {
                        const inDir = (player.facing === 1 && e.x > player.x - 20) || (player.facing === -1 && e.x < player.x + 20);
                        if (inDir && Math.abs((e.y - e.h / 2) - beamY) < 88 + e.h / 2) {
                            damageEnemy(e, Math.round(18 * amukMult), false, player.facing * 5.5, true);
                            spawnParticles(e.x, e.y - e.h / 2, '#22d3ee', 4, 6, 4);
                        }
                    }
                }
            }

            // Player Movement + Double Jump
            const moveLeft = keys['KeyA'] || keys['ArrowLeft'];
            const moveRight = keys['KeyD'] || keys['ArrowRight'];
            const jumpKey = keys['KeyW'] || keys['ArrowUp'] || keys['Space'];

            if (player.dashTimer > 0) {
                player.dashTimer--;
                player.afterimages.push({ x: player.x, y: player.y, facing: player.facing, life: 10 });
            } else {
                const baseSpeed = player.amukTimer > 0 ? 9.5 : (player.element === 'angin' ? 7.4 : 6.4);
                const speed = player.megaLaserActive > 0 ? baseSpeed * 0.35 : baseSpeed;
                if (moveLeft) { player.vx = -speed; if (player.megaLaserActive <= 0) player.facing = -1; }
                else if (moveRight) { player.vx = speed; if (player.megaLaserActive <= 0) player.facing = 1; }
                else { player.vx *= 0.72; }
            }

            if (jumpKey && !player.jumpPressed && player.jumpsLeft > 0) {
                player.vy = player.amukTimer > 0 ? -16 : -14.5;
                player.onGround = false;
                player.jumpsLeft--;
                player.jumpPressed = true;
                spawnParticles(player.x, player.y, player.jumpsLeft === 0 ? '#38bdf8' : '#94a3b8', 7, 3, 3);
            }
            if (!jumpKey) player.jumpPressed = false;

            player.vy += 0.72;
            player.x += player.vx;
            player.y += player.vy;

            if (player.y >= GROUND_Y) {
                player.y = GROUND_Y;
                player.vy = 0;
                player.onGround = true;
                player.jumpsLeft = 2;
            }
            player.x = Math.max(30, Math.min(W - 30, player.x));

            if (keys['KeyJ'] || mouse.down) performAttack();
            if (activeLaserBeam) { activeLaserBeam.life--; if (activeLaserBeam.life <= 0) activeLaserBeam = null; }

            if (Math.abs(player.vx) > 0.5 && player.onGround) player.animTimer += 0.25;
            else player.animTimer += 0.06;

            for (let i = player.afterimages.length - 1; i >= 0; i--) {
                player.afterimages[i].life--;
                if (player.afterimages[i].life <= 0) player.afterimages.splice(i, 1);
            }

            // Wave Spawner
            if (waveEnemiesToSpawn > 0) {
                spawnTimer--;
                if (spawnTimer <= 0 && enemies.length < 8) {
                    spawnEnemy();
                    waveEnemiesToSpawn--;
                    spawnTimer = Math.max(35, 105 - wave * 6);
                }
            } else if (enemies.length === 0) {
                startWave(wave + 1);
            }

            // Update Elemental Effects (Jurus Sakti [R])
            for (let i = elementalEffects.length - 1; i >= 0; i--) {
                const ef = elementalEffects[i];
                if (ef.delay && ef.delay > 0) { ef.delay--; continue; }
                ef.life--;

                if (ef.type === 'fireWall') {
                    ef.x += ef.vx;
                    if (frameCount % 2 === 0) spawnParticles(ef.x, GROUND_Y - Math.random() * 120, '#f97316', 4, 5, 5);
                    if (frameCount % 6 === 0) {
                        for (let e of enemies) {
                            if (Math.abs(e.x - ef.x) < ef.w * 0.65 && e.y > GROUND_Y - ef.h) {
                                damageEnemy(e, ef.damage, true, Math.sign(ef.vx) * 6, true);
                                e.burnTimer = 240;
                            }
                        }
                    }
                } else if (ef.type === 'tsunami') {
                    ef.x += ef.vx;
                    if (frameCount % 2 === 0) spawnParticles(ef.x, GROUND_Y - Math.random() * 180, '#22d3ee', 4, 6, 4);
                    for (let e of enemies) {
                        if (!ef.hitIds.has(e) && Math.abs(e.x - ef.x) < ef.w * 0.6) {
                            ef.hitIds.add(e);
                            damageEnemy(e, ef.damage, true, Math.sign(ef.vx) * 16, false);
                            e.freezeTimer = 110; // Freeze
                            e.slowTimer = 200;
                        }
                    }
                } else if (ef.type === 'earthSpike') {
                    ef.h = Math.min(ef.maxH, ef.h + 26);
                    for (let e of enemies) {
                        if (!ef.hitIds.has(e) && Math.abs(e.x - ef.x) < ef.w + e.w * 0.35 && e.y > GROUND_Y - ef.h) {
                            ef.hitIds.add(e);
                            damageEnemy(e, ef.damage, true, 0, true);
                            if (!e.isBoss) { e.vy = -13; e.stunTimer = 70; }
                            spawnParticles(ef.x, GROUND_Y - 40, '#fbbf24', 10, 6, 4);
                        }
                    }
                } else if (ef.type === 'tornado') {
                    ef.x += ef.vx;
                    if (frameCount % 2 === 0) spawnParticles(ef.x + (Math.random() - 0.5) * 60, GROUND_Y - Math.random() * 190, '#34d399', 3, 5, 3);
                    for (let e of enemies) {
                        const dist = Math.abs(e.x - ef.x);
                        if (dist < 170) {
                            if (!e.isBoss) e.x += (ef.x - e.x) * 0.14; // Pull in
                            if (frameCount % 9 === 0 && dist < 85) {
                                damageEnemy(e, ef.damage, false, 0, false);
                            }
                        }
                    }
                }

                if (ef.life <= 0) elementalEffects.splice(i, 1);
            }

            // Update Enemies
            for (let i = enemies.length - 1; i >= 0; i--) {
                const e = enemies[i];
                if (e.hp <= 0) { enemies.splice(i, 1); continue; }
                if (e.hitFlash > 0) e.hitFlash--;
                if (e.attackCd > 0) e.attackCd--;

                // Status Effects
                if (e.burnTimer > 0) {
                    e.burnTimer--;
                    if (frameCount % 25 === 0) {
                        e.hp -= 8;
                        spawnParticles(e.x, e.y - e.h / 2, '#f97316', 4, 3, 3);
                        addFloatingText(e.x, e.y - e.h, '🔥 -8', '#fb923c', 13);
                        if (e.hp <= 0) { killEnemy(e); enemies.splice(i, 1); continue; }
                    }
                }
                if (e.slowTimer > 0) e.slowTimer--;
                if (e.freezeTimer > 0) { e.freezeTimer--; continue; }
                if (e.stunTimer > 0) {
                    e.stunTimer--;
                    if (e.type !== 'pterodactyl') {
                        e.vy += 0.65; e.y += e.vy;
                        if (e.y >= GROUND_Y) { e.y = GROUND_Y; e.vy = 0; }
                    }
                    continue;
                }

                const spdMult = e.slowTimer > 0 ? 0.5 : 1;
                e.anim += 0.15 * spdMult;
                const dx = player.x - e.x;
                if (e.type !== 'triceratops' || e.chargeTimer <= 0) e.facing = dx >= 0 ? 1 : -1;

                if (e.type === 'raptor') {
                    if (Math.abs(dx) > 48) e.vx += (e.facing * e.speed * spdMult - e.vx) * 0.15;
                    else { e.vx *= 0.8; if (e.attackCd <= 0) { damagePlayer(e.damage); e.attackCd = 55; } }
                    e.x += e.vx;
                } else if (e.type === 'sabertooth') {
                    if (e.pounceCd > 0) e.pounceCd--;
                    if (Math.abs(dx) < 240 && Math.abs(dx) > 80 && e.pounceCd <= 0 && e.y >= GROUND_Y) {
                        e.vy = -10.5; e.vx = e.facing * 10 * spdMult; e.pounceCd = 130;
                    } else if (e.y >= GROUND_Y) {
                        e.vx += (e.facing * e.speed * spdMult - e.vx) * 0.12;
                    }
                    e.vy += 0.6; e.x += e.vx; e.y += e.vy;
                    if (e.y >= GROUND_Y) { e.y = GROUND_Y; e.vy = 0; }
                    if (Math.abs(dx) < 55 && Math.abs(player.y - e.y) < 50 && e.attackCd <= 0) {
                        damagePlayer(e.damage); e.attackCd = 60;
                    }
                } else if (e.type === 'triceratops') {
                    if (e.chargeCd > 0) e.chargeCd--;
                    if (e.chargeTimer > 0) {
                        e.chargeTimer--;
                        e.vx = e.facing * e.chargeSpeed * spdMult;
                        if (frameCount % 3 === 0) spawnParticles(e.x, GROUND_Y, '#94a3b8', 2, 3, 3);
                    } else if (Math.abs(dx) < 360 && e.chargeCd <= 0) {
                        e.chargeTimer = 45; e.chargeCd = 150; playSound('roar');
                    } else {
                        e.vx += (e.facing * e.speed * spdMult - e.vx) * 0.12;
                    }
                    e.x += e.vx;
                    if (Math.abs(dx) < 68 && Math.abs(player.y - e.y) < 55 && e.attackCd <= 0) {
                        damagePlayer(e.damage); e.attackCd = 65;
                    }
                } else if (e.type === 'pterodactyl') {
                    e.x += e.facing * e.speed * spdMult;
                    e.y = e.baseY + Math.sin(e.anim * 0.5) * 30;
                    if (e.attackCd <= 0 && Math.abs(dx) < 440) {
                        const ang = Math.atan2((player.y - 35) - e.y, player.x - e.x);
                        projectiles.push({
                            type: 'acid', fromPlayer: false,
                            x: e.x, y: e.y + 10,
                            vx: Math.cos(ang) * 7.5, vy: Math.sin(ang) * 7.5,
                            damage: 12, life: 110, color: '#a3e635'
                        });
                        e.attackCd = 110;
                    }
                } else if (e.type === 'trex') {
                    if (Math.abs(dx) > 108) e.x += e.facing * e.speed * spdMult;
                    else if (e.attackCd <= 0) {
                        damagePlayer(e.damage); addShake(10, 12); e.attackCd = 70;
                    }
                    // Stomp Quake
                    e.stompCd--;
                    if (e.stompCd <= 0) {
                        playSound('earth'); addShake(14, 18);
                        addShockwave(e.x, GROUND_Y, 260, '#ef4444', 8);
                        if (player.onGround && Math.abs(player.x - e.x) < 250) damagePlayer(18);
                        e.stompCd = 220;
                    }
                    // Plasma Roar
                    e.specialCd--;
                    if (e.specialCd <= 0) {
                        playSound('roar'); addShake(10, 15);
                        for (let k = -1; k <= 1; k++) {
                            const ang = Math.atan2((player.y - 35) - (e.y - 115), player.x - e.x) + k * 0.18;
                            projectiles.push({
                                type: 'magma', fromPlayer: false,
                                x: e.x + e.facing * 50, y: e.y - 115,
                                vx: Math.cos(ang) * 8.5, vy: Math.sin(ang) * 8.5,
                                damage: 18, life: 120, color: '#f97316'
                            });
                        }
                        e.specialCd = 150;
                    }
                }
            }

            // Update Projectiles
            for (let i = projectiles.length - 1; i >= 0; i--) {
                const p = projectiles[i];
                if (p.gravity) p.vy += p.gravity;
                p.x += p.vx; p.y += p.vy; p.life--;

                if ((p.type === 'clusterMain' || p.type === 'carpetBomb' || p.type === 'rocket') && frameCount % 2 === 0) {
                    spawnParticles(p.x, p.y, p.color, 2, 2, 4);
                }

                let remove = p.life <= 0 || p.x < -120 || p.x > W + 120 || p.y > GROUND_Y + 25;

                if (p.fromPlayer) {
                    let hitEnemy = null;
                    for (let e of enemies) {
                        if (p.hitIds && p.hitIds.has(e)) continue;
                        if (Math.abs(p.x - e.x) < e.w / 2 + 16 && p.y > e.y - e.h - 14 && p.y < e.y + 14) {
                            hitEnemy = e; break;
                        }
                    }

                    if (p.type === 'clusterMain' && (hitEnemy || p.y >= GROUND_Y)) {
                        const ex = p.x, ey = Math.min(p.y, GROUND_Y);
                        explodeArea(ex, ey, p.radius, p.damage, false);
                        for (let m = 0; m < 4; m++) {
                            projectiles.push({
                                type: 'clusterMini', fromPlayer: true,
                                x: ex, y: ey - 10,
                                vx: -6 + m * 4 + (Math.random() - 0.5) * 2,
                                vy: -8 - Math.random() * 4,
                                gravity: 0.42, damage: Math.round(p.damage * 0.55),
                                radius: 75, life: 70, color: '#fbbf24'
                            });
                        }
                        remove = true;
                    } else if ((p.type === 'clusterMini' || p.type === 'rocket') && (hitEnemy || p.y >= GROUND_Y)) {
                        explodeArea(p.x, Math.min(p.y, GROUND_Y), p.radius, p.damage, false);
                        remove = true;
                    } else if (p.type === 'carpetBomb' && (hitEnemy || p.y >= GROUND_Y)) {
                        explodeArea(p.x, Math.min(p.y, GROUND_Y), p.radius, p.damage, true);
                        remove = true;
                    } else if (hitEnemy) {
                        const isCrit = Math.random() < 0.28;
                        damageEnemy(hitEnemy, Math.round(p.damage * (isCrit ? 1.5 : 1)), isCrit, Math.sign(p.vx) * 4, !!p.armorBreak);
                        if (p.hitIds) p.hitIds.add(hitEnemy);
                        p.pierce--;
                        if (p.pierce <= 0) remove = true;
                    }
                } else {
                    if (Math.abs(p.x - player.x) < 26 && p.y > player.y - player.h && p.y < player.y) {
                        damagePlayer(p.damage);
                        remove = true;
                    }
                }
                if (remove) projectiles.splice(i, 1);
            }

            // Pickups
            for (let i = pickups.length - 1; i >= 0; i--) {
                const pk = pickups[i];
                pk.vy += 0.35; pk.y += pk.vy;
                if (pk.y >= GROUND_Y - 12) { pk.y = GROUND_Y - 12; pk.vy = 0; }
                pk.life--;
                if (Math.abs(pk.x - player.x) < 38 && Math.abs(pk.y - (player.y - 30)) < 45) {
                    playSound('pickup');
                    if (pk.type === 'hp') {
                        player.hp = Math.min(player.maxHp, player.hp + 28);
                        addFloatingText(player.x, player.y - 80, '+28 NYAWA', '#34d399', 18);
                    } else {
                        player.rage = Math.min(player.maxRage, player.rage + 30);
                        addFloatingText(player.x, player.y - 80, '+30 AMUK', '#fde047', 18);
                    }
                    pickups.splice(i, 1);
                } else if (pk.life <= 0) pickups.splice(i, 1);
            }

            // FX Updates
            for (let i = slashArcs.length - 1; i >= 0; i--) { slashArcs[i].life--; if (slashArcs[i].life <= 0) slashArcs.splice(i, 1); }
            for (let i = ultBlades.length - 1; i >= 0; i--) { ultBlades[i].y += ultBlades[i].vy; ultBlades[i].life--; if (ultBlades[i].life <= 0) ultBlades.splice(i, 1); }
            for (let i = shockwaves.length - 1; i >= 0; i--) {
                const sw = shockwaves[i]; sw.radius += (sw.maxRadius - sw.radius) * 0.22; sw.alpha -= 0.055;
                if (sw.alpha <= 0) shockwaves.splice(i, 1);
            }
            for (let i = particles.length - 1; i >= 0; i--) {
                const pt = particles[i]; pt.x += pt.vx; pt.y += pt.vy; pt.vy += pt.gravity; pt.life--;
                if (pt.life <= 0) particles.splice(i, 1);
            }
            for (let i = floatingTexts.length - 1; i >= 0; i--) {
                const ft = floatingTexts[i]; ft.y += ft.vy; ft.life--;
                if (ft.life <= 0) floatingTexts.splice(i, 1);
            }

            updateHUD();
        }

        // ==========================================
        // HUD UPDATE
        // ==========================================
        function updateHUD() {
            if (!player) return;
            document.getElementById('hpBar').style.width = `${(player.hp / player.maxHp) * 100}%`;
            document.getElementById('hpText').textContent = `${Math.ceil(player.hp)} / ${player.maxHp}`;

            const engPct = Math.floor((player.energy / player.maxEnergy) * 100);
            document.getElementById('energyBar').style.width = `${engPct}%`;
            document.getElementById('energyText').textContent = `${engPct}%`;

            const ragePct = Math.floor((player.rage / player.maxRage) * 100);
            document.getElementById('rageBar').style.width = `${ragePct}%`;
            document.getElementById('rageText').textContent = ragePct >= 100 ? 'SEDIA!' : `${ragePct}%`;
            document.getElementById('rageContainer').classList.toggle('rage-ready', ragePct >= 100);

            const amukHud = document.getElementById('amukActiveHud');
            if (player.amukTimer > 0) {
                amukHud.classList.remove('hidden');
                document.getElementById('amukTimerText').textContent = (player.amukTimer / 60).toFixed(1) + 's';
            } else {
                amukHud.classList.add('hidden');
            }

            // Skill Buttons
            const btnJurus = document.getElementById('btnSkillJurus');
            const cdJurusText = document.getElementById('cdJurusText');
            if (player.jurusCd <= 0 && player.energy >= 40) {
                cdJurusText.textContent = 'SEDIA!';
                btnJurus.classList.add('ready-elem');
            } else {
                cdJurusText.textContent = player.jurusCd > 0 ? Math.ceil(player.jurusCd / 60) + 's' : '40% TENAGA';
                btnJurus.classList.remove('ready-elem');
            }

            const btnLaser = document.getElementById('btnSkillLaser');
            const cdLaserText = document.getElementById('cdLaserText');
            if (player.megaLaserCd <= 0) { cdLaserText.textContent = 'SEDIA!'; btnLaser.classList.add('ready-cyan'); }
            else { cdLaserText.textContent = Math.ceil(player.megaLaserCd / 60) + 's'; btnLaser.classList.remove('ready-cyan'); }

            const btnBomb = document.getElementById('btnSkillBomb');
            const cdBombText = document.getElementById('cdBombText');
            if (player.carpetBombCd <= 0) { cdBombText.textContent = 'SEDIA!'; btnBomb.classList.add('ready-orange'); }
            else { cdBombText.textContent = Math.ceil(player.carpetBombCd / 60) + 's'; btnBomb.classList.remove('ready-orange'); }

            const btnAmuk = document.getElementById('btnSkillAmuk');
            const cdAmukText = document.getElementById('cdAmukText');
            if (ragePct >= 100) {
                cdAmukText.textContent = 'AKTIFKAN!'; cdAmukText.className = 'text-[9px] font-bold text-yellow-300';
                btnAmuk.classList.add('ready-gold');
            } else {
                cdAmukText.textContent = ragePct + '%'; cdAmukText.className = 'text-[9px] font-bold text-slate-400';
                btnAmuk.classList.remove('ready-gold');
            }

            document.getElementById('waveText').textContent = `GELOMBANG ${wave}`;
            document.getElementById('scoreText').textContent = score;

            const comboBox = document.getElementById('comboBox');
            if (combo >= 2) { comboBox.classList.remove('hidden'); document.getElementById('comboText').textContent = `KOMBO x${combo}!`; }
            else comboBox.classList.add('hidden');

            if (bossActive) {
                document.getElementById('bossHpBar').style.width = `${Math.max(0, (bossActive.hp / bossActive.maxHp) * 100)}%`;
                document.getElementById('bossHpText').textContent = `${Math.max(0, Math.ceil(bossActive.hp))} / ${bossActive.maxHp}`;
            }
        }

        // ==========================================
        // RENDERING
        // ==========================================
        function drawKualaLumpurBackground() {
            const isAmukSky = player && player.amukTimer > 0;
            const skyGrad = ctx.createLinearGradient(0, 0, 0, GROUND_Y);
            if (isAmukSky) {
                skyGrad.addColorStop(0, '#2a0505'); skyGrad.addColorStop(0.45, '#7f1d1d');
                skyGrad.addColorStop(0.8, '#b45309'); skyGrad.addColorStop(1, '#f59e0b');
            } else {
                skyGrad.addColorStop(0, '#070314'); skyGrad.addColorStop(0.45, '#1b0e36');
                skyGrad.addColorStop(0.78, '#451a3e'); skyGrad.addColorStop(1, '#7c2d12');
            }
            ctx.fillStyle = skyGrad;
            ctx.fillRect(0, 0, W, GROUND_Y);

            if (lightningTimer > 0 && frameCount % 3 === 0) {
                ctx.save();
                ctx.strokeStyle = '#fef08a'; ctx.shadowColor = '#f59e0b'; ctx.shadowBlur = 20; ctx.lineWidth = 3;
                let lx = Math.random() * W;
                ctx.beginPath(); ctx.moveTo(lx, 0);
                for (let ly = 40; ly < GROUND_Y; ly += 45) { lx += (Math.random() - 0.5) * 60; ctx.lineTo(lx, ly); }
                ctx.stroke(); ctx.restore();
            }

            // Moon
            ctx.save();
            const moonGrad = ctx.createRadialGradient(W * 0.78, H * 0.2, 10, W * 0.78, H * 0.2, 120);
            moonGrad.addColorStop(0, isAmukSky ? 'rgba(253,224,71,0.95)' : 'rgba(254,240,138,0.88)');
            moonGrad.addColorStop(0.35, isAmukSky ? 'rgba(239,68,68,0.5)' : 'rgba(251,146,60,0.32)');
            moonGrad.addColorStop(1, 'rgba(251,146,60,0)');
            ctx.fillStyle = moonGrad;
            ctx.beginPath(); ctx.arc(W * 0.78, H * 0.2, 120, 0, Math.PI * 2); ctx.fill();
            ctx.restore();

            const px = player ? (player.x - W / 2) * 0.04 : 0;

            // Far Layer: Merdeka 118, Menara KL, Exchange 106
            ctx.save(); ctx.translate(-px * 0.5, 0);
            const m118X = W * 0.16;
            ctx.fillStyle = '#140c29';
            ctx.beginPath();
            ctx.moveTo(m118X - 38, GROUND_Y); ctx.lineTo(m118X - 24, GROUND_Y - 255);
            ctx.lineTo(m118X + 6, GROUND_Y - 305); ctx.lineTo(m118X + 10, GROUND_Y - 390);
            ctx.lineTo(m118X + 14, GROUND_Y - 305); ctx.lineTo(m118X + 34, GROUND_Y - 225);
            ctx.lineTo(m118X + 42, GROUND_Y); ctx.closePath(); ctx.fill();
            ctx.strokeStyle = 'rgba(56,189,248,0.35)'; ctx.lineWidth = 1.5; ctx.stroke();

            const klTowerX = W * 0.35;
            ctx.fillStyle = '#170f2e';
            ctx.fillRect(klTowerX - 7, GROUND_Y - 245, 14, 245);
            ctx.beginPath();
            ctx.moveTo(klTowerX - 24, GROUND_Y - 225); ctx.lineTo(klTowerX + 24, GROUND_Y - 225);
            ctx.lineTo(klTowerX + 18, GROUND_Y - 258); ctx.lineTo(klTowerX - 18, GROUND_Y - 258);
            ctx.closePath(); ctx.fill();
            ctx.fillStyle = '#38bdf8'; ctx.fillRect(klTowerX - 20, GROUND_Y - 244, 40, 3);
            ctx.fillStyle = '#170f2e'; ctx.fillRect(klTowerX - 2, GROUND_Y - 335, 4, 80);
            ctx.fillStyle = frameCount % 40 < 20 ? '#ef4444' : '#7f1d1d';
            ctx.beginPath(); ctx.arc(klTowerX, GROUND_Y - 337, 3, 0, Math.PI * 2); ctx.fill();

            const trxX = W * 0.84;
            ctx.fillStyle = '#160d2b';
            ctx.fillRect(trxX - 30, GROUND_Y - 285, 60, 285);
            ctx.fillStyle = 'rgba(251,191,36,0.28)';
            ctx.beginPath();
            ctx.moveTo(trxX - 30, GROUND_Y - 285); ctx.lineTo(trxX - 18, GROUND_Y - 325);
            ctx.lineTo(trxX + 18, GROUND_Y - 325); ctx.lineTo(trxX + 30, GROUND_Y - 285);
            ctx.closePath(); ctx.fill();
            ctx.restore();

            // Mid Layer: KLCC Twin Towers
            ctx.save(); ctx.translate(-px, 0);
            const klccX = W * 0.56, towerW = 34, towerH = 305, gap = 58;
            function drawPetronas(cx) {
                ctx.fillStyle = '#1e1b3a';
                ctx.fillRect(cx - towerW / 2, GROUND_Y - towerH * 0.65, towerW, towerH * 0.65);
                ctx.fillRect(cx - towerW * 0.4, GROUND_Y - towerH * 0.82, towerW * 0.8, towerH * 0.2);
                ctx.fillRect(cx - towerW * 0.28, GROUND_Y - towerH * 0.94, towerW * 0.56, towerH * 0.14);
                ctx.fillStyle = '#e2e8f0'; ctx.fillRect(cx - 2, GROUND_Y - towerH - 55, 4, 65);
                ctx.fillStyle = 'rgba(186,230,253,0.35)';
                for (let y = GROUND_Y - 20; y > GROUND_Y - towerH * 0.92; y -= 14) {
                    const bw = y < GROUND_Y - towerH * 0.82 ? towerW * 0.5 : (y < GROUND_Y - towerH * 0.65 ? towerW * 0.72 : towerW * 0.9);
                    ctx.fillRect(cx - bw / 2, y, bw, 3);
                }
            }
            drawPetronas(klccX - gap / 2); drawPetronas(klccX + gap / 2);
            const bridgeY = GROUND_Y - 142;
            ctx.fillStyle = '#38bdf8'; ctx.fillRect(klccX - gap / 2 + 12, bridgeY, gap - 24, 9);
            ctx.strokeStyle = '#94a3b8'; ctx.lineWidth = 2;
            ctx.beginPath(); ctx.moveTo(klccX - gap / 2 + 16, bridgeY + 45); ctx.lineTo(klccX, bridgeY + 9); ctx.lineTo(klccX + gap / 2 - 16, bridgeY + 45); ctx.stroke();

            // Street Lamps
            for (let lx = 80; lx < W; lx += 220) {
                ctx.fillStyle = '#334155'; ctx.fillRect(lx, GROUND_Y - 88, 4, 88);
                ctx.fillStyle = '#38bdf8'; ctx.fillRect(lx - 6, GROUND_Y - 90, 16, 4);
            }
            ctx.restore();

            for (let d of drones) {
                ctx.fillStyle = '#334155'; ctx.fillRect(d.x - 10, d.y - 3, 20, 6);
                ctx.fillStyle = Math.sin(d.blink) > 0 ? '#ef4444' : '#38bdf8';
                ctx.beginPath(); ctx.arc(d.x, d.y + 3, 2.5, 0, Math.PI * 2); ctx.fill();
            }

            // Road
            const roadGrad = ctx.createLinearGradient(0, GROUND_Y, 0, H);
            roadGrad.addColorStop(0, '#1e293b'); roadGrad.addColorStop(0.2, '#0f172a'); roadGrad.addColorStop(1, '#020617');
            ctx.fillStyle = roadGrad; ctx.fillRect(0, GROUND_Y, W, H - GROUND_Y);
            ctx.fillStyle = isAmukSky ? '#ef4444' : '#f59e0b'; ctx.fillRect(0, GROUND_Y, W, 3);
            ctx.fillStyle = 'rgba(251,191,36,0.45)';
            for (let rx = 20; rx < W; rx += 95) ctx.fillRect(rx, GROUND_Y + 34, 48, 6);

            for (let emb of embers) {
                ctx.fillStyle = emb.color; ctx.globalAlpha = emb.alpha;
                ctx.fillRect(emb.x, emb.y, emb.size, emb.size * 2.5);
            }
            ctx.globalAlpha = 1;
        }

        function drawPlayer(p, alpha = 1) {
            ctx.save();
            ctx.globalAlpha = alpha * (p.invincible > 0 && frameCount % 6 < 3 ? 0.55 : 1);
            ctx.translate(p.x, p.y);
            const elData = ELEMENTS[p.element];

            if (p.amukTimer > 0 && alpha === 1) {
                const auraGrad = ctx.createRadialGradient(0, -40, 10, 0, -40, 66 + Math.sin(frameCount * 0.3) * 8);
                auraGrad.addColorStop(0, 'rgba(253,224,71,0.65)');
                auraGrad.addColorStop(0.5, 'rgba(249,115,22,0.35)');
                auraGrad.addColorStop(1, 'rgba(239,68,68,0)');
                ctx.fillStyle = auraGrad;
                ctx.beginPath(); ctx.arc(0, -40, 74, 0, Math.PI * 2); ctx.fill();
            }

            ctx.scale(p.facing, 1);
            const bob = p.onGround ? Math.sin(p.animTimer) * 3 : 0;
            const legSwing = Math.abs(p.vx) > 0.5 && p.onGround ? Math.sin(p.animTimer * 2) * 12 : 0;

            ctx.fillStyle = 'rgba(0,0,0,0.45)';
            ctx.beginPath(); ctx.ellipse(0, 2, 22, 6, 0, 0, Math.PI * 2); ctx.fill();

            // Legs
            ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 9; ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(-6, -26 + bob); ctx.lineTo(-8 - legSwing, -4);
            ctx.moveTo(6, -26 + bob); ctx.lineTo(8 + legSwing, -4);
            ctx.stroke();

            ctx.strokeStyle = p.amukTimer > 0 ? '#fde047' : elData.glow; ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(-8 - legSwing * 0.7, -14); ctx.lineTo(-8 - legSwing, -5);
            ctx.moveTo(8 + legSwing * 0.7, -14); ctx.lineTo(8 + legSwing, -5);
            ctx.stroke();

            // Torso & Sampin
            ctx.fillStyle = '#111827';
            ctx.beginPath(); ctx.roundRect(-14, -56 + bob, 28, 32, 6); ctx.fill();
            ctx.strokeStyle = '#f59e0b'; ctx.lineWidth = 2; ctx.stroke();
            ctx.fillStyle = '#b45309'; ctx.fillRect(-15, -34 + bob, 30, 11);
            ctx.fillStyle = '#fde047'; ctx.fillRect(-15, -31 + bob, 30, 2);

            // Elemental Core
            ctx.fillStyle = elData.glow;
            ctx.beginPath(); ctx.arc(4, -44 + bob, 4.5, 0, Math.PI * 2); ctx.fill();

            // Head & Visor
            ctx.fillStyle = '#d6a37a';
            ctx.beginPath(); ctx.arc(0, -64 + bob, 11, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = p.amukTimer > 0 ? '#ef4444' : elData.glow;
            ctx.fillRect(2, -67 + bob, 10, 4);

            // TANJAK HITAM-EMAS
            ctx.save(); ctx.translate(0, -72 + bob);
            ctx.fillStyle = '#09090b'; ctx.strokeStyle = '#fbbf24'; ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(-13, 2); ctx.lineTo(13, 2); ctx.lineTo(16, -9);
            ctx.lineTo(4, -19); ctx.lineTo(-4, -11); ctx.lineTo(-15, -13);
            ctx.closePath(); ctx.fill(); ctx.stroke();
            ctx.fillStyle = '#fbbf24'; ctx.fillRect(-12, -2, 24, 3);
            ctx.restore();

            // Equipped Weapon
            ctx.save(); ctx.translate(8 - p.recoil, -42 + bob);
            if (p.weapon === 0) {
                const swingRot = p.attackCd > 5 ? 1.25 : -0.4;
                ctx.rotate(swingRot);
                ctx.fillStyle = '#d97706'; ctx.fillRect(-4, -3, 10, 6);
                ctx.strokeStyle = elData.core;
                ctx.shadowColor = elData.glow; ctx.shadowBlur = 18;
                ctx.lineWidth = p.element === 'tanah' ? 6 : 4;
                ctx.beginPath();
                ctx.moveTo(6, 0);
                ctx.quadraticCurveTo(14, -6, 22, 0);
                ctx.quadraticCurveTo(30, 6, 38, 0);
                ctx.lineTo(50, 0);
                ctx.stroke();
            } else if (p.weapon === 1) {
                ctx.fillStyle = '#0f172a'; ctx.fillRect(0, -5, 34, 10);
                ctx.fillStyle = '#22d3ee'; ctx.fillRect(8, -2, 28, 4);
            } else if (p.weapon === 2) {
                ctx.fillStyle = '#334155'; ctx.fillRect(-4, -7, 36, 14);
                ctx.fillStyle = '#f97316'; ctx.fillRect(24, -8, 8, 16);
            } else if (p.weapon === 3) {
                ctx.fillStyle = '#1e293b'; ctx.fillRect(0, -4, 40, 9);
                ctx.fillStyle = '#34d399'; ctx.fillRect(8, -2, 34, 3);
            } else if (p.weapon === 4) {
                ctx.fillStyle = '#334155'; ctx.fillRect(-6, -7, 40, 14);
                ctx.fillStyle = '#fb7185'; ctx.fillRect(26, -8, 9, 16);
            }
            ctx.restore();
            ctx.restore();
        }

        function drawEnemy(e) {
            ctx.save();
            ctx.translate(e.x, e.y);
            ctx.scale(e.facing, 1);

            const isFlash = e.hitFlash > 0;
            const isFrozen = e.freezeTimer > 0;
            const bounce = Math.abs(Math.sin(e.anim)) * 4;

            ctx.fillStyle = 'rgba(0,0,0,0.4)';
            ctx.beginPath(); ctx.ellipse(0, 2, e.w * 0.42, 7, 0, 0, Math.PI * 2); ctx.fill();

            if (e.type === 'raptor') {
                ctx.fillStyle = isFlash ? '#ffffff' : (isFrozen ? '#67e8f9' : '#15803d');
                ctx.beginPath(); ctx.moveTo(-15, -24 - bounce); ctx.lineTo(-42, -32 - bounce); ctx.lineTo(-15, -14 - bounce); ctx.fill();
                ctx.beginPath(); ctx.ellipse(0, -24 - bounce, 20, 12, -0.2, 0, Math.PI * 2); ctx.fill();
                ctx.beginPath(); ctx.ellipse(20, -38 - bounce, 14, 8, 0.1, 0, Math.PI * 2); ctx.fill();
                ctx.fillStyle = '#ef4444'; ctx.beginPath(); ctx.arc(24, -40 - bounce, 2.5, 0, Math.PI * 2); ctx.fill();
                ctx.strokeStyle = isFlash ? '#ffffff' : '#166534'; ctx.lineWidth = 5;
                ctx.beginPath();
                ctx.moveTo(-4, -15); ctx.lineTo(-10 + Math.sin(e.anim * 2) * 8, 0);
                ctx.moveTo(6, -15); ctx.lineTo(10 - Math.sin(e.anim * 2) * 8, 0);
                ctx.stroke();
            } else if (e.type === 'sabertooth') {
                ctx.fillStyle = isFlash ? '#ffffff' : (isFrozen ? '#67e8f9' : '#d97706');
                ctx.beginPath(); ctx.roundRect(-24, -34 - bounce, 44, 20, 8); ctx.fill();
                ctx.fillStyle = '#451a03';
                ctx.fillRect(-14, -34 - bounce, 4, 14); ctx.fillRect(-2, -34 - bounce, 4, 14); ctx.fillRect(10, -34 - bounce, 4, 14);
                ctx.fillStyle = isFlash ? '#ffffff' : '#f59e0b';
                ctx.beginPath(); ctx.arc(22, -30 - bounce, 12, 0, Math.PI * 2); ctx.fill();
                ctx.fillStyle = '#ffffff';
                ctx.beginPath(); ctx.moveTo(26, -24 - bounce); ctx.lineTo(29, -12 - bounce); ctx.lineTo(32, -24 - bounce); ctx.fill();
                ctx.fillStyle = '#ef4444'; ctx.beginPath(); ctx.arc(26, -33 - bounce, 2.5, 0, Math.PI * 2); ctx.fill();
                ctx.strokeStyle = isFlash ? '#ffffff' : '#b45309'; ctx.lineWidth = 6;
                ctx.beginPath();
                ctx.moveTo(-16, -16); ctx.lineTo(-18 + Math.sin(e.anim * 2) * 9, 0);
                ctx.moveTo(14, -16); ctx.lineTo(16 - Math.sin(e.anim * 2) * 9, 0);
                ctx.stroke();
            } else if (e.type === 'triceratops') {
                ctx.fillStyle = isFlash ? '#ffffff' : (isFrozen ? '#67e8f9' : '#475569');
                ctx.beginPath(); ctx.roundRect(-36, -48 - bounce, 62, 32, 12); ctx.fill();
                ctx.fillStyle = isFlash ? '#ffffff' : '#334155';
                ctx.beginPath(); ctx.arc(22, -44 - bounce, 20, -Math.PI * 0.7, Math.PI * 0.4); ctx.fill();
                if (!e.armorBroken) { ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 3; ctx.stroke(); }
                ctx.fillStyle = '#fef08a';
                ctx.beginPath(); ctx.moveTo(28, -50 - bounce); ctx.lineTo(48, -56 - bounce); ctx.lineTo(30, -43 - bounce); ctx.fill();
                ctx.beginPath(); ctx.moveTo(32, -34 - bounce); ctx.lineTo(44, -38 - bounce); ctx.lineTo(32, -28 - bounce); ctx.fill();
                ctx.fillStyle = e.chargeTimer > 0 ? '#ef4444' : '#f59e0b';
                ctx.beginPath(); ctx.arc(26, -36 - bounce, 3, 0, Math.PI * 2); ctx.fill();
                ctx.strokeStyle = isFlash ? '#ffffff' : '#1e293b'; ctx.lineWidth = 10;
                ctx.beginPath();
                ctx.moveTo(-22, -20); ctx.lineTo(-24 + Math.sin(e.anim * 2) * 8, 0);
                ctx.moveTo(12, -20); ctx.lineTo(14 - Math.sin(e.anim * 2) * 8, 0);
                ctx.stroke();
            } else if (e.type === 'pterodactyl') {
                const flap = Math.sin(e.anim * 2.2) * 22;
                ctx.fillStyle = isFlash ? '#ffffff' : (isFrozen ? '#67e8f9' : '#7e22ce');
                ctx.beginPath(); ctx.moveTo(0, 0); ctx.lineTo(-28, -16 + flap); ctx.lineTo(-10, 6); ctx.lineTo(26, -16 + flap); ctx.closePath(); ctx.fill();
                ctx.fillStyle = isFlash ? '#ffffff' : '#a855f7';
                ctx.beginPath(); ctx.moveTo(6, -6); ctx.lineTo(32, 0); ctx.lineTo(6, 8); ctx.lineTo(-12, -10); ctx.closePath(); ctx.fill();
                ctx.fillStyle = '#a3e635'; ctx.beginPath(); ctx.arc(14, -1, 3, 0, Math.PI * 2); ctx.fill();
            } else if (e.type === 'trex') {
                ctx.fillStyle = isFlash ? '#ffffff' : (isFrozen ? '#67e8f9' : '#7f1d1d');
                ctx.beginPath(); ctx.moveTo(-25, -75 - bounce); ctx.lineTo(-95, -90 - bounce); ctx.lineTo(-25, -45 - bounce); ctx.fill();
                ctx.beginPath(); ctx.ellipse(0, -78 - bounce, 46, 34, -0.3, 0, Math.PI * 2); ctx.fill();
                ctx.strokeStyle = '#f97316'; ctx.lineWidth = 3;
                ctx.beginPath(); ctx.moveTo(-20, -85 - bounce); ctx.lineTo(-5, -70 - bounce); ctx.lineTo(10, -82 - bounce); ctx.stroke();
                ctx.fillStyle = isFlash ? '#ffffff' : '#991b1b';
                ctx.beginPath(); ctx.roundRect(15, -148 - bounce, 56, 36, 8); ctx.fill();
                ctx.fillStyle = '#fef08a';
                for (let t = 25; t < 65; t += 10) {
                    ctx.beginPath(); ctx.moveTo(t, -112 - bounce); ctx.lineTo(t + 4, -103 - bounce); ctx.lineTo(t + 8, -112 - bounce); ctx.fill();
                }
                ctx.fillStyle = '#fde047'; ctx.beginPath(); ctx.arc(48, -135 - bounce, 5, 0, Math.PI * 2); ctx.fill();
                ctx.strokeStyle = isFlash ? '#ffffff' : '#450a0a'; ctx.lineWidth = 16;
                ctx.beginPath();
                ctx.moveTo(-14, -48); ctx.lineTo(-18 + Math.sin(e.anim) * 12, -2);
                ctx.moveTo(16, -48); ctx.lineTo(18 - Math.sin(e.anim) * 12, -2);
                ctx.stroke();
            }
            ctx.restore();

            if (!e.isBoss && e.hp < e.maxHp) {
                const bw = 46;
                ctx.fillStyle = 'rgba(0,0,0,0.65)'; ctx.fillRect(e.x - bw / 2, e.y - e.h - 14, bw, 5);
                ctx.fillStyle = '#ef4444'; ctx.fillRect(e.x - bw / 2, e.y - e.h - 14, bw * (e.hp / e.maxHp), 5);
            }
        }

        function drawElementalEffects() {
            for (let ef of elementalEffects) {
                if (ef.delay && ef.delay > 0) continue;
                ctx.save();
                if (ef.type === 'fireWall') {
                    const grad = ctx.createLinearGradient(ef.x, GROUND_Y, ef.x, GROUND_Y - ef.h);
                    grad.addColorStop(0, 'rgba(253,224,71,0.95)');
                    grad.addColorStop(0.45, 'rgba(249,115,22,0.85)');
                    grad.addColorStop(1, 'rgba(220,38,38,0)');
                    ctx.fillStyle = grad;
                    ctx.shadowColor = '#f97316'; ctx.shadowBlur = 25;
                    ctx.beginPath();
                    ctx.ellipse(ef.x, GROUND_Y - ef.h * 0.45, ef.w * 0.5, ef.h * 0.55, 0, 0, Math.PI * 2);
                    ctx.fill();
                } else if (ef.type === 'tsunami') {
                    const grad = ctx.createLinearGradient(ef.x, GROUND_Y, ef.x, GROUND_Y - ef.h);
                    grad.addColorStop(0, 'rgba(6,182,212,0.9)');
                    grad.addColorStop(0.6, 'rgba(34,211,238,0.8)');
                    grad.addColorStop(1, 'rgba(224,242,254,0.95)');
                    ctx.fillStyle = grad;
                    ctx.shadowColor = '#22d3ee'; ctx.shadowBlur = 25;
                    ctx.beginPath();
                    ctx.arc(ef.x, GROUND_Y, ef.h * 0.78, Math.PI, 0);
                    ctx.fill();
                } else if (ef.type === 'earthSpike') {
                    ctx.fillStyle = '#78350f';
                    ctx.strokeStyle = '#fbbf24'; ctx.lineWidth = 3;
                    ctx.beginPath();
                    ctx.moveTo(ef.x - ef.w / 2, GROUND_Y);
                    ctx.lineTo(ef.x, GROUND_Y - ef.h);
                    ctx.lineTo(ef.x + ef.w / 2, GROUND_Y);
                    ctx.closePath(); ctx.fill(); ctx.stroke();
                } else if (ef.type === 'tornado') {
                    ctx.strokeStyle = '#34d399'; ctx.shadowColor = '#10b981'; ctx.shadowBlur = 18;
                    ctx.lineWidth = 5;
                    for (let r = 0; r < 8; r++) {
                        const ry = GROUND_Y - r * 30;
                        const rw = 20 + r * 11 + Math.sin(frameCount * 0.4 + r) * 10;
                        ctx.beginPath();
                        ctx.ellipse(ef.x, ry, rw, 10, 0, 0, Math.PI * 2);
                        ctx.stroke();
                    }
                }
                ctx.restore();
            }
        }

        function draw() {
            ctx.save();
            if (shakeTime > 0) {
                ctx.translate((Math.random() - 0.5) * shakeIntensity, (Math.random() - 0.5) * shakeIntensity);
            }

            drawKualaLumpurBackground();

            if (gameState !== 'title') {
                for (let pk of pickups) {
                    ctx.save();
                    ctx.translate(pk.x, pk.y + Math.sin(frameCount * 0.12) * 4);
                    ctx.fillStyle = pk.type === 'hp' ? '#10b981' : '#eab308';
                    ctx.shadowColor = ctx.fillStyle; ctx.shadowBlur = 12;
                    ctx.beginPath(); ctx.arc(0, 0, 11, 0, Math.PI * 2); ctx.fill();
                    ctx.fillStyle = '#ffffff'; ctx.font = 'bold 12px Rajdhani'; ctx.textAlign = 'center';
                    ctx.fillText(pk.type === 'hp' ? '+' : '⚡', 0, 4);
                    ctx.restore();
                }

                for (let ai of player.afterimages) {
                    drawPlayer({ ...player, x: ai.x, y: ai.y, facing: ai.facing }, ai.life / 18);
                }
                drawPlayer(player, 1);

                if (activeLaserBeam) {
                    ctx.save();
                    ctx.strokeStyle = '#22d3ee'; ctx.shadowColor = '#06b6d4'; ctx.shadowBlur = 16; ctx.lineWidth = 8;
                    ctx.beginPath(); ctx.moveTo(activeLaserBeam.x1, activeLaserBeam.y1); ctx.lineTo(activeLaserBeam.x2, activeLaserBeam.y2); ctx.stroke();
                    ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 3; ctx.stroke();
                    ctx.restore();
                }

                if (player.megaLaserActive > 0) {
                    ctx.save();
                    const bx = player.x + player.facing * 26;
                    const by = player.y - player.h * 0.55;
                    const endX = player.facing === 1 ? W + 50 : -50;
                    const pulse = 58 + Math.sin(frameCount * 0.9) * 14;
                    ctx.strokeStyle = 'rgba(34,211,238,0.85)'; ctx.shadowColor = '#06b6d4'; ctx.shadowBlur = 35; ctx.lineWidth = pulse;
                    ctx.beginPath(); ctx.moveTo(bx, by); ctx.lineTo(endX, by); ctx.stroke();
                    ctx.strokeStyle = '#ffffff'; ctx.lineWidth = pulse * 0.42;
                    ctx.beginPath(); ctx.moveTo(bx, by); ctx.lineTo(endX, by); ctx.stroke();
                    ctx.strokeStyle = '#fde047'; ctx.lineWidth = 3;
                    ctx.beginPath(); ctx.moveTo(bx, by);
                    for (let lx = bx; (player.facing === 1 ? lx < W : lx > 0); lx += player.facing * 65) {
                        ctx.lineTo(lx, by + (Math.random() - 0.5) * pulse * 0.9);
                    }
                    ctx.stroke(); ctx.restore();
                }

                for (let sa of slashArcs) {
                    ctx.save();
                    ctx.translate(sa.x, sa.y); ctx.scale(sa.facing, 1);
                    ctx.globalAlpha = sa.life / sa.maxLife;
                    ctx.strokeStyle = sa.isAmuk ? '#fde047' : sa.color;
                    ctx.shadowColor = sa.color; ctx.shadowBlur = 18;
                    ctx.lineWidth = sa.step === 3 || sa.isAmuk ? 12 : 6;
                    ctx.beginPath(); ctx.arc(0, 0, sa.step === 3 || sa.isAmuk ? 64 : 46, -Math.PI * 0.45, Math.PI * 0.45); ctx.stroke();
                    ctx.restore();
                }

                drawElementalEffects();
                for (let e of enemies) drawEnemy(e);

                for (let p of projectiles) {
                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.fillStyle = p.color; ctx.shadowColor = p.color; ctx.shadowBlur = 12;
                    if (p.type === 'railgun') {
                        ctx.rotate(p.angle); ctx.fillRect(-28, -3, 56, 6);
                        ctx.fillStyle = '#ffffff'; ctx.fillRect(-22, -1, 44, 2);
                    } else if (p.type === 'crescent' || p.type === 'windSlash') {
                        ctx.scale(p.facing, 1);
                        ctx.strokeStyle = p.color; ctx.shadowBlur = 20;
                        ctx.lineWidth = p.type === 'crescent' ? 10 : 6;
                        ctx.beginPath(); ctx.arc(-8, 0, p.type === 'crescent' ? 42 : 28, -Math.PI * 0.42, Math.PI * 0.42); ctx.stroke();
                    } else if (p.type === 'clusterMain' || p.type === 'carpetBomb' || p.type === 'rocket') {
                        ctx.beginPath(); ctx.arc(0, 0, p.type === 'carpetBomb' ? 14 : 10, 0, Math.PI * 2); ctx.fill();
                        ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.arc(0, 0, 5, 0, Math.PI * 2); ctx.fill();
                    } else {
                        ctx.beginPath(); ctx.arc(0, 0, 7, 0, Math.PI * 2); ctx.fill();
                    }
                    ctx.restore();
                }

                for (let ub of ultBlades) {
                    ctx.save();
                    ctx.translate(ub.x, ub.y); ctx.rotate(ub.angle);
                    ctx.strokeStyle = ub.color; ctx.shadowColor = ub.color; ctx.shadowBlur = 22; ctx.lineWidth = 9;
                    ctx.beginPath(); ctx.moveTo(-45, 0); ctx.quadraticCurveTo(-15, -14, 12, 0); ctx.quadraticCurveTo(38, 14, 65, 0); ctx.stroke();
                    ctx.restore();
                }

                for (let sw of shockwaves) {
                    ctx.save(); ctx.globalAlpha = Math.max(0, sw.alpha);
                    ctx.strokeStyle = sw.color; ctx.lineWidth = sw.lineWidth;
                    ctx.beginPath(); ctx.arc(sw.x, sw.y, sw.radius, 0, Math.PI * 2); ctx.stroke();
                    ctx.restore();
                }

                for (let pt of particles) {
                    ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
                    ctx.fillStyle = pt.color;
                    ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2); ctx.fill();
                }
                ctx.globalAlpha = 1;

                for (let ft of floatingTexts) {
                    ctx.save(); ctx.globalAlpha = Math.max(0, ft.life / ft.maxLife);
                    ctx.font = `bold ${ft.size}px 'Rajdhani', sans-serif`; ctx.textAlign = 'center';
                    ctx.fillStyle = '#000000'; ctx.fillText(ft.text, ft.x + 2, ft.y + 2);
                    ctx.fillStyle = ft.color; ctx.fillText(ft.text, ft.x, ft.y);
                    ctx.restore();
                }

                if (ultFlash > 0) {
                    ctx.fillStyle = `rgba(253,224,71,${ultFlash / 50})`;
                    ctx.fillRect(0, 0, W, H);
                }
            }
            ctx.restore();
        }

        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        // ==========================================
        // INPUT LISTENERS
        // ==========================================
        window.addEventListener('keydown', (e) => {
            keys[e.code] = true;
            if (gameState !== 'playing') return;

            if (e.code === 'Digit1') selectWeapon(0);
            if (e.code === 'Digit2') selectWeapon(1);
            if (e.code === 'Digit3') selectWeapon(2);
            if (e.code === 'Digit4') selectWeapon(3);
            if (e.code === 'Digit5') selectWeapon(4);
            if (e.code === 'KeyQ') selectWeapon((player.weapon + 4) % 5);
            if (e.code === 'KeyE') selectWeapon((player.weapon + 1) % 5);

            // 4 Elements Keris Sakti
            if (e.code === 'KeyZ') selectElement('api');
            if (e.code === 'KeyX') selectElement('air');
            if (e.code === 'KeyC') selectElement('tanah');
            if (e.code === 'KeyV') selectElement('angin');

            if (e.code === 'ShiftLeft' || e.code === 'ShiftRight' || e.code === 'KeyK') triggerDash();
            if (e.code === 'KeyR') triggerJurusSakti();
            if (e.code === 'KeyF') triggerMegaLaser();
            if (e.code === 'KeyG') triggerCarpetBomb();
            if (e.code === 'KeyU') triggerUltimate();
            if (e.code === 'KeyP' || e.code === 'Escape') togglePause();
        });

        window.addEventListener('keyup', (e) => { keys[e.code] = false; });

        canvas.addEventListener('mousemove', (e) => { mouse.x = e.clientX; mouse.y = e.clientY; });
        canvas.addEventListener('mousedown', (e) => {
            if (gameState !== 'playing') return;
            initAudio();
            if (e.button === 0) mouse.down = true;
            if (e.button === 2) triggerUltimate();
        });
        window.addEventListener('mouseup', (e) => { if (e.button === 0) mouse.down = false; });
        canvas.addEventListener('contextmenu', (e) => e.preventDefault());

        function bindTouch(id, keyCode, fn = null) {
            const el = document.getElementById(id);
            el.addEventListener('touchstart', (e) => {
                e.preventDefault(); initAudio();
                if (keyCode) keys[keyCode] = true;
                if (fn) fn();
            });
            el.addEventListener('touchend', (e) => {
                e.preventDefault();
                if (keyCode) keys[keyCode] = false;
            });
        }
        bindTouch('tLeft', 'KeyA');
        bindTouch('tRight', 'KeyD');
        bindTouch('tJump', 'Space');
        bindTouch('tAttack', 'KeyJ');
        bindTouch('tDash', null, triggerDash);

        function togglePause() {
            if (gameState === 'playing') {
                gameState = 'paused';
                pauseScreen.classList.remove('hidden');
            } else if (gameState === 'paused') {
                gameState = 'playing';
                pauseScreen.classList.add('hidden');
            }
        }

        document.getElementById('startBtn').addEventListener('click', startGame);
        document.getElementById('restartBtn').addEventListener('click', startGame);
        document.getElementById('restartFromPauseBtn').addEventListener('click', startGame);
        document.getElementById('resumeBtn').addEventListener('click', togglePause);
        document.getElementById('pauseBtn').addEventListener('click', togglePause);
        document.getElementById('muteBtn').addEventListener('click', () => {
            isMuted = !isMuted;
            document.getElementById('muteBtn').textContent = isMuted ? '🔇' : '🔊';
        });

        window.onload = function() {
            resizeCanvas();
            initAtmosphere();
            gameLoop();
        };
    </script>
</body>
</html>
