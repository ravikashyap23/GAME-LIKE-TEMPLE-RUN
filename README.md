# GAME-LIKE-TEMPLE-RUN
ITS LIKE TEMPLE RUN A MINI GAME THAT CONSISTS OF A MAN RUNNING OVER THE STREETS AND COLLECTING COIN.

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Temple Dash 3D - Endless Runner</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Three.js r128 -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- Google Fonts: Cinzel for ancient temple title & Inter for crisp UI -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #131c14;
            font-family: 'Inter', sans-serif;
        }
        #game-container {
            position: relative;
            width: 100%;
            height: 100%;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        .temple-title {
            font-family: 'Cinzel', serif;
            text-shadow: 0 4px 12px rgba(0, 0, 0, 0.8), 0 0 25px rgba(245, 158, 11, 0.5);
        }
        .gold-btn {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 50%, #b45309 100%);
            box-shadow: 0 6px 0 #78350f, 0 12px 24px rgba(0, 0, 0, 0.5);
            transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.15s ease;
        }
        .gold-btn:hover {
            filter: brightness(1.08);
        }
        .gold-btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #78350f, 0 6px 12px rgba(0, 0, 0, 0.5);
        }
        .glass-panel {
            background: rgba(20, 28, 22, 0.78);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(245, 158, 11, 0.35);
        }
        @keyframes pulseGlow {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.04); }
        }
        .pulse-anim {
            animation: pulseGlow 2.2s infinite ease-in-out;
        }
        /* Speed lines overlay when running fast */
        #speed-vignette {
            pointer-events: none;
            background: radial-gradient(circle, transparent 58%, rgba(251, 191, 36, 0.12) 100%);
            opacity: 0;
            transition: opacity 0.4s ease;
        }
        /* Damage flash overlay */
        #flash-overlay {
            pointer-events: none;
            background-color: rgba(239, 68, 68, 0.55);
            opacity: 0;
            transition: opacity 0.25s ease-out;
        }
    </style>
