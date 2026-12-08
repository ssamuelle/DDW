<script setup>
import { ref, reactive, onMounted, onBeforeUnmount } from 'vue'

const IMAGE = 'https://avatars.githubusercontent.com/u/187120564?v=4.png'
const root = ref(null)
const cv = ref(null)
const mode = ref('menu') // menu | play | over
const msg = ref('')
const hud = reactive({ score: 0, level: 1, hp: 100, kills: 0, need: 10, bombs: 3, combo: 0, fx: 0, total: 0 })

const NAMES = ['WARM-UP', 'BRUH', 'GLASS RAIN', 'BLACK HOLE', 'MEGA SPRAY', 'CHINA STORM', 'REALITY.EXE', 'PHOTO APOCALYPSE', 'HEAT DEATH', 'ABSOLUTE CINEMA']
const SAY = ['你疯了吗？！', 'SYSTEM OVERLOAD!!!', 'THE PHOTO IS ALIVE', '电脑正在爆炸！！！', 'ERROR 404: SANITY', 'RUN FOR YOUR LIFE', 'ABSOLUTE CINEMA', '哈哈哈哈哈哈']
const EMO = ['🔥', '💀', '😂', '🚀', '💥', '🤯', '⭐', '🍕', '🐸', '👁️', '🌈', '⚡']
const CHR = '中国你好哈龙火疯啊天电脑爆炸'

const img = new Image()
img.src = IMAGE

let ctx, W, H, raf, last = 0, T = 0, frame = 0, fxCount = 0, msgTimer, AC
let shake = 0, flash = 0, scare = 0, lastShatter = -1, spawnT = 0, fireT = 0, dashCd = 0, comboT = 0, rainT = 0, eventT = 0
let enemies = [], bullets = [], parts = [], shards = [], rings = [], texts = [], picks = []
const P = { x: 0, y: 0, r: 28, inv: 0, dash: 0, dx: 1, dy: 0 }
const M = { x: 0, y: 0, down: false, right: false }
const K = {}

const rnd = (a, b) => Math.random() * (b - a) + a
const pick = a => a[Math.floor(Math.random() * a.length)]

function beep(f, d = 0.08, ty = 'square', v = 0.04) {
  try {
    AC = AC || new AudioContext()
    const o = AC.createOscillator(), g = AC.createGain()
    o.type = ty
    o.frequency.value = f
    g.gain.value = v
    g.gain.exponentialRampToValueAtTime(0.0001, AC.currentTime + d)
    o.connect(g)
    g.connect(AC.destination)
    o.start()
    o.stop(AC.currentTime + d)
  } catch {}
}

function say(t) {
  msg.value = t
  clearTimeout(msgTimer)
  msgTimer = setTimeout(() => (msg.value = ''), 1800)
}

function pic(x, y, s, rot = 0, a = 1) {
  ctx.save()
  ctx.translate(x, y)
  ctx.rotate(rot)
  ctx.globalAlpha = a
  if (img.complete && img.naturalWidth) ctx.drawImage(img, -s / 2, -s / 2, s, s)
  else { ctx.font = s + 'px serif'; ctx.fillText('😎', 0, 0) }
  ctx.restore()
}

function burst(x, y, n = 30, spd = 600, types = ['spark', 'spark', 'emo', 'img', 'chr']) {
  fxCount += n
  for (let i = 0; i < n; i++) {
    if (parts.length > 2200) parts.shift()
    const a = rnd(0, 6.283), s = rnd(60, spd), ty = pick(types)
    const p = { x, y, vx: Math.cos(a) * s, vy: Math.sin(a) * s, life: rnd(0.6, 1.8), ty, ch: ty === 'chr' ? pick(CHR) : pick(EMO), sz: rnd(12, 40), rot: rnd(0, 6), vr: rnd(-12, 12), h: rnd(0, 360), g: rnd(0, 500) }
    p.max = p.life
    parts.push(p)
  }
}

function ring(x, y, big = 1) {
  fxCount += 3
  rings.push({ x, y, r: 10, v: 700 * big, life: 0.6, h: rnd(0, 360) })
}

