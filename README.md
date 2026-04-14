# philpiggysmith
pig to piff
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SHRED LOG — 10 Week Tracker</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #070707;
  --bg1: #111111;
  --bg2: #181818;
  --bg3: #1f1f1f;
  --border: #242424;
  --border2: #2e2e2e;
  --accent: #c8f135;
  --accent-dim: #7a9a20;
  --text: #f0f0f0;
  --text-muted: #666;
  --text-dim: #999;
  --push: #4f9cf9;
  --pull: #a78bfa;
  --run: #34d399;
  --hiit: #fb923c;
  --legs: #fbbf24;
  --rest: #555;
  --red: #f87171;
  --green: #34d399;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html, body { background: var(--bg); color: var(--text); font-family: 'DM Sans', sans-serif; min-height: 100vh; font-size: 14px; }
.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); border: 0; }

/* SETUP */
.setup-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.95); display: flex; align-items: center; justify-content: center; z-index: 999; }
.setup-card { background: var(--bg1); border: 1px solid var(--border2); border-radius: 14px; padding: 36px 32px; width: 340px; }
.setup-logo { font-family: 'Bebas Neue', cursive; font-size: 32px; letter-spacing: 3px; color: var(--accent); margin-bottom: 4px; }
.setup-sub { font-size: 13px; color: var(--text-muted); margin-bottom: 28px; line-height: 1.5; }
.form-group { margin-bottom: 16px; }
.form-label { font-size: 11px; letter-spacing: 1px; color: var(--text-muted); margin-bottom: 6px; display: block; text-transform: uppercase; font-family: 'DM Mono', monospace; }
.form-input { width: 100%; background: var(--bg2); border: 1px solid var(--border2); border-radius: 7px; padding: 11px 13px; color: var(--text); font-size: 14px; font-family: 'DM Sans', sans-serif; outline: none; transition: border-color 0.15s; }
.form-input:focus { border-color: var(--accent-dim); }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.btn-primary { width: 100%; background: var(--accent); color: #0a0a0a; font-family: 'Bebas Neue', cursive; font-size: 20px; letter-spacing: 2.5px; border: none; border-radius: 8px; padding: 13px; cursor: pointer; margin-top: 10px; transition: opacity 0.15s; }
.btn-primary:hover { opacity: 0.88; }

/* HEADER */
.app-header { display: flex; align-items: center; gap: 14px; padding: 14px 20px; border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 100; background: rgba(7,7,7,0.95); backdrop-filter: blur(8px); }
.logo { font-family: 'Bebas Neue', cursive; font-size: 20px; letter-spacing: 3px; color: var(--accent); }
.header-sep { width: 1px; height: 20px; background: var(--border2); }
.header-week { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text-muted); letter-spacing: 1px; }
.header-spacer { flex: 1; }
.header-right { display: flex; align-items: center; gap: 16px; }
.header-stat { text-align: right; }
.header-stat-val { font-family: 'Bebas Neue', cursive; font-size: 19px; color: var(--text); line-height: 1; }
.header-stat-label { font-family: 'DM Mono', monospace; font-size: 10px; color: var(--text-muted); }

/* STATS ROW */
.stats-row { display: flex; gap: 8px; padding: 10px 20px; background: var(--bg1); border-bottom: 1px solid var(--border); overflow-x: auto; }
.stat-pill { flex-shrink: 0; background: var(--bg2); border-radius: 7px; padding: 8px 14px; display: flex; flex-direction: column; gap: 1px; min-width: 72px; }
.stat-val { font-family: 'Bebas Neue', cursive; font-size: 20px; color: var(--text); line-height: 1; }
.stat-key { font-size: 10px; color: var(--text-muted); letter-spacing: 0.3px; text-transform: uppercase; font-family: 'DM Mono', monospace; white-space: nowrap; }
.val-accent { color: var(--accent) !important; }
.val-green { color: var(--green) !important; }
.val-blue { color: var(--push) !important; }

/* WEEK STRIP */
.week-strip { display: flex; gap: 6px; padding: 12px 20px; overflow-x: auto; border-bottom: 1px solid var(--border); background: var(--bg); }
.week-btn { flex-shrink: 0; width: 56px; height: 60px; border-radius: 9px; border: 1px solid var(--border2); background: var(--bg1); cursor: pointer; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 3px; transition: all 0.15s; }
.week-btn:hover { border-color: #3a3a3a; }
.week-btn.active { border-color: var(--accent); background: rgba(200,241,53,0.06); }
.week-btn-label { font-family: 'DM Mono', monospace; font-size: 9px; color: var(--text-muted); letter-spacing: 1px; }
.week-btn-num { font-family: 'Bebas Neue', cursive; font-size: 22px; line-height: 1; color: var(--text-dim); }
.week-btn.active .week-btn-num { color: var(--accent); }
.week-dots { display: flex; gap: 2px; }
.wd { width: 4px; height: 4px; border-radius: 50%; background: var(--border2); }
.wd.on { background: var(--accent); }
.wd.partial { background: var(--accent-dim); }

/* DAY TABS */
.day-tabs-wrap { display: flex; padding: 10px 20px; gap: 6px; border-bottom: 1px solid var(--border); overflow-x: auto; background: var(--bg); }
.day-tab { flex-shrink: 0; padding: 7px 15px; border-radius: 7px; border: 1px solid var(--border2); background: transparent; cursor: pointer; color: var(--text-muted); font-size: 13px; font-weight: 500; transition: all 0.15s; display: flex; align-items: center; gap: 7px; font-family: 'DM Sans', sans-serif; }
.day-tab:hover { border-color: #383838; color: var(--text-dim); }
.day-tab.active { border-color: var(--accent); color: var(--accent); background: rgba(200,241,53,0.05); }
.day-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--border2); flex-shrink: 0; transition: background 0.15s; }
.day-tab.logged .day-dot { background: var(--accent); }

