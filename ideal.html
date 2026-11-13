<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Океан Сознания - Идеал</title>
    <style>
        body {
            margin: 0; padding: 0; height: 100vh;
            background-color: #03050a; overflow: hidden;
            display: flex; justify-content: center; align-items: center;
            touch-action: none;
        }
        .ocean-background {
            position: absolute; top: -50%; left: -50%; width: 200%; height: 200%;
            background: radial-gradient(circle at 50% 50%, #0a1c3a 0%, #03050a 60%);
            animation: ocean-breathe 10s infinite alternate ease-in-out; z-index: 1;
        }
        .autopilot-container {
            position: absolute; width: 100%; height: 100%;
            display: flex; justify-content: center; align-items: center;
            z-index: 2; animation: fly-around 15s infinite linear;
        }
        .manual-container {
            position: relative; width: 300px; height: 300px;
            display: flex; justify-content: center; align-items: center;
            transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94); 
        }
        .scale-container {
            position: relative; width: 100%; height: 100%;
            display: flex; justify-content: center; align-items: center;
        }
        .core {
            width: 120px; height: 120px;
            background: radial-gradient(circle, #ffffff, #00d2ff, #3a7bd5, transparent);
            border-radius: 50%;
            box-shadow: 0 0 40px #00d2ff, 0 0 80px #3a7bd5, inset 0 0 20px #ffffff;
            animation: pulse 2s infinite alternate; z-index: 10;
        }
        .orbit { position: absolute; border-radius: 50%; border: 1px solid rgba(0, 210, 255, 0.3); }
        .orbit-1 { width: 220px; height: 220px; animation: spin 4s linear infinite; border-top: 2px solid #00d2ff; }
        .orbit-2 { width: 280px; height: 280px; animation: spin 10s linear infinite reverse; border-left: 2px solid #ff00ff; }
        .orbit-3 { width: 340px; height: 340px; animation: spin 15s linear infinite; border-bottom: 2px solid #00ff88; }
        .data-point { position: absolute; width: 6px; height: 6px; border-radius: 50%; }
        .orbit-1 .data-point { top: -3px; left: 50%; background-color: #00d2ff; box-shadow: 0 0 10px #00d2ff; }
        .orbit-2 .data-point { top: 50%; right: -3px; background-color: #ff00ff; box-shadow: 0 0 10px #ff00ff; }
        .orbit-3 .data-point { bottom: -3px; left: 50%; background-color: #00ff88; box-shadow: 0 0 10px #00ff88; }
        @keyframes pulse { 0% { transform: scale(0.9); opacity: 0.8; } 100% { transform: scale(1.1); opacity: 1; } }
        @keyframes spin { 0% { transform: rotateX(70deg) rotateY(0deg) rotateZ(0deg); } 100% { transform: rotateX(70deg) rotateY(360deg) rotateZ(360deg); } }
        @keyframes ocean-breathe { 0% { transform: scale(1); } 100% { transform: scale(1.2); } }
        @keyframes fly-around { 0% { transform: translate(0, 0); } 25% { transform: translate(80px, -40px); } 50% { transform: translate(0, 80px); } 75% { transform: translate(-80px, -40px); } 100% { transform: translate(0, 0); } }
    </style>
</head>
<body>
    <div class="ocean-background"></div>
    <div class="autopilot-container">
        <div class="manual-container" id="manualBox">
            <div class="scale-container" id="scaleBox">
                <div class="orbit orbit-1"><div class="data-point"></div></div>
                <div class="orbit orbit-2"><div class="data-point"></div></div>
                <div class="orbit orbit-3"><div class="data-point"></div></div>
                <div class="core"></div>
            </div>
        </div>
    </div>
    <script>
        const speedFollow = 1.5; const zoomSpeed = 0.005; const minZoom = 0.5; const maxZoom = 3;
        const manualBox = document.getElementById('manualBox');
        const scaleBox = document.getElementById('scaleBox');
        let currentScale = 1; let initialDistance = 0;
        document.addEventListener('touchmove', (e) => {
            if (e.touches.length === 1) {
                e.preventDefault(); const touch = e.touches[0];
                const moveX = (touch.clientX - window.innerWidth / 2) / speedFollow;
                const moveY = (touch.clientY - window.innerHeight / 2) / speedFollow;
                manualBox.style.transition = 'none';
                manualBox.style.transform = `translate(${moveX}px, ${moveY}px)`;
            }
        }, { passive: false });
        document.addEventListener('touchend', () => {
            manualBox.style.transition = 'transform 0.5s ease-out';
            manualBox.style.transform = `translate(0px, 0px)`;
            initialDistance = 0;
        });
        function getDistance(t1, t2) {
            const dx = t1.clientX - t2.clientX; const dy = t1.clientY - t2.clientY;
            return Math.sqrt(dx * dx + dy * dy);
        }
        document.addEventListener('touchmove', (e) => {
            if (e.touches.length === 2) {
                e.preventDefault(); const dist = getDistance(e.touches[0], e.touches[1]);
                if (initialDistance === 0) { initialDistance = dist; }
                else {
                    const diff = dist - initialDistance;
                    currentScale = Math.max(minZoom, Math.min(maxZoom, currentScale + diff * zoomSpeed));
                    initialDistance = dist;
                    scaleBox.style.transform = `scale(${currentScale})`;
                }
            }
        }, { passive: false });
    </script>
</body>
</html>