// GLASS SHATTER: rozbije presne to, co je teraz na obrazovke
function shatter(cx, cy, power = 1) {
  if (T - lastShatter < 0.25) return
  lastShatter = T
  const sn = document.createElement('canvas')
  sn.width = W
  sn.height = H
  sn.getContext('2d').drawImage(cv.value, 0, 0)
  const rays = 16, rg = 6, R = Math.hypot(W, H)
  const grid = []
  for (let k = 0; k <= rg; k++) {
    grid[k] = []
    const r = R * Math.pow(k / rg, 1.6)
    for (let i = 0; i <= rays; i++) {
      const a = (i % rays) * 6.283 / rays + (k && i % rays ? rnd(-0.12, 0.12) : 0)
      grid[k][i] = k ? [cx + Math.cos(a) * r + rnd(-18, 18), cy + Math.sin(a) * r + rnd(-18, 18)] : [cx, cy]
    }
    grid[k][rays] = grid[k][0]
  }
  for (let k = 0; k < rg; k++) {
    for (let i = 0; i < rays; i++) {
      const q = [grid[k][i], grid[k][i + 1], grid[k + 1][i + 1], grid[k + 1][i]]
      const gx = q.reduce((s, p) => s + p[0], 0) / 4, gy = q.reduce((s, p) => s + p[1], 0) / 4
      const d = Math.atan2(gy - cy, gx - cx), sp = rnd(80, 420) * power + 260 / (1 + k)
      shards.push({ sn, gx, gy, x: gx, y: gy, p: q.map(p => [p[0] - gx, p[1] - gy]), vx: Math.cos(d) * sp, vy: Math.sin(d) * sp - 150, r: 0, vr: rnd(-4, 4), life: rnd(1.1, 2.2) })
    }
  }
  fxCount += rays * rg
  if (shards.length > 600) shards.splice(0, shards.length - 600)
  shake = Math.min(2.5, shake + 0.8 * power)
  beep(120, 0.3, 'sawtooth', 0.08)
  beep(2400, 0.15, 'triangle', 0.05)
}

function spawnEnemy(kind) {
  const e = Math.floor(rnd(0, 4))
  const x = e === 0 ? -60 : e === 1 ? W + 60 : rnd(0, W)
  const y = e === 2 ? -60 : e === 3 ? H + 60 : rnd(0, H)
  const k = kind || (Math.random() < 0.1 ? 'big' : Math.random() < 0.16 ? 'zoom' : 'norm')
  const lv = hud.level
  if (k === 'zoom') enemies.push({ k, x: rnd(W * 0.2, W * 0.8), y: rnd(H * 0.2, H * 0.8), s: 20, hp: 3, t: 0, rot: 0 })
  else enemies.push({ k, x, y, s: k === 'big' ? 130 : rnd(45, 70), hp: k === 'big' ? 8 + lv : 1 + (lv > 3 ? 1 : 0), rot: 0, sp: rnd(60, 120) + lv * 14 })
}

function kill(e) {
  const big = e.k === 'big' || e.k === 'zoom'
  burst(e.x, e.y, big ? 90 : 25, big ? 900 : 500)
  ring(e.x, e.y, big ? 1.6 : 1)
  if (big) shatter(e.x, e.y, 1)
  hud.combo++
  comboT = 2
  hud.score += 10 * Math.max(1, Math.floor(hud.combo / 3)) * (big ? 5 : 1)
  hud.kills++
  texts.push({ x: e.x, y: e.y, life: 1, txt: '+' + 10 * hud.combo, col: `hsl(${rnd(0, 360)},100%,70%)` })
  if (Math.random() < 0.18) picks.push({ x: e.x, y: e.y, t: pick(['⭐', '⭐', '💣', '❤️']), ph: rnd(0, 6) })
  beep(rnd(300, 900), 0.1, 'square')
  enemies.splice(enemies.indexOf(e), 1)
  if (hud.kills >= hud.need) levelUp()
}

function levelUp() {
  hud.level++
  hud.kills = 0
  hud.need = 10 + hud.level * 6
  hud.hp = Math.min(100, hud.hp + 25)
  hud.bombs++
  flash = 1
  scare = 1.2
  say(`LEVEL ${hud.level}: ${NAMES[Math.min(hud.level - 1, NAMES.length - 1)] || 'BEYOND'}`)
  shatter(W / 2, H / 2, 3)
  burst(W / 2, H / 2, 500, 1100)
  ring(W / 2, H / 2, 3)
  ;[400, 600, 800, 1200].forEach((f, i) => setTimeout(() => beep(f, 0.15, 'square', 0.06), i * 90))
}

