🎾 Maine ek Tennis Game banaya hai, sirf HTML, CSS aur JavaScript se!

✅ Computer ke against match
✅ Asli tennis scoring (15, 30, 40, Deuce)
✅ Mouse, touch aur keyboard controls
✅ Koi library nahi, sab ek hi file mein

▶️ Kaise khelein:
1. Neeche ka code tennis.html naam se save karein
2. File ko browser mein kholein
3. Click ya Space se serve karein

Kya aap CPU ko hara sakte hain? Comment mein batayein! 👇
#JavaScript #HTML #CSS #GameDev #CodingProjects

👇 CODE 👇

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tennis Game</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { min-height: 100vh; display: flex; flex-direction: column; align-items: center; justify-content: center;
         gap: 10px; padding: 10px; background: #102a1c; color: #fff; font-family: system-ui, sans-serif; }
  #score { font-size: 1.3rem; font-weight: 700; text-align: center; }
  canvas { width: min(100%, 440px, 52vh); aspect-ratio: 2 / 3; border-radius: 8px; touch-action: none; }
  p { font-size: .85rem; opacity: .75; text-align: center; }
</style>
</head>
<body>
<div id="score"></div>
<canvas id="game" width="400" height="600"></canvas>
<p>Mouse / finger / ← → se racket chalayein. Click, tap ya Space se serve. P = pause.</p>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const scoreEl = document.getElementById('score');
const W = canvas.width, H = canvas.height;
const PW = 70, PH = 10, R = 7, WIN_GAMES = 3;

const player = { x: W / 2, y: H - 40 };
const cpu = { x: W / 2, y: 40 };
const ball = { x: 0, y: 0, vx: 0, vy: 0 };
const keys = {};
let points, games, state, message, server, aim;

function reset() {
  points = [0, 0];
  games = [0, 0];
  server = 0;               // 0 = player, 1 = computer
  message = 'Click / Space se serve karein';
  newPoint();
}

function newPoint() {
  state = 'serve';
  ball.vx = ball.vy = 0;
  aim = 0;
  updateScore();
}

function scoreText() {
  const [a, b] = points;
  if (a >= 3 && b >= 3) {
    if (a === b) return 'Deuce';
    return a > b ? 'Advantage: Aap' : 'Advantage: CPU';
  }
  const names = [0, 15, 30, 40];
  return `${names[a]} - ${names[b]}`;
}

function updateScore() {
  scoreEl.innerHTML = `Games: Aap ${games[0]} - ${games[1]} CPU<br>${scoreText()}`;
}

function winPoint(who) {
  points[who]++;
  message = who === 0 ? 'Point aapka!' : 'Point CPU ka';
  if (points[who] >= 4 && points[who] - points[1 - who] >= 2) {
    games[who]++;
    points = [0, 0];
    server = 1 - server;
    message = who === 0 ? 'Game aapka!' : 'Game CPU ka';
  }
  newPoint();
  if (games[who] === WIN_GAMES) {
    state = 'over';
    message = who === 0 ? '🏆 Aap match jeet gaye!' : 'CPU match jeet gaya';
  }
}

function serve() {
  if (state === 'over') { reset(); return; }
  if (state !== 'serve') return;
  state = 'play';
  ball.vy = server === 0 ? -5 : 5;
  ball.vx = (Math.random() - 0.5) * 4;
}

// Racket ke kis hisse pe ball lagi, usse angle banta hai
function hit(paddle, dir) {
  const offset = (ball.x - paddle.x) / (PW / 2 + R);
  const speed = Math.min(Math.hypot(ball.vx, ball.vy) * 1.05, 11);
  const angle = offset * 0.9;
  ball.vx = speed * Math.sin(angle);
  ball.vy = dir * speed * Math.cos(angle);
  ball.y = paddle.y + dir * (PH / 2 + R);
  if (paddle === player) aim = (Math.random() - 0.5) * PW * 0.9;
}

function clamp(x) {
  return Math.max(PW / 2, Math.min(W - PW / 2, x));
}

function update(dt) {
  if (keys.ArrowLeft) player.x = clamp(player.x - 7 * dt);
  if (keys.ArrowRight) player.x = clamp(player.x + 7 * dt);

  // CPU ki speed limited hai, isliye use haraya ja sakta hai
  const target = ball.vy < 0 ? ball.x + aim : W / 2;
  const step = 4.2 * dt;
  cpu.x = clamp(cpu.x + Math.max(-step, Math.min(step, target - cpu.x)));

  if (state === 'serve') {
    const p = server === 0 ? player : cpu;
    ball.x = p.x;
    ball.y = p.y + (server === 0 ? -16 : 16);
    if (server === 1 && (cpu.wait = (cpu.wait || 0) + dt) > 70) {
      cpu.wait = 0;
      serve();
    }
    return;
  }
  if (state !== 'play') return;

  const oldY = ball.y;
  ball.x += ball.vx * dt;
  ball.y += ball.vy * dt;

  if (ball.x < R || ball.x > W - R) {
    ball.x = Math.max(R, Math.min(W - R, ball.x));
    ball.vx *= -1;
  }

  const near = p => Math.abs(ball.x - p.x) <= PW / 2 + R;
  const front = PH / 2 + R;
  if (ball.vy > 0 && oldY <= player.y - front && ball.y >= player.y - front && near(player)) hit(player, -1);
  if (ball.vy < 0 && oldY >= cpu.y + front && ball.y <= cpu.y + front && near(cpu)) hit(cpu, 1);

  if (ball.y > H + R) winPoint(1);
  else if (ball.y < -R) winPoint(0);
}

function draw() {
  ctx.fillStyle = '#2e7d4f';
  ctx.fillRect(0, 0, W, H);
  ctx.strokeStyle = '#fff';
  ctx.lineWidth = 3;
  ctx.strokeRect(20, 20, W - 40, H - 40);
  ctx.beginPath();
  [[60, 20, 60, H - 20], [W - 60, 20, W - 60, H - 20],
   [60, 160, W - 60, 160], [60, H - 160, W - 60, H - 160],
   [W / 2, 160, W / 2, H - 160]].forEach(([a, b, c, d]) => { ctx.moveTo(a, b); ctx.lineTo(c, d); });
  ctx.stroke();

  ctx.fillStyle = '#ddd';               // net
  ctx.fillRect(0, H / 2 - 3, W, 6);

  ctx.fillStyle = '#ffcc33';
  ctx.fillRect(player.x - PW / 2, player.y - PH / 2, PW, PH);
  ctx.fillStyle = '#ff6b6b';
  ctx.fillRect(cpu.x - PW / 2, cpu.y - PH / 2, PW, PH);

  ctx.fillStyle = '#d8ff3e';
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, R, 0, Math.PI * 2);
  ctx.fill();

  if (state !== 'play') {
    ctx.fillStyle = 'rgba(0,0,0,.6)';
    ctx.fillRect(30, H / 2 - 45, W - 60, 90);
    ctx.fillStyle = '#fff';
    ctx.textAlign = 'center';
    ctx.font = 'bold 20px system-ui';
    ctx.fillText(state === 'paused' ? 'Paused' : message, W / 2, H / 2 - 5);
    ctx.font = '14px system-ui';
    const sub = state === 'over' ? 'Dobara khelne ke liye click karein'
              : state === 'paused' ? 'P dabayein'
              : server === 0 ? 'Aapki serve: click / Space' : 'CPU serve kar raha hai...';
    ctx.fillText(sub, W / 2, H / 2 + 22);
  }
}

function move(e) {
  if (state === 'paused') return;
  const rect = canvas.getBoundingClientRect();
  player.x = clamp((e.clientX - rect.left) * W / rect.width);
}
canvas.addEventListener('pointermove', move);
canvas.addEventListener('pointerdown', e => {
  move(e);
  if (server === 0 || state === 'over') serve();
});
addEventListener('keydown', e => {
  if (['Space', 'ArrowLeft', 'ArrowRight'].includes(e.code)) e.preventDefault();
  keys[e.code] = true;
  if (e.code === 'Space' && (server === 0 || state === 'over')) serve();
  if (e.code === 'KeyP') {
    if (state === 'play') state = 'paused';
    else if (state === 'paused') state = 'play';
  }
});
addEventListener('keyup', e => keys[e.code] = false);

let last = performance.now();
function loop(now) {
  const dt = Math.min((now - last) / (1000 / 60), 2);   // har screen par same speed
  last = now;
  update(dt);
  draw();
  requestAnimationFrame(loop);
}

reset();
requestAnimationFrame(loop);
</script>
</body>
</html>