/* NAV */
.nav-bar { display: flex; padding: 0 20px; border-bottom: 1px solid var(--border); background: var(--bg); }
.nav-btn { padding: 11px 16px; font-size: 13px; font-weight: 500; color: var(--text-muted); cursor: pointer; border: none; border-bottom: 2px solid transparent; background: transparent; font-family: 'DM Sans', sans-serif; transition: all 0.15s; }
.nav-btn:hover { color: var(--text-dim); }
.nav-btn.active { color: var(--accent); border-bottom-color: var(--accent); }

/* MAIN GRID */
.main-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; padding: 16px 20px; }
@media (max-width: 720px) { .main-grid { grid-template-columns: 1fr; } }

/* PANELS */
.panel { background: var(--bg1); border: 1px solid var(--border); border-radius: 11px; overflow: hidden; }
.panel-head { padding: 12px 16px; border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 10px; }
.panel-title { font-family: 'Bebas Neue', cursive; font-size: 16px; letter-spacing: 2px; color: var(--text); }
.panel-tag { font-family: 'DM Mono', monospace; font-size: 10px; padding: 3px 9px; border-radius: 5px; font-weight: 500; letter-spacing: 1px; }
.t-PUSH { background: rgba(79,156,249,0.12); color: var(--push); }
.t-PULL { background: rgba(167,139,250,0.12); color: var(--pull); }
.t-RUN  { background: rgba(52,211,153,0.12); color: var(--run); }
.t-HIIT { background: rgba(251,146,60,0.12); color: var(--hiit); }
.t-LEGS { background: rgba(251,191,36,0.12); color: var(--legs); }
.t-REST { background: rgba(85,85,85,0.12); color: var(--rest); }
.panel-sub { font-size: 12px; color: var(--text-muted); margin-left: auto; }
.panel-body { padding: 14px 16px; }

