<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Pac-Maze Arcade</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    background-color: #09090b;
    color: #fafafa;
    font-family: 'Courier New', Courier, monospace;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    padding: 8px;
    user-select: none;
    -webkit-user-select: none;
  }
  #hud {
    display: flex;
    justify-content: space-between;
    width: 100%;
    max-width: 448px;
    padding: 4px 6px 8px;
    font-size: 18px;
    font-weight: bold;
    letter-spacing: 1px;
  }
  .label { color: #a1a1aa; font-size: 11px; display: block; }
  #game-container {
    position: relative;
    border: 3px solid #2563eb;
    border-radius: 6px;
    box-shadow: 0 0 20px rgba(37, 99, 235, 0.35);
    background: #000;
  }
  canvas {
    display: block;
    max-width: 94vw;
    max-height: 68vh;
    width: auto;
    height: auto;
  }
  #overlay {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.85);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 20px;
    z-index: 10;
  }
  #overlay h1 {
    color: #facc15;
    font-size: 28px;
    margin-bottom: 10px;
    text-shadow: 2px 2px #b45309;
  }
  #overlay p {
    color: #d4d4d8;
    font-size: 14px;
    margin-bottom: 20px;
    line-height: 1.5;
  }
  #start-btn {
    background: #facc15;
    color: #09090b;
    border: none;
    padding: 14px 32px;
    font-family: inherit;
    font-size: 17px;
    font-weight: bold;
    border-radius: 6px;
    cursor: pointer;
    text-transform: uppercase;
    touch-action: manipulation;
  }
  #start-btn:active { transform: scale(0.95); }

  #dpad {
    display: grid;
    grid-template-columns: repeat(3, 52px);
    grid-template-rows: repeat(2, 46px);
    gap: 6px;
    margin-top: 10px;
  }
  .pad-btn {
    background: #18181b;
    color: #facc15;
    border: 2px solid #3f3f46;
    border-radius: 8px;
    font-size: 18px;
    font-weight: bold;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    touch-action: manipulation;
  }
  .pad-btn:active {
    background: #facc15;
    color: #09090b;
  }
  #controls-hint {
    margin-top: 6px;
    font-size: 11px;
    color: #71717a;
  }
</style>
</head>
<body>

<div id="hud">
  <div><span class="label">SCORE</span><span id="score">0</span></div>
  <div><span class="label">HIGH SCORE</span><span id="high-score">0</span></div>
  <div><span class="label">LIVES</span><span id="lives">3</span></div>
</div>

<div id="game-container">
  <canvas id="game" width="448" height="496"></canvas>
  <div id="overlay">
    <h1 id="overlay-title">PAC-MAZE</h1>
    <p id="overlay-msg">Clear all dots. Eat big pellets to turn the tables on ghosts.<br><br>Arrow Keys, WASD, Swipe, or D-Pad below.</p>
    <button id="start-btn" type="button">Start Game</button>
  </div>
</div>

<div id="dpad">
  <div></div>
  <button class="pad-btn" type="button" data-dir="UP">&#9650;</button>
  <div></div>
  <button class="pad-btn" type="button" data-dir="LEFT">&#9664;</button>
  <button class="pad-btn" type="button" data-dir="DOWN">&#9660;</button>
  <button class="pad-btn" type="button" data-dir="RIGHT">&#9654;</button>
</div>

<div id="controls-hint">Arrow Keys / WASD / Swipe / Tap D-Pad</div>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const scoreEl = document.getElementById('score');
const highScoreEl = document.getElementById('high-score');
const livesEl = document.getElementById('lives');
const overlay = document.getElementById('overlay');
const overlayTitle = document.getElementById('overlay-title');
const overlayMsg = document.getElementById('overlay-msg');
const startBtn = document.getElementById('start-btn');

const TILE = 16;
const COLS = 28;
const ROWS = 31;

