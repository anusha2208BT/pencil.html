# pencil.html
<!doctype html>
<body style="background:#111;color:#ccc;font-family:sans-serif;text-align:center">
<h2>Air Pencil</h2>
<video id="v" playsinline muted
  style="position:fixed;left:0;top:0;width:2px;height:2px;opacity:0;pointer-events:none"></video>
<canvas id="c" width="640" height="480"></canvas>

<div style="margin:8px">
  Pencil style:
  <button id="m-index" class="on">Index finger</button>
  <button id="m-pinch">Pinch (like a pen)</button>
</div>
<div style="margin:8px">
  <button data-color="#ff4d6d">Red</button>
  <button data-color="#4dd2ff">Blue</button>
  <button data-color="#7CFC00">Green</button>
  <button data-color="#ffd23f">Yellow</button>
  <button data-color="#ffffff">White</button>
  <button id="clear">Clear all</button>
  <button id="save">Save</button>
</div>
<p id="status">Starting...</p>

<style>
  button { padding:6px 12px; border-radius:8px; border:1px solid #444; background:#222; color:#eee; cursor:pointer; }
  button.on { background:#f9a8d4; color:#3b0a24; font-weight:bold; border-color:#f9a8d4; }
</style>

<script type="module">
import { HandLandmarker, FilesetResolver }
  from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";

const c = document.getElementById('c');
const ctx = c.getContext('2d');
const v = document.getElementById('v');
const status = document.getElementById('status');

const paper = document.createElement('canvas');   // your drawing lives here
paper.width = c.width; paper.height = c.height;
const pctx = paper.getContext('2d');

// ===== settings you can tune =====
const TRIM = 2;            // points held back and discarded when you stop (bigger = cleaner ends, shorter strokes)
const COOLDOWN_MS = 200;   // pause after a stroke before a new one can start
const JUMP_LIMIT = 0.9;    // fingertip jump (as fraction of hand size) that counts as "pen lifted"
const PINCH_ON = 0.35;     // pinch starts below this
const PINCH_OFF = 0.50;    // pinch stays on until above this (hysteresis)
// =================================

let color = '#ff4d6d';
let pencilMode = 'index';
let handLandmarker, delegateUsed = '';
let lastVideoTime = -1;
let detectMs = 0;

let cursor = null;
let pose = 'none';
let candidate = 'none', candCount = 0;
let lastHandTime = 0;
let penBlockUntil = 0;

// stroke state
let pending = [];          // points not yet inked
let committed = null;      // last point that is already on the paper
let lastRaw = null;        // previous raw tip position (for jump detection)
const smooth = { x: 0, y: 0, ready: false };

function endStroke() {
  if (pending.length > 0 || committed) penBlockUntil = performance.now() + COOLDOWN_MS;
  pending = [];            // the held-back tail is thrown away = no mess
  committed = null;
  lastRaw = null;
  smooth.ready = false;
}

// ---------- load model ----------
async function loadModel() {
  const vision = await FilesetResolver.forVisionTasks(
    "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm"
  );
  const modelPath =
    "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";
  for (const delegate of ["GPU", "CPU"]) {
    try {
      handLandmarker = await HandLandmarker.createFromOptions(vision, {
        baseOptions: { modelAssetPath: modelPath, delegate },
        runningMode: "VIDEO",
        numHands: 1,
        minHandDetectionConfidence: 0.5,
        minTrackingConfidence: 0.5
      });
      delegateUsed = delegate;
      return;
    } catch (e) { console.warn(delegate + " failed", e); }
  }
  throw new Error("Could not load the hand model");
}

async function startCamera() {
  const stream = await navigator.mediaDevices.getUserMedia({
    video: { width: 480, height: 390, frameRate: 30 }
  });
  v.srcObject = stream;
  await v.play();
}

// ---------- helpers ----------
const fingerUp = (lm, tip, pip) => lm[tip].y < lm[pip].y;
const dist = (a, b) => Math.hypot((a.x - b.x) * c.width, (a.y - b.y) * c.height);

function smoothPoint(x, y) {
  if (!smooth.ready) { smooth.x = x; smooth.y = y; smooth.ready = true; }
  smooth.x += (x - smooth.x) * 0.8;
  smooth.y += (y - smooth.y) * 0.8;
  return { x: smooth.x, y: smooth.y };
}

function detectPose(lm) {
  const indexUp  = fingerUp(lm, 8, 6);
  const middleUp = fingerUp(lm, 12, 10);
  const ringUp   = fingerUp(lm, 16, 14);
  const pinkyUp  = fingerUp(lm, 20, 18);
  const handSize = dist(lm[0], lm[9]);
  const gap = dist(lm[4], lm[8]) / handSize;                // thumb-index gap relative to hand size

  if (indexUp && middleUp && ringUp && pinkyUp) return 'eraser';

  if (pencilMode === 'pinch') {
    // hysteresis: easy to keep pinching, harder to start
    const pinching = pose === 'pencil' ? gap < PINCH_OFF : gap < PINCH_ON;
    return pinching ? 'pencil' : 'hover';
  }
  // index mode: index clearly up, middle and ring folded
  const indexClear = lm[8].y < lm[6].y - 0.02;
  if (indexClear && !middleUp && !ringUp) return 'pencil';
  return 'hover';
}

function pencilTip(lm) {
  if (pencilMode === 'pinch')
    return { x: (1 - (lm[4].x + lm[8].x) / 2) * c.width, y: ((lm[4].y + lm[8].y) / 2) * c.height };
  return { x: (1 - lm[8].x) * c.width, y: lm[8].y * c.height };
}

function setPose(p) {
  if (pose === 'pencil' && p !== 'pencil') endStroke();
  pose = p; candidate = p; candCount = 0;
}

// ---------- DETECT LOOP ----------
let lastDetect = 0;
function detectLoop() {
  requestAnimationFrame(detectLoop);
  const now = performance.now();
  if (!handLandmarker || now - lastDetect < 33) return;
  if (v.currentTime === lastVideoTime) return;
  lastDetect = now;
  lastVideoTime = v.currentTime;

  const t0 = performance.now();
  const result = handLandmarker.detectForVideo(v, now);
  detectMs = performance.now() - t0;

  if (result.landmarks.length === 0) {
    if (now - lastHandTime > 200) { cursor = null; endStroke(); pose = 'none'; }
    return;
  }
  lastHandTime = now;
  const lm = result.landmarks[0];

  // --- pose change logic: leaving pencil is instant, starting needs 2 frames ---
  let p = detectPose(lm);
  if (p === 'pencil' && now < penBlockUntil) p = 'hover';      // cooldown after a stroke
  if (pose === 'pencil' && p !== 'pencil') {
    setPose(p);                                                // instant pen-up
  } else if (p !== pose) {
    if (p === candidate) candCount++; else { candidate = p; candCount = 1; }
    if (candCount >= 2) setPose(p);
  } else { candidate = p; candCount = 0; }

  if (pose === 'pencil') {
    const tip = pencilTip(lm);
    const handSize = dist(lm[0], lm[9]);

    // sudden big jump = the finger is curling away -> lift the pen
    if (lastRaw && Math.hypot(tip.x - lastRaw.x, tip.y - lastRaw.y) > handSize * JUMP_LIMIT) {
      endStroke();
      cursor = { type: 'hover', x: tip.x, y: tip.y };
      return;
    }
    lastRaw = tip;

    const pt = smoothPoint(tip.x, tip.y);
    // ignore tiny movements (avoids blobs while holding still)
    const ref = pending.length ? pending[pending.length - 1] : committed;
    if (!ref || Math.hypot(pt.x - ref.x, pt.y - ref.y) > 1.5) pending.push(pt);

    // ink only the points that are older than TRIM
    while (pending.length > TRIM) {
      const q = pending.shift();
      if (committed) {
        pctx.strokeStyle = color;
        pctx.lineWidth = 5;
        pctx.lineCap = 'round';
        pctx.lineJoin = 'round';
        pctx.beginPath();
        pctx.moveTo(committed.x, committed.y);
        pctx.lineTo(q.x, q.y);
        pctx.stroke();
      }
      committed = q;
    }
    cursor = { type: 'pencil', x: pt.x, y: pt.y };

  } else if (pose === 'eraser') {
    const px = (1 - (lm[0].x + lm[9].x) / 2) * c.width;
    const py = ((lm[0].y + lm[9].y) / 2) * c.height;
    const r = dist(lm[0], lm[9]) * 0.8;
    pctx.save();
    pctx.globalCompositeOperation = 'destination-out';
    pctx.beginPath();
    pctx.arc(px, py, r, 0, Math.PI * 2);
    pctx.fill();
    pctx.restore();
    cursor = { type: 'eraser', x: px, y: py, r };

  } else {
    const tip = pencilTip(lm);
    cursor = { type: 'hover', x: tip.x, y: tip.y };
  }
}

// ---------- RENDER LOOP ----------
let frames = 0, fpsTime = performance.now(), fps = 0;
function render() {
  requestAnimationFrame(render);

  ctx.save();
  ctx.translate(c.width, 0);
  ctx.scale(-1, 1);
  ctx.drawImage(v, 0, 0, c.width, c.height);
  ctx.restore();

  ctx.drawImage(paper, 0, 0);

  // faint preview of the not-yet-inked tail (it disappears if you lift the pen)
  if (pending.length > 0) {
    ctx.save();
    ctx.globalAlpha = 0.35;
    ctx.strokeStyle = color;
    ctx.lineWidth = 5; ctx.lineCap = 'round'; ctx.lineJoin = 'round';
    ctx.beginPath();
    const start = committed || pending[0];
    ctx.moveTo(start.x, start.y);
    pending.forEach(q => ctx.lineTo(q.x, q.y));
    ctx.stroke();
    ctx.restore();
  }

  if (cursor) {
    ctx.lineWidth = 3;
    if (cursor.type === 'pencil') {
      ctx.fillStyle = color;
      ctx.beginPath(); ctx.arc(cursor.x, cursor.y, 6, 0, Math.PI * 2); ctx.fill();
    } else if (cursor.type === 'eraser') {
      ctx.strokeStyle = 'white';
      ctx.setLineDash([8, 6]);
      ctx.beginPath(); ctx.arc(cursor.x, cursor.y, cursor.r, 0, Math.PI * 2); ctx.stroke();
      ctx.setLineDash([]);
    } else {
      ctx.strokeStyle = 'rgba(255,255,255,0.6)';
      ctx.beginPath(); ctx.arc(cursor.x, cursor.y, 10, 0, Math.PI * 2); ctx.stroke();
    }
  }

  frames++;
  const now = performance.now();
  if (now - fpsTime > 1000) {
    fps = frames; frames = 0; fpsTime = now;
    if (handLandmarker) {
      const how = pencilMode === 'pinch' ? 'Pinch = pencil' : 'Index finger = pencil';
      status.textContent = `${how} | Open palm = eraser | ${fps} fps | detect ${detectMs.toFixed(0)} ms | ${delegateUsed}`;
    }
  }
}

// ---------- buttons ----------
function setMode(m) {
  pencilMode = m;
  endStroke(); pose = 'none';
  document.getElementById('m-index').classList.toggle('on', m === 'index');
  document.getElementById('m-pinch').classList.toggle('on', m === 'pinch');
}
document.getElementById('m-index').addEventListener('click', () => setMode('index'));
document.getElementById('m-pinch').addEventListener('click', () => setMode('pinch'));
document.querySelectorAll('[data-color]').forEach(b =>
  b.addEventListener('click', () => { color = b.dataset.color; })
);
document.getElementById('clear').addEventListener('click', () =>
  pctx.clearRect(0, 0, paper.width, paper.height)
);
document.getElementById('save').addEventListener('click', () => {
  const a = document.createElement('a');
  a.href = c.toDataURL('image/png');
  a.download = 'my-drawing.png';
  a.click();
});

// ---------- start ----------
try {
  await startCamera();
  status.textContent = 'Camera on. Loading hand model...';
  render();
  detectLoop();
  await loadModel();
} catch (e) {
  status.textContent = 'Error: ' + e.message;
  console.error(e);
}
</script>
</body>
