<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Arcade Maze Chaser</title>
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
    overflow: hidden;
    touch-action: none;
  }
  #hud {
    display: flex;
    justify-content: space-between;
    width: 100%;
    max-width: 448px;
    padding: 10px 8px;
    font-size: 18px;
    font-weight: bold;
    letter-spacing: 1px;
  }
  .label { color: #a1a1aa; font-size: 12px; display: block; }
  #game-container {
    position: relative;
    border: 3px solid #2563eb;
    border-radius: 6px;
    box-shadow: 0 0 20px rgba(37, 99, 235, 0.35);
    background: #000;
  }
  canvas {
    display: block;
    max-width: 100vw;
    height: auto;
  }
  #overlay {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.82);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 20px;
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
  button {
    background: #facc15;
    color: #09090b;
    border: none;
    padding: 12px 28px;
    font-family: inherit;
    font-size: 16px;
    font-weight: bold;
    border-radius: 4px;
    cursor: pointer;
    text-transform: uppercase;
  }
  button:active { transform: scale(0.96); }
  #controls-hint {
    margin-top: 12px;
    font-size: 12px;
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
    <p id="overlay-msg">Clear all dots. Eat big pellets to turn the tables on ghosts.<br><br>Use Arrow Keys, WASD, or Swipe.</p>
    <button id="start-btn">Start Game</button>
  </div>
</div>

<div id="controls-hint">DESKTOP: Arrow Keys / WASD &bull; MOBILE: Swipe anywhere</div>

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

// 0: empty, 1: wall, 2: dot, 3: power pellet, 4: ghost house door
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
  player = {
    x: 13.5 * TILE,
    y: 23 * TILE,
    dir: DIRS.NONE,
    nextDir: DIRS.NONE,
    speed: 2
  };

  ghosts = [
    { name: 'Blinky', color: '#ef4444', x: 13.5 * TILE, y: 11 * TILE, dir: DIRS.LEFT,  speed: 1.75, inHouse: false, exitDelay: 0 },
    { name: 'Pinky',  color: '#f472b6', x: 13.5 * TILE, y: 14 * TILE, dir: DIRS.UP,    speed: 1.7,  inHouse: true,  exitDelay: 90 },
    { name: 'Inky',   color: '#38bdf8', x: 11.5 * TILE, y: 14 * TILE, dir: DIRS.UP,    speed: 1.65, inHouse: true,  exitDelay: 210 },
    { name: 'Clyde',  color: '#fb923c', x: 15.5 * TILE, y: 14 * TILE, dir: DIRS.UP,    speed: 1.6,  inHouse: true,  exitDelay: 330 }
  ];
  frightenedTimer = 0;
}

function startGame() {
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

function isWall(col, row, allowGate = false) {
  if (row === 14 && (col < 0 || col >= COLS)) return false; // tunnel wrap
  if (col < 0 || col >= COLS || row < 0 || row >= ROWS) return true;
  const tile = map[row][col];
  if (tile === 1) return true;
  if (tile === 4 && !allowGate) return true;
  return false;
}

function canMove(x, y, dir, allowGate = false) {
  const nextX = x + dir.x * 2;
  const nextY = y + dir.y * 2;
  const pad = TILE * 0.42;

  const corners = [
    { c: Math.floor((nextX - pad) / TILE), r: Math.floor((nextY - pad) / TILE) },
    { c: Math.floor((nextX + pad) / TILE), r: Math.floor((nextY - pad) / TILE) },
    { c: Math.floor((nextX - pad) / TILE), r: Math.floor((nextY + pad) / TILE) },
    { c: Math.floor((nextX + pad) / TILE), r: Math.floor((nextY + pad) / TILE) }
  ];

  return !corners.some(pt => isWall(pt.c, pt.r, allowGate));
}

function wrapTunnel(entity) {
  if (entity.x < -TILE /
