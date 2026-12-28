# Game-free-fire
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Arena 3D Shooter - Unlimited Edition</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', sans-serif; }
    body { overflow: hidden; background: #111; color: #fff; user-select: none; }
    #hud {
      position: fixed; top: 12px; left: 12px; right: 12px;
      display: flex; justify-content: space-between; align-items: flex-start;
      pointer-events: none; z-index: 10;
    }
    .panel {
      background: rgba(0, 0, 0, 0.65); padding: 10px 14px; border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.2); backdrop-filter: blur(4px);
    }
    .currency { font-size: 16px; font-weight: bold; display: flex; gap: 16px; }
    .gold { color: #ffd700; }
    .diamond { color: #00e5ff; }
    .cheat-badge { color: #00ff88; font-weight: bold; font-size: 14px; margin-top: 4px; }
    #crosshair {
      position: fixed; top: 50%; left: 50%; width: 20px; height: 20px;
      transform: translate(-50%, -50%); pointer-events: none; z-index: 10;
    }
    #crosshair::before, #crosshair::after {
      content: ''; position: absolute; background: #00ff88;
    }
    #crosshair::before { top: 9px; left: 0; width: 20px; height: 2px; }
    #crosshair::after { left: 9px; top: 0; width: 2px; height: 20px; }
    #hitText {
      position: fixed; top: 38%; left: 50%; transform: translate(-50%, -50%);
      font-size: 28px; font-weight: 900; color: #ffeb3b;
      text-shadow: 0 0 10px #ff5722; pointer-events: none; z-index: 15;
      opacity: 0; transition: opacity 0.15s;
    }
    #menu {
      position: fixed; inset: 0; background: rgba(10, 12, 20, 0.88);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      z-index: 20; gap: 16px; padding: 20px;
    }
    #menu h1 { font-size: 32px; color: #ffd700; text-align: center; }
    .btn {
      background: #00c853; color: #000; border: none; padding: 12px 28px;
      font-size: 18px; font-weight: bold; border-radius: 8px; cursor: pointer;
    }
    .btn:hover { background: #00e676; }
    .shop {
      background: rgba(255,255,255,0.08); padding: 16px; border-radius: 12px;
      max-width: 680px; width: 100%; border: 1px solid rgba(255,255,255,0.15);
    }
    .shop h2 { font-size: 18px; margin-bottom: 10px; text-align: center; color: #00e5ff; }
    .skins { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 10px; }
    .skin-card {
      background: rgba(0,0,0,0.5); padding: 10px; border-radius: 8px; text-align: center;
      border: 2px solid transparent; cursor: pointer;
    }
    .skin-card.active { border-color: #00ff88; }
    .swatch { width: 32px; height: 32px; border-radius: 50%; margin: 0 auto 6px; border: 2px solid #fff; }
    .toggle-row { display: flex; align-items: center; gap: 10px; font-size: 16px; }
    .toggle-row input { width: 20px; height: 20px; cursor: pointer; }
  </style>
</head>
<body>

  <div id="hud">
    <div class="panel">
      <div class="currency">
        <span class="gold">🪙 Gold: ∞ (999,999,999)</span>
        <span class="diamond">💎 Diamond: ∞ (999,999,999)</span>
      </div>
      <div class="cheat-badge" id="cheatStatus">⚡ Cheat Auto-Headshot: AKTIF</div>
    </div>
    <div class="panel" style="text-align:right">
      <div style="font-size:18px;font-weight:bold">Skor: <span id="score">0</span></div>
      <div style="font-size:13px;color:#ccc">Tekan ESC untuk Toko &amp; Kostum</div>
    </div>
  </div>

  <div id="crosshair"></div>
  <div id="hitText">HEADSHOT! +100</div>

  <div id="menu">
    <h1>🎯 Arena 3D Shooter</h1>
    <div class="toggle-row">
      <input type="checkbox" id="autoHeadshot" checked />
      <label for="autoHeadshot">Aktifkan Cheat <b>Tembak Badan = HEADSHOT</b></label>
    </div>

    <div class="shop">
      <h2>🛒 Toko Kostum &amp; Skin Senjata (Semua Gratis / Unlimited)</h2>
      <div class="skins" id="skinList"></div>
    </div>

    <button class="btn" id="playBtn">▶ MULAI MAIN</button>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    // Konfigurasi Kostum / Skin
    const skins = [
      { name: "Cyber Gold", gun: 0xffd700, body: 0xffb300, price: "1,000 Gold" },
      { name: "Diamond Ice", gun: 0x00e5ff, body: 0x00b8d4, price: "500 Diamond" },
      { name: "Neon Ninja", gun: 0x00ff88, body: 0x1b5e20, price: "2,500 Gold" },
      { name: "Crimson Bot", gun: 0xff1744, body: 0xb71c1c, price: "1,000 Diamond" },
      { name: "Shadow Void", gun: 0xaa00ff, body: 0x311b92, price: "5,000 Gold" }
    ];
    let activeSkin = 0;

    // Scene Setup
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x1a2035);
    scene.fog = new THREE.Fog(0x1a2035, 15, 70);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 100);
    camera.position.set(0, 1.7, 8);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    // Pencahayaan
    scene.add(new THREE.AmbientLight(0xffffff, 0.7));
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
    dirLight.position.set(10, 20, 10);
    scene.add(dirLight);

    // Lantai Grid
    const grid = new THREE.GridHelper(80, 40, 0x00e5ff, 0x334155);
    scene.add(grid);

    // Senjata di Tangan (mengikuti kamera)
    const gunGeo = new THREE.BoxGeometry(0.22, 0.22, 0.8);
    const gunMat = new THREE.MeshStandardMaterial({ color: skins[0].gun, metalness: 0.6, roughness: 0.3 });
    const gun = new THREE.Mesh(gunGeo, gunMat);
    gun.position.set(0.38, -0.32, -0.65);
    camera.add(gun);
    scene.add(camera);

    // Target Robot 3D
    const targets = [];
    function spawnTarget() {
      const group = new THREE.Group();
      const bodyGeo = new THREE.BoxGeometry(1.1, 1.6, 0.7);
      const bodyMat = new THREE.MeshStandardMaterial({ color: skins[activeSkin].body });
      const body = new THREE.Mesh(bodyGeo, bodyMat);
      body.position.y = 1.0;
      body.userData = { part: "body", parentGroup: group };

      const headGeo = new THREE.BoxGeometry(0.75, 0.75, 0.75);
      const headMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
      const head = new THREE.Mesh(headGeo, headMat);
      head.position.y = 2.25;
      head.userData = { part: "head", parentGroup: group };

      group.add(body);
      group.add(head);
      group.position.set((Math.random() - 0.5) * 32, 0, -5 - Math.random() * 25);
      scene.add(group);
      targets.push({ group, body, head, speed: (Math.random() - 0.5) * 0.06 });
    }
    for (let i = 0; i < 6; i++) spawnTarget();

    // Render Toko Kostum
    const skinList = document.getElementById("skinList");
    function renderSkins() {
      skinList.innerHTML = "";
      skins.forEach((s, i) => {
        const card = document.createElement("div");
        card.className = "skin-card" + (i === activeSkin ? " active" : "");
        const hex = "#" + s.gun.toString(16).padStart(6, "0");
        card.innerHTML = `
          <div class="swatch" style="background:${hex}"></div>
          <div style="font-weight:bold;font-size:14px">${s.name}</div>
          <div style="font-size:12px;color:#ffd700">${i === activeSkin ? "DIPAKAI" : s.price}</div>
        `;
        card.onclick = () => {
          activeSkin = i;
          gunMat.color.setHex(s.gun);
          targets.forEach(t => t.body.material.color.setHex(s.body));
          renderSkins();
        };
        skinList.appendChild(card);
      });
    }
    renderSkins();

    // Cheat Toggle
    const autoHeadshotEl = document.getElementById("autoHeadshot");
    const cheatStatus = document.getElementById("cheatStatus");
    autoHeadshotEl.addEventListener("change", () => {
      cheatStatus.textContent = autoHeadshotEl.checked
        ? "⚡ Cheat Auto-Headshot: AKTIF"
        : "Cheat Auto-Headshot: Nonaktif";
      cheatStatus.style.color = autoHeadshotEl.checked ? "#00ff88" : "#ff5252";
    });

    // Kontrol Kamera & Pointer Lock
    let yaw = 0, pitch = 0, score = 0;
    const keys = {};
    const menu = document.getElementById("menu");
    const playBtn = document.getElementById("playBtn");

    playBtn.addEventListener("click", () => {
      document.body.requestPointerLock();
    });

    document.addEventListener("pointerlockchange", () => {
      menu.style.display = document.pointerLockElement === document.body ? "none" : "flex";
    });

    document.addEventListener("mousemove", (e) => {
      if (document.pointerLockElement !== document.body) return;
      yaw -= e.movementX * 0.0025;
      pitch = Math.max(-1.0, Math.min(1.0, pitch - e.movementY * 0.0025));
      camera.rotation.order = "YXZ";
      camera.rotation.y = yaw;
      camera.rotation.x = pitch;
    });

    document.addEventListener("keydown", (e) => keys[e.code] = true);
    document.addEventListener("keyup", (e) => keys[e.code] = false);

    // Menembak (Raycaster)
    const raycaster = new THREE.Raycaster();
    const hitText = document.getElementById("hitText");
    let hitTimer = null;

    function showHitFeedback(msg, color) {
      hitText.textContent = msg;
      hitText.style.color = color;
      hitText.style.opacity = "1";
      clearTimeout(hitTimer);
      hitTimer = setTimeout(() => hitText.style.opacity = "0", 450);
    }

    document.addEventListener("mousedown", () => {
      if (document.pointerLockElement !== document.body) return;
      // Efek recoil senjata
      gun.position.z = -0.5;
      setTimeout(() => gun.position.z = -0.65, 80);

      raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
      const meshes = targets.flatMap(t => [t.body, t.head]);
      const hits = raycaster.intersectObjects(meshes);

      if (hits.length > 0) {
        const hitObj = hits[0].object;
        const isHeadshot = hitObj.userData.part === "head" || autoHeadshotEl.checked;
        score += isHeadshot ? 100 : 25;
        document.getElementById("score").textContent = score;

        showHitFeedback(
          isHeadshot ? "HEADSHOT! +100" : "HIT! +25",
          isHeadshot ? "#ffeb3b" : "#00e5ff"
        );

        // Respawn target di posisi acak baru
        const grp = hitObj.userData.parentGroup;
        grp.position.set((Math.random() - 0.5) * 32, 0, -6 - Math.random() * 24);
      }
    });

    // Loop Game
    function animate() {
      requestAnimationFrame(animate);

      if (document.pointerLockElement === document.body) {
        const speed = 0.14;
        const forward = new THREE.Vector3(-Math.sin(yaw), 0, -Math.cos(yaw));
        const right = new THREE.Vector3(Math.cos(yaw), 0, -Math.sin(yaw));
        if (keys["KeyW"]) camera.position.addScaledVector(forward, speed);
        if (keys["KeyS"]) camera.position.addScaledVector(forward, -speed);
        if (keys["KeyA"]) camera.position.addScaledVector(right, -speed);
        if (keys["KeyD"]) camera.position.addScaledVector(right, speed);
      }

      // Gerakkan target ke kiri & kanan
      targets.forEach(t => {
        t.group.position.x += t.speed;
        if (Math.abs(t.group.position.x) > 18) t.speed *= -1;
      });

      renderer.render(scene, camera);
    }
    animate();

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