</head>
<body>
<div id="game-container">
    <!-- Three.js WebGL Mount -->
    <div id="canvas-mount" class="w-full h-full"></div>

    <!-- Visual Screen Effects -->
    <div id="speed-vignette" class="fixed inset-0 z-10"></div>
    <div id="flash-overlay" class="fixed inset-0 z-10"></div>

    <!-- HUD (Heads-Up Display) -->
    <div id="hud" class="fixed top-0 left-0 right-0 z-20 p-3 sm:p-5 flex justify-between items-start pointer-events-none hidden">
        <!-- Left Stats: Distance & Multiplier -->
        <div class="flex flex-col gap-2">
            <div class="glass-panel rounded-2xl px-4 py-2 flex items-center gap-3 shadow-lg">
                <div class="w-8 h-8 rounded-full bg-amber-500/20 border border-amber-400/50 flex items-center justify-center text-amber-400 font-bold text-sm">
                    M
                </div>
                <div>
                    <div class="text-[10px] uppercase tracking-wider text-amber-200/70 font-semibold">Distance</div>
                    <div id="score-display" class="text-xl sm:text-2xl font-extrabold text-white tracking-tight leading-none">0m</div>
                </div>
            </div>

            <div class="glass-panel rounded-xl px-3 py-1.5 flex items-center gap-2 self-start">
                <span class="text-xs text-emerald-300 font-semibold">BEST:</span>
                <span id="hud-best" class="text-xs sm:text-sm font-bold text-amber-300">0m</span>
            </div>
        </div>

        <!-- Right Stats: Coins & Controls -->
        <div class="flex items-center gap-2 sm:gap-3 pointer-events-auto">
            <!-- Coin Counter -->
            <div class="glass-panel rounded-2xl px-4 py-2 flex items-center gap-2.5 shadow-lg">
                <svg class="w-6 h-6 text-amber-400 drop-shadow" viewBox="0 0 24 24" fill="currentColor">
                    <circle cx="12" cy="12" r="10" fill="#F59E0B" stroke="#FEF3C7" stroke-width="1.5"/>
                    <text x="12" y="16" text-anchor="middle" font-size="11" font-weight="bold" fill="#78350F">$</text>
                </svg>
                <div>
                    <div class="text-[10px] uppercase tracking-wider text-amber-200/70 font-semibold">Idols</div>
                    <div id="coin-display" class="text-lg sm:text-xl font-extrabold text-amber-300 leading-none">0</div>
                </div>
            </div>

            <!-- Sound Mute Toggle -->
            <button id="mute-btn" aria-label="Toggle Sound" class="glass-panel w-11 h-11 rounded-2xl flex items-center justify-center text-amber-100 hover:bg-amber-500/20 active:scale-95 transition">
                <svg id="icon-sound-on" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/>
                </svg>
                <svg id="icon-sound-off" class="w-5 h-5 hidden text-red-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"/>
                </svg>
            </button>

            <!-- Pause Button -->
            <button id="pause-btn" aria-label="Pause Game" class="glass-panel w-11 h-11 rounded-2xl flex items-center justify-center text-amber-100 hover:bg-amber-500/20 active:scale-95 transition">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                    <rect x="6" y="5" width="4" height="14" rx="1"/>
                    <rect x="14" y="5" width="4" height="14" rx="1"/>
                </svg>
            </button>
        </div>
    </div>

    <!-- Mobile Quick Touch Controls (Bottom Overlay Hint / Optional On-Screen D-Pad for accessibility) -->
    <div id="mobile-hint" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-20 pointer-events-none opacity-0 transition-opacity duration-500">
        <div class="glass-panel px-4 py-1.5 rounded-full text-xs text-amber-100/90 font-medium whitespace-nowrap">
            Swipe or use Arrow Keys / WASD to Dodge, Jump &amp; Slide
        </div>
    </div>

    <!-- START SCREEN OVERLAY -->
    <div id="start-screen" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-black/55 backdrop-blur-sm">
        <div class="glass-panel max-w-md w-full rounded-3xl p-6 sm:p-8 text-center shadow-2xl border-2 border-amber-500/40">
            <div class="inline-block px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs font-bold tracking-widest uppercase mb-3">
                Ancient Jungle Runner
            </div>
            <h1 class="temple-title text-4xl sm:text-5xl font-black text-transparent bg-clip-text bg-gradient-to-b from-amber-200 via-amber-400 to-amber-600 mb-2">
                TEMPLE DASH
            </h1>
            <p class="text-stone-300 text-sm sm:text-base mb-6">
                Outrun the cursed ruins! Dodge ancient pillars, leap over fallen logs, and slide beneath spiked temple gates.
            </p>

            <!-- Obstacle Legend -->
            <div class="grid grid-cols-3 gap-2 mb-6 text-left">
                <div class="bg-black/40 rounded-2xl p-2.5 border border-white/10">
                    <div class="text-amber-400 font-bold text-xs mb-0.5">▲ JUMP</div>
                    <div class="text-[11px] text-stone-300 leading-tight">Up / W / Swipe Up over logs &amp; hurdles</div>
                </div>
                <div class="bg-black/40 rounded-2xl p-2.5 border border-white/10">
                    <div class="text-emerald-400 font-bold text-xs mb-0.5">▼ SLIDE</div>
                    <div class="text-[11px] text-stone-300 leading-tight">Down / S / Swipe Down under high gates</div>
                </div>
                <div class="bg-black/40 rounded-2xl p-2.5 border border-white/10">
                    <div class="text-sky-400 font-bold text-xs mb-0.5">◀ ▶ DODGE</div>
                    <div class="text-[11px] text-stone-300 leading-tight">Left &amp; Right to evade stone pillars</div>
                </div>
            </div>

            <!-- Best Score Pill -->
            <div class="flex justify-center gap-4 mb-6 text-xs sm:text-sm">
                <div class="bg-stone-900/80 px-4 py-2 rounded-xl border border-amber-500/20">
                    <span class="text-stone-400">Best Distance: </span>
                    <span id="start-best-score" class="text-amber-400 font-bold">0m</span>
                </div>
                <div class="bg-stone-900/80 px-4 py-2 rounded-xl border border-amber-500/20">
                    <span class="text-stone-400">Total Idols: </span>
                    <span id="start-total-coins" class="text-amber-400 font-bold">0</span>
                </div>
            </div>

            <button id="start-btn" class="gold-btn pulse-anim w-full py-4 rounded-2xl text-stone-950 font-black text-lg sm:text-xl tracking-wider uppercase cursor-pointer">
                RUN FOR YOUR LIFE
            </button>
            <p class="text-[11px] text-stone-400 mt-3">Drag mouse on screen anytime to adjust camera angle slightly</p>
        </div>
    </div>

    <!-- PAUSE OVERLAY -->
    <div id="pause-screen" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-black/65 backdrop-blur-sm hidden">
        <div class="glass-panel max-w-xs w-full rounded-3xl p-6 text-center shadow-2xl">
            <h2 class="temple-title text-3xl font-black text-amber-300 mb-2">PAUSED</h2>
            <p class="text-stone-300 text-sm mb-6">Catch your breath, explorer.</p>
            <div class="flex flex-col gap-3">
                <button id="resume-btn" class="gold-btn w-full py-3.5 rounded-2xl text-stone-950 font-extrabold text-base uppercase tracking-wider cursor-pointer">
                    Resume Run
                </button>
                <button id="restart-from-pause-btn" class="w-full py-3 rounded-2xl bg-stone-800 hover:bg-stone-700 text-stone-200 font-semibold text-sm border border-white/10 transition cursor-pointer">
                    Restart Run
                </button>
            </div>
        </div>
    </div>

    <!-- GAME OVER OVERLAY -->
    <div id="gameover-screen" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-black/70 backdrop-blur-md hidden">
        <div class="glass-panel max-w-md w-full rounded-3xl p-6 sm:p-8 text-center shadow-2xl border-2 border-red-500/40">
            <div id="new-record-badge" class="hidden inline-block px-3 py-1 rounded-full bg-amber-400 text-stone-950 text-xs font-black tracking-widest uppercase mb-2 animate-bounce">
                ★ NEW RECORD! ★
            </div>
            <h2 class="temple-title text-3xl sm:text-4xl font-black text-red-400 mb-1">CRASHED!</h2>
            <p id="crash-reason" class="text-stone-300 text-sm mb-6">You hit an ancient temple barrier.</p>

            <div class="grid grid-cols-2 gap-3 mb-6">
                <div class="bg-black/45 rounded-2xl p-4 border border-amber-500/20">
                    <div class="text-xs text-stone-400 uppercase font-semibold">Distance</div>
                    <div id="final-score" class="text-2xl sm:text-3xl font-black text-white mt-1">0m</div>
                </div>
                <div class="bg-black/45 rounded-2xl p-4 border border-amber-500/20">
                    <div class="text-xs text-stone-400 uppercase font-semibold">Idols Collected</div>
                    <div id="final-coins" class="text-2xl sm:text-3xl font-black text-amber-400 mt-1">0</div>
                </div>
            </div>

            <div class="bg-stone-900/80 rounded-xl py-2.5 px-4 mb-6 flex justify-between items-center text-sm border border-white/10">
                <span class="text-stone-400 font-medium">All-Time Best Distance</span>
                <span id="gameover-best" class="text-amber-300 font-extrabold">0m</span>
            </div>

            <button id="restart-btn" class="gold-btn w-full py-4 rounded-2xl text-stone-950 font-black text-lg tracking-wider uppercase cursor-pointer">
                RUN AGAIN
            </button>
        </div>
    </div>
</div>

<script>
/**
 * TEMPLE DASH 3D - Endless Runner
 * Complete single-file Three.js implementation with procedural 3D character,
 * multi-lane physics, 4 barrier archetypes, collectible golden idols,
 * particle systems, Web Audio synthesized sound effects, and touch/keyboard controls.
 */

// ==========================================
// 1. PROCEDURAL WEB AUDIO SOUND ENGINE
// ==========================================
class SoundEngine {
    constructor() {
        this.ctx = null;
        this.muted = false;
        this.stepTimer = 0;
    }

    init() {
        if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) {
                this.ctx = new AudioCtx();
            }
        }
        if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume();
        }
    }

    toggleMute() {
        this.muted = !this.muted;
        return this.muted;
    }

    playStep(isRight) {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'triangle';
        const baseFreq = isRight ? 115 : 98;
        osc.frequency.setValueAtTime(baseFreq, now);
        osc.frequency.exponentialRampToValueAtTime(42, now + 0.06);

        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.065);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.07);
    }

    playLaneSwitch() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.exponentialRampToValueAtTime(340, now + 0.09);

        gain.gain.setValueAtTime(0.1, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.1);
    }

    playJump() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(190, now);
        osc.frequency.exponentialRampToValueAtTime(520, now + 0.22);

        gain.gain.setValueAtTime(0.16, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.25);
    }

    playSlide() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        // Filtered noise whoosh for sliding on stone
        const bufferSize = this.ctx.sampleRate * 0.25;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
            data[i] = Math.random() * 2 - 1;
        }
        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.setValueAtTime(900, now);
        filter.frequency.exponentialRampToValueAtTime(300, now + 0.25);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.18, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start(now);
    }

    playCoin() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(880, now);
        osc.frequency.setValueAtTime(1318.5, now + 0.06); // A5 -> E6 chime

        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.23);
    }

    playCrash() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(130, now);
        osc.frequency.exponentialRampToValueAtTime(32, now + 0.45);

        gain.gain.setValueAtTime(0.28, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.48);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.5);
    }
}

