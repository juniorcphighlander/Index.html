<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Diamond Universe: Pro Edition</title>
    <style>
        :root { 
            --gold: #fbc02d; 
            --gold-light: #fff2ae;
            --cyan: #00e5ff; 
            --purple: #7b1fa2;
            --glass: rgba(0, 0, 0, 0.7);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Orbitron', sans-serif; -webkit-tap-highlight-color: transparent; }
        
        /* FUNDO DE GAME ANIMADO */
        body { 
            background: #050505;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(123, 31, 162, 0.2) 0%, transparent 40%),
                radial-gradient(circle at 80% 70%, rgba(0, 229, 255, 0.15) 0%, transparent 40%),
                url('https://www.transparenttextures.com/patterns/stardust.png');
            color: #fff; 
            overflow: hidden; 
            width: 100vw; height: 100vh; 
            display: flex; align-items: center; justify-content: center;
        }

        @keyframes bgMove {
            0% { background-position: 0% 0%; }
            100% { background-position: 100% 100%; }
        }

        /* FUNDO DE REVELAÇÃO (DENTRO DO JOGO) */
        #main-bg { 
            position: fixed; inset: 0; 
            background: url('https://images.unsplash.com/photo-1614728263952-84ea256f9679?auto=format&fit=crop&w=1920') center/cover;
            z-index: 1;
            opacity: 0;
            transition: 1.5s ease;
        }
        .reveal-active #main-bg { opacity: 1; }

        /* TELA DE LOGIN / MODAIS */
        .modal { position: fixed; inset: 0; z-index: 5000; display: flex; align-items: center; justify-content: center; background: rgba(0,0,0,0.4); backdrop-filter: blur(5px); }
        
        .card { 
            background: var(--glass);
            backdrop-filter: blur(20px);
            padding: 40px 30px;
            border-radius: 30px;
            border: 2px solid rgba(251, 192, 45, 0.3);
            text-align: center;
            width: 90%;
            max-width: 400px;
            box-shadow: 0 0 50px rgba(0,0,0,0.8), inset 0 0 20px rgba(251, 192, 45, 0.1);
            animation: fadeIn 0.8s ease-out;
        }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

        .logo {
            font-size: 38px;
            font-weight: 900;
            margin-bottom: 30px;
            text-transform: uppercase;
            letter-spacing: 4px;
            background: linear-gradient(to bottom, var(--gold-light), var(--gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 10px rgba(251, 192, 45, 0.5));
        }

        /* INPUTS */
        .input-group { text-align: left; margin-top: 15px; }
        .input-group label { font-size: 10px; color: var(--gold); text-transform: uppercase; margin-left: 10px; letter-spacing: 1px; }
        
        input { 
            width: 100%; 
            padding: 14px; 
            margin-top: 5px;
            border-radius: 15px; 
            border: 1px solid rgba(255,255,255,0.1); 
            background: rgba(255, 255, 255, 0.05); 
            color: white; 
            font-size: 14px;
            outline: none;
            transition: 0.3s;
        }
        input:focus { border-color: var(--cyan); box-shadow: 0 0 10px rgba(0, 229, 255, 0.3); }

        /* BOTÕES */
        button.btn-main { 
            width: 100%; 
            padding: 16px; 
            border-radius: 15px; 
            border: none; 
            background: linear-gradient(180deg, var(--gold-light), var(--gold));
            font-weight: 900; 
            color: #2b1f00; 
            cursor: pointer; 
            margin-top: 20px; 
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.4);
            transition: 0.3s;
        }
        button.btn-main:hover { transform: translateY(-2px); filter: brightness(1.1); }

        .btn-secondary { background: transparent !important; color: var(--cyan) !important; border: 1px solid var(--cyan) !important; }
        .btn-guest { background: rgba(255,255,255,0.05) !important; color: #fff !important; border: 1px dashed rgba(255,255,255,0.3) !important; margin-top: 10px; font-size: 11px; }

        /* INTERFACE DO JOGO */
        .ui-layer { position: relative; z-index: 10; width: 95%; max-width: 440px; display: none; }
        .hud { background: var(--glass); padding: 20px; border-radius: 25px; border: 1px solid rgba(255,255,255,0.1); margin-bottom: 15px; }
        
        #board { 
            display: grid; grid-template-columns: repeat(7, 1fr); gap: 8px; 
            background: rgba(0, 0, 0, 0.5); padding: 12px; border-radius: 20px; 
            border: 1px solid rgba(255,255,255,0.1);
        }
        .tile { 
            aspect-ratio: 1; background: rgba(255,255,255,0.05); border-radius: 12px; 
            display: flex; align-items: center; justify-content: center; font-size: 28px; 
            cursor: pointer; border: 1px solid transparent; transition: 0.2s;
        }
        .tile:hover { background: rgba(255,255,255,0.1); }
        .tile.selected { border-color: var(--gold); background: rgba(251, 192, 45, 0.2); transform: scale(1.15); z-index: 10; box-shadow: 0 0 20px var(--gold); }
        .tile.match { transform: scale(0); opacity: 0; }
        
        .bar-bg { height: 10px; background: rgba(255,255,255,0.1); border-radius: 5px; margin-top: 5px; overflow: hidden; }
        .bar-fill { height: 100%; transition: 0.6s; width: 0%; }
    </style>
