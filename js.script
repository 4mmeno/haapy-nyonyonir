/* =========================================================
   WRITE YOUR STORY HERE (between the two backticks ` `).
   If you fill it, this text is shown to her on page 3.
   ========================================================= */
const STORY = ``;

(() => {
  'use strict';
  const $ = s => document.querySelector(s);
  const rand = (a, b) => a + Math.random() * (b - a);
  const TAU = Math.PI * 2;
  const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches;
  const pages = document.querySelectorAll('.page');
  let current = 0;

  /* Pre-rendered glow sprite (much faster on phones than shadowBlur) */
  function glow(color) {
    const c = document.createElement('canvas');
    c.width = c.height = 64;
    const g = c.getContext('2d');
    const r = g.createRadialGradient(32, 32, 0, 32, 32, 32);
    r.addColorStop(0, '#fff');
    r.addColorStop(.18, color);
    r.addColorStop(.45, color + '44');
    r.addColorStop(1, color + '00');
    g.fillStyle = r;
    g.fillRect(0, 0, 64, 64);
    return c;
  }
  const WHITE = glow('#cfdcff'), GOLD = glow('#ffd275'), ROSE = glow('#ff5d7e');
  const dot = (ctx, img, x, y, size, alpha = 1) => {
    ctx.globalAlpha = Math.max(0, Math.min(1, alpha));
    ctx.drawImage(img, x - size / 2, y - size / 2, size, size);
    ctx.globalAlpha = 1;
  };
  function fit(canvas) {
    const r = canvas.getBoundingClientRect(), d = Math.min(devicePixelRatio || 1, 2);
    canvas.width = Math.round(r.width * d);
    canvas.height = Math.round(r.height * d);
    canvas.getContext('2d').setTransform(d, 0, 0, d, 0, 0);
    return r;
  }

  /* ---------- Night sky: stars, shooting stars, sparkles, fireworks ---------- */
  const sky = $('#sky'), sx = sky.getContext('2d');
  let W = 0, H = 0, stars = [], sparkles = [], shoots = [], sparks = [];
  let nextShoot = 1, nextFirework = 0;

  function sizeSky() {
    const r = fit(sky), widthChanged = r.width !== W;
    W = r.width; H = r.height;
    if (!widthChanged) return;
    const n = Math.min(240, Math.round(W * H / 3500));
    stars = Array.from({ length: n }, () => ({ x: Math.random(), y: Math.random(), s: rand(3, 9), p: rand(0, TAU), v: rand(.6, 2.4) }));
    sparkles = Array.from({ length: 24 }, () => ({ x: Math.random(), y: Math.random(), s: rand(5, 12), p: rand(0, TAU), v: rand(.008, .03) }));
  }

  /* Burst of particles, used by fireworks, unlock and heart */
  function burst(list, x, y, count, speed, imgs) {
    const img = imgs[Math.floor(Math.random() * imgs.length)];
    for (let i = 0; i < count; i++) {
      const a = rand(0, TAU), v = rand(.2, 1) * speed;
      list.push({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v, life: rand(.8, 1.8), s: rand(6, 14), img });
    }
  }
  function drawSparks(ctx, list, dt) {
    for (let i = list.length - 1; i >= 0; i--) {
      const p = list[i];
      p.life -= dt;
      if (p.life <= 0) { list.splice(i, 1); continue; }
      p.vx *= .97; p.vy = p.vy * .97 + 35 * dt;
      p.x += p.vx * dt; p.y += p.vy * dt;
      dot(ctx, p.img, p.x, p.y, p.s, p.life);
    }
  }

  function drawSky(t, dt) {
    sx.clearRect(0, 0, W, H);
    for (const s of stars) dot(sx, WHITE, s.x * W, s.y * H, s.s, reduced ? .7 : .55 + .45 * Math.sin(s.p + t * s.v));
    if (reduced) return;
    for (const s of sparkles) {
      s.y -= s.v * dt;
      if (s.y < -.02) { s.y = 1.02; s.x = Math.random(); }
      dot(sx, GOLD, s.x * W + Math.sin(t + s.p) * 12, s.y * H, s.s, .35 + .35 * Math.sin(t * 2 + s.p));
    }
    nextShoot -= dt;
    if (nextShoot <= 0) { shoots.push({ x: rand(.2, 1) * W, y: rand(0, .4) * H, life: 1 }); nextShoot = rand(1.5, 4); }
    for (let i = shoots.length - 1; i >= 0; i--) {
      const s = shoots[i];
      s.life -= dt * 1.1; s.x -= 420 * dt; s.y += 210 * dt;
      if (s.life <= 0) { shoots.splice(i, 1); continue; }
      const g = sx.createLinearGradient(s.x, s.y, s.x + 110, s.y - 55);
      g.addColorStop(0, `rgba(255,255,255,${s.life})`);
      g.addColorStop(1, 'rgba(255,255,255,0)');
      sx.strokeStyle = g; sx.lineWidth = 2;
      sx.beginPath(); sx.moveTo(s.x, s.y); sx.lineTo(s.x + 110, s.y - 55); sx.stroke();
    }
    if (current === 1) {
      nextFirework -= dt;
      if (nextFirework <= 0) {
        const r = $('#date').getBoundingClientRect();
        burst(sparks, rand(r.left, r.right), r.top + rand(-70, 30), 38, 150, [GOLD, GOLD, ROSE, WHITE]);
        nextFirework = rand(.45, 1.1);
      }
    }
    drawSparks(sx, sparks, dt);
  }

  /* ---------- Navigation ---------- */
  function go(n) {
    if (document.activeElement) document.activeElement.blur();
    current = n;
    pages.forEach((p, i) => p.classList.toggle('active', i === n));
    pages[n].scrollTop = 0;
    if (n === 4) requestAnimationFrame(sizeHeart);
  }
  document.querySelectorAll('[data-go]').forEach(b => b.addEventListener('click', () => go(+b.dataset.go)));

  /* ---------- Password ---------- */
  const card = $('#lockForm'), code = $('#code'), error = $('#error');
  let unlocked = false;
  card.addEventListener('submit', e => {
    e.preventDefault();
    if (unlocked) return;
    // Also accept Arabic digits from an Arabic keyboard
    const value = code.value.trim().replace(/[٠-٩]/g, d => d.charCodeAt(0) - 1632);
    if (value === '2027') {
      unlocked = true;
      error.textContent = '';
      card.classList.remove('wrong');
      card.classList.add('open');
      code.blur();
      const r = card.getBoundingClientRect();
      for (let i = 0; i < 3; i++) burst(sparks, r.left + r.width / 2, r.top + r.height / 2, 45, 320, [GOLD, WHITE]);
      setTimeout(() => go(1), 1200);
    } else {
      error.textContent = 'Wrong Code ❤️';
      card.classList.remove('wrong');
      void card.offsetWidth; // restart the shake
      card.classList.add('wrong');
      code.value = '';
    }
  });
  code.addEventListener('input', () => card.classList.remove('wrong'));

  /* ---------- Story ---------- */
  const story = $('#story');
  if (STORY.trim()) {
    story.textContent = STORY.trim();
    story.contentEditable = 'false';
  } else {
    try { story.textContent = localStorage.getItem('ourStory') || ''; } catch (e) {}
    story.addEventListener('input', () => {
      const text = story.innerText.trim() ? story.innerText : '';
      if (!text) story.textContent = '';
      try { localStorage.setItem('ourStory', text); } catch (e) {}
    });
  }

  /* ---------- Floating hearts ---------- */
  for (let i = 0; i < 18; i++) {
    const h = document.createElement('span');
    h.textContent = '♥';
    h.style.cssText = `left:${rand(0, 94)}%;font-size:${rand(14, 36)}px;animation-duration:${rand(7, 13)}s;animation-delay:-${rand(0, 12)}s`;
    $('#hearts').appendChild(h);
  }

  /* ---------- Music ---------- */
  const song = $('#song'), music = $('#music'), toast = $('#toast');
  const showPlaying = on => {
    music.classList.toggle('on', on);
    music.textContent = on ? '❚❚' : '♪';
    music.setAttribute('aria-pressed', on);
    music.setAttribute('aria-label', on ? 'Pause music' : 'Play music');
  };
  music.addEventListener('click', () => {
    if (!song.paused) { song.pause(); return; }
    const p = song.play();
    if (p) p.catch(() => {
      toast.textContent = 'Music could not play. Check assets/music/song.mp3';
      toast.style.display = 'block';
      setTimeout(() => { toast.style.display = 'none'; }, 3500);
    });
  });
  song.addEventListener('play', () => showPlaying(true));
  song.addEventListener('pause', () => showPlaying(false));

  /* ---------- Final page: drag stars into a heart ---------- */
  const final = $('.final'), canvas = $('#heart'), hx = canvas.getContext('2d');
  const SLOTS = 16;
  let w = 0, h = 0, slots = [], done = false, doneTime = 0, fx = [], nextFx = 0;
  const drags = new Map(); // one entry per finger

  // Heart curve, t from 0 to 2π, centred on (0,0), about 32 x 29 units
  const curve = t => ({
    x: 16 * Math.sin(t) ** 3,
    y: -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)) - 2.5
  });
  // Points evenly spaced along the outline
  const unitSlots = (() => {
    const pts = Array.from({ length: 601 }, (_, i) => curve(i / 600 * TAU));
    const len = [0];
    for (let i = 1; i < pts.length; i++) len[i] = len[i - 1] + Math.hypot(pts[i].x - pts[i - 1].x, pts[i].y - pts[i - 1].y);
    return Array.from({ length: SLOTS }, (_, k) => pts[len.findIndex(l => l >= len[600] * k / SLOTS)]);
  })();

  // Positions are stored as fractions, so rotating the phone keeps them
  const golden = Array.from({ length: SLOTS + 6 }, (_, i) => {
    // spread around the edges and the middle
    const a = i / (SLOTS + 6) * TAU, r = i % 4 === 0 ? rand(.05, .2) : rand(.43, .48);
    return { x: .5 + Math.cos(a) * r, y: .5 + Math.sin(a) * r, gold: true, slot: -1, s: 30, p: rand(0, TAU) };
  });
  const field = Array.from({ length: 260 }, () => ({ x: rand(.02, .98), y: rand(.02, .98), gold: false, slot: -1, s: rand(5, 13), p: rand(0, TAU) }));
  const all = field.concat(golden);

  function sizeHeart() {
    const r = fit(canvas);
    if (!r.width || !r.height) return;
    w = r.width; h = r.height;
    const scale = Math.min(w * .86 / 32, h * .84 / 29);
    slots = unitSlots.map((p, i) => ({ x: w / 2 + p.x * scale, y: h / 2 + p.y * scale, star: slots[i] ? slots[i].star : null }));
  }
  if (window.ResizeObserver) new ResizeObserver(sizeHeart).observe($('#stage'));

  const position = s => s.slot >= 0 ? slots[s.slot] : { x: s.x * w, y: s.y * h };
  const filled = () => slots.filter(s => s.star).length;
  function updateCount() { $('#count').textContent = `${filled()} of ${SLOTS} stars in place`; }

  function place(star, i) {
    const from = position(star);
    star.slot = i;
    star.fly = { x: from.x, y: from.y, t: 0 };
    slots[i].star = star;
    burst(fx, slots[i].x, slots[i].y, 12, 90, [GOLD]);
    updateCount();
    if (filled() === SLOTS) complete();
  }
  function nearestSlot(x, y, max) {
    let best = -1;
    slots.forEach((s, i) => {
      const d = Math.hypot(s.x - x, s.y - y);
      if (!s.star && d < max) { max = d; best = i; }
    });
    return best;
  }
  function complete() {
    done = true; doneTime = 0; drags.clear();
    final.classList.add('done');
    for (let i = 0; i < 8; i++) burst(fx, w / 2, h / 2, 34, rand(200, 420), [GOLD, ROSE, WHITE]);
  }

  const point = e => { const r = canvas.getBoundingClientRect(); return { x: e.clientX - r.left, y: e.clientY - r.top }; };
  canvas.addEventListener('pointerdown', e => {
    e.preventDefault();
    const p = point(e);
    if (done) { burst(fx, p.x, p.y, 30, 180, [ROSE, GOLD]); return; }
    // Golden stars have priority and a generous touch area
    let star = null, best = 34;
    for (const pool of [golden, field]) {
      for (const s of pool) {
        if (s.slot >= 0) continue;
        const d = Math.hypot(s.x * w - p.x, s.y * h - p.y);
        if (d < best) { best = d; star = s; }
      }
      if (star) break;
      best = 24;
    }
    if (!star) return;
    star.fly = null;
    drags.set(e.pointerId, { star, x: p.x, y: p.y, moved: false });
    try { canvas.setPointerCapture(e.pointerId); } catch (err) {}
  });
  canvas.addEventListener('pointermove', e => {
    const d = drags.get(e.pointerId);
    if (!d) return;
    const p = point(e);
    if (Math.hypot(p.x - d.x, p.y - d.y) > 8) d.moved = true;
    d.star.x = Math.max(.02, Math.min(.98, p.x / w));
    d.star.y = Math.max(.02, Math.min(.98, p.y / h));
  });
  function release(e) {
    const d = drags.get(e.pointerId);
    if (!d) return;
    drags.delete(e.pointerId);
    const tap = !d.moved && e.type === 'pointerup' && d.star.gold;
    const i = nearestSlot(d.star.x * w, d.star.y * h, tap ? Infinity : 44);
    if (i >= 0) place(d.star, i);
  }
  canvas.addEventListener('pointerup', release);
  canvas.addEventListener('pointercancel', release);

  // Helper: stars fly into the remaining places one by one
  let helping = false;
  $('#help').addEventListener('click', () => {
    if (helping) return;
    helping = true;
    const step = () => {
      const i = slots.findIndex(s => !s.star);
      const star = golden.concat(field).find(s => s.slot < 0);
      if (done || i < 0 || !star) { helping = false; return; }
      place(star, i);
      setTimeout(step, 140);
    };
    step();
  });

  function heartPath(scale) {
    const unit = Math.min(w * .86 / 32, h * .84 / 29) * scale;
    hx.beginPath();
    for (let i = 0; i <= 100; i++) {
      const p = curve(i / 100 * TAU);
      hx[i ? 'lineTo' : 'moveTo'](w / 2 + p.x * unit, h / 2 + p.y * unit);
    }
    hx.closePath();
  }

  function drawHeart(t, dt) {
    if (!w) return;
    hx.clearRect(0, 0, w, h);
    let beat = 1;
    if (done) {
      doneTime += dt;
      const fade = Math.min(1, doneTime / 1.5);
      beat = 1 + (reduced ? 0 : .035 * Math.max(0, Math.sin(t * 5)) ** 3);
      for (const [width, alpha] of [[26, .08], [14, .16], [4, .9]]) {
        heartPath(beat);
        hx.lineWidth = width; hx.strokeStyle = `rgba(255,93,126,${alpha * fade})`; hx.stroke();
      }
      hx.fillStyle = `rgba(255,70,110,${.28 * fade})`; hx.fill();
      nextFx -= dt;
      if (nextFx <= 0 && !reduced) { burst(fx, rand(0, w), rand(0, h * .8), 24, 130, [GOLD, ROSE, WHITE]); nextFx = .5; }
    }
    // Decorative and loose stars
    for (const s of all) {
      if (s.slot >= 0) continue;
      const twinkle = .65 + .35 * Math.sin(t * 2 + s.p);
      dot(hx, s.gold ? GOLD : WHITE, s.x * w, s.y * h, s.gold ? s.s + Math.sin(t * 3 + s.p) * 4 : s.s, done ? twinkle * .6 : twinkle);
    }
    // Empty places
    if (!done) {
      hx.strokeStyle = `rgba(255,225,160,${.4 + .25 * Math.sin(t * 3)})`;
      hx.lineWidth = 1.5;
      for (const s of slots) if (!s.star) { hx.beginPath(); hx.arc(s.x, s.y, 9, 0, TAU); hx.stroke(); }
    }
    // Lines between neighbouring stars
    hx.strokeStyle = done ? 'rgba(255,200,215,.9)' : 'rgba(255,215,130,.75)';
    hx.lineWidth = 2;
    slots.forEach((a, i) => {
      const j = (i + 1) % SLOTS, b = slots[j];
      if (!a.star || !b.star || done) return;
      hx.beginPath(); hx.moveTo(a.x, a.y); hx.lineTo(b.x, b.y); hx.stroke();
    });
    // Stars in place
    slots.forEach(s => {
      const star = s.star;
      if (!star) return;
      let x = w / 2 + (s.x - w / 2) * beat, y = h / 2 + (s.y - h / 2) * beat;
      if (star.fly) {
        star.fly.t += dt * 2.5;
        const k = 1 - (1 - Math.min(1, star.fly.t)) ** 3;
        x = star.fly.x + (x - star.fly.x) * k;
        y = star.fly.y + (y - star.fly.y) * k;
        if (star.fly.t >= 1) star.fly = null;
      }
      dot(hx, done ? ROSE : GOLD, x, y, done ? 40 : 36);
    });
    drawSparks(hx, fx, dt);
  }

  /* ---------- One animation loop for everything ---------- */
  let last = 0;
  function frame(ms) {
    const t = ms / 1000, dt = Math.min(.05, t - last || 0);
    last = t;
    drawSky(t, dt);
    if (current === 4) drawHeart(t, dt);
    requestAnimationFrame(frame);
  }
  addEventListener('resize', () => { sizeSky(); if (current === 4) sizeHeart(); });
  sizeSky();
  $('#count').textContent = `0 of ${SLOTS} stars in place`;
  requestAnimationFrame(frame);
})();