const sound = new SoundEngine();

// ==========================================
// 2. GAME CONFIGURATION & STATE
// ==========================================
const CONFIG = {
    LANE_WIDTH: 2.7,          // Distance between Left (-2.7), Center (0), Right (+2.7)
    INITIAL_SPEED: 22,        // Starting forward speed (units/sec)
    MAX_SPEED: 54,            // Top speed
    SPEED_ACCEL: 0.42,        // Speed gain per second
    GRAVITY: -58,             // Jump gravity
    JUMP_FORCE: 20.5,         // Initial vertical jump velocity
    SLIDE_DURATION: 0.68,     // Seconds character stays sliding
    TRACK_LENGTH: 160,        // Visible track distance ahead
    SPAWN_Z: -135,            // Where obstacles spawn
    DESPAWN_Z: 18             // Behind camera cleanup
};

const STATE = {
    status: 'START',          // START, PLAYING, PAUSED, GAMEOVER
    speed: CONFIG.INITIAL_SPEED,
    distance: 0,
    coins: 0,
    bestDistance: parseInt(localStorage.getItem('templeDash_bestDist') || '0', 10),
    totalCoins: parseInt(localStorage.getItem('templeDash_totalCoins') || '0', 10),
    currentLane: 0,           // -1 (Left), 0 (Center), 1 (Right)
    targetX: 0,
    playerY: 0,
    velocityY: 0,
    isJumping: false,
    isSliding: false,
    slideTimer: 0,
    runCycle: 0,
    nextSpawnZ: -35,
    cameraShake: 0,
    camYawOffset: 0,
    camPitchOffset: 0
};

// ==========================================
// 3. THREE.JS SCENE, LIGHTING & ENVIRONMENT
// ==========================================
const container = document.getElementById('canvas-mount');
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x162419);
scene.fog = new THREE.FogExp2(0x162419, 0.0145);

const camera = new THREE.PerspectiveCamera(62, window.innerWidth / window.innerHeight, 0.1, 180);
camera.position.set(0, 5.4, 9.2);
camera.lookAt(0, 2.0, -12);

const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

// Lights: Warm golden sunlight filtering through ancient jungle canopy
const hemiLight = new THREE.HemisphereLight(0xffe8b3, 0x1b3320, 0.75);
scene.add(hemiLight);

const dirLight = new THREE.DirectionalLight(0xffd27d, 1.25);
dirLight.position.set(16, 32, 18);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 95;
const d = 18;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

// Subtle warm torchlight following player
const playerTorchLight = new THREE.PointLight(0xff8c1a, 1.1, 18);
playerTorchLight.position.set(0, 3.5, 2);
scene.add(playerTorchLight);

// ==========================================
// 4. SHARED MATERIALS & PROCEDURAL TRACK
// ==========================================
const materials = {
    stoneBase: new THREE.MeshStandardMaterial({ color: 0x57534e, roughness: 0.85, metalness: 0.08 }),
    stoneDark: new THREE.MeshStandardMaterial({ color: 0x3f3b37, roughness: 0.9, metalness: 0.05 }),
    stoneTrim: new THREE.MeshStandardMaterial({ color: 0x78716c, roughness: 0.75 }),
    moss: new THREE.MeshStandardMaterial({ color: 0x2d5a27, roughness: 0.95 }),
    woodLog: new THREE.MeshStandardMaterial({ color: 0x6b3e1e, roughness: 0.88 }),
    woodDark: new THREE.MeshStandardMaterial({ color: 0x452611, roughness: 0.92 }),
    gold: new THREE.MeshStandardMaterial({
        color: 0xffc815,
        emissive: 0x784500,
        emissiveIntensity: 0.35,
        roughness: 0.25,
        metalness: 0.85
    }),
    dangerRed: new THREE.MeshStandardMaterial({ color: 0xb91c1c, roughness: 0.6 }),
    flame: new THREE.MeshBasicMaterial({ color: 0xffaa00 })
};

// Track Segments Pool (infinite scrolling ancient stone causeway)
const trackSegments = [];
const SEGMENT_LEN = 12;
const NUM_SEGMENTS = 16;

function createTrackSegment(zPos) {
    const group = new THREE.Group();
    group.position.z = zPos;

    // Main stone walkway (width covers 3 lanes: 3 * 2.7 = 8.1 + curbs = 9.4)
    const roadGeo = new THREE.BoxGeometry(9.4, 1.2, SEGMENT_LEN - 0.12);
    const road = new THREE.Mesh(roadGeo, materials.stoneBase);
    road.position.y = -0.6;
    road.receiveShadow = true;
    group.add(road);

    // Subtle lane divider grooves
    [-CONFIG.LANE_WIDTH * 0.5, CONFIG.LANE_WIDTH * 0.5].forEach(xDivider => {
        const lineGeo = new THREE.BoxGeometry(0.14, 0.04, SEGMENT_LEN - 0.15);
        const line = new THREE.Mesh(lineGeo, materials.stoneDark);
        line.position.set(xDivider, 0.01, 0);
        line.receiveShadow = true;
        group.add(line);
    });

    // Raised stone curbs on left and right edges
    [-4.95, 4.95].forEach(sideX => {
        const curbGeo = new THREE.BoxGeometry(0.65, 0.55, SEGMENT_LEN);
        const curb = new THREE.Mesh(curbGeo, materials.stoneTrim);
        curb.position.set(sideX, 0.15, 0);
        curb.castShadow = true;
        curb.receiveShadow = true;
        group.add(curb);
    });

    // Jungle abyss floor below
    const abyssGeo = new THREE.PlaneGeometry(90, SEGMENT_LEN);
    const abyss = new THREE.Mesh(abyssGeo, materials.moss);
    abyss.rotation.x = -Math.PI / 2;
    abyss.position.y = -6.5;
    group.add(abyss);

    // Temple Columns & Torches on alternating segments
    if (Math.abs(Math.round(zPos / SEGMENT_LEN)) % 2 === 0) {
        [-6.3, 6.3].forEach(colX => {
            const pillarGroup = new THREE.Group();
            pillarGroup.position.set(colX, 0, 0);

            const base = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.2, 1.5), materials.stoneDark);
            base.position.y = 0.4;
            pillarGroup.add(base);

            const shaft = new THREE.Mesh(new THREE.CylinderGeometry(0.55, 0.65, 7.5, 8), materials.stoneBase);
            shaft.position.y = 4.2;
            shaft.castShadow = true;
            pillarGroup.add(shaft);

            // Torch sconce facing inward
            const torchStick = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.06, 0.9, 6), materials.woodDark);
            torchStick.position.set(colX < 0 ? 0.75 : -0.75, 3.3, 0);
            torchStick.rotation.z = colX < 0 ? -0.45 : 0.45;
            pillarGroup.add(torchStick);

            const flame = new THREE.Mesh(new THREE.OctahedronGeometry(0.24, 0), materials.flame);
            flame.position.set(colX < 0 ? 0.95 : -0.95, 3.75, 0);
            flame.userData.isFlame = true;
            pillarGroup.add(flame);

            group.add(pillarGroup);
        });
    }

    // Lush jungle foliage clusters outside the walkway
    [-9.5, 9.5, -14, 14].forEach((treeX, idx) => {
        if ((Math.abs(Math.round(zPos)) + idx) % 3 === 0) {
            const foliage = new THREE.Mesh(
                new THREE.DodecahedronGeometry(1.8 + (idx % 2) * 0.7, 1),
                materials.moss
            );
            foliage.position.set(treeX, -1.2, (idx - 1.5) * 2.2);
            group.add(foliage);
        }
    });

    scene.add(group);
    trackSegments.push(group);
}

