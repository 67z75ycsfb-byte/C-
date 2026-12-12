<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>CS 3D: Zhiguli Edition</title>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #111;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            touch-action: none;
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
        #hud {
            position: absolute;
            top: 15px;
            left: 15px;
            right: 15px;
            display: flex;
            justify-content: space-between;
            color: #fff;
            font-weight: bold;
            font-size: 16px;
            text-shadow: 1px 1px 2px #000;
            pointer-events: none;
            z-index: 10;
        }
        .hud-box {
            background: rgba(0, 0, 0, 0.5);
            padding: 6px 12px;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 16px;
            height: 16px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 10;
        }
        #crosshair::before, #crosshair::after {
            content: '';
            position: absolute;
            background: #00ff00;
        }
        #crosshair::before { top: 7px; left: 0; width: 16px; height: 2px; }
        #crosshair::after { top: 0; left: 7px; width: 2px; height: 16px; }
        
        /* Сенсорное управление */
        #joystick-zone {
            position: absolute;
            bottom: 30px;
            left: 30px;
            width: 120px;
            height: 120px;
            background: rgba(255, 255, 255, 0.15);
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            z-index: 20;
        }
        #joystick-knob {
            position: absolute;
            top: 35px;
            left: 35px;
            width: 50px;
            height: 50px;
            background: rgba(255, 255, 255, 0.6);
            border-radius: 50%;
            pointer-events: none;
        }
        #look-zone {
            position: absolute;
            top: 0;
            right: 0;
            width: 55%;
            height: 100%;
            z-index: 15;
        }
        .action-btn {
            position: absolute;
            background: rgba(255, 255, 255, 0.2);
            border: 2px solid rgba(255, 255, 255, 0.4);
            color: white;
            font-weight: bold;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 25;
            cursor: pointer;
        }
        .action-btn:active {
            background: rgba(255, 255, 255, 0.5);
        }
        #btn-fire {
            bottom: 40px;
            right: 35px;
            width: 80px;
            height: 80px;
            background: rgba(220, 50, 50, 0.5);
            border-color: rgba(255, 100, 100, 0.8);
            font-size: 16px;
        }
        #btn-jump {
            bottom: 135px;
            right: 45px;
            width: 55px;
            height: 55px;
            font-size: 12px;
        }
        #btn-weapon {
            bottom: 50px;
            right: 130px;
            width: 60px;
            height: 60px;
            font-size: 12px;
        }
        #start-overlay {
            position: absolute;
            inset: 0;
            background: rgba(0, 0, 0, 0.85);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: white;
            z-index: 100;
            text-align: center;
            padding: 20px;
        }
        #start-btn {
            margin-top: 20px;
            padding: 15px 35px;
            font-size: 20px;
            font-weight: bold;
            background: #e67e22;
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
        }
        #damage-flash {
            position: absolute;
            inset: 0;
            background: rgba(255, 0, 0, 0.4);
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.15s;
            z-index: 5;
        }
    </style>
    <script src="https://cloudflare.com"></script>
</head>
<body>

<div id="game-container">
    <div id="damage-flash"></div>
    <div id="hud">
        <div class="hud-box">HP: <span id="hp-val">100</span></div>
        <div class="hud-box">Оружие: <span id="weapon-val">AK-47</span></div>
        <div class="hud-box">Счёт: <span id="score-val">0</span></div>
    </div>
    <div id="crosshair"></div>

    <!-- Зоны управления -->
    <div id="look-zone"></div>
    <div id="joystick-zone"><div id="joystick-knob"></div></div>
    
    <button type="button" id="btn-fire" class="action-btn">ОГОНЬ</button>
    <button type="button" id="btn-jump" class="action-btn">ПРЫЖОК</button>
    <button type="button" id="btn-weapon" class="action-btn">СМЕНА</button>

    <div id="start-overlay">
        <h1>CS 3D: ЖИГУЛИ (Mirage)</h1>
        <p>Слева — движение, справа — обзор.<br>Нажмите кнопку ниже для включения звука и старта.</p>
        <button type="button" id="start-btn">ИГРАТЬ</button>
    </div>
</div>

<script>
    // --- АУДИО (Web Audio API для работы на iPhone без внешних файлов) ---
    let audioCtx = null;
    function initAudio() {
        if (!audioCtx) {
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') {
            audioCtx.resume();
        }
    }

    function playShootSound(isAK) {
        if (!audioCtx) return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = isAK ? 'sawtooth' : 'square';
        osc.frequency.setValueAtTime(isAK ? 160 : 280, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(30, audioCtx.currentTime + 0.12);
        
        gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.12);
        
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.12);
    }

    // --- НАСТРОЙКА THREE.JS ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xd2b48c);
    scene.fog = new THREE.FogExp2(0xd2b48c, 0.025); // Туман войны

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 100);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    document.getElementById('game-container').appendChild(renderer.domElement);

    // Освещение
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xfff0dd, 0.8);
    dirLight.position.set(20, 40, 20);
    scene.add(dirLight);

    // Пол (песчаник в стиле Mirage)
    const floorGeo = new THREE.PlaneGeometry(100, 100);
    const floorMat = new THREE.MeshLambertMaterial({ color: 0xc2a378 });
    const floor = new THREE.Mesh(floorGeo, floorMat);
    floor.rotation.x = -Math.PI / 2;
    scene.add(floor);

    // Стены и укрытия (коллайдеры)
    const obstacles = [];
    const wallMat = new THREE.MeshLambertMaterial({ color: 0xdfb98a });
    const crateMat = new THREE.MeshLambertMaterial({ color: 0x8b5a2b });

    function addBox(x, y, z, w, h, d, mat) {
        const geo = new THREE.BoxGeometry(w, h, d);
        const mesh = new THREE.Mesh(geo, mat);
        mesh.position.set(x, y, z);
        scene.add(mesh);
        obstacles.push({
            minX: x - w / 2, maxX: x + w / 2,
            minZ: z - d / 2, maxZ: z + d / 2,
            mesh: mesh
        });
        return mesh;
    }

    // Границы карты
    addBox(0, 3, -45, 90, 6, 2, wallMat);
    addBox(0, 3, 45, 90, 6, 2, wallMat);
    addBox(-45, 3, 0, 2, 6, 90, wallMat);
    addBox(45, 3, 0, 2, 6, 90, wallMat);

    // Стены центра и проходов
    addBox(-12, 2.5, -10, 14, 5, 2, wallMat);
    addBox(12, 2.5, 8, 2, 5, 16, wallMat);
    addBox(0, 2.5, 20, 18, 5, 2, wallMat);
    addBox(-20, 2.5, 12, 2, 5, 14, wallMat);

    // Ящики
    addBox(-5, 1, -4, 2, 2, 2, crateMat);
    addBox(6, 1, -15, 2.5, 2, 2.5, crateMat);

    // --- 3D МОДЕЛЬ "ЖИГУЛИ" (ВАЗ-2106) ---
    function createZhiguli(x, z, rotY, colorHex) {
        const car = new THREE.Group();
        const bodyMat = new THREE.MeshLambertMaterial({ color: colorHex });
        const glassMat = new THREE.MeshLambertMaterial({ color: 0x223344 });
        const wheelMat = new THREE.MeshLambertMaterial({ color: 0x1a1a1a });
        const chromeMat = new THREE.MeshLambertMaterial({ color: 0xcccccc });

        // Нижняя часть кузова
        const chassis = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.65, 4.1), bodyMat);
        chassis.position.y = 0.55;
        car.add(chassis);