// 0: empty, 1: wall, 2: dot, 3: power pellet, 4: ghost gate
const BASE_MAP = [
  "1111111111111111111111111111",
  "1222222222222112222222222221",
  "1211112111112112111112111121",
  "1311112111112112111112111131",
  "1211112111112112111112111121",
  "1222222222222222222222222221",
  "1211112112111111112112111121",
  "1211112112111111112112111121",
  "1222222112222112222112222221",
  "1111112111110110111112111111",
  "0000012111110110111112100000",
  "0000012110000000000112100000",
  "0000012110111441110112100000",
  "1111112110100000010112111111",
  "0000002000100000010002000000",
  "1111112110100000010112111111",
  "0000012110111111110112100000",
  "0000012110000000000112100000",
  "0000012110111111110112100000",
  "1111112110111111110112111111",
  "1222222222222112222222222221",
  "1211112111112112111112111121",
  "1211112111112112111112111121",
  "1322112222222002222222112231",
  "1112112112111111112112112111",
  "1112112112111111112112112111",
  "1222222112222112222112222221",
  "1211111111112112111111111121",
  "1211111111112112111111111121",
  "1222222222222222222222222221",
  "1111111111111111111111111111"
];

let map = [];
let score = 0;
let highScore = Number(localStorage.getItem('pacmaze_high') || 0);
let lives = 3;
let dotsRemaining = 0;
let frightenedTimer = 0;
let ghostCombo = 0;
let gameRunning = false;
let animFrame;
let mouthOpen = 0;
let mouthDir = 1;

highScoreEl.textContent = highScore;

const DIRS = {
  LEFT:  { x: -1, y: 0 },
  RIGHT: { x: 1,  y: 0 },
  UP:    { x: 0,  y: -1 },
  DOWN:  { x: 0,  y: 1 },
  NONE:  { x: 0,  y: 0 }
};

let player = {};
let ghosts = [];

function initMap() {
  map = BASE_MAP.map(row => row.split('').map(Number));
  dotsRemaining = 0;
  for (let r = 0; r < ROWS; r++) {
    for (let c = 0; c < COLS; c++) {
      if (map[r][c] === 2 || map[r][c] === 3) dotsRemaining++;
    }
  }
}

function resetPositions() {
  // Exact center of tile (col 13, row 23) -> (13.5 * 16, 23.5 * 16)
  player = {
    x: 13.5 * TILE,
    y: 23.5 * TILE,
    dir: DIRS.LEFT,
    nextDir: DIRS.LEFT,
    speed: 2
  };

  // Nakatapat lahat sa center ng open tiles para walang sabit
  ghosts = [
    { name: 'Blinky', color: '#ef4444', x: 13.5 * TILE, y: 11.5 * TILE, dir: DIRS.LEFT,  speed: 1.75, state: 'chase', exitTimer: 0 },
    { name: 'Pinky',  color: '#f472b6', x: 13.5 * TILE, y: 14.5 * TILE, dir: DIRS.UP,    speed: 1.7,  state: 'house', exitTimer: 60 },
    { name: 'Inky',   color: '#38bdf8', x: 11.5 * TILE, y: 14.5 * TILE, dir: DIRS.RIGHT, speed: 1.65, state: 'house', exitTimer: 180 },
    { name: 'Clyde',  color: '#fb923c', x: 15.5 * TILE, y: 14.5 * TILE, dir: DIRS.LEFT,  speed: 1.6,  state: 'house', exitTimer: 300 }
  ];
  frightenedTimer = 0;
}

function startGame(e) {
  if (e) e.preventDefault();
  score = 0;
  lives = 3;
  scoreEl.textContent = score;
  livesEl.textContent = lives;
  initMap();
  resetPositions();
  overlay.style.display = 'none';
  gameRunning = true;
  cancelAnimationFrame(animFrame);
  loop();
}

function isTileOpen(col, row) {
  if (row === 14 && (col < 0 || col >= COLS)) return true; // Side tunnel
  if (col < 0 || col >= COLS || row < 0 || row >= ROWS) return false;
  const tile = map[row][col];
  return tile !== 1 && tile !== 4;
}

function wrapTunnel(entity) {
  if (entity.x < -TILE / 2) entity.x = COLS * TILE + TILE / 2;
  if (entity.x > COLS * TILE + TILE / 2) entity.x = -TILE / 2;
}