function bomb() {
  if (hud.bombs <= 0) return
  hud.bombs--
  flash = 1
  shake = 2.5
  shatter(P.x, P.y, 2.5)
  ring(P.x, P.y, 4)
  burst(P.x, P.y, 300, 1200)
  ;[...enemies].forEach(kill)
}

function shoot() {
  const a0 = Math.atan2(M.y - P.y, M.x - P.x)
  const n = Math.min(1 + Math.floor(hud.level / 2), 9)
  for (let i = 0; i < n; i++) {
    const a = a0 + (i - (n - 1) / 2) * 0.13 + rnd(-0.03, 0.03)
    bullets.push({ x: P.x, y: P.y, vx: Math.cos(a) * 950, vy: Math.sin(a) * 950, life: 1.4, rot: 0 })
  }
  fxCount += n
  burst(P.x, P.y, 3, 300, ['spark'])
  beep(250 + rnd(0, 200), 0.04, 'square', 0.02)
}

function reset() {
  Object.assign(hud, { score: 0, level: 1, hp: 100, kills: 0, need: 10, bombs: 3, combo: 0 })
  enemies = []; bullets = []; parts = []; shards = []; rings = []; texts = []; picks = []
  P.x = W / 2; P.y = H / 2; P.inv = 0
  shake = 0; flash = 0; scare = 0
}

function start() {
  reset()
  mode.value = 'play'
  say('SHOOT EVERYTHING!!!')
  burst(W / 2, H / 2, 200, 900)
  beep(500, 0.2)
}