/* EXERCISES */
.ex-list { display: flex; flex-direction: column; gap: 10px; margin-bottom: 12px; }
.ex-item { border: 1px solid var(--border); border-radius: 8px; overflow: hidden; }
.ex-header { padding: 9px 12px; background: var(--bg2); display: flex; align-items: center; justify-content: space-between; }
.ex-name { font-size: 13px; font-weight: 500; color: var(--text); }
.ex-actions { display: flex; gap: 5px; }
.ex-sets { padding: 8px 12px; display: flex; flex-direction: column; gap: 5px; }
.set-col-headers { display: grid; grid-template-columns: 26px 1fr 1fr 22px; gap: 6px; margin-bottom: 3px; }
.col-h { font-size: 10px; color: var(--text-muted); text-align: center; font-family: 'DM Mono', monospace; letter-spacing: 0.5px; }
.set-row { display: grid; grid-template-columns: 26px 1fr 1fr 22px; gap: 6px; align-items: center; }
.set-num { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text-muted); text-align: center; }
.set-inp { background: var(--bg); border: 1px solid var(--border2); border-radius: 5px; padding: 5px 6px; color: var(--text); font-size: 13px; font-family: 'DM Mono', monospace; outline: none; width: 100%; text-align: center; transition: border-color 0.1s; }
.set-inp:focus { border-color: var(--accent-dim); }
.set-inp::placeholder { color: #333; }
.btn-xs { width: 22px; height: 22px; border: none; background: transparent; color: var(--text-muted); cursor: pointer; border-radius: 4px; display: flex; align-items: center; justify-content: center; font-size: 15px; line-height: 1; transition: color 0.1s; }
.btn-xs:hover { color: var(--red); }
.btn-sm { font-size: 11px; padding: 4px 10px; border: 1px solid var(--border2); border-radius: 5px; background: transparent; color: var(--text-muted); cursor: pointer; font-family: 'DM Sans', sans-serif; transition: all 0.12s; }
.btn-sm:hover { border-color: #3a3a3a; color: var(--text-dim); }
.add-ex-row { display: flex; gap: 7px; margin-bottom: 10px; }
.add-ex-inp { flex: 1; background: var(--bg2); border: 1px solid var(--border2); border-radius: 6px; padding: 7px 11px; color: var(--text); font-size: 13px; font-family: 'DM Sans', sans-serif; outline: none; }
.add-ex-inp:focus { border-color: var(--accent-dim); }
.add-ex-inp::placeholder { color: #333; }
.btn-add-ex { padding: 7px 14px; background: var(--bg3); border: 1px solid var(--border2); border-radius: 6px; color: var(--text-dim); font-size: 12px; cursor: pointer; font-family: 'DM Sans', sans-serif; transition: all 0.12s; white-space: nowrap; }
.btn-add-ex:hover { border-color: #3a3a3a; color: var(--text); }
.btn-done { display: flex; align-items: center; justify-content: center; gap: 9px; padding: 11px; border: 1px solid var(--border2); border-radius: 8px; background: transparent; color: var(--text-muted); font-size: 13px; font-weight: 500; cursor: pointer; width: 100%; transition: all 0.15s; margin-bottom: 2px; font-family: 'DM Sans', sans-serif; }
.btn-done:hover { border-color: #3a3a3a; color: var(--text-dim); }
.btn-done.done { border-color: var(--accent); color: var(--accent); background: rgba(200,241,53,0.05); }
.check-circle { width: 18px; height: 18px; border-radius: 50%; border: 1.5px solid currentColor; display: flex; align-items: center; justify-content: center; font-size: 10px; flex-shrink: 0; }
.notes-area { width: 100%; background: var(--bg2); border: 1px solid var(--border2); border-radius: 7px; padding: 9px 11px; color: var(--text); font-size: 13px; font-family: 'DM Sans', sans-serif; outline: none; resize: vertical; min-height: 64px; margin-top: 10px; line-height: 1.5; }
.notes-area:focus { border-color: var(--accent-dim); }
.notes-area::placeholder { color: #2e2e2e; }
.section-lbl { font-size: 10px; letter-spacing: 1px; color: var(--text-muted); text-transform: uppercase; font-family: 'DM Mono', monospace; margin-bottom: 8px; margin-top: 14px; }

/* NUTRITION */
.nut-targets { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 14px; }
.nt-card { background: var(--bg2); border-radius: 8px; padding: 10px 12px; }
.nt-val { font-family: 'Bebas Neue', cursive; font-size: 22px; line-height: 1; }
.nt-lbl { font-size: 10px; color: var(--text-muted); margin-top: 1px; }
.nt-bar { height: 3px; border-radius: 2px; background: var(--border2); margin-top: 7px; overflow: hidden; }
.nt-fill { height: 100%; border-radius: 2px; transition: width 0.4s; }
.c-kcal { color: var(--accent); }
.c-pro  { color: var(--push); }
.c-wt   { color: var(--text-dim); }
.meal-list { display: flex; flex-direction: column; gap: 7px; margin-bottom: 8px; }
.meal-row { display: grid; grid-template-columns: 1fr 58px auto 58px auto 22px; gap: 6px; align-items: center; background: var(--bg2); border: 1px solid var(--border); border-radius: 7px; padding: 8px 10px; }
.meal-name-inp { background: transparent; border: none; color: var(--text); font-size: 13px; font-family: 'DM Sans', sans-serif; outline: none; width: 100%; min-width: 0; }
.meal-name-inp::placeholder { color: #2e2e2e; }
.meal-num-inp { background: var(--bg); border: 1px solid var(--border2); border-radius: 5px; padding: 4px 6px; color: var(--text); font-family: 'DM Mono', monospace; font-size: 12px; outline: none; text-align: center; width: 100%; }
.meal-num-inp:focus { border-color: var(--accent-dim); }
.meal-unit { font-size: 10px; color: var(--text-muted); font-family: 'DM Mono', monospace; white-space: nowrap; }
.weight-row { display: flex; align-items: center; gap: 10px; padding-top: 12px; margin-top: 8px; border-top: 1px solid var(--border); }
.wt-lbl { font-size: 12px; color: var(--text-muted); flex: 1; }
.wt-inp { background: var(--bg2); border: 1px solid var(--border2); border-radius: 7px; padding: 7px 12px; color: var(--text); font-family: 'Bebas Neue', cursive; font-size: 20px; width: 88px; outline: none; text-align: center; transition: border-color 0.15s; }
.wt-inp:focus { border-color: var(--accent-dim); }
.wt-unit { font-size: 12px; color: var(--text-muted); font-family: 'DM Mono', monospace; }

/* WEEK SUMMARY */
.week-sum { display: grid; grid-template-columns: repeat(7, 1fr); padding: 10px 20px; border-top: 1px solid var(--border); background: var(--bg1); gap: 4px; }
.ws-day { text-align: center; padding: 6px 2px; border-radius: 6px; }
.ws-day.ws-current { background: rgba(200,241,53,0.04); }
.ws-lbl { font-size: 9px; color: var(--text-muted); font-family: 'DM Mono', monospace; letter-spacing: 0.5px; }
.ws-icon { font-family: 'Bebas Neue', cursive; font-size: 17px; margin: 2px 0; line-height: 1; }
.ws-kcal { font-size: 9px; color: var(--text-muted); font-family: 'DM Mono', monospace; }

/* PROGRESS VIEW */
.progress-wrap { padding: 16px 20px; }
.prog-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
@media (max-width: 720px) { .prog-grid { grid-template-columns: 1fr; } }
.prog-card { background: var(--bg1); border: 1px solid var(--border); border-radius: 11px; padding: 16px; }
.prog-card-title { font-family: 'Bebas Neue', cursive; font-size: 14px; letter-spacing: 2px; color: var(--text-muted); margin-bottom: 12px; }

/* SCROLLBAR */
::-webkit-scrollbar { width: 4px; height: 4px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: #2a2a2a; border-radius: 2px; }
::-webkit-scrollbar-thumb:hover { background: #333; }

/* DIVIDER */
.divider { height: 1px; background: var(--border); margin: 10px 0; }
</style>
</head>
<body>
<span class="sr-only">SHRED LOG — 10 week workout and nutrition tracker</span>

<!-- SETUP -->
<div id="setup-overlay" class="setup-overlay" style="display:none">
  <div class="setup-card">
    <div class="setup-logo">SHRED LOG</div>
    <div class="setup-sub">Your 10-week transformation starts here. Enter your details to begin.</div>
    <div class="form-group">
      <label class="form-label" for="s-name">Your name</label>
      <input id="s-name" class="form-input" type="text" placeholder="e.g. Tom" autocomplete="off">
    </div>
    <div class="form-row">
      <div class="form-group">
        <label class="form-label" for="s-sw">Start weight (kg)</label>
        <input id="s-sw" class="form-input" type="number" placeholder="94" step="0.1" min="50" max="250">
      </div>
      <div class="form-group">
        <label class="form-label" for="s-tw">Target weight (kg)</label>
        <input id="s-tw" class="form-input" type="number" placeholder="84" step="0.1" min="50" max="250">
      </div>
    </div>
    <div class="form-group">
      <label class="form-label" for="s-date">Start date</label>
      <input id="s-date" class="form-input" type="date">
    </div>
    <button class="btn-primary" onclick="setupSave()">START TRACKING →</button>
  </div>
</div>

<!-- HEADER -->
<header class="app-header">
  <div class="logo">SHRED LOG</div>
  <div class="header-sep"></div>
  <div class="header-week" id="h-week">WEEK 1 / 10</div>
  <div class="header-spacer"></div>
  <div class="header-right">
    <div class="header-stat">
      <div class="header-stat-val" id="h-name">—</div>
      <div class="header-stat-label">athlete</div>
    </div>
    <div class="header-sep"></div>
    <div class="header-stat">
      <div class="header-stat-val" id="h-wt">— kg</div>
      <div class="header-stat-label">today</div>
    </div>
  </div>
</header>

<!-- STATS -->
<div class="stats-row">
  <div class="stat-pill"><div class="stat-val val-accent" id="s-lost">—</div><div class="stat-key">kg lost</div></div>
  <div class="stat-pill"><div class="stat-val" id="s-togo">—</div><div class="stat-key">kg to go</div></div>
  <div class="stat-pill"><div class="stat-val val-green" id="s-wo">0</div><div class="stat-key">workouts</div></div>
  <div class="stat-pill"><div class="stat-val val-blue" id="s-streak">0</div><div class="stat-key">wk streak</div></div>
  <div class="stat-pill"><div class="stat-val" id="s-kcal">—</div><div class="stat-key">avg kcal</div></div>
  <div class="stat-pill"><div class="stat-val" id="s-days">—</div><div class="stat-key">days left</div></div>
</div>

<!-- WEEK STRIP -->
<div class="week-strip" id="week-strip"></div>

<!-- NAV -->
<div class="nav-bar">
  <button class="nav-btn active" onclick="switchNav('log',this)">Daily Log</button>
  <button class="nav-btn" onclick="switchNav('progress',this)">Progress</button>
</div>

<!-- LOG VIEW -->
<div id="view-log">
  <div class="day-tabs-wrap" id="day-tabs"></div>
  <div class="main-grid">
    <div class="panel" id="train-panel">
      <div class="panel-head">
        <div class="panel-title">TRAINING</div>
        <div class="panel-tag" id="pt-tag">—</div>
        <div class="panel-sub" id="pt-sub">—</div>
      </div>
      <div class="panel-body" id="train-body"></div>
    </div>
    <div class="panel" id="nut-panel">
      <div class="panel-head"><div class="panel-title">NUTRITION</div></div>
      <div class="panel-body" id="nut-body"></div>
    </div>
  </div>
</div>

<!-- PROGRESS VIEW -->
<div id="view-progress" style="display:none">
  <div class="progress-wrap">
    <div class="prog-grid">
      <div class="prog-card">
        <div class="prog-card-title">WEIGHT (KG)</div>
        <canvas id="c-weight" height="150"></canvas>
      </div>
      <div class="prog-card">
        <div class="prog-card-title">WORKOUTS PER WEEK</div>
        <canvas id="c-wo" height="150"></canvas>
      </div>
    </div>
    <div class="prog-grid" style="margin-top:14px">
      <div class="prog-card">
        <div class="prog-card-title">AVG DAILY CALORIES</div>
        <canvas id="c-kcal" height="130"></canvas>
      </div>
      <div class="prog-card">
        <div class="prog-card-title">AVG DAILY PROTEIN (G)</div>
        <canvas id="c-prot" height="130"></canvas>
      </div>
    </div>
  </div>
</div>

<!-- WEEK SUMMARY BAR -->
<div class="week-sum" id="week-sum"></div>

<script>
const KCAL_TARGET = 2100;
const PROT_TARGET = 190;

const SCHED = {
  1: { label: 'Upper Push', tag: 'PUSH',
       exs: ['Bench Press','Overhead Press','Dips','Tricep Pushdown','Incline Walk 20min'] },
  2: { label: 'Zone 2 Run', tag: 'RUN',
       exs: ['Easy Run 5–8km (conversational pace)'] },
  3: { label: 'Upper Pull', tag: 'PULL',
       exs: ['Weighted Chin-ups','Barbell Row','Cable Row','Face Pulls','Bicep Curls','Incline Walk 20min'] },
  4: { label: 'HIIT', tag: 'HIIT',
       exs: ['6 × 400m Sprints (90sec rest)','Alt: 20min Cycling Intervals (30on/90off)'] },
  5: { label: 'Legs', tag: 'LEGS',
       exs: ['Barbell Squat','Romanian Deadlift','Lunges','Leg Press','Calf Raises'] },
  6: { label: 'Long Run', tag: 'RUN',
       exs: ['Moderate Run 8–10km'] },
  7: { label: 'Rest + Walk', tag: 'REST',
       exs: ['10k+ Steps','Stretching / Mobility'] }
};

const DNAMES = ['MON','TUE','WED','THU','FRI','SAT','SUN'];
const DFULL  = ['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday'];

let st = { week: 1, day: 1 };
let db = {};

function key(w,d) { return `w${w}d${d}`; }

function load() {
  try { db = JSON.parse(localStorage.getItem('shredlog3') || '{}'); } catch(e) { db = {}; }
  if (!db.meta) {
    const overlay = document.getElementById('setup-overlay');
    overlay.style.display = 'flex';
    document.getElementById('s-date').value = new Date().toISOString().split('T')[0];
  }
}

function save() { localStorage.setItem('shredlog3', JSON.stringify(db)); }

function setupSave() {
  const name = document.getElementById('s-name').value.trim() || 'Athlete';
  const sw = parseFloat(document.getElementById('s-sw').value) || 94;
  const tw = parseFloat(document.getElementById('s-tw').value) || 84;
  const dt = document.getElementById('s-date').value || new Date().toISOString().split('T')[0];
  db.meta = { name, startWeight: sw, targetWeight: tw, startDate: dt };
  save();
  document.getElementById('setup-overlay').style.display = 'none';
  renderAll();
}

function getDay(w,d) {
  const k = key(w,d);
  if (!db[k]) db[k] = {
    weight: null,
    done: false,
    exs: SCHED[d].exs.map(n => ({ name: n, sets: [{ r:'', w:'' }] })),
    meals: [],
    notes: ''
  };
  return db[k];
}

/* ---- RENDER ALL ---- */
function renderAll() {
  renderHeader();
  renderStats();
  renderWeekStrip();
  renderDayTabs();
  renderTraining();
  renderNutrition();
  renderWeekSum();
}

function renderHeader() {
  document.getElementById('h-week').textContent = `WEEK ${st.week} / 10`;
  if (db.meta) document.getElementById('h-name').textContent = db.meta.name;
  const d = getDay(st.week, st.day);
  document.getElementById('h-wt').textContent = d.weight ? `${d.weight} kg` : '— kg';
}

function renderStats() {
  if (!db.meta) return;
  const { startWeight, targetWeight, startDate } = db.meta;
  let lastWt = null;
  outer: for (let w = 10; w >= 1; w--) for (let d = 7; d >= 1; d--) {
    const k = key(w,d); if (db[k] && db[k].weight) { lastWt = db[k].weight; break outer; }
  }
  const lost = lastWt ? +(startWeight - lastWt).toFixed(1) : null;
  const togo = lastWt ? Math.max(0, lastWt - targetWeight).toFixed(1) : (startWeight - targetWeight).toFixed(1);
  document.getElementById('s-lost').textContent = lost !== null ? lost : '—';
  document.getElementById('s-togo').textContent = togo;

  let wos = 0;
  for (let w = 1; w <= 10; w++) for (let d = 1; d <= 7; d++) {
    const k = key(w,d); if (db[k] && db[k].done) wos++;
  }
  document.getElementById('s-wo').textContent = wos;

  // streak: consecutive weeks with ≥4 workouts
  let streak = 0;
  for (let w = st.week; w >= 1; w--) {
    let c = 0;
    for (let d = 1; d <= 7; d++) { const k = key(w,d); if (db[k] && db[k].done) c++; }
    if (c >= 4) streak++; else break;
  }
  document.getElementById('s-streak').textContent = streak;

  // This week avg kcal
  let totalK = 0, kDays = 0;
  for (let d = 1; d <= 7; d++) {
    const k = key(st.week, d);
    if (db[k] && db[k].meals && db[k].meals.length) {
      const kcal = db[k].meals.reduce((s,m) => s + (parseFloat(m.k)||0), 0);
      if (kcal > 0) { totalK += kcal; kDays++; }
    }
  }
  document.getElementById('s-kcal').textContent = kDays ? Math.round(totalK/kDays) : '—';

  if (startDate) {
    const end = new Date(startDate); end.setDate(end.getDate() + 70);
    const left = Math.max(0, Math.round((end - new Date()) / 86400000));
    document.getElementById('s-days').textContent = left;
  }
}

function renderWeekStrip() {
  const el = document.getElementById('week-strip'); el.innerHTML = '';
  for (let w = 1; w <= 10; w++) {
    const dots = [];
    for (let d = 1; d <= 7; d++) { const k = key(w,d); dots.push(db[k] && db[k].done); }
    const btn = document.createElement('button');
    btn.className = 'week-btn' + (w === st.week ? ' active' : '');
    btn.innerHTML = `<div class="week-btn-label">WK</div><div class="week-btn-num">${w}</div><div class="week-dots">${dots.map(on=>`<div class="wd${on?' on':''}"></div>`).join('')}</div>`;
    btn.onclick = () => { st.week = w; st.day = 1; renderAll(); };
    el.appendChild(btn);
  }
}

function renderDayTabs() {
  const el = document.getElementById('day-tabs'); el.innerHTML = '';
  for (let d = 1; d <= 7; d++) {
    const k = key(st.week, d);
    const logged = db[k] && (db[k].done || (db[k].meals && db[k].meals.length));
    const btn = document.createElement('button');
    btn.className = `day-tab${d===st.day?' active':''}${logged?' logged':''}`;
    btn.innerHTML = `<div class="day-dot"></div>${DNAMES[d-1]}`;
    btn.onclick = () => { st.day = d; renderAll(); };
    el.appendChild(btn);
  }
}

/* ---- TRAINING ---- */
function renderTraining() {
  const sched = SCHED[st.day];
  const data  = getDay(st.week, st.day);
  const tag = document.getElementById('pt-tag');
  tag.textContent = sched.tag; tag.className = `panel-tag t-${sched.tag}`;
  document.getElementById('pt-sub').textContent = sched.label;
  const body = document.getElementById('train-body'); body.innerHTML = '';

  // Exercise list
  const exList = document.createElement('div'); exList.className = 'ex-list';
  data.exs.forEach((ex, ei) => {
    const item = document.createElement('div'); item.className = 'ex-item';
    const hdr = document.createElement('div'); hdr.className = 'ex-header';
    hdr.innerHTML = `<span class="ex-name">${ex.name}</span><div class="ex-actions"><button class="btn-sm" onclick="addSet(${ei})">+ set</button><button class="btn-xs" onclick="rmEx(${ei})" title="Remove">×</button></div>`;
    item.appendChild(hdr);
    const setsDiv = document.createElement('div'); setsDiv.className = 'ex-sets';
    const colH = document.createElement('div'); colH.className = 'set-col-headers';
    colH.innerHTML = `<div></div><div class="col-h">REPS</div><div class="col-h">KG</div><div></div>`;
    setsDiv.appendChild(colH);
    ex.sets.forEach((s,si) => {
      const row = document.createElement('div'); row.className = 'set-row';
      row.innerHTML = `<div class="set-num">${si+1}</div><input class="set-inp" type="number" placeholder="—" value="${s.r}" onchange="updSet(${ei},${si},'r',this.value)" min="0" max="100"><input class="set-inp" type="number" placeholder="—" value="${s.w}" onchange="updSet(${ei},${si},'w',this.value)" min="0" max="500" step="2.5"><button class="btn-xs" onclick="rmSet(${ei},${si})" title="Remove">×</button>`;
      setsDiv.appendChild(row);
    });
    item.appendChild(setsDiv);
    exList.appendChild(item);
  });
  body.appendChild(exList);

  // Add exercise input
  const addRow = document.createElement('div'); addRow.className = 'add-ex-row';
  addRow.innerHTML = `<input class="add-ex-inp" id="new-ex" type="text" placeholder="Add custom exercise..." autocomplete="off"><button class="btn-add-ex" onclick="addEx()">+ Add</button>`;
  body.appendChild(addRow);

  // Done button
  const doneBtn = document.createElement('button');
  doneBtn.className = `btn-done${data.done?' done':''}`;
  doneBtn.innerHTML = `<div class="check-circle">${data.done?'✓':''}</div>${data.done?'WORKOUT COMPLETE':'MARK AS DONE'}`;
  doneBtn.onclick = toggleDone;
  body.appendChild(doneBtn);

  // Notes
  const lbl = document.createElement('div'); lbl.className = 'section-lbl'; lbl.textContent = 'Session notes';
  body.appendChild(lbl);
  const ta = document.createElement('textarea'); ta.className = 'notes-area';
  ta.placeholder = 'How did it feel? PRs, energy, adjustments...';
  ta.value = data.notes || '';
  ta.onchange = e => { getDay(st.week,st.day).notes = e.target.value; save(); };
  body.appendChild(ta);
}

function addSet(ei) { const d=getDay(st.week,st.day); d.exs[ei].sets.push({r:'',w:''}); save(); renderTraining(); }
function rmSet(ei,si) { const d=getDay(st.week,st.day); if(d.exs[ei].sets.length>1){d.exs[ei].sets.splice(si,1);} save(); renderTraining(); }
function updSet(ei,si,f,v) { getDay(st.week,st.day).exs[ei].sets[si][f]=v; save(); }
function rmEx(ei) { const d=getDay(st.week,st.day); d.exs.splice(ei,1); save(); renderTraining(); }
function addEx() {
  const inp = document.getElementById('new-ex'); const nm = inp.value.trim(); if(!nm) return;
  getDay(st.week,st.day).exs.push({name:nm,sets:[{r:'',w:''}]}); inp.value=''; save(); renderTraining();
}
function toggleDone() { const d=getDay(st.week,st.day); d.done=!d.done; save(); renderAll(); }

/* ---- NUTRITION ---- */
function renderNutrition() {
  const data = getDay(st.week, st.day);
  const body = document.getElementById('nut-body'); body.innerHTML = '';

  const totalK = data.meals.reduce((s,m)=>s+(parseFloat(m.k)||0),0);
  const totalP = data.meals.reduce((s,m)=>s+(parseFloat(m.p)||0),0);
  const kPct = Math.min(100,(totalK/KCAL_TARGET)*100);
  const pPct = Math.min(100,(totalP/PROT_TARGET)*100);
  const kColor = totalK > KCAL_TARGET*1.08 ? 'var(--red)' : 'var(--accent)';

  // Macro targets
  const tgts = document.createElement('div'); tgts.className = 'nut-targets';
  tgts.innerHTML = `
    <div class="nt-card">
      <div class="nt-val c-kcal" style="color:${kColor}">${Math.round(totalK)}</div>
      <div class="nt-lbl">of ${KCAL_TARGET} kcal</div>
      <div class="nt-bar"><div class="nt-fill" style="width:${kPct}%;background:${kColor}"></div></div>
    </div>
    <div class="nt-card">
      <div class="nt-val c-pro">${Math.round(totalP)}g</div>
      <div class="nt-lbl">of ${PROT_TARGET}g protein</div>
      <div class="nt-bar"><div class="nt-fill" style="width:${pPct}%;background:var(--push)"></div></div>
    </div>
    <div class="nt-card">
      <div class="nt-val c-wt" id="nt-wt-val">${data.weight || '—'}</div>
      <div class="nt-lbl">kg bodyweight</div>
    </div>`;
  body.appendChild(tgts);

  // Meal list
  const mLbl = document.createElement('div'); mLbl.className = 'section-lbl'; mLbl.textContent = 'Meals logged';
  body.appendChild(mLbl);
  const mList = document.createElement('div'); mList.className = 'meal-list';
  if (!data.meals.length) {
    const em = document.createElement('div');
    em.style.cssText = 'color:#2e2e2e;font-size:13px;padding:8px 0;text-align:center;';
    em.textContent = 'No meals logged yet — tap + Add Meal';
    mList.appendChild(em);
  }
  data.meals.forEach((meal,mi) => {
    const row = document.createElement('div'); row.className = 'meal-row';
    row.innerHTML = `<input class="meal-name-inp" type="text" placeholder="e.g. Chicken & rice" value="${meal.n||''}" onchange="updMeal(${mi},'n',this.value)"><input class="meal-num-inp" type="number" placeholder="kcal" value="${meal.k||''}" onchange="updMeal(${mi},'k',this.value)" min="0" max="3000" step="10"><div class="meal-unit">kcal</div><input class="meal-num-inp" type="number" placeholder="pro" value="${meal.p||''}" onchange="updMeal(${mi},'p',this.value)" min="0" max="300" step="1"><div class="meal-unit">g pro</div><button class="btn-xs" onclick="rmMeal(${mi})">×</button>`;
    mList.appendChild(row);
  });
  body.appendChild(mList);
  const addBtn = document.createElement('button'); addBtn.className = 'btn-sm'; addBtn.style.marginTop='4px'; addBtn.textContent = '+ Add meal'; addBtn.onclick = addMeal;
  body.appendChild(addBtn);

  // Weight
  const wRow = document.createElement('div'); wRow.className = 'weight-row';
  wRow.innerHTML = `<div class="wt-lbl">Today's bodyweight</div><input class="wt-inp" type="number" placeholder="—" value="${data.weight||''}" onchange="updWt(this.value)" min="50" max="250" step="0.1"><div class="wt-unit">kg</div>`;
  body.appendChild(wRow);
}

function addMeal() { getDay(st.week,st.day).meals.push({n:'',k:'',p:''}); save(); renderNutrition(); }
function rmMeal(mi) { getDay(st.week,st.day).meals.splice(mi,1); save(); renderNutrition(); }
function updMeal(mi,f,v) {
  getDay(st.week,st.day).meals[mi][f]=v; save();
  // live update macro totals
  const d = getDay(st.week,st.day);
  const totalK = d.meals.reduce((s,m)=>s+(parseFloat(m.k)||0),0);
  const totalP = d.meals.reduce((s,m)=>s+(parseFloat(m.p)||0),0);
  const kPct = Math.min(100,(totalK/KCAL_TARGET)*100);
  const pPct = Math.min(100,(totalP/PROT_TARGET)*100);
  const kColor = totalK > KCAL_TARGET*1.08 ? 'var(--red)' : 'var(--accent)';
  const kEl = document.querySelector('.c-kcal'); if(kEl){kEl.textContent=Math.round(totalK);kEl.style.color=kColor;}
  const kBar = document.querySelector('.nt-card:first-child .nt-fill'); if(kBar){kBar.style.width=kPct+'%';kBar.style.background=kColor;}
  const pEl = document.querySelector('.c-pro'); if(pEl) pEl.textContent=Math.round(totalP)+'g';
  const pBar = document.querySelector('.nt-card:nth-child(2) .nt-fill'); if(pBar) pBar.style.width=pPct+'%';
  renderWeekSum(); renderStats();
}
function updWt(v) {
  getDay(st.week,st.day).weight = parseFloat(v)||null; save();
  document.getElementById('h-wt').textContent = v ? `${v} kg` : '— kg';
  const wv = document.getElementById('nt-wt-val'); if(wv) wv.textContent = v || '—';
  renderStats();
}

/* ---- WEEK SUMMARY ---- */
function renderWeekSum() {
  const el = document.getElementById('week-sum'); el.innerHTML = '';
  for (let d = 1; d <= 7; d++) {
    const k = key(st.week,d);
    const data = db[k];
    const done = data && data.done;
    const kcal = data && data.meals ? data.meals.reduce((s,m)=>s+(parseFloat(m.k)||0),0) : 0;
    const div = document.createElement('div');
    div.className = `ws-day${d===st.day?' ws-current':''}`;
    div.innerHTML = `<div class="ws-lbl">${DNAMES[d-1]}</div><div class="ws-icon" style="color:${done?'var(--accent)':'var(--border2)'}">${done?'●':'○'}</div><div class="ws-kcal">${kcal>0?Math.round(kcal):'—'}</div>`;
    el.appendChild(div);
  }
}

/* ---- NAV ---- */
function switchNav(view, btn) {
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById('view-log').style.display = view==='log' ? '' : 'none';
  document.getElementById('view-progress').style.display = view==='progress' ? '' : 'none';
  if (view==='progress') setTimeout(drawCharts, 50);
}

/* ---- CHARTS ---- */
function drawCharts() {
  const wkLabels = Array.from({length:10},(_,i)=>`W${i+1}`);

  // Weight
  const wtVals = wkLabels.map((_,wi)=>{
    for (let d=7;d>=1;d--){const k=key(wi+1,d);if(db[k]&&db[k].weight)return db[k].weight;} return null;
  });
  drawLine('c-weight', wkLabels, wtVals, '#c8f135', db.meta?db.meta.targetWeight:null);

  // Workouts
  const woVals = wkLabels.map((_,wi)=>{
    let c=0; for(let d=1;d<=7;d++){const k=key(wi+1,d);if(db[k]&&db[k].done)c++;} return c;
  });
  drawBars('c-wo', wkLabels, woVals, '#4f9cf9', null);

  // Kcal
  const kVals = wkLabels.map((_,wi)=>{
    let tot=0,days=0;
    for(let d=1;d<=7;d++){const k=key(wi+1,d);if(db[k]&&db[k].meals&&db[k].meals.length){const kc=db[k].meals.reduce((s,m)=>s+(parseFloat(m.k)||0),0);if(kc>0){tot+=kc;days++;}}}
    return days?Math.round(tot/days):null;
  });
  drawBars('c-kcal', wkLabels, kVals, '#fbbf24', KCAL_TARGET);

  // Protein
  const pVals = wkLabels.map((_,wi)=>{
    let tot=0,days=0;
    for(let d=1;d<=7;d++){const k=key(wi+1,d);if(db[k]&&db[k].meals&&db[k].meals.length){const pr=db[k].meals.reduce((s,m)=>s+(parseFloat(m.p)||0),0);if(pr>0){tot+=pr;days++;}}}
    return days?Math.round(tot/days):null;
  });
  drawBars('c-prot', wkLabels, pVals, '#a78bfa', PROT_TARGET);
}

function setupCanvas(id) {
  const c = document.getElementById(id); if(!c)return null;
  const dpr = window.devicePixelRatio||1;
  const W = c.parentElement.clientWidth||300;
  const H = parseInt(c.getAttribute('height')||'150');
  c.width = W*dpr; c.height = H*dpr; c.style.width=W+'px'; c.style.height=H+'px';
  const ctx = c.getContext('2d'); ctx.scale(dpr,dpr);
  return {ctx,W,H};
}

function drawLine(id, labels, vals, color, target) {
  const r = setupCanvas(id); if(!r)return;
  const {ctx,W,H} = r;
  const pad = {t:14,r:12,b:22,l:38};
  const cw=W-pad.l-pad.r, ch=H-pad.t-pad.b;
  const valid = vals.filter(v=>v!=null);
  if(!valid.length){ctx.fillStyle='#2a2a2a';ctx.font='12px DM Sans,sans-serif';ctx.textAlign='center';ctx.fillText('No data yet',W/2,H/2);return;}
  const allVals = [...valid, target].filter(v=>v!=null);
  const mx = Math.max(...allVals)*1.01, mn = Math.min(...allVals)*0.98;
  const rng = mx-mn||1;
  const gx = i => pad.l + (i/(labels.length-1))*cw;
  const gy = v => pad.t + ((mx-v)/rng)*ch;
  // grid
  ctx.strokeStyle='#1c1c1c'; ctx.lineWidth=0.5;
  for(let i=0;i<=4;i++){const y=pad.t+(i/4)*ch;ctx.beginPath();ctx.moveTo(pad.l,y);ctx.lineTo(W-pad.r,y);ctx.stroke();ctx.fillStyle='#444';ctx.font='9px DM Mono,monospace';ctx.textAlign='right';ctx.fillText((mx-(i/4)*rng).toFixed(1),pad.l-3,y+3);}
  // target
  if(target!=null){const ty=gy(target);ctx.strokeStyle='#c8f135';ctx.lineWidth=1;ctx.setLineDash([4,4]);ctx.beginPath();ctx.moveTo(pad.l,ty);ctx.lineTo(W-pad.r,ty);ctx.stroke();ctx.setLineDash([]);}
  // fill
  const pts=vals.map((v,i)=>v!=null?[gx(i),gy(v)]:null).filter(Boolean);
  if(pts.length>1){ctx.fillStyle=color+'15';ctx.beginPath();pts.forEach(([x,y],i)=>i?ctx.lineTo(x,y):ctx.moveTo(x,y));ctx.lineTo(pts[pts.length-1][0],pad.t+ch);ctx.lineTo(pts[0][0],pad.t+ch);ctx.closePath();ctx.fill();ctx.strokeStyle=color;ctx.lineWidth=1.5;ctx.beginPath();pts.forEach(([x,y],i)=>i?ctx.lineTo(x,y):ctx.moveTo(x,y));ctx.stroke();}
  // dots + labels
  vals.forEach((v,i)=>{ctx.fillStyle='#444';ctx.font='9px DM Mono,monospace';ctx.textAlign='center';ctx.fillText(labels[i],gx(i),H-5);if(v!=null){ctx.fillStyle=color;ctx.beginPath();ctx.arc(gx(i),gy(v),3,0,Math.PI*2);ctx.fill();ctx.fillStyle='#888';ctx.font='8px DM Mono,monospace';ctx.fillText(v.toFixed(1),gx(i),gy(v)-5);}});
}

function drawBars(id, labels, vals, color, target) {
  const r = setupCanvas(id); if(!r)return;
  const {ctx,W,H} = r;
  const pad = {t:14,r:12,b:22,l:34};
  const cw=W-pad.l-pad.r, ch=H-pad.t-pad.b;
  const allVals = [...vals.filter(v=>v!=null), target||0];
  const mx = Math.max(...allVals, 1)*1.05;
  const bW = (cw/labels.length)*0.55;
  const gap = cw/labels.length;
  // grid
  ctx.strokeStyle='#1c1c1c'; ctx.lineWidth=0.5;
  for(let i=0;i<=4;i++){const y=pad.t+(i/4)*ch;ctx.beginPath();ctx.moveTo(pad.l,y);ctx.lineTo(W-pad.r,y);ctx.stroke();ctx.fillStyle='#444';ctx.font='9px DM Mono,monospace';ctx.textAlign='right';ctx.fillText(Math.round(mx-(i/4)*mx),pad.l-3,y+3);}
  // target
  if(target){const ty=pad.t+(1-target/mx)*ch;ctx.strokeStyle='#c8f135';ctx.lineWidth=1;ctx.setLineDash([4,4]);ctx.beginPath();ctx.moveTo(pad.l,ty);ctx.lineTo(W-pad.r,ty);ctx.stroke();ctx.setLineDash([]);}
  // bars
  vals.forEach((v,i)=>{
    const x=pad.l+i*gap+gap*0.225;
    const bH=v!=null?Math.max(2,(v/mx)*ch):0;
    const y=pad.t+ch-bH;
    ctx.fillStyle=v!=null?color+'88':'#1a1a1a';
    ctx.beginPath(); if(ctx.roundRect){ctx.roundRect(x,y,bW,bH,2);}else{ctx.rect(x,y,bW,bH);} ctx.fill();
    ctx.fillStyle='#444';ctx.font='9px DM Mono,monospace';ctx.textAlign='center';ctx.fillText(labels[i],x+bW/2,H-5);
    if(v!=null){ctx.fillStyle='#888';ctx.font='8px DM Mono,monospace';ctx.fillText(Math.round(v),x+bW/2,y-4);}
  });
}

/* ---- INIT ---- */
load();
if (db.meta) renderAll();
</script>
</body>
</html>