</head>
<body>

<div id="main-bg"></div>

<div id="auth-screen" class="modal">
    <div class="card">
        <div class="logo">Diamond<br>Universe</div>
        
        <div id="auth-form">
            <div class="input-group">
                <label>Utilizador</label>
                <input type="text" id="username" placeholder="Teu nome de herói">
            </div>
            
            <div id="email-box" style="display:none" class="input-group">
                <label>Email</label>
                <input type="email" id="email" placeholder="teu@email.com">
            </div>

            <div class="input-group">
                <label>Password</label>
                <input type="password" id="password" placeholder="••••••••">
            </div>

            <button class="btn-main" onclick="handleAuth()" id="auth-btn">ENTRAR NO JOGO</button>
            <button class="btn-main btn-secondary" onclick="toggleAuth()" id="toggle-btn">CRIAR NOVA CONTA</button>
            <button class="btn-main btn-guest" onclick="enterAsGuest()">MODO VISITANTE (OFFLINE)</button>
        </div>
    </div>
</div>

<div id="mode-screen" class="modal" style="display:none">
    <div class="card">
        <div class="logo" style="font-size: 22px;">ESCOLHE O MODO</div>
        <p id="welcome-txt" style="font-size: 14px; margin-bottom: 20px; color: var(--cyan);"></p>
        <button class="btn-main" onclick="startGame('solo')">AVENTURA SOLO</button>
        <button class="btn-main btn-secondary" onclick="startGame('pvp')">BATALHA PVP (100 💎)</button>
        <p onclick="location.reload()" style="margin-top:25px; font-size:11px; opacity:0.4; cursor:pointer;">Sair da conta</p>
    </div>
</div>

<div class="ui-layer" id="game-ui">
    <div class="hud">
        <div style="display:flex; justify-content: space-between; font-size: 11px;">
            <span>PONTOS: <b id="score-me">0</b></span>
            <span>META: <b>5000</b></span>
        </div>
        <div class="bar-bg"><div id="bar-me" class="bar-fill" style="background: var(--cyan); box-shadow: 0 0 10px var(--cyan);"></div></div>
        
        <div id="opp-ui" style="display:none; margin-top:15px;">
            <div style="display:flex; justify-content: space-between; font-size: 11px; color: #ff3b30;">
                <span>RIVAL: <b id="score-opp">0</b></span>
            </div>
            <div class="bar-bg"><div id="bar-opp" class="bar-fill" style="background: #ff3b30;"></div></div>
        </div>
    </div>
    
    <div id="board"></div>
    
    <div style="text-align:center; margin-top:15px;">
        <span style="color:var(--gold); font-weight: 900; font-size: 14px;">💎 DIAMANTES: <span id="coins-ui">0</span></span>
    </div>
</div>