function update(dt) {
  shake = Math.max(0, shake - dt * 2)
  flash = Math.max(0, flash - dt * 2.5)
  scare = Math.max(0, scare - dt * 1.2)
  comboT -= dt
  if (comboT <= 0) hud.combo = 0
  const lv = mode.value === 'play' ? hud.level : 4

  // Dazd (obrazky, cinstina) podla levelu
  rainT -= dt
  if (rainT <= 0) {
    rainT = lv >= 3 ? 0.03 : 0.1
    if (lv >= 2 || mode.value === 'menu') parts.push({ x: rnd(0, W), y: -40, vx: rnd(-30, 30), vy: rnd(200, 500), life: 4, max: 4, ty: pick(['img', 'chr', 'emo']), ch: pick(CHR), sz: rnd(18, 46), rot: rnd(0, 6), vr: rnd(-4, 4), h: 0, g: 0 })
    fxCount++
  }

  // Stopa za mysou (interaktivne)
  if (frame % 2 === 0) {
    const p = { x: M.x, y: M.y, vx: rnd(-80, 80), vy: rnd(-80, 80), life: 0.8, ty: pick(['spark', 'emo', 'img']), ch: pick(EMO), sz: rnd(14, 34), rot: 0, vr: rnd(-6, 6), h: (T * 200) % 360, g: 200 }
    p.max = p.life
    parts.push(p)
    fxCount++
  }

  if (mode.value !== 'play') {
    eventT -= dt
    if (eventT <= 0) { eventT = rnd(0.4, 1.2); burst(rnd(0, W), rnd(0, H), 40, 700); if (Math.random() < 0.3) shatter(rnd(0, W), rnd(0, H), 1) }
    return
  }

  // Hrac
  const ax = (K.d || K.arrowright ? 1 : 0) - (K.a || K.arrowleft ? 1 : 0)
  const ay = (K.s || K.arrowdown ? 1 : 0) - (K.w || K.arrowup ? 1 : 0)
  if (ax || ay) { const l = Math.hypot(ax, ay); P.dx = ax / l; P.dy = ay / l }
  dashCd -= dt
  if (K.shift && dashCd <= 0 && (ax || ay)) { P.dash = 0.15; dashCd = 0.8; shake += 0.3; burst(P.x, P.y, 30, 400, ['img', 'spark']) }
  P.dash -= dt
  P.inv -= dt
  const sp = (ax || ay ? 1 : 0) * (P.dash > 0 ? 1400 : 360)
  P.x = Math.max(P.r, Math.min(W - P.r, P.x + P.dx * sp * dt))
  P.y = Math.max(P.r, Math.min(H - P.r, P.y + P.dy * sp * dt))
  if (frame % 3 === 0) parts.push({ x: P.x, y: P.y, vx: 0, vy: 0, life: 0.5, max: 0.5, ty: 'img', ch: '', sz: 30, rot: rnd(-1, 1), vr: 0, h: 0, g: 0 })

  fireT -= dt
  if (M.down && fireT <= 0) { fireT = 0.09; shoot() }

  // Spawn
  spawnT -= dt
  if (spawnT <= 0) {
    spawnT = Math.max(0.18, 0.9 - hud.level * 0.07)
    for (let i = 0; i < 1 + Math.floor(hud.level / 4); i++) spawnEnemy()
  }

  // Level eventy
  if (lv >= 4) { eventT -= dt; if (eventT <= 0) { eventT = rnd(3, 7); scare = 0.8; beep(80, 0.4, 'sawtooth', 0.08); say(pick(SAY)) } }
  if (lv >= 5 && frame % 18 === 0) burst(rnd(0, W), rnd(0, H), 25, 500)
  if (lv >= 6 && frame % 240 === 0) shatter(rnd(0, W), rnd(0, H), 1.2)

  // Gula
  for (let i = bullets.length - 1; i >= 0; i--) {
    const b = bullets[i]
    b.x += b.vx * dt; b.y += b.vy * dt; b.rot += dt * 15; b.life -= dt
    fxCount++
    if (b.life <= 0 || b.x < -50 || b.x > W + 50 || b.y < -50 || b.y > H + 50) { bullets.splice(i, 1); continue }
    for (const e of enemies) {
      if (Math.hypot(b.x - e.x, b.y - e.y) < e.s / 2 + 14) {
        e.hp--
        burst(b.x, b.y, 8, 400, ['spark', 'emo'])
        bullets.splice(i, 1)
        if (e.hp <= 0) kill(e)
        break
      }
    }
  }

  // Cierna diera (pravy klik, od levelu 3)
  const bh = M.right && hud.level >= 3

  // Nepriatelia
  for (const e of [...enemies]) {
    e.rot += dt
    if (e.k === 'zoom') {
      e.t += dt
      e.s = 20 + Math.pow(e.t / 2.2, 2) * H * 1.1
      if (e.t > 2.2) {
        hud.hp -= 25; shake = 2.5; flash = 1
        shatter(e.x, e.y, 3); burst(e.x, e.y, 150, 1000); beep(60, 0.5, 'sawtooth', 0.1)
        enemies.splice(enemies.indexOf(e), 1)
        say('IT JUMPED INTO YOUR EYES!!!')
      }
      continue
    }
    const d = Math.hypot(P.x - e.x, P.y - e.y) || 1
    e.x += (P.x - e.x) / d * e.sp * dt
    e.y += (P.y - e.y) / d * e.sp * dt
    if (bh) {
      e.x += (M.x - e.x) * dt * 4; e.y += (M.y - e.y) * dt * 4
      if (Math.hypot(M.x - e.x, M.y - e.y) < 60) { kill(e); continue }
    }
    if (d < e.s / 2 + P.r && P.inv <= 0) {
      hud.hp -= e.k === 'big' ? 25 : 10
      P.inv = 1; shake = 1.5; flash = 0.7
      shatter(P.x, P.y, 1.5); burst(P.x, P.y, 60, 800)
      if (e.k !== 'big') enemies.splice(enemies.indexOf(e), 1)
    }
  }

  // Pickupy
  for (let i = picks.length - 1; i >= 0; i--) {
    const k = picks[i]
    if (Math.hypot(P.x - k.x, P.y - k.y) < 45) {
      if (k.t === '⭐') hud.score += 100
      else if (k.t === '💣') hud.bombs++
      else hud.hp = Math.min(100, hud.hp + 20)
      burst(k.x, k.y, 40, 600)
      ring(k.x, k.y)
      beep(1200, 0.12, 'triangle', 0.06)
      picks.splice(i, 1)
    }
  }

  if (hud.hp <= 0) {
    hud.hp = 0
    mode.value = 'over'
    shatter(P.x, P.y, 4)
    burst(P.x, P.y, 600, 1400)
    flash = 1
  }
}