for (let i = 0; i < NUM_SEGMENTS; i++) {
    createTrackSegment(12 - i * SEGMENT_LEN);
}

// ==========================================
// 5. ARTICULATED 3D RUNNING MAN CHARACTER
// ==========================================
class RunnerCharacter {
    constructor() {
        this.root = new THREE.Group();
        this.bodyPivot = new THREE.Group();
        this.root.add(this.bodyPivot);

        // Materials for the Adventurer (Explorer outfit)
        const skinMat = new THREE.MeshStandardMaterial({ color: 0xf1c27d, roughness: 0.6 });
        const shirtMat = new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.7 }); // Explorer ochre vest
        const pantsMat = new THREE.MeshStandardMaterial({ color: 0x292524, roughness: 0.85 }); // Dark cargo pants
        const hatMat = new THREE.MeshStandardMaterial({ color: 0x5c3a21, roughness: 0.8 });   // Adventurer fedora
        const packMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.85 });  // Leather backpack

        // Torso
        this.torso = new THREE.Mesh(new THREE.BoxGeometry(0.76, 0.95, 0.42), shirtMat);
        this.torso.position.y = 1.48;
        this.torso.castShadow = true;
        this.bodyPivot.add(this.torso);

        // Backpack (visible from behind!)
        const backpack = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.68, 0.28), packMat);
        backpack.position.set(0, 1.52, 0.32);
        backpack.castShadow = true;
        this.bodyPivot.add(backpack);

        // Head & Explorer Hat
        this.headGroup = new THREE.Group();
        this.headGroup.position.set(0, 2.22, 0);
        const head = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.5, 0.5), skinMat);
        head.castShadow = true;
        this.headGroup.add(head);

        const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.48, 0.06, 12), hatMat);
        hatBrim.position.y = 0.24;
        this.headGroup.add(hatBrim);

        const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.3, 0.24, 12), hatMat);
        hatCrown.position.y = 0.36;
        this.headGroup.add(hatCrown);
        this.bodyPivot.add(this.headGroup);

        // Left & Right Arms (pivoted at shoulders)
        this.leftArmPivot = new THREE.Group();
        this.leftArmPivot.position.set(-0.52, 1.88, 0);
        const leftArm = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.78, 0.24), skinMat);
        leftArm.position.y = -0.32;
        leftArm.castShadow = true;
        this.leftArmPivot.add(leftArm);
        this.bodyPivot.add(this.leftArmPivot);

        this.rightArmPivot = new THREE.Group();
        this.rightArmPivot.position.set(0.52, 1.88, 0);
        const rightArm = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.78, 0.24), skinMat);
        rightArm.position.y = -0.32;
        rightArm.castShadow = true;
        this.rightArmPivot.add(rightArm);
        this.bodyPivot.add(this.rightArmPivot);

        // Left & Right Legs (pivoted at hips)
        this.leftLegPivot = new THREE.Group();
        this.leftLegPivot.position.set(-0.21, 1.02, 0);
        const leftLeg = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.96, 0.3), pantsMat);
        leftLeg.position.y = -0.46;
        leftLeg.castShadow = true;
        this.leftLegPivot.add(leftLeg);
        this.bodyPivot.add(this.leftLegPivot);

        this.rightLegPivot = new THREE.Group();
        this.rightLegPivot.position.set(0.21, 1.02, 0);
        const rightLeg = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.96, 0.3), pantsMat);
        rightLeg.position.y = -0.46;
        rightLeg.castShadow = true;
        this.rightLegPivot.add(rightLeg);
        this.bodyPivot.add(this.rightLegPivot);

        // Ground contact shadow blob
        const shadowGeo = new THREE.CircleGeometry(0.65, 16);
        const shadowMat = new THREE.MeshBasicMaterial({ color: 0x000000, transparent: true, opacity: 0.42 });
        this.blobShadow = new THREE.Mesh(shadowGeo, shadowMat);
        this.blobShadow.rotation.x = -Math.PI / 2;
        this.blobShadow.position.y = 0.03;
        scene.add(this.blobShadow);

        scene.add(this.root);
    }

    update(dt, state) {
        // Horizontal smooth lane interpolation
        const prevX = this.root.position.x;
        this.root.position.x = THREE.MathUtils.lerp(this.root.position.x, state.targetX, Math.min(1, dt * 15));
        const dx = this.root.position.x - prevX;

        // Vertical position
        this.root.position.y = state.playerY;

        // Keep ground shadow pinned to floor directly below player
        this.blobShadow.position.x = this.root.position.x;
        this.blobShadow.position.z = this.root.position.z;
        const shadowScale = Math.max(0.45, 1 - state.playerY * 0.14);
        this.blobShadow.scale.set(shadowScale, shadowScale, 1);

        // Bank/tilt into turns
        this.bodyPivot.rotation.z = THREE.MathUtils.clamp(-dx * 2.4, -0.35, 0.35);

        if (state.status !== 'PLAYING') {
            // Idle breathing animation on start screen
            const t = performance.now() * 0.003;
            this.bodyPivot.position.y = Math.sin(t) * 0.04;
            this.leftArmPivot.rotation.x = Math.sin(t) * 0.08;
            this.rightArmPivot.rotation.x = -Math.sin(t) * 0.08;
            return;
        }

        if (state.isSliding) {
            // SLIDE POSE: Lean far back and drop low to ground
            this.bodyPivot.rotation.x = THREE.MathUtils.lerp(this.bodyPivot.rotation.x, 1.18, dt * 18);
            this.bodyPivot.position.y = THREE.MathUtils.lerp(this.bodyPivot.position.y, -0.58, dt * 18);
            this.leftLegPivot.rotation.x = -1.1;
            this.rightLegPivot.rotation.x = -0.5;
            this.leftArmPivot.rotation.x = -0.8;
            this.rightArmPivot.rotation.x = -0.8;
        } else if (state.isJumping) {
            // JUMP POSE: Athletic mid-air stride
            this.bodyPivot.rotation.x = THREE.MathUtils.lerp(this.bodyPivot.rotation.x, -0.15, dt * 12);
            this.bodyPivot.position.y = THREE.MathUtils.lerp(this.bodyPivot.position.y, 0, dt * 12);
            this.leftLegPivot.rotation.x = 0.65;
            this.rightLegPivot.rotation.x = -0.55;
            this.leftArmPivot.rotation.x = -0.95;
            this.rightArmPivot.rotation.x = 0.55;
        } else {
            // RUNNING CYCLE: Vigorous sprinting arms & legs
            this.bodyPivot.rotation.x = THREE.MathUtils.lerp(this.bodyPivot.rotation.x, -0.18, dt * 14);
            const prevCycle = state.runCycle;
            state.runCycle += dt * (state.speed * 0.68);

            // Trigger subtle footstep sound at bottom of stride
            if (Math.floor(prevCycle / Math.PI) !== Math.floor(state.runCycle / Math.PI)) {
                sound.playStep(Math.floor(state.runCycle / Math.PI) % 2 === 0);
                spawnDustParticle(this.root.position.x, 0.1, 0.3);
            }

            const swing = Math.sin(state.runCycle);
            const bounce = Math.abs(Math.cos(state.runCycle)) * 0.16;

            this.bodyPivot.position.y = bounce;
            this.leftLegPivot.rotation.x = swing * 1.05;
            this.rightLegPivot.rotation.x = -swing * 1.05;
            this.leftArmPivot.rotation.x = -swing * 0.95;
            this.rightArmPivot.rotation.x = swing * 0.95;
        }
    }

    // Returns current AABB bounding box for fair, responsive collision detection
    getHitbox() {
        const x = this.root.position.x;
        const y = this.root.position.y;
        const halfWidth = 0.36;
        const height = STATE.isSliding ? 0.95 : 2.25;
        return {
            minX: x - halfWidth,
            maxX: x + halfWidth,
            minY: y,
            maxY: y + height,
            minZ: -0.35,
            maxZ: 0.35
        };
    }
}