<script>
    const ICONS = ['💎', '🟣', '🟠', '🟦', '🟡', '🍀'];
    let user = { name: "", coins: 0 };
    let game = { active: false, score: 0, oppScore: 0, target: 5000, tiles: [], selected: null, isPvp: false, processing: false };
    let isLoginMode = true;

    function toggleAuth() {
        isLoginMode = !isLoginMode;
        document.getElementById('email-box').style.display = isLoginMode ? 'none' : 'block';
        document.getElementById('auth-btn').innerText = isLoginMode ? 'ENTRAR NO JOGO' : 'REGISTAR AGORA';
        document.getElementById('toggle-btn').innerText = isLoginMode ? 'CRIAR NOVA CONTA' : 'VOLTAR AO LOGIN';
    }

    function enterAsGuest() {
        user = { name: "Guest" + Math.floor(Math.random()*99), coins: 200 };
        showModes();
    }

    function handleAuth() {
        const u = document.getElementById('username').value;
        if(!u) return alert("Insira um nome");
        user = { name: u, coins: 500 };
        showModes();
    }

    function showModes() {
        document.getElementById('auth-screen').style.display = 'none';
        document.getElementById('mode-screen').style.display = 'flex';
        document.getElementById('welcome-txt').innerText = "OLÁ, " + user.name.toUpperCase();
        document.getElementById('coins-ui').innerText = user.coins;
    }

    function startGame(mode) {
        game.isPvp = (mode === 'pvp');
        document.getElementById('mode-screen').style.display = 'none';
        document.getElementById('game-ui').style.display = 'block';
        document.getElementById('opp-ui').style.display = game.isPvp ? 'block' : 'none';
        document.body.classList.add('reveal-active');
        initGame();
    }

    function initGame() {
        game.score = 0; game.oppScore = 0; game.active = true;
        createBoard();
        if(game.isPvp) startAI();
    }

    function createBoard() {
        const b = document.getElementById('board');
        b.innerHTML = ''; game.tiles = [];
        for(let i=0; i<49; i++) {
            const t = document.createElement('div');
            t.className = 'tile';
            t.dataset.idx = i;
            t.innerHTML = ICONS[Math.floor(Math.random()*ICONS.length)];
            t.onclick = () => onTileClick(t);
            b.appendChild(t); game.tiles.push(t);
        }
    }

    function onTileClick(t) {
        if(!game.active || game.processing) return;
        if(game.selected) {
            const i1 = parseInt(game.selected.dataset.idx);
            const i2 = parseInt(t.dataset.idx);
            if([i1-1, i1+1, i1-7, i1+7].includes(i2)) {
                game.processing = true;
                let tmp = t.innerHTML;
                t.innerHTML = game.selected.innerHTML;
                game.selected.innerHTML = tmp;
                checkMatches();
            }
            game.selected.classList.remove('selected');
            game.selected = null;
        } else {
            game.selected = t;
            t.classList.add('selected');
        }
    }

    function checkMatches() {
        let matched = new Set();
        for(let i=0; i<49; i++) {
            let ic = game.tiles[i].innerHTML;
            if(i%7 < 5 && ic == game.tiles[i+1].innerHTML && ic == game.tiles[i+2].innerHTML) [i, i+1, i+2].forEach(n => matched.add(n));
            if(i < 35 && ic == game.tiles[i+7].innerHTML && ic == game.tiles[i+14].innerHTML) [i, i+7, i+14].forEach(n => matched.add(n));
        }

        if(matched.size > 0) {
            game.score += matched.size * 50;
            matched.forEach(i => {
                game.tiles[i].classList.add('match');
                setTimeout(() => {
                    game.tiles[i].innerHTML = ICONS[Math.floor(Math.random()*ICONS.length)];
                    game.tiles[i].classList.remove('match');
                }, 300);
            });
            updateUI();
            setTimeout(() => { game.processing = false; checkMatches(); }, 400);
        } else {
            game.processing = false;
        }
    }

    function updateUI() {
        document.getElementById('score-me').innerText = game.score;
        document.getElementById('bar-me').style.width = Math.min((game.score/game.target)*100, 100) + "%";
        if(game.isPvp) {
            document.getElementById('score-opp').innerText = game.oppScore;
            document.getElementById('bar-opp').style.width = Math.min((game.oppScore/game.target)*100, 100) + "%";
        }
        if(game.score >= game.target) { alert("VITÓRIA CELESTIAL!"); location.reload(); }
    }

    function startAI() {
        setInterval(() => {
            if(game.active) { game.oppScore += 100; updateUI(); }
        }, 1500);
    }
</script>
</body>
</html>