// Smooth tile-based movement: hindi na sasabit sa kanto
function updatePlayer() {
  const col = Math.floor(player.x / TILE);
  const row = Math.floor(player.y / TILE);
  const centerX = (col + 0.5) * TILE;
  const centerY = (row + 0.5) * TILE;
  const distToCenter = Math.hypot(player.x - centerX, player.y - centerY);

  // Instant reverse anytime
  if (
    player.nextDir !== DIRS.NONE &&
    player.nextDir.x === -player.dir.x &&
    player.nextDir.y === -player.dir.y
  ) {
    player.dir = player.nextDir;
  }

  // Kapag malapit sa center ng tile, check kung pwede lumiko sa nextDir
  if (distToCenter <= player.speed) {
    if (
      player.nextDir !== DIRS.NONE &&
      isTileOpen(col + player.nextDir.x, row + player.nextDir.y)
    ) {
      player.x = centerX;
      player.y = centerY;
      player.dir = player.nextDir;
    }

    // Kung pader ang nasa harap, huminto nang malinis sa center ng tile
    if (!isTileOpen(col + player.dir.x, row + player.dir.y)) {
      player.x = centerX;
      player.y = centerY;
      return;
    }
  }

  player.x += player.dir.x * player.speed;
  player.y += player.dir.y * player.speed;
  wrapTunnel(player);

  // Kainin ang dot o power pellet
  const newCol = Math.floor(player.x / TILE);
  const newRow = Math.floor(player.y / TILE);
  if (newRow >= 0 && newRow < ROWS && newCol >= 0 && newCol < COLS) {
    const tile = map[newRow][newCol];
    if (tile === 2) {
      map[newRow][newCol] = 0;
      addScore(10);
      dotsRemaining--;
    } else if (tile === 3) {
      map[newRow][newCol] = 0;
      addScore(50);
      dotsRemaining--;
      frightenedTimer = 420;
      ghostCombo = 0;
      ghosts.forEach(g => {
        if (g.state === 'chase') {
          g.dir = { x: -g.dir.x, y: -g.dir.y };
        }
      });
    }
  }

  if (dotsRemaining === 0) {
    winGame();
  }
}

function updateGhosts() {
  if (frightenedTimer > 0) frightenedTimer--;

  ghosts.forEach(g => {
    // 1. Nasa loob ng ghost house (nag-aantay o papunta sa pinto)
    if (g.state === 'house') {
      if (g.exitTimer > 0) {
        g.exitTimer--;
        // Mag-bounce nang konti sa loob habang naghihintay
        g.y += Math.sin(g.exitTimer * 0.15) * 0.3;
        return;
      }
      // Step A: Igitna muna sa x = 13.5 * TILE (tapat ng pinto)
      const doorX = 13.5 * TILE;
      const exitY = 11.5 * TILE;
      if (Math.abs(g.x - doorX) > 1.5) {
        g.x += Math.sign(doorX - g.x) * 1.4;
      } else {
        // Step B: Umakyat palabas ng gate papuntang row 11.5
        g.x = doorX;
        g.y -= 1.4;
        if (g.y <= exitY) {
          g.y = exitY;
          g.state = 'chase';
          g.dir = Math.random() < 0.5 ? DIRS.LEFT : DIRS.RIGHT;
        }
      }
      return;
    }

    // 2. Nasa labas ng maze (Chase / Frightened)
    const speed = frightenedTimer > 0 ? g.speed * 0.6 : g.speed;
    const col = Math.floor(g.x / TILE);
    const row = Math.floor(g.y / TILE);
    const centerX = (col + 0.5) * TILE;
    const centerY = (row + 0.5) * TILE;
    const distToCenter = Math.hypot(g.x - centerX, g.y - centerY);

    if (distToCenter <= speed) {
      const options = [DIRS.UP, DIRS.DOWN, DIRS.LEFT, DIRS.RIGHT].filter(d => {
        if (d.x === -g.dir.x && d.y === -g.dir.y) return false;
        return isTileOpen(col + d.x, row + d.y);
      });

      if (options.length > 0) {
        g.x = centerX;
        g.y = centerY;

        if (frightenedTimer > 0) {
          g.dir = options[Math.floor(Math.random() * options.length)];
        } else {
          let tx = player.x;
          let ty = player.y;
          if (g.name === 'Pinky') {
            tx += player.dir.x * TILE * 3;
            ty += player.dir.y * TILE * 3;
          } else if (g.name === 'Inky') {
            tx -= player.dir.x * TILE * 2;
            ty -= player.dir.y * TILE * 2;
          } else if (g.name === 'Clyde' && Math.hypot(g.x - player.x, g.y - player.y) < TILE * 6) {
            tx = 0;
            ty = ROWS * TILE;
          }

          options.sort((a, b) => {
            const distA = Math.hypot((centerX + a.x * TILE) - tx, (centerY + a.y * TILE) - ty);
            const distB = Math.hypot((centerX + b.x * TILE) - tx, (centerY + b.y * TILE) - ty);
            return distA - distB;
          });
          g.dir = options[0];
        }
      } else if (!isTileOpen(col + g.dir.x, row + g.dir.y)) {
        g.x = centerX;
        g.y = centerY;
        g.dir = { x: -g.dir.x, y: -g.dir.y };
      }
    }

    g.x += g.dir.x * speed;
    g.y += g.dir.y * speed;
    wrapTunnel(g);

    // Banggaan kay Pac-Man
    if (Math.hypot(g.x - player.x, g.y - player.y) < TILE * 0.75) {
      if (frightenedTimer > 0) {
        ghostCombo++;
        addScore(200 * ghostCombo);
        g.x = 13.5 * TILE;
        g.y = 14.5 * TILE;
        g.state = 'house';
        g.exitTimer = 90;
      } else {
        handlePlayerDeath();
      }
    }
  });
}