const player = new RunnerCharacter();

// ==========================================
// 6. OBSTACLES & COLLECTIBLE GOLD IDOLS
// ==========================================
const obstacles = [];
const coins = [];

/**
 * Obstacle Types:
 * 1. 'LOW_LOG'   : Fallen mossy log / hurdle across lane (y: 0 -> 1.15). Must JUMP over!
 * 2. 'HIGH_GATE' : Suspended spiked temple beam on side posts (y: 1.32 -> 3.6). Must SLIDE under!
 * 3. 'PILLAR'    : Tall solid ancient stone obelisk/boulder (y: 0 -> 3.8). Must DODGE left/right!
 */
function createObstacle(type, laneIndex, zPos) {
    const group = new THREE.Group();
    const laneX = laneIndex * CONFIG.LANE_WIDTH;
    group.position.set(laneX, 0, zPos);

    let hitbox = { minX: laneX - 0.9, maxX: laneX + 0.9, minY: 0, maxY: 2, minZ: zPos - 0.55, maxZ: zPos + 0.55 };

    if (type === 'LOW_LOG') {
        // Fallen ancient log with stone end-caps
        const log = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.52, 2.35, 10), materials.woodLog);
        log.rotation.z = Math.PI / 2;
        log.position.y = 0.52;
        log.castShadow = true;
        log.receiveShadow = true;
        group.add(log);

        // Moss patch on top of log
        const mossPatch = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.18, 0.55), materials.moss);
        mossPatch.position.y = 0.98;
        group.add(mossPatch);

        hitbox = {
            minX: laneX - 1.02,
            maxX: laneX + 1.02,
            minY: 0,
            maxY: 1.02,
            minZ: zPos - 0.45,
            maxZ: zPos + 0.45
        };
    } else if (type === 'HIGH_GATE') {
        // Two thin side posts + heavy overhead stone lintel with red warning spikes
        [-1.12, 1.12].forEach(px => {
            const post = new THREE.Mesh(new THREE.BoxGeometry(0.24, 3.6, 0.35), materials.stoneDark);
            post.position.set(px, 1.8, 0);
            post.castShadow = true;
            group.add(post);
        });

        // Overhead crossbar (leaves 1.32m clearance underneath for sliding)
        const beam = new THREE.Mesh(new THREE.BoxGeometry(2.5, 1.85, 0.75), materials.stoneBase);
        beam.position.set(0, 2.32, 0);
        beam.castShadow = true;
        group.add(beam);

        // Red warning trim & downward spikes
        const trim = new THREE.Mesh(new THREE.BoxGeometry(2.54, 0.18, 0.78), materials.dangerRed);
        trim.position.set(0, 1.42, 0);
        group.add(trim);

        for (let sx = -0.85; sx <= 0.85; sx += 0.425) {
            const spike = new THREE.Mesh(new THREE.ConeGeometry(0.11, 0.32, 5), materials.stoneTrim);
            spike.rotation.x = Math.PI;
            spike.position.set(sx, 1.24, 0);
            group.add(spike);
        }

        hitbox = {
            minX: laneX - 1.02,
            maxX: laneX + 1.02,
            minY: 1.26, // Player standing height is 2.25 (hits!), sliding height is 0.95 (passes cleanly!)
            maxY: 3.5,
            minZ: zPos - 0.42,
            maxZ: zPos + 0.42
        };
    } else if (type === 'PILLAR') {
        // Tall carved temple totem / boulder wall
        const mainBlock = new THREE.Mesh(new THREE.BoxGeometry(2.15, 3.7, 1.35), materials.stoneDark);
        mainBlock.position.y = 1.85;
        mainBlock.castShadow = true;
        mainBlock.receiveShadow = true;
        group.add(mainBlock);

        // Decorative carved bands
        const band1 = new THREE.Mesh(new THREE.BoxGeometry(2.26, 0.35, 1.44), materials.stoneTrim);
        band1.position.y = 1.1;
        group.add(band1);

        const band2 = new THREE.Mesh(new THREE.BoxGeometry(2.26, 0.35, 1.44), materials.dangerRed);
        band2.position.y = 2.6;
        group.add(band2);

        hitbox = {
            minX: laneX - 0.98,
            maxX: laneX + 0.98,
            minY: 0,
            maxY: 3.7,
            minZ: zPos - 0.62,
            maxZ: zPos + 0.62
        };
    }

    scene.add(group);
    obstacles.push({
        mesh: group,
        type,
        laneIndex,
        hitbox,
        z: zPos
    });
}

