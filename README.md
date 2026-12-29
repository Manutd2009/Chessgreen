# Chessgreen
Chess
Chessgreen
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chessgreen — Play & Puzzles</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-main: #161512;
      --bg-card: #262421;
      --accent: #81b64c;
      --sq-light: #ebecd0;
      --sq-dark: #779556;
    }
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: var(--bg-main);
      color: #f4efe6;
      min-height: 100vh;
    }
    .font-mono-chess {
      font-family: 'JetBrains Mono', monospace;
    }
    .board-container {
      position: relative;
      display: grid;
      grid-template-columns: 24px 1fr;
      gap: 8px;
    }
    .eval-bar {
      width: 24px;
      height: 100%;
      background: #312e2b;
      border-radius: 4px;
      position: relative;
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, 0.1);
      display: flex;
      flex-direction: column;
    }
    .eval-white {
      background: #e8e6e3;
      width: 100%;
      height: 50%;
      transition: height 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
    }
    .eval-black {
      background: #1b1a17;
      flex-grow: 1;
    }
    .eval-text {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
      font-size: 9px;
      font-weight: 700;
      pointer-events: none;
      z-index: 10;
      color: #1b1a17;
    }
    .board-grid {
      display: grid;
      grid-template-columns: repeat(8, 1fr);
      grid-template-rows: repeat(8, 1fr);
      aspect-ratio: 1 / 1;
      user-select: none;
    }
    .square {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }
    .sq-light { background-color: var(--sq-light); }
    .sq-dark { background-color: var(--sq-dark); }
    .sq-last { box-shadow: inset 0 0 0 9999px rgba(255, 255, 51, 0.35); }
    .sq-selected { box-shadow: inset 0 0 0 9999px rgba(129, 182, 76, 0.55); }
    .sq-check { box-shadow: inset 0 0 18px 4px rgba(220, 38, 38, 0.9); }
    .legal-dot::after {
      content: '';
      position: absolute;
      width: 28%;
      height: 28%;
      border-radius: 50%;
      background: rgba(0, 0, 0, 0.25);
    }
    .legal-capture::after {
      content: '';
      position: absolute;
      width: 84%;
      height: 84%;
      border-radius: 50%;
      border: 4px solid rgba(0, 0, 0, 0.25);
    }
    .piece-svg {
      width: 86%;
      height: 86%;
      pointer-events: none;
    }
    .theme-green { --sq-light: #ebecd0; --sq-dark: #779556; }
    .theme-wood  { --sq-light: #f0d9b5; --sq-dark: #b58863; }
    .theme-slate { --sq-light: #dee3e6; --sq-dark: #788a94; }
  </style>
</head>
<body class="antialiased">
  <div class="max-w-6xl mx-auto px-3 sm:px-6 py-4">
    <header class="flex flex-wrap items-center justify-between gap-3 mb-4 pb-3 border-b border-white/10">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-lg bg-[#81b64c] text-[#161512] flex items-center justify-center font-bold text-xl">♞</div>
        <div>
          <h1 class="text-xl font-bold leading-none">Chessgreen</h1>
          <p class="text-xs text-white/50 mt-0.5">Browser Stockfish • Real-time Eval</p>
        </div>
      </div>
      <nav class="flex items-center gap-2">
        <button id="mode-play" class="px-3.5 py-1.5 rounded-lg text-sm font-semibold bg-[#81b64c] text-[#161512]">Play AI</button>
        <button id="mode-puzzle" class="px-3.5 py-1.5 rounded-lg text-sm font-semibold bg-[#262421] text-white/80 border border-white/10">Daily Puzzles</button>
      </nav>
    </header>

    <main class="grid grid-cols-1 lg:grid-cols-[minmax(0,590px)_1fr] gap-5 items-start">
      <section class="flex flex-col gap-2">
        <!-- Opponent Clock -->
        <div class="flex items-center justify-between bg-[#262421] px-3.5 py-2 rounded-lg border border-white/5">
          <div>
            <div id="opponent-name" class="text-sm font-semibold">Stockfish (Club)</div>
            <div id="engine-status" class="text-[11px] text-white/50">Ready</div>
          </div>
          <div id="clock-top" class="font-mono-chess text-lg font-semibold px-3 py-1 rounded bg-[#161512]">05:00</div>
        </div>

        <!-- Board + Eval Bar Wrapper -->
        <div class="board-container">
          <div class="eval-bar">
            <span id="eval-score" class="eval-text top-1">+0.0</span>
            <div id="eval-white" class="eval-white"></div>
            <div class="eval-black"></div>
          </div>
          <div id="board-wrapper" class="theme-green rounded-lg overflow-hidden shadow-2xl border border-white/10">
            <div id="board" class="board-grid w-full"></div>
          </div>
        </div>

        <!-- Player Clock -->
        <div class="flex items-center justify-between bg-[#262421] px-3.5 py-2 rounded-lg border border-white/5">
          <div>
            <div id="player-label" class="text-sm font-semibold">You</div>
            <div id="game-status" class="text-[11px] text-[#81b64c]">White to move</div>
          </div>
          <div id="clock-bottom" class="font-mono-chess text-lg font-semibold px-3 py-1 rounded bg-[#161512]">05:00</div>
        </div>
      </section>

      <aside class="bg-[#262421] rounded-xl border border-white/10 p-4 flex flex-col gap-4">
        <div id="panel-play" class="flex flex-col gap-4">
          <!-- Side Selector -->
          <div class="flex flex-col gap-1 text-xs text-white/60">
            Play Side
            <div class="grid grid-cols-3 gap-2 bg-[#161512] p-1 rounded-lg border border-white/10">
              <button id="side-w" class="py-1.5 rounded text-xs font-semibold bg-[#81b64c] text-[#161512]">White</button>
              <button id="side-b" class="py-1.5 rounded text-xs font-semibold text-white/70 hover:text-white">Black</button>
              <button id="side-r" class="py-1.5 rounded text-xs font-semibold text-white/70 hover:text-white">Random</button>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <label class="flex flex-col gap-1 text-xs text-white/60">Difficulty
              <select id="difficulty-select" class="bg-[#161512] text-white text-sm rounded-lg px-2.5 py-2 border border-white/10">
                <option value="2">Beginner (Depth 2)</option>
                <option value="6" selected>Club (Depth 6)</option>
                <option value="12">Advanced (Depth 12)</option>
              </select>
            </label>
            <label class="flex flex-col gap-1 text-xs text-white/60">Time Control
              <select id="time-select" class="bg-[#161512] text-white text-sm rounded-lg px-2.5 py-2 border border-white/10">
                <option value="180">3+0 Blitz</option>
                <option value="300" selected>5+0 Blitz</option>
                <option value="600">10+0 Rapid</option>
              </select>
            </label>
          </div>

          <label class="flex flex-col gap-1 text-xs text-white/60">Board Theme
            <select id="theme-select" class="bg-[#161512] text-white text-sm rounded-lg px-2.5 py-2 border border-white/10">
              <option value="theme-green">Classic Green</option>
              <option value="theme-wood">Walnut Wood</option>
              <option value="theme-slate">Slate Gray</option>
            </select>
          </label>

          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
            <button id="btn-new" class="px-3 py-2 rounded-lg text-xs font-semibold bg-[#81b64c] text-[#161512]">New Game</button>
            <button id="btn-flip" class="px-3 py-2 rounded-lg text-xs font-semibold bg-[#161512] border border-white/10">Flip Board</button>
            <button id="btn-undo" class="px-3 py-2 rounded-lg text-xs font-semibold bg-[#161512] border border-white/10">Undo</button>
            <button id="btn-copy-pgn" class="px-3 py-2 rounded-lg text-xs font-semibold bg-[#161512] border border-white/10">Copy PGN</button>
          </div>

          <div>
            <div class="flex items-center justify-between mb-1.5">
              <span class="text-xs font-semibold uppercase tracking-wider text-white/50">Move History (SAN)</span>
              <span id="move-count" class="text-xs font-mono-chess text-white/40">0 moves</span>
            </div>
            <div id="move-list" class="font-mono-chess text-sm bg-[#161512] rounded-lg border border-white/10 p-2.5 h-48 overflow-y-auto grid grid-cols-[2.2rem_1fr_1fr] gap-y-1 content-start"></div>
          </div>
        </div>

        <!-- Puzzle Panel -->
        <div id="panel-puzzle" class="hidden flex-col gap-4">
          <div class="flex items-center justify-between">
            <div>
              <h2 id="puzzle-title" class="text-base font-bold">Puzzle #1</h2>
              <p id="puzzle-desc" class="text-xs text-white/60 mt-0.5">Find the best tactical move.</p>
            </div>
            <span id="puzzle-streak" class="font-mono-chess text-xs bg-[#81b64c]/20 text-[#81b64c] px-2.5 py-1 rounded-full font-semibold">Streak: 0</span>
          </div>
          <div id="puzzle-feedback" class="text-sm rounded-lg px-3 py-2.5 bg-[#161512] border border-white/10 text-white/70">Play the winning move.</div>
          <div class="flex gap-2">
            <button id="btn-hint" class="flex-1 px-3 py-2 rounded-lg text-xs font-semibold bg-[#161512] border border-white/10">Show Hint</button>
            <button id="btn-next-puzzle" class="flex-1 px-3 py-2 rounded-lg text-xs font-semibold bg-[#81b64c] text-[#161512]">Next Puzzle</button>
          </div>
        </div>
      </aside>
    </main>
  </div>

  <script>
    const GLYPHS = { wK:'♔',wQ:'♕',wR:'♖',wB:'♗',wN:'♘',wP:'♙',bK:'♚',bQ:'♛',bR:'♜',bB:'♝',bN:'♞',bP:'♟' };
    const PUZZLES = [
      { title:'Puzzle #1 — Back Rank Mate', desc:'White to move: mate in 1.', fen:'6k1/5ppp/8/8/8/8/5PPP/3R2K1 w - - 0 1', sol:['d1d8'], hint:'Use the 8th rank.' },
      { title:'Puzzle #2 — Corridor Mate', desc:'White to move: mate in 1.', fen:'4r1k1/5ppp/8/8/8/8/5PPP/4R1K1 w - - 0 1', sol:['e1e8'], hint:'Trade off the back-rank defender.' },
      { title:'Puzzle #3 — Scholar Finish', desc:'White to move: mate in 1.', fen:'r1bqkb1r/pppp1ppp/2n2n2/4p2Q/2B1P3/8/PPPP1PPP/RNB1K1NR w KQkq - 4 4', sol:['h5f7'], hint:'Attack f7.' },
      { title:'Puzzle #4 — Ladder Mate', desc:'White to move: mate in 1.', fen:'7k/R7/6R1/8/8/8/8/6K1 w - - 0 1', sol:['g6g8'], hint:'Push the rook to g8.' },
      { title:'Puzzle #5 — Knight Fork', desc:'Black to move: jump in.', fen:'r1bqk2r/pppp1ppp/2n5/4p3/2B1P3/5Q2/PPPP1PPP/RNB1K1NR b KQkq - 1 3', sol:['c6d4'], hint:'Hit the queen and c2.' }
    ];

    const game = new Chess();
    let mode = 'play', orientation = 'w', selected = null, legal = [], lastMove = null, gameOver = false;
    let whiteTime = 300, blackTime = 300, timer = null, puzzleIdx = 0, streak = 0;
    let playerColor = 'w', engineReady = false, stockfish = null;

    function svgPiece(code) {
      const w = code[0] === 'w';
      return `<svg class="piece-svg" viewBox="0 0 100 100"><text x="50" y="76" text-anchor="middle" font-size="78" fill="${w?'#fff':'#1b1a17'}" stroke="${w?'#1b1a17':'#e5e5e5'}" stroke-width="2.2">${GLYPHS[code]}</text></svg>`;
    }

    const audioCtx = typeof AudioContext !== 'undefined' ? new AudioContext() : null;
    function playSound(type) {
      if (!audioCtx) return;
      if (audioCtx.state === 'suspended') audioCtx.resume();
      const osc = audioCtx.createOscillator(), gain = audioCtx.createGain();
      osc.connect(gain); gain.connect(audioCtx.destination);
      if (type === 'capture') {
        osc.frequency.setValueAtTime(220, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.12);
        osc.start(); osc.stop(audioCtx.currentTime + 0.12);
      } else if (type === 'check') {
        osc.frequency.setValueAtTime(520, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.12, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.2);
        osc.start(); osc.stop(audioCtx.currentTime + 0.2);
      } else {
        osc.frequency.setValueAtTime(320, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.06, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.08);
        osc.start(); osc.stop(audioCtx.currentTime + 0.08);
      }
    }

    function initStockfish() {
      try {
        const url = 'https://cdnjs.cloudflare.com/ajax/libs/stockfish.js/10.0.2/stockfish.js';
        const blob = new Blob([`importScripts('${url}');`], { type: 'application/javascript' });
        stockfish = new Worker(URL.createObjectURL(blob));
        stockfish.onmessage = (e) => {
          const line = String(e.data || '');
          if (line === 'uciok') {
            engineReady = true;
            document.getElementById('engine-status').textContent = 'Stockfish ready';
          }
          if (line.includes('info depth') && line.includes('score cp')) {
            const parts = line.split(' ');
            const idx = parts.indexOf('cp');
            if (idx !== -1) {
              let cp = parseInt(parts[idx + 1], 10);
              if (game.turn() === 'b') cp = -cp;
              updateEvalBar(cp / 100);
            }
          } else if (line.includes('info depth') && line.includes('score mate')) {
            const parts = line.split(' ');
            const idx = parts.indexOf('mate');
            if (idx !== -1) {
              const m = parseInt(parts[idx + 1], 10);
              updateEvalBar(m > 0 ? 99 : -99, true);
            }
          }
          if (line.startsWith('bestmove') && mode === 'play' && !gameOver) {
            const uci = line.split(' ')[1];
            if (uci && uci !== '(none)' && game.turn() !== playerColor) {
              const m = game.move({ from: uci.slice(0,2), to: uci.slice(2,4), promotion: uci[4] || 'q' });
              if (m) {
                lastMove = { from: m.from, to: m.to };
                playSound(m.captured ? 'capture' : 'move');
                renderAll();
              }
            }
          }
        };
        stockfish.postMessage('uci');
      } catch { document.getElementById('engine-status').textContent = 'Fallback AI'; }
    }

    function updateEvalBar(score, isMate = false) {
      const whitePct = Math.max(5, Math.min(95, 50 + (score * 4.5)));
      document.getElementById('eval-white').style.height = `${whitePct}%`;
      const txt = isMate ? `M${Math.abs(Math.round(score/10))}` : `${score > 0 ? '+' : ''}${score.toFixed(1)}`;
      document.getElementById('eval-score').textContent = txt;
    }

    function askEngine() {
      if (mode !== 'play' || game.game_over() || gameOver || game.turn() === playerColor) return;
      const depth = parseInt(document.getElementById('difficulty-select').value, 10) || 6;
      if (stockfish && engineReady) {
        stockfish.postMessage(`position fen ${game.fen()}`);
        stockfish.postMessage(`go depth ${depth}`);
      } else {
        setTimeout(() => {
          const moves = game.moves({ verbose: true });
          if (!moves.length) return;
          const m = game.move(moves[Math.floor(Math.random() * moves.length)]);
          if (m) { lastMove = { from: m.from, to: m.to }; playSound('move'); renderAll(); }
        }, 300);
      }
    }

    function renderBoard() {
      const board = document.getElementById('board');
      board.innerHTML = '';
      const files = ['a','b','c','d','e','f','g','h'], ranks = ['8','7','6','5','4','3','2','1'];
      const rf = orientation === 'w' ? files : [...files].reverse(), rr = orientation === 'w' ? ranks : [...ranks].reverse();
      const targets = new Set(legal.map(m => m.to));
      for (let r = 0; r < 8; r++) for (let c = 0; c < 8; c++) {
        const sq = rf[c] + rr[r], sqEl = document.createElement('div');
        sqEl.className = `square ${(r+c)%2===0?'sq-light':'sq-dark'}`;
        if (lastMove && (sq === lastMove.from || sq === lastMove.to)) sqEl.classList.add('sq-last');
        if (selected === sq) sqEl.classList.add('sq-selected');
        const piece = game.get(sq);
        if (piece && piece.type === 'k' && piece.color === game.turn() && game.in_check()) sqEl.classList.add('sq-check');
        if (targets.has(sq)) sqEl.classList.add(piece ? 'legal-capture' : 'legal-dot');
        if (piece) sqEl.innerHTML = svgPiece(piece.color + piece.type.toUpperCase());
        sqEl.onclick = () => onSquare(sq);
        board.appendChild(sqEl);
      }
    }

    function onSquare(sq) {
      if (gameOver || game.game_over()) return;
      if (!selected) {
        const p = game.get(sq);
        if (p && p.color === game.turn() && (mode !== 'play' || game.turn() === playerColor)) {
          selected = sq; legal = game.moves({ square: sq, verbose: true }); renderBoard();
        }
        return;
      }
      const cand = legal.find(m => m.to === sq);
      if (cand) {
        const move = game.move({ from: selected, to: sq, promotion: 'q' });
        selected = null; legal = [];
        if (move) {
          lastMove = { from: move.from, to: move.to };
          playSound(game.in_check() ? 'check' : (move.captured ? 'capture' : 'move'));
          if (mode === 'puzzle') checkPuzzle(move.from + move.to);
          else { renderAll(); setTimeout(askEngine, 200); }
        }
        return;
      }
      selected = null; legal = []; renderBoard();
    }

    function checkPuzzle(uci) {
      const p = PUZZLES[puzzleIdx], fb = document.getElementById('puzzle-feedback');
      if (p.sol.includes(uci)) {
        streak++; gameOver = true;
        document.getElementById('puzzle-streak').textContent = `Streak: ${streak}`;
        fb.textContent = 'Correct!';
      } else {
        streak = 0;
        document.getElementById('puzzle-streak').textContent = `Streak: ${streak}`;
        fb.textContent = 'Try again.';
        setTimeout(() => { game.undo(); lastMove = null; renderAll(); }, 500);
      }
      renderAll();
    }

    function fmt(s) { return `${String(Math.floor(s/60)).padStart(2,'0')}:${String(s%60).padStart(2,'0')}`; }
    function renderAll() {
      renderBoard();
      const h = game.history();
      document.getElementById('move-count').textContent = `${h.length} moves`;
      let html = '';
      for (let i = 0; i < h.length; i += 2) html += `<span class="text-white/40">${i/2+1}.</span><span>${h[i]}</span><span>${h[i+1]||''}</span>`;
      document.getElementById('move-list').innerHTML = html || '<span class="col-span-3 text-white/30 text-xs">No moves yet.</span>';
      document.getElementById('clock-top').textContent = fmt(orientation === 'w' ? blackTime : whiteTime);
      document.getElementById('clock-bottom').textContent = fmt(orientation === 'w' ? whiteTime : blackTime);
      document.getElementById('game-status').textContent = game.in_checkmate() ? 'Checkmate!' : `${game.turn()==='w'?'White':'Black'} to move`;
    }

    function newGame() {
      const sec = parseInt(document.getElementById('time-select').value, 10) || 300;
      whiteTime = blackTime = sec; game.reset(); gameOver = false; selected = null; legal = []; lastMove = null;
      updateEvalBar(0);
      orientation = playerColor;
      clearInterval(timer);
      timer = setInterval(() => {
        if (mode !== 'play' || gameOver || game.game_over() || !game.history().length) return;
        if (game.turn() === 'w') whiteTime = Math.max(0, whiteTime - 1); else blackTime = Math.max(0, blackTime - 1);
        renderAll();
      }, 1000);
      renderAll();
      if (playerColor === 'b') setTimeout(askEngine, 300);
    }

    function selectSide(color) {
      playerColor = color === 'r' ? (Math.random() < 0.5 ? 'w' : 'b') : color;
      ['w', 'b', 'r'].forEach(c => {
        const btn = document.getElementById(`side-${c}`);
        if (c === color) {
          btn.className = 'py-1.5 rounded text-xs font-semibold bg-[#81b64c] text-[#161512]';
        } else {
          btn.className = 'py-1.5 rounded text-xs font-semibold text-white/70 hover:text-white';
        }
      });
      newGame();
    }

    document.getElementById('side-w').onclick = () => selectSide('w');
    document.getElementById('side-b').onclick = () => selectSide('b');
    document.getElementById('side-r').onclick = () => selectSide('r');

    document.getElementById('btn-new').onclick = newGame;
    document.getElementById('btn-flip').onclick = () => { orientation = orientation === 'w' ? 'b' : 'w'; renderAll(); };
    document.getElementById('btn-undo').onclick = () => { game.undo(); game.undo(); gameOver = false; renderAll(); };
    document.getElementById('btn-copy-pgn').onclick = () => {
      navigator.clipboard.writeText(game.pgn());
      alert('PGN copied to clipboard!');
    };
    document.getElementById('theme-select').onchange = (e) => { document.getElementById('board-wrapper').className = `${e.target.value} rounded-lg overflow-hidden shadow-2xl border border-white/10`; };
    document.getElementById('mode-play').onclick = () => { mode = 'play'; document.getElementById('panel-play').classList.remove('hidden'); document.getElementById('panel-puzzle').classList.add('hidden'); newGame(); };
    document.getElementById('mode-puzzle').onclick = () => {
      mode = 'puzzle'; clearInterval(timer); gameOver = false;
      document.getElementById('panel-play').classList.add('hidden'); document.getElementById('panel-puzzle').classList.remove('hidden'); document.getElementById('panel-puzzle').classList.add('flex');
      const p = PUZZLES[puzzleIdx % PUZZLES.length]; game.load(p.fen); orientation = game.turn();
      document.getElementById('puzzle-title').textContent = p.title; document.getElementById('puzzle-desc').textContent = p.desc;
      document.getElementById('puzzle-feedback').textContent = 'Play the winning move.'; renderAll();
    };
    document.getElementById('btn-hint').onclick = () => { document.getElementById('puzzle-feedback').textContent = `Hint: ${PUZZLES[puzzleIdx % PUZZLES.length].hint}`; };
    document.getElementById('btn-next-puzzle').onclick = () => { puzzleIdx++; document.getElementById('mode-puzzle').click(); };

    initStockfish();
    newGame();
  </script>
</body>
</html>