function draw(dt) {
  const lv = mode.value === 'menu' ? 3 : hud.level
  const h = (lv * 47 + T * 20) % 360
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  ctx.globalAlpha = 1
  ctx.fillStyle = `hsla(${h},60%,6%,0.35)`
  ctx.fillRect(0, 0, W, H)
  ctx.strokeStyle = `hsla(${h + 120},100%,60%,0.15)`
  ctx.lineWidth = 1
  const g = 60, o = (T * 40) % g
  ctx.beginPath()
  for (let x = -g + o; x < W; x += g) { ctx.moveTo(x, 0); ctx.lineTo(x, H) }
  for (let y = -g + o; y < H; y += g) { ctx.moveTo(0, y); ctx.lineTo(W, y) }
  ctx.stroke()

  // Pickupy
  ctx.font = '34px sans-serif'
  for (const k of picks) ctx.fillText(k.t, k.x, k.y + Math.sin(T * 5 + k.ph) * 6)

  // Gula = lietajuce fotky
  for (const b of bullets) pic(b.x, b.y, 30, b.rot)

  // Nepriatelia
  for (const e of enemies) {
    if (e.k === 'zoom') continue
    ctx.shadowBlur = 25
    ctx.shadowColor = `hsl(${(e.rot * 80) % 360},100%,60%)`
    pic(e.x, e.y, e.s, Math.sin(e.rot * 3) * 0.3)
    ctx.shadowBlur = 0
  }

  // Hrac
  if (mode.value === 'play' && (P.inv <= 0 || frame % 4 < 2)) {
    ctx.shadowBlur = 30
    ctx.shadowColor = '#f0f'
    pic(P.x, P.y, P.r * 2, 0)
    ctx.shadowBlur = 0
    ctx.strokeStyle = '#ff0'
    ctx.lineWidth = 3
    ctx.strokeRect(P.x - P.r, P.y - P.r, P.r * 2, P.r * 2)
  }

  // Particles
  const bh = M.right && hud.level >= 3 && mode.value === 'play'
  for (let i = parts.length - 1; i >= 0; i--) {
    const p = parts[i]
    p.life -= dt
    if (p.life <= 0) { parts.splice(i, 1); continue }
    if (bh) { p.vx += (M.x - p.x) * dt * 3; p.vy += (M.y - p.y) * dt * 3 }
    p.vy += p.g * dt; p.x += p.vx * dt; p.y += p.vy * dt; p.rot += p.vr * dt
    const a = Math.min(1, (p.life / p.max) * 2)
    if (p.ty === 'spark') { ctx.globalAlpha = a; ctx.fillStyle = `hsl(${p.h},100%,60%)`; ctx.fillRect(p.x, p.y, p.sz * 0.25 + 2, p.sz * 0.25 + 2) }
    else if (p.ty === 'img') pic(p.x, p.y, p.sz, p.rot, a)
    else {
      ctx.save(); ctx.globalAlpha = a; ctx.translate(p.x, p.y); ctx.rotate(p.rot)
      ctx.font = p.sz + 'px sans-serif'; ctx.fillStyle = '#0f6'
      ctx.shadowBlur = p.ty === 'chr' ? 10 : 0; ctx.shadowColor = '#0f6'
      ctx.fillText(p.ch, 0, 0); ctx.restore()
    }
  }
  ctx.globalAlpha = 1

  if (bh) {
    for (let i = 0; i < 4; i++) {
      ctx.strokeStyle = `hsl(${T * 300 + i * 90},100%,60%)`; ctx.lineWidth = 3
      ctx.beginPath(); ctx.arc(M.x, M.y, 30 + i * 22 + Math.sin(T * 10 + i) * 8, T * 6 + i, T * 6 + i + 4); ctx.stroke()
    }
  }

  // Shockwaves
  for (let i = rings.length - 1; i >= 0; i--) {
    const r = rings[i]
    r.r += r.v * dt; r.life -= dt
    if (r.life <= 0) { rings.splice(i, 1); continue }
    ctx.strokeStyle = `hsla(${r.h},100%,65%,${r.life * 1.6})`; ctx.lineWidth = 6 * r.life + 1
    ctx.beginPath(); ctx.arc(r.x, r.y, r.r, 0, 6.283); ctx.stroke()
  }

  // Zoom nepriatelia: fotka skace do oci
  for (const e of enemies) {
    if (e.k !== 'zoom') continue
    ctx.shadowBlur = 40; ctx.shadowColor = '#f00'
    pic(e.x, e.y, e.s, Math.sin(T * 30) * 0.08, 0.92)
    ctx.shadowBlur = 0
  }

  // Glass shards
  for (let i = shards.length - 1; i >= 0; i--) {
    const s = shards[i]
    s.life -= dt
    if (s.life <= 0) { shards.splice(i, 1); continue }
    s.x += s.vx * dt; s.y += s.vy * dt; s.vy += 900 * dt; s.r += s.vr * dt
    ctx.save()
    ctx.globalAlpha = Math.min(1, s.life * 1.2)
    ctx.translate(s.x, s.y); ctx.rotate(s.r)
    ctx.beginPath()
    s.p.forEach(([x, y], j) => (j ? ctx.lineTo(x, y) : ctx.moveTo(x, y)))
    ctx.closePath()
    ctx.save(); ctx.clip(); ctx.drawImage(s.sn, -s.gx, -s.gy); ctx.restore()
    ctx.fillStyle = 'rgba(160,240,255,0.18)'; ctx.fill()
    ctx.strokeStyle = 'rgba(255,255,255,0.85)'; ctx.lineWidth = 2; ctx.stroke()
    ctx.restore()
  }

  // Texty
  ctx.font = '900 26px Arial'
  for (let i = texts.length - 1; i >= 0; i--) {
    const t = texts[i]
    t.life -= dt; t.y -= 60 * dt
    if (t.life <= 0) { texts.splice(i, 1); continue }
    ctx.globalAlpha = t.life; ctx.fillStyle = t.col; ctx.fillText(t.txt, t.x, t.y)
  }
  ctx.globalAlpha = 1

  // Glitch: posunute pasy obrazovky
  const gl = lv >= 3 ? Math.min(12, lv * 1.2) : 0
  for (let i = 0; i < gl * (flash + shake * 0.5 + 0.2); i++) {
    const y = rnd(0, H), hh = rnd(4, 60)
    ctx.drawImage(cv.value, 0, y, W, hh, rnd(-40, 40) * (1 + shake), y, W, hh)
  }

  // Jumpscare: gigantska fotka cez celu obrazovku
  if (scare > 0) {
    const s = Math.max(W, H) * (1.1 + (1 - scare) * 0.4)
    pic(W / 2, H / 2, s, Math.sin(T * 40) * 0.05, Math.min(0.85, scare))
  }
  if (flash > 0) { ctx.fillStyle = `rgba(255,255,255,${flash * 0.8})`; ctx.fillRect(0, 0, W, H) }

  // Efekt na CSS urovni: farby + trasenie
  cv.value.style.filter = `hue-rotate(${(T * 40 + lv * 50) % 360}deg) saturate(1.5) ${flash > 0.6 && lv > 6 ? 'invert(1)' : ''}`
  const sh = shake * 14 + lv * 0.3
  root.value.style.transform = `translate(${rnd(-sh, sh)}px,${rnd(-sh, sh)}px) rotate(${rnd(-sh, sh) * 0.04}deg)`
}