function createCoin(laneIndex, yPos, zPos) {
    const coinGeo = new THREE.CylinderGeometry(0.42, 0.42, 0.14, 14);
    coinGeo.rotateX(Math.PI / 2);
    const mesh = new THREE.Mesh(coinGeo, materials.gold);
    mesh.position.set(laneIndex * CONFIG.LANE_WIDTH, yPos, zPos);
    mesh.castShadow = true;
    scene.add(mesh);

    coins.push({
        mesh,
        laneIndex,
        y: yPos,
        z: zPos,
        collected: false
    });
}

// Spawn a smart, always-solvable wave of barriers & coin trails
function spawnWave(zPos) {
    const lanes = [-1, 0, 1];
    // Shuffle lanes
    for (let i = lanes.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [lanes[i], lanes[j]] = [lanes[j], lanes[i]];
    }

    const types = ['LOW_LOG', 'HIGH_GATE', 'PILLAR'];
    const numObstacles = Math.random() < 0.42 ? 1 : 2; // Always leave at least 1 clear or jumpable/slideable lane!

    const usedLanes = new Set();
    for (let i = 0; i < numObstacles; i++) {
        const lane = lanes[i];
        usedLanes.add(lane);
        const type = types[Math.floor(Math.random() * types.length)];
        createObstacle(type, lane, zPos);

        // Place rewarding coin arc over LOW_LOG or low trail under HIGH_GATE
        if (type === 'LOW_LOG' && Math.random() < 0.75) {
            createCoin(lane, 1.25, zPos + 3.2);
            createCoin(lane, 2.25, zPos);
            createCoin(lane, 1.25, zPos - 3.2);
        } else if (type === 'HIGH_GATE' && Math.random() < 0.75) {
            createCoin(lane, 0.55, zPos + 2.5);
            createCoin(lane, 0.55, zPos);
            createCoin(lane, 0.55, zPos - 2.5);
        }
    }

    // Spawn a line of coins in an open lane
    const openLane = lanes.find(l => !usedLanes.has(l));
    if (openLane !== undefined && Math.random() < 0.65) {
        for (let c = -1; c <= 1; c++) {
            createCoin(openLane, 0.85, zPos + c * 2.8);
        }
    }
}

// ==========================================
// 7. PARTICLE SYSTEM (DUST & GOLD SPARKLES)
// ==========================================
const particles = [];
const dustGeo = new THREE.BoxGeometry(0.16, 0.16, 0.16);
const dustMat = new THREE.MeshBasicMaterial({ color: 0xa8a29e, transparent: true, opacity: 0.65 });
const sparkMat = new THREE.MeshBasicMaterial({ color: 0xfbbf24, transparent: true, opacity: 0.95 });

function spawnDustParticle(x, y, z) {
    if (particles.length > 45) return;
    const mesh = new THREE.Mesh(dustGeo, dustMat.clone());
    mesh.position.set(x + (Math.random() - 0.5) * 0.4, y, z);
    scene.add(mesh);
    particles.push({
        mesh,
        vx: (Math.random() - 0.5) * 1.8,
        vy: 1.2 + Math.random() * 1.5,
        vz: 3 + Math.random() * 2,
        life: 0.35
    });
}

function spawnCoinBurst(x, y, z) {
    for (let i = 0; i < 8; i++) {
        const mesh = new THREE.Mesh(dustGeo, sparkMat.clone());
        mesh.position.set(x, y, z);
        scene.add(mesh);
        particles.push({
            mesh,
            vx: (Math.random() - 0.5) * 6,
            vy: 2 + Math.random() * 5,
            vz: (Math.random() - 0.5) * 6,
            life: 0.45
        });
    }
}

function updateParticles(dt) {
    for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.life -= dt;
        if (p.life <= 0) {
            scene.remove(p.mesh);
            particles.splice(i, 1);
            continue;
        }
        p.mesh.position.x += p.vx * dt;
        p.mesh.position.y += p.vy * dt;
        p.mesh.position.z += p.vz * dt;
        p.mesh.rotation.x += 6 * dt;
        p.mesh.rotation.y += 6 * dt;
        p.mesh.material.opacity = Math.max(0, p.life * 2);
    }
}

// ==========================================
// 8. PLAYER ACTIONS & INPUT CONTROLS
// ==========================================
function moveLeft() {
    if (STATE.status !== 'PLAYING') return;
    if (STATE.currentLane > -1) {
        STATE.currentLane--;
        STATE.targetX = STATE.currentLane * CONFIG.LANE_WIDTH;
        sound.playLaneSwitch();
    }
}

function moveRight() {
    if (STATE.status !== 'PLAYING') return;
    if (STATE.currentLane < 1) {
        STATE.currentLane++;
        STATE.targetX = STATE.currentLane * CONFIG.LANE_WIDTH;
        sound.playLaneSwitch();
    }
}

function jump() {
    if (STATE.status !== 'PLAYING') return;
    if (!STATE.isJumping) {
        STATE.isJumping = true;
        STATE.isSliding = false;
        STATE.slideTimer = 0;
        STATE.velocityY = CONFIG.JUMP_FORCE;
        sound.playJump();
        for (let i = 0; i < 5; i++) spawnDustParticle(player.root.position.x, 0.15, 0);
    }
}

function slide() {
    if (STATE.status !== 'PLAYING') return;
    if (STATE.isJumping) {
        // Fast-drop slam into slide!
        STATE.velocityY = -36;
    }
    STATE.isSliding = true;
    STATE.slideTimer = CONFIG.SLIDE_DURATION;
    sound.playSlide();
}

// Keyboard Controls (Arrow Keys + WASD + Space + Escape/P)
window.addEventListener('keydown', (e) => {
    if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Space'].includes(e.code)) {
        e.preventDefault();
    }
    if (e.code === 'Escape' || e.code === 'KeyP') {
        if (STATE.status === 'PLAYING') pauseGame();
        else if (STATE.status === 'PAUSED') resumeGame();
        return;
    }
    if (STATE.status !== 'PLAYING') return;

    switch (e.code) {
        case 'ArrowLeft':
        case 'KeyA':
            moveLeft();
            break;
        case 'ArrowRight':
        case 'KeyD':
            moveRight();
            break;
        case 'ArrowUp':
        case 'KeyW':
        case 'Space':
            jump();
            break;
        case 'ArrowDown':
        case 'KeyS':
            slide();
            break;
    }
});

