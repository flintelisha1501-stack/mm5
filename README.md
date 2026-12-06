<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MM5 – Official App</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, sans-serif; }
    body {
      background: linear-gradient(135deg, #1a0b2e 0%, #3b185f 50%, #16213e 100%);
      color: #fff; min-height: 100vh; display: flex; flex-direction: column; align-items: center; padding: 20px;
    }
    header { text-align: center; margin-bottom: 20px; padding-bottom: 15px; border-bottom: 2px solid #f15bb5; width: 100%; max-width: 900px; }
    .logo-container { display: flex; flex-direction: column; align-items: center; margin-bottom: 10px; }
    .app-logo {
      width: 90px; height: 90px; border-radius: 50%; object-fit: cover;
      border: 3px solid #f15bb5; box-shadow: 0 0 15px rgba(241, 91, 181, 0.5); margin-bottom: 8px;
      background: rgba(255,255,255,0.1);
    }
    .logo-btn {
      background: rgba(255,255,255,0.15); color: #f15bb5; border: 1px solid #f15bb5;
      padding: 4px 12px; border-radius: 15px; font-size: 0.75rem; cursor: pointer;
    }
    h1 { font-size: 1.9rem; color: #f15bb5; text-shadow: 0 0 10px rgba(241, 91, 181, 0.6); }
    .subtitle { color: #00f5d4; font-size: 0.95rem; margin-top: 5px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 15px; width: 100%; max-width: 900px; }
    .card {
      background: rgba(255, 255, 255, 0.08); border: 2px solid rgba(255, 255, 255, 0.2);
      border-radius: 16px; padding: 20px; text-align: center; backdrop-filter: blur(10px);
    }
    .btn {
      background: linear-gradient(90deg, #f15bb5, #9b5de5); color: #fff; border: none;
      padding: 12px 18px; border-radius: 25px; font-weight: bold; font-size: 0.95rem;
      margin-top: 12px; cursor: pointer; width: 100%;
    }
    .btn:active { transform: scale(0.97); }
    .btn-back { background: #333; margin-top: 20px; max-width: 240px; }
    .hidden { display: none !important; }
    .player-pill {
      background: rgba(0, 245, 212, 0.15); border: 2px solid #00f5d4; border-radius: 12px;
      padding: 10px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px;
    }
    .role-box { padding: 15px; border-radius: 12px; margin: 15px 0; font-weight: bold; font-size: 1.15rem; }
    .role-moerder { background: rgba(230, 57, 70, 0.3); border: 2px solid #e63946; color: #ff8fa3; }
    .role-sheriff { background: rgba(0, 119, 182, 0.3); border: 2px solid #0077b6; color: #90e0ef; }
    .role-ablenker { background: rgba(247, 127, 0, 0.3); border: 2px solid #f77f00; color: #fcbf49; }
    .role-unschuldig { background: rgba(42, 157, 143, 0.3); border: 2px solid #2a9d8f; color: #80ed99; }
    input, select { padding: 8px; border-radius: 8px; border: none; margin-top: 5px; }
  </style>
</head>
<body>

  <header>
    <div class="logo-container">
      <img id="mm5-logo-img" class="app-logo hidden" src="" alt="MM5 Logo">
      <div id="mm5-logo-placeholder" class="app-logo" style="display:flex; align-items:center; justify-content:center; font-size:2.2rem;">🔪</div>
      <label class="logo-btn">
        🖼️ Eigenes MM5-Logo hochladen
        <input type="file" accept="image/*" style="display:none;" onchange="uploadLogo(this, 'mm5_standalone_logo', 'mm5-logo-img', 'mm5-logo-placeholder')">
      </label>
    </div>
    <h1>MM5 – OFFICIAL APP</h1>
    <p class="subtitle">Elisha16 Edition • Multiplayer-Lobby & Rollen</p>
  </header>

  <!-- HAUPTMENÜ -->
  <div id="mm5-home" class="card" style="max-width: 500px; width: 100%;">
    <h2>Willkommen bei MM5</h2>
    <p style="margin: 10px 0; color: #ccc;">4 Rollen • Täuschung • Mit Freunden spielen</p>
    <button class="btn" onclick="openLobby()">▶️ LOBBY BETRETEN</button>
    <button class="btn" style="background: #3b185f; border: 1px solid #00f5d4;" onclick="toggleMusicBox()">🎵 Sieges-Songs verwalten</button>

    <div id="music-box" class="hidden" style="margin-top: 15px; text-align: left; background: rgba(0,0,0,0.4); padding: 15px; border-radius: 12px;">
      <p style="font-size: 0.8rem; color: #00f5d4; margin-bottom: 10px;">Musik bleibt im Menü & Match aus und startet nur beim Sieg!</p>
      <label style="font-size: 0.85rem;">🔴 Sieg Mörder:</label><br>
      <input type="file" accept="audio/*" onchange="winSongs.moerder = URL.createObjectURL(this.files[0])" style="margin-bottom: 10px; width: 100%;"><br>
      <label style="font-size: 0.85rem;">🔵 Sieg Sheriff:</label><br>
      <input type="file" accept="audio/*" onchange="winSongs.sheriff = URL.createObjectURL(this.files[0])" style="margin-bottom: 10px; width: 100%;"><br>
      <label style="font-size: 0.85rem;">🟢 Sieg Unschuldige & 🟠 Ablenker:</label><br>
      <input type="file" accept="audio/*" onchange="winSongs.unschuldige = URL.createObjectURL(this.files[0])" style="width: 100%;">
    </div>
  </div>

  <!-- SPIELER-LOBBY & MATCH -->
  <div id="mm5-stage" class="hidden" style="width: 100%; max-width: 900px;">
    <div id="mm5-content"></div>
    <div style="text-align: center;">
      <button class="btn btn-back" onclick="goHome()">🚪 Zum Hauptmenü</button>
    </div>
  </div>

  <script>
    function uploadLogo(input, storageKey, imgId, placeholderId) {
      const file = input.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        localStorage.setItem(storageKey, e.target.result);
        applyLogo(storageKey, imgId, placeholderId);
      };
      reader.readAsDataURL(file);
    }

    function applyLogo(storageKey, imgId, placeholderId) {
      const saved = localStorage.getItem(storageKey);
      if (saved) {
        const img = document.getElementById(imgId);
        img.src = saved;
        img.classList.remove('hidden');
        document.getElementById(placeholderId).classList.add('hidden');
      }
    }
    window.addEventListener('DOMContentLoaded', () => applyLogo('mm5_standalone_logo', 'mm5-logo-img', 'mm5-logo-placeholder'));

    const audioPlayer = new Audio();
    const winSongs = { moerder: null, sheriff: null, unschuldige: null };
    let myName = "Elisha16", myAvatar = "👑";
    let roomCode = Math.random().toString(36).substring(2, 6).toUpperCase();
    let players = [{ name: myName, avatar: myAvatar }];
    const friendsList = [
      { name: "Leon_Anime", avatar: "⚡" },
      { name: "Maya_Star", avatar: "🌟" },
      { name: "Kai_Gamer", avatar: "🎮" }
    ];

    function toggleMusicBox() { document.getElementById('music-box').classList.toggle('hidden'); }

    function goHome() {
      audioPlayer.pause();
      audioPlayer.currentTime = 0;
      document.getElementById('mm5-stage').classList.add('hidden');
      document.getElementById('mm5-home').classList.remove('hidden');
    }

    function openLobby() {
      document.getElementById('mm5-home').classList.add('hidden');
      document.getElementById('mm5-stage').classList.remove('hidden');
      renderLobby();
    }

    function inviteFriend(idx) {
      const f = friendsList[idx];
      if (!players.some(p => p.name === f.name)) {
        players.push({ name: f.name, avatar: f.avatar });
        renderLobby();
      } else {
        alert(f.name + " ist schon in deiner Lobby!");
      }
    }

    function saveProfile() {
      const val = document.getElementById('p-name').value.trim();
      const av = document.getElementById('p-avatar').value;
      if (val) {
        myName = val; myAvatar = av;
        players[0] = { name: myName, avatar: myAvatar };
        renderLobby();
      }
    }

    function joinCode() {
      const code = document.getElementById('code-input').value.trim().toUpperCase();
      if (code.length === 4) {
        roomCode = code;
        alert("Du bist Raum [" + code + "] beigetreten!");
        renderLobby();
      } else {
        alert("Bitte einen 4-stelligen Raum-Code eingeben.");
      }
    }

    function renderLobby() {
      const playersHTML = players.map(p => `
        <div class="player-pill">
          <span>${p.avatar} <strong>${p.name}</strong></span>
          <span style="color:#80ed99; font-size:0.85rem;">● Bereit</span>
        </div>
      `).join('');

      const friendsHTML = friendsList.map((f, i) => `
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
          <span>${f.avatar} ${f.name}</span>
          <button class="btn" style="width:auto; margin:0; padding:6px 12px; font-size:0.8rem;" onclick="inviteFriend(${i})">+ Einladen</button>
        </div>
      `).join('');

      document.getElementById('mm5-content').innerHTML = `
        <div class="card" style="margin-bottom:15px; border-color:#f15bb5;">
          <h2>🌐 SPIELER-LOBBY</h2>
          <p style="color:#fee440; margin:5px 0; font-size:1.1rem;">Raum-Code: <strong>${roomCode}</strong></p>
          <button class="btn" style="max-width:260px; background:#0077b6;" onclick="alert('Einladungs-Code kopiert: ' + roomCode)">📤 Code für Freunde kopieren</button>
        </div>
        <div class="grid">
          <div class="card">
            <h3>👥 Sichtbare Spieler (${players.length}/12)</h3>
            <div style="margin:12px 0;">${playersHTML}</div>
            <button class="btn" style="background:linear-gradient(90deg, #00f5d4, #2a9d8f); color:#1a0b2e;" onclick="startRound()">▶️ RUNDE STARTEN</button>
          </div>
          <div class="card">
            <h3>🤝 Freunde & Profil</h3>
            <div style="margin:10px 0;">${friendsHTML}</div>
            <hr style="margin:12px 0; border-color:rgba(255,255,255,0.2);">
            <select id="p-avatar"><option>👑</option><option>🦊</option><option>🐉</option><option>⚡</option></select>
            <input type="text" id="p-name" value="${myName}">
            <button class="btn" style="padding:8px; font-size:0.85rem;" onclick="saveProfile()">Profil speichern</button>
            <hr style="margin:12px 0; border-color:rgba(255,255,255,0.2);">
            <input type="text" id="code-input" placeholder="Raum-Code" maxlength="4" style="width:120px; text-transform:uppercase;">
            <button class="btn" style="width:auto; padding:8px 15px; font-size:0.85rem;" onclick="joinCode()">Beitreten</button>
          </div>
        </div>
      `;
    }

    function startRound() {
      audioPlayer.pause();
      const roles = [
        { id: 'moerder', name: '🔴 MÖRDER', css: 'role-moerder', desc: 'Eliminiere heimlich alle Spieler, ohne erwischt zu werden.' },
        { id: 'sheriff', name: '🔵 SHERIFF', css: 'role-sheriff', desc: 'Beschütze die Unschuldigen und stoppe den Mörder!' },
        { id: 'ablenker', name: '🟠 ABLENKER (Team Unschuldige)', css: 'role-ablenker', desc: 'Täuschungs-Profi! Du gewinnst mit den Unschuldigen.' },
        { id: 'unschuldig', name: '🟢 UNSCHULDIGER', css: 'role-unschuldig', desc: 'Überlebe die Runde und hilf dem Sheriff.' }
      ];
      const r = roles[Math.floor(Math.random() * roles.length)];
      let ablenkerBtns = r.id === 'ablenker' ? `
        <div style="margin-top:12px;">
          <button class="btn" style="background:#f77f00;" onclick="alert('💀 Du stellst dich tot!')">💀 Todstellen</button>
          <button class="btn" style="background:#f77f00;" onclick="alert('🔫 Fake-Waffe gezogen!')">🔫 Fake-Waffe</button>
          <button class="btn" style="background:#f77f00;" onclick="alert('🔪 Fake-Messer gezogen!')">🔪 Fake-Messer</button>
        </div>
      ` : '';

      document.getElementById('mm5-content').innerHTML = `
        <div class="card" style="max-width:500px; margin:0 auto;">
          <h2>🔪 MM5 – Match läuft</h2>
          <div class="role-box ${r.css}">Deine Rolle: ${r.name}</div>
          <p>${r.desc}</p>
          ${ablenkerBtns}
          <hr style="margin:15px 0; border-color:rgba(255,255,255,0.2);">
          <button class="btn" style="background:#e63946;" onclick="triggerWin('moerder')">🔴 Mörder gewinnt</button>
          <button class="btn" style="background:#0077b6;" onclick="triggerWin('sheriff')">🔵 Sheriff gewinnt</button>
          <button class="btn" style="background:#2a9d8f;" onclick="triggerWin('unschuldige')">🟢 Unschuldige & 🟠 Ablenker gewinnen</button>
        </div>
      `;
    }

    function triggerWin(winner) {
      let title = "", color = "";
      if (winner === 'moerder') { title = "🔴 MÖRDER GEWINNT!"; color = "#e63946"; if (winSongs.moerder) { audioPlayer.src = winSongs.moerder; audioPlayer.play(); } }
      else if (winner === 'sheriff') { title = "🔵 SHERIFF GEWINNT!"; color = "#0077b6"; if (winSongs.sheriff) { audioPlayer.src = winSongs.sheriff; audioPlayer.play(); } }
      else { title = "🟢 UNSCHULDIGE & 🟠 ABLENKER GEWINNEN!"; color = "#2a9d8f"; if (winSongs.unschuldige) { audioPlayer.src = winSongs.unschuldige; audioPlayer.play(); } }

      document.getElementById('mm5-content').innerHTML = `
        <div class="card" style="max-width:500px; margin:0 auto; border-color:${color};">
          <h2 style="color:${color};">${title}</h2>
          <p style="margin:15px 0; color:#00f5d4;">🎵 Elisha16 Sieges-Song läuft!</p>
          <button class="btn" onclick="openLobby()">🔄 Zurück zur Lobby</button>
        </div>
      `;
    }
  </script>
</body>
</html>