function loop(ts) {
  raf = requestAnimationFrame(loop)
  const dt = Math.min(0.033, (ts - last) / 1000 || 0.016)
  last = ts
  T += dt
  frame++
  update(dt)
  draw(dt)
  if (frame % 5 === 0) { hud.fx = parts.length + shards.length + bullets.length + rings.length; hud.total = fxCount }
}

const resize = () => { W = cv.value.width = innerWidth; H = cv.value.height = innerHeight }
const onMove = e => { M.x = e.clientX; M.y = e.clientY }
const onDown = e => { onMove(e); if (mode.value !== 'play') return; if (e.button === 2) M.right = true; else M.down = true }
const onUp = () => { M.down = false; M.right = false }
function onKey(e) {
  const k = e.key.toLowerCase()
  if ([' ', 'arrowup', 'arrowdown', 'arrowleft', 'arrowright'].includes(k)) e.preventDefault()
  K[k] = e.type === 'keydown'
  if (e.type === 'keydown' && k === ' ' && mode.value === 'play') bomb()
  if (e.type === 'keydown' && k === 'enter' && mode.value !== 'play') start()
}

onMounted(() => {
  ctx = cv.value.getContext('2d')
  resize()
  M.x = W / 2; M.y = H / 2
  reset()
  last = performance.now()
  raf = requestAnimationFrame(loop)
  addEventListener('resize', resize)
  addEventListener('pointermove', onMove)
  addEventListener('pointerup', onUp)
  addEventListener('keydown', onKey)
  addEventListener('keyup', onKey)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  clearTimeout(msgTimer)
  removeEventListener('resize', resize)
  removeEventListener('pointermove', onMove)
  removeEventListener('pointerup', onUp)
  removeEventListener('keydown', onKey)
  removeEventListener('keyup', onKey)
})
</script>