// Touch Swipe Gestures (Mobile & Tablet)
let touchStartX = 0;
let touchStartY = 0;
let touchHandled = false;

window.addEventListener('touchstart', (e) => {
    if (e.touches.length > 0) {
        touchStartX = e.touches[0].clientX;
        touchStartY = e.touches[0].clientY;
        touchHandled = false;
    }
}, { passive: true });

window.addEventListener('touchmove', (e) => {
    if (touchHandled || STATE.status !== 'PLAYING' || e.touches.length === 0) return;
    const dx = e.touches[0].clientX - touchStartX;
    const dy = e.touches[0].clientY - touchStartY;
    const threshold = 28;

    if (Math.abs(dx) > threshold || Math.abs(dy) > threshold) {
        touchHandled = true;
        if (Math.abs(dx) > Math.abs(dy)) {
            if (dx < 0) moveLeft();
            else moveRight();
        } else {
            if (dy < 0) jump();
            else slide();
        }
    }
}, { passive: true });

// Mouse Drag Camera Angle Control & Mouse Swipe
let isMouseDown = false;
let mouseStartX = 0;
let mouseStartY = 0;

renderer.domElement.addEventListener('mousedown', (e) => {
    isMouseDown = true;
    mouseStartX = e.clientX;
    mouseStartY = e.clientY;
});

window.addEventListener('mousemove', (e) => {
    if (!isMouseDown) return;
    const dx = (e.clientX - mouseStartX) / window.innerWidth;
    const dy = (e.clientY - mouseStartY) / window.innerHeight;
    STATE.camYawOffset = THREE.MathUtils.clamp(dx * 5.5, -2.5, 2.5);
    STATE.camPitchOffset = THREE.MathUtils.clamp(dy * 3.5, -1.2, 2.2);
});

window.addEventListener('mouseup', () => {
    isMouseDown = false;
});

// ==========================================
// 9. COLLISION DETECTION & GAME FLOW
// ==========================================
function boxesIntersect(a, b) {
    return (
        a.minX <= b.maxX &&
        a.maxX >= b.minX &&
        a.minY <= b.maxY &&
        a.maxY >= b.minY &&
        a.minZ <= b.maxZ &&
        a.maxZ >= b.minZ
    );
}

function clearEntities() {
    obstacles.forEach(o => scene.remove(o.mesh));
    obstacles.length = 0;
    coins.forEach(c => scene.remove(c.mesh));
    coins.length = 0;
}

function startGame() {
    sound.init();
    clearEntities();

    STATE.status = 'PLAYING';
    STATE.speed = CONFIG.INITIAL_SPEED;
    STATE.distance = 0;
    STATE.coins = 0;
    STATE.currentLane = 0;
    STATE.targetX = 0;
    STATE.playerY = 0;
    STATE.velocityY = 0;
    STATE.isJumping = false;
    STATE.isSliding = false;
    STATE.slideTimer = 0;
    STATE.cameraShake = 0;
    player.root.position.set(0, 0, 0);

    // Pre-populate initial runway waves
    for (let z = -42; z >= -138; z -= 24) {
        spawnWave(z);
    }

    // UI transitions
    document.getElementById('start-screen').classList.add('hidden');
    document.getElementById('gameover-screen').classList.add('hidden');
    document.getElementById('pause-screen').classList.add('hidden');
    document.getElementById('hud').classList.remove('hidden');
    document.getElementById('hud-best').textContent = `${STATE.bestDistance}m`;

    const hint = document.getElementById('mobile-hint');
    hint.style.opacity = '1';
    setTimeout(() => { hint.style.opacity = '0'; }, 3500);
}

function pauseGame() {
    if (STATE.status !== 'PLAYING') return;
    STATE.status = 'PAUSED';
    document.getElementById('pause-screen').classList.remove('hidden');
}

function resumeGame() {
    if (STATE.status !== 'PAUSED') return;
    STATE.status = 'PLAYING';
    document.getElementById('pause-screen').classList.add('hidden');
    lastTime = performance.now();
}

function triggerGameOver(obstacleType) {
    STATE.status = 'GAMEOVER';
    STATE.cameraShake = 0.65;
    sound.playCrash();

    // Red damage flash
    const flash = document.getElementById('flash-overlay');
    flash.style.opacity = '1';
    setTimeout(() => { flash.style.opacity = '0'; }, 240);

    const finalDist = Math.floor(STATE.distance);
    const isNewRecord = finalDist > STATE.bestDistance;
    if (isNewRecord) {
        STATE.bestDistance = finalDist;
        localStorage.setItem('templeDash_bestDist', String(STATE.bestDistance));
    }
    STATE.totalCoins += STATE.coins;
    localStorage.setItem('templeDash_totalCoins', String(STATE.totalCoins));

    // Tailored feedback message based on obstacle type
    const reasonEl = document.getElementById('crash-reason');
    if (obstacleType === 'LOW_LOG') {
        reasonEl.textContent = 'Tripped over a mossy jungle log! Jump (▲) over low logs.';
    } else if (obstacleType === 'HIGH_GATE') {
        reasonEl.textContent = 'Struck a spiked temple gate! Slide (▼) beneath high gates.';
    } else {
        reasonEl.textContent = 'Smashed into a solid stone pillar! Dodge (◀ ▶) left or right.';
    }

    document.getElementById('final-score').textContent = `${finalDist}m`;
    document.getElementById('final-coins').textContent = STATE.coins;
    document.getElementById('gameover-best').textContent = `${STATE.bestDistance}m`;
    document.getElementById('new-record-badge').classList.toggle('hidden', !isNewRecord);

    document.getElementById('hud').classList.add('hidden');
    document.getElementById('gameover-screen').classList.remove('hidden');
}

// ==========================================
// 10. UI EVENT LISTENERS
// ==========================================
document.getElementById('start-best-score').textContent = `${STATE.bestDistance}m`;
document.getElementById('start-total-coins').textContent = STATE.totalCoins;

document.getElementById('start-btn').addEventListener('click', startGame);
document.getElementById('restart-btn').addEventListener('click', startGame);
document.getElementById('restart-from-pause-btn').addEventListener('click', startGame);
document.getElementById('pause-btn').addEventListener('click', pauseGame);
document.getElementById('resume-btn').addEventListener('click', resumeGame);