function addScore(pts) {
  score += pts;
  scoreEl.textContent = score;
  if (score > highScore) {
    highScore = score;
    highScoreEl.textContent = highScore;
    localStorage.setItem('pacmaze_high', highScore);
  }
}

function handlePlayerDeath() {
  lives--;
  livesEl.textContent = lives;
  if (lives <= 0) {
    gameRunning = false;
    overlayTitle.textContent = 'GAME OVER';
    overlayMsg.textContent = `Final Score: ${score}`;
    startBtn.textContent = 'Play Again';
    overlay.style.display = 'flex';
  } else {
    resetPositions();
  }
}

function winGame() {
  gameRunning = false;
  overlayTitle.textContent = 'STAGE CLEAR!';
  overlayMsg.textContent = `You cleared the maze! Score: ${score}`;
  startBtn.textContent = 'Play Again';
  overlay.style.display = 'flex';
}

function draw() {
  ctx.fillStyle = '#000';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  for (let r = 0; r < ROWS; r++) {
    for (let c = 0; c < COLS; c++) {
      const tile = map[r][c];
      const x = c * TILE;
      const y = r * TILE;

      if (tile === 1) {
        ctx.fillStyle = '#1d4ed8';
        ctx.fillRect(x + 1, y + 1, TILE - 2, TILE - 2);
      } else if (tile === 4) {
        ctx.fillStyle = '#f472b6';
        ctx.fillRect(x, y + TILE / 2 - 2, TILE, 4);
      } else if (tile === 2) {
        ctx.fillStyle = '#fde68a';
        ctx.beginPath();
        ctx.arc(x + TILE / 2, y + TILE / 2, 2.2, 0, Math.PI * 2);
        ctx.fill();
      } else if (tile === 3) {
        ctx.fillStyle = '#fef08a';
        ctx.beginPath();
        ctx.arc(x + TILE / 2, y + TILE / 2, 5.5, 0, Math.PI * 2);
        ctx.fill();
      }
    }
  }

  mouthOpen += 0.08 * mouthDir;
  if (mouthOpen > 0.25 || mouthOpen < 0.02) mouthDir *= -1;

  let angle = 0;
  if (player.dir === DIRS.DOWN) angle = Math.PI / 2;
  else if (player.dir === DIRS.LEFT) angle = Math.PI;
  else if (player.dir === DIRS.UP) angle = -Math.PI / 2;

  ctx.fillStyle = '#facc15';
  ctx.beginPath();
  ctx.moveTo(player.x, player.y);
  ctx.arc(
    player.x,
    player.y,
    TILE * 0.46,
    angle + mouthOpen * Math.PI,
    angle + (2 - mouthOpen) * Math.PI
  );
  ctx.closePath();
  ctx.fill();

  ghosts.forEach(g => {
    const r = TILE * 0.46;
    let bodyColor = g.color;
    if (frightenedTimer > 0 && g.state === 'chase') {
      bodyColor = frightenedTimer < 120 && Math.floor(frightenedTimer / 15) % 2 === 0
        ? '#f8fafc'
        : '#2563eb';
    }

    ctx.fillStyle = bodyColor;
    ctx.beginPath();
    ctx.arc(g.x, g.y - 1, r, Math.PI, 0);
    ctx.lineTo(g.x + r, g.y + r);
    ctx.lineTo(g.x + r * 0.33, g.y + r * 0.65);
    ctx.lineTo(g.x, g.y + r);
    ctx.lineTo(g.x - r * 0.33, g.y + r * 0.65);
    ctx.lineTo(g.x - r, g.y + r);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = '#fff';
    ctx.beginPath();
    ctx.arc(g.x - 3, g.y - 2, 2.3, 0, Math.PI * 2);
    ctx.arc(g.x + 3, g.y - 2, 2.3, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = '#0f172a';
    ctx.beginPath();
    ctx.arc(g.x - 3 + g.dir.x, g.y - 2 + g.dir.y, 1.2, 0, Math.PI * 2);
    ctx.arc(g.x + 3 + g.dir.x, g.y - 2 + g.dir.y, 1.2, 0, Math.PI * 2);
    ctx.fill();
  });
}

function loop() {
  if (!gameRunning) return;
  updatePlayer();
  updateGhosts();
  draw();
  animFrame = requestAnimationFrame(loop);
}

window.addEventListener('keydown', e => {
  const key = e.key.toLowerCase();
  if (['arrowup', 'arrowdown', 'arrowleft', 'arrowright', ' '].includes(key)) {
    e.preventDefault();
  }
  if (!gameRunning && (key === 'enter' || key === ' ')) {
    startGame();
    return;
  }
  if (key === 'arrowup' || key === 'w') player.nextDir = DIRS.UP;
  else if (key === 'arrowdown' || key === 's') player.nextDir = DIRS.DOWN;
  else if (key === 'arrowleft' || key === 'a') player.nextDir = DIRS.LEFT;
  else if (key === 'arrowright' || key === 'd') player.nextDir = DIRS.RIGHT;
});

document.querySelectorAll('.pad-btn').forEach(btn => {
  const dirKey = btn.getAttribute('data-dir');
  const setDirection = (e) => {
    e.preventDefault();
    player.nextDir = DIRS[dirKey];
  };
  btn.addEventListener('touchstart', setDirection, { passive: false });
  btn.addEventListener('mousedown', setDirection);
});

let touchStartX = 0;
let touchStartY = 0;

canvas.addEventListener('touchstart', e => {
  touchStartX = e.touches[0].clientX;
  touchStartY = e.touches[0].clientY;
}, { passive: true });

canvas.addEventListener('touchend', e => {
  const dx = e.changedTouches[0].clientX - touchStartX;
  const dy = e.changedTouches[0].clientY - touchStartY;
  if (Math.abs(dx) < 20 && Math.abs(dy) < 20) return;

  if (Math.abs(dx) > Math.abs(dy)) {
    player.nextDir = dx > 0 ? DIRS.RIGHT : DIRS.LEFT;
  } else {
    player.nextDir = dy > 0 ? DIRS.DOWN : DIRS.UP;
  }
}, { passive: true });

startBtn.addEventListener('click', startGame);
startBtn.addEventListener('touchend', startGame);

initMap();
resetPositions();
draw();
</script>
</body>
</html>