<template>
  <div ref="root" class="root">
    <canvas ref="cv" @contextmenu.prevent @pointerdown="onDown"></canvas>

    <div v-if="mode === 'play'" class="hud">
      <span>⭐ {{ hud.score }}</span>
      <span>LV {{ hud.level }} ({{ hud.kills }}/{{ hud.need }})</span>
      <span>🔥 x{{ hud.combo }}</span>
      <span>💣 {{ hud.bombs }}</span>
      <span class="hp"><i :style="{ width: hud.hp + '%' }"></i></span>
      <span>💥 {{ hud.fx }} live / {{ hud.total }} total</span>
    </div>

    <div v-if="msg" class="msg">{{ msg }}</div>

    <div v-if="mode !== 'play'" class="overlay">
      <h1>{{ mode === 'over' ? 'GAME OVER' : 'CRAZY.EXE' }}</h1>
      <img :src="IMAGE" class="hero" />
      <p v-if="mode === 'over'">Score {{ hud.score }}, level {{ hud.level }}, {{ hud.total }} efektov</p>
      <p v-else>Ty si fotka. Fotky ti skacu do oci. Rozbi vsetko.</p>
      <button @click="start">{{ mode === 'over' ? 'ZNOVU' : 'START' }}</button>
      <small>WASD = pohyb · klik/drz = strielaj · SPACE = bomba (rozbije obrazovku) · SHIFT = dash · pravy klik = cierna diera (LV 3+)</small>
    </div>
  </div>
</template>

<style scoped>
.root { position: fixed; inset: 0; background: #080710; overflow: hidden; font-family: Arial, sans-serif; color: #fff; cursor: crosshair; }
canvas { display: block; width: 100%; height: 100%; }
.hud { position: fixed; top: 0; left: 0; right: 0; display: flex; flex-wrap: wrap; gap: 18px; padding: 12px 20px; font: 700 16px monospace; color: #0ff; background: #000a; pointer-events: none; }
.hp { width: 160px; height: 16px; border: 2px solid #f0f; align-self: center; }
.hp i { display: block; height: 100%; background: linear-gradient(90deg, #f04, #ff0); }
.msg { position: fixed; top: 22%; left: 0; right: 0; text-align: center; font-size: clamp(26px, 6vw, 70px); font-weight: 900; color: #f0f; text-shadow: 0 0 25px #f0f, 0 0 60px #0ff; pointer-events: none; }
.overlay { position: fixed; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 14px; text-align: center; padding: 20px; background: #000a; cursor: default; }
h1 { margin: 0; font-size: clamp(40px, 9vw, 100px); background: linear-gradient(90deg, #0ff, #f0f, #ff0); -webkit-background-clip: text; background-clip: text; color: transparent; }
.hero { width: 180px; height: 180px; border-radius: 30px; border: 5px solid #ff0; box-shadow: 0 0 50px #f0f; animation: float 2s ease-in-out infinite; }
@keyframes float { 50% { transform: translateY(-14px) rotate(4deg); } }
button { padding: 18px 40px; font-size: 20px; font-weight: 900; color: #fff; border: 0; border-radius: 14px; background: linear-gradient(45deg, #ff004c, #a000ff); box-shadow: 0 0 30px #f0f8; cursor: pointer; }
small { color: #9ab; max-width: 600px; }
@media (prefers-reduced-motion: reduce) { .hero { animation: none; } }
</style>