document.getElementById('mute-btn').addEventListener('click', () => {
    sound.init();
    const isMuted = sound.toggleMute();
    document.getElementById('icon-sound-on').classList.toggle('hidden', isMuted);
    document.getElementById('icon-sound-off').classList.toggle('hidden', !isMuted);
});

// ==========================================
// 11. MAIN ANIMATION & SIMULATION LOOP
// ==========================================
let lastTime = performance.now();

function updateSimulation(dt) {
    // Animate torch flames continuously
    const flamePulse = 0.85 + Math.sin(performance.now() * 0.015) * 0.22;
    trackSegments.forEach(seg => {
        seg.traverse(child => {
            if (child.userData && child.userData.isFlame) {
                child.scale.set(flamePulse, flamePulse * 1.25, flamePulse);
                child.rotation.y += dt * 4;
            }
        });
    });

    if (STATE.status !== 'PLAYING') {
        player.update(dt, STATE);
        // Subtle camera shake decay on crash
        if (STATE.cameraShake > 0) {
            STATE.cameraShake = Math.max(0, STATE.cameraShake - dt * 1.8);
            camera.position.x = (Math.random() - 0.5) * STATE.cameraShake;
            camera.position.y = 5.4 + (Math.random() - 0.5) * STATE.cameraShake;
        }
        return;
    }

    // Increase forward speed & distance
    STATE.speed = Math.min(CONFIG.MAX_SPEED, STATE.speed + CONFIG.SPEED_ACCEL * dt);
    const dz = STATE.speed * dt;
    STATE.distance += dz * 0.55;

    // Speed lines vignette intensity
    const speedRatio = (STATE.speed - CONFIG.INITIAL_SPEED) / (CONFIG.MAX_SPEED - CONFIG.INITIAL_SPEED);
    document.getElementById('speed-vignette').style.opacity = (speedRatio * 0.85).toFixed(2);

    // Update HUD numbers
    document.getElementById('score-display').textContent = `${Math.floor(STATE.distance)}m`;
    document.getElementById('coin-display').textContent = STATE.coins;

    // Jump Vertical Physics
    if (STATE.isJumping) {
        STATE.playerY += STATE.velocityY * dt;
        STATE.velocityY += CONFIG.GRAVITY * dt;
        if (STATE.playerY <= 0) {
            STATE.playerY = 0;
            STATE.velocityY = 0;
            STATE.isJumping = false;
            for (let i = 0; i < 4; i++) spawnDustParticle(player.root.position.x, 0.1, 0);
        }
    }

    // Slide Timer
    if (STATE.isSliding) {
        STATE.slideTimer -= dt;
        if (STATE.slideTimer <= 0) {
            STATE.isSliding = false;
        }
    }

    // Update Character Mesh & Animations
    player.update(dt, STATE);

    // Scroll Track Segments infinitely
    for (let i = 0; i < trackSegments.length; i++) {
        const seg = trackSegments[i];
        seg.position.z += dz;
        if (seg.position.z > SEGMENT_LEN * 1.5) {
            seg.position.z -= NUM_SEGMENTS * SEGMENT_LEN;
        }
    }

    // Spawn new waves when furthest obstacle moves forward
    let furthestZ = 0;
    for (let i = 0; i < obstacles.length; i++) {
        if (obstacles[i].z < furthestZ) furthestZ = obstacles[i].z;
    }
    const minSpacing = Math.max(19, 25 - speedRatio * 4);
    if (furthestZ > CONFIG.SPAWN_Z + minSpacing) {
        spawnWave(CONFIG.SPAWN_Z);
    }

    // Update Obstacles & Check Collisions
    const playerBox = player.getHitbox();
    for (let i = obstacles.length - 1; i >= 0; i--) {
        const obs = obstacles[i];
        obs.z += dz;
        obs.mesh.position.z = obs.z;
        obs.hitbox.minZ += dz;
        obs.hitbox.maxZ += dz;

        if (boxesIntersect(playerBox, obs.hitbox)) {
            triggerGameOver(obs.type);
            return;
        }

        if (obs.z > CONFIG.DESPAWN_Z) {
            scene.remove(obs.mesh);
            obstacles.splice(i, 1);
        }
    }

    // Update Coins & Check Collection
    for (let i = coins.length - 1; i >= 0; i--) {
        const c = coins[i];
        c.z += dz;
        c.mesh.position.z = c.z;
        c.mesh.rotation.y += dt * 3.8;
        c.mesh.position.y = c.y + Math.sin(performance.now() * 0.006 + c.z) * 0.12;

        if (!c.collected) {
            const dx = Math.abs(player.root.position.x - c.mesh.position.x);
            const dy = Math.abs((STATE.playerY + 1.1) - c.mesh.position.y);
            const dzCoin = Math.abs(c.z);
            if (dx < 0.95 && dy < 1.35 && dzCoin < 0.95) {
                c.collected = true;
                STATE.coins++;
                sound.playCoin();
                spawnCoinBurst(c.mesh.position.x, c.mesh.position.y, c.z);
                scene.remove(c.mesh);
                coins.splice(i, 1);
                continue;
            }
        }

        if (c.z > CONFIG.DESPAWN_Z) {
            scene.remove(c.mesh);
            coins.splice(i, 1);
        }
    }

    updateParticles(dt);

    // Dynamic Chase Camera (smoothly follows lane + mouse drag offset)
    if (!isMouseDown) {
        STATE.camYawOffset = THREE.MathUtils.lerp(STATE.camYawOffset, 0, dt * 3);
        STATE.camPitchOffset = THREE.MathUtils.lerp(STATE.camPitchOffset, 0, dt * 3);
    }
    const desiredCamX = player.root.position.x * 0.48 + STATE.camYawOffset;
    const desiredCamY = 5.4 + STATE.playerY * 0.25 + STATE.camPitchOffset;
    camera.position.x = THREE.MathUtils.lerp(camera.position.x, desiredCamX, dt * 8);
    camera.position.y = THREE.MathUtils.lerp(camera.position.y, desiredCamY, dt * 8);
    camera.lookAt(player.root.position.x * 0.3, 1.9, -12);

    // Torch light follows player
    playerTorchLight.position.x = player.root.position.x;
}

function animate(now) {
    requestAnimationFrame(animate);
    const dt = Math.min(0.05, (now - lastTime) / 1000);
    lastTime = now;

    updateSimulation(dt);
    renderer.render(scene, camera);
}

// Responsive Window Resize
window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});

// Start loop on window load
window.onload = function () {
    lastTime = performance.now();
    animate(lastTime);
};
</script>
</body>
</html>
