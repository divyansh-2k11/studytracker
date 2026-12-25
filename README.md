<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#070c18">
<title>STUDY TRACKER · 2026–27 | BOARD MODE</title>
<style>
:root {
  --bg: #070b14;
  --surface: #0d1626;
  --surface-raised: #132036;
  --surface-glass: rgba(14, 25, 44, 0.82);
  --border: rgba(154, 182, 214, 0.15);
  --border-strong: rgba(102, 224, 194, 0.42);
  --text: #f1f6ff;
  --muted: #9ab0cc;
  --primary: #6b8cff;
  --cyan: #56e0c6;
  --violet: #c084fc;
  --success: #34d399;
  --warning: #fbbf24;
  --danger: #fb7185;
  --shadow: 0 22px 54px rgba(2, 5, 14, 0.62);
}
*, *::before, *::after { box-sizing: border-box; }
html, body {
  margin: 0;
  padding: 0;
  min-height: 100%;
  color: var(--text);
  font-size: 15px; line-height: 1.55; font-family: var(--app-font, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif);
  background: var(--bg-grad, none), var(--bg);
}
button, input, select, textarea { font: inherit; color: var(--text); }
button {
  cursor: pointer;
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 10px 15px;
  background: var(--surface-raised);
  font-weight: 650;
  transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease, filter 0.15s ease;
}
button:hover:not(:disabled) { border-color: var(--border-strong); filter: brightness(1.08); transform: translateY(-1px); }
button:active:not(:disabled) { transform: translateY(0); }
button:disabled { opacity: 0.45; cursor: not-allowed; }
button.primary { background: var(--primary); border-color: var(--border-strong); color: var(--primary-text, #fff); box-shadow: 0 8px 22px rgba(61, 112, 232, 0.3); }
button.success { background: linear-gradient(135deg, #16483b, #206854); border-color: rgba(75, 212, 160, 0.45); color: var(--success); }
button.ghost { background: var(--surface-soft, rgba(14, 24, 43, 0.55)); color: var(--text); }
button.danger { background: linear-gradient(135deg, #4d1e2b, #6e2739); border-color: rgba(241, 111, 124, 0.45); color: var(--danger); }
button.small { padding: 6px 11px; font-size: 13px; border-radius: 10px; }
input, select, textarea {
  width: 100%;
  background: var(--input-bg, rgba(7, 13, 26, 0.85)); color: var(--text);
  border: 1px solid var(--border);
  border-radius: 11px;
  padding: 10px 12px;
  outline: none;
}
input:focus, select:focus, textarea:focus { border-color: var(--cyan); box-shadow: 0 0 0 3px rgba(82, 216, 237, 0.16); }
textarea { min-height: 78px; resize: vertical; }
label { display: block; color: var(--muted); font-size: 13px; margin: 0 0 6px; }
:focus-visible { outline: 2px solid var(--cyan); outline-offset: 2px; }
[hidden] { display: none !important; }

.wrap { max-width: 1220px; margin: 0 auto; padding: 22px; }
.topbar {
  display: flex; align-items: center; justify-content: space-between; gap: 14px; flex-wrap: wrap;
  padding: 14px 18px;
  border-radius: 18px;
  background: var(--surface-glass);
  backdrop-filter: blur(12px);
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
}
.brand { display: flex; align-items: center; gap: 13px; }
.logo {
  width: 44px; height: 44px; border-radius: 14px;
  background: linear-gradient(135deg, var(--primary), var(--cyan));
  display: grid; place-items: center; color: #051024; font-weight: 900; font-size: 16px; flex-shrink: 0;
}
.brand-title { margin: 0; font-size: 18px; letter-spacing: 0.05em; }
.brand-sub { margin: 0; font-size: 12px; color: var(--muted); }
.status-row { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.board-badge {
  display: inline-flex; align-items: center; gap: 7px; padding: 5px 12px; border-radius: 999px;
  font-size: 11px; font-weight: 800; letter-spacing: 0.09em; text-transform: uppercase;
  color: var(--success); background: rgba(75, 212, 160, 0.12); border: 1px solid rgba(75, 212, 160, 0.45);
}
.board-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--success); box-shadow: 0 0 8px var(--success); }
.pill { display: inline-flex; align-items: center; gap: 6px; padding: 4px 10px; border-radius: 999px; font-size: 12px; border: 1px solid var(--border); color: var(--muted); background: var(--surface-soft, rgba(14, 24, 43, 0.75)); }
.pill.good { color: var(--success); border-color: rgba(75, 212, 160, 0.4); }
.pill.warn { color: var(--warning); border-color: rgba(245, 189, 97, 0.45); }
.pill.cyan { color: var(--cyan); border-color: rgba(82, 216, 237, 0.45); }

.subnav {
  display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap;
  margin: 16px 0 22px; padding: 10px 14px;
  background: var(--surface-glass); backdrop-filter: blur(10px);
  border: 1px solid var(--border); border-radius: 15px;
}
.subnav-links { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.subnav button.active { background: var(--primary); border-color: var(--primary); color: var(--primary-text, #fff); }

.home-hero {
  position: relative;
  overflow: hidden;
  padding: 32px;
  border-radius: 24px;
  background: var(--hero-bg, var(--surface));
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow);
}
.eyebrow { font-size: 11px; text-transform: uppercase; letter-spacing: 0.16em; color: var(--cyan); font-weight: 800; }
.home-hero h2 { margin: 8px 0 12px; font-size: clamp(26px, 3.8vw, 40px); line-height: 1.12; max-width: 24ch; }
.quote-box {
  margin-top: 16px; padding: 15px 18px; border-radius: 16px;
  background: rgba(7, 12, 24, 0.72); border: 1px solid var(--border);
  display: flex; align-items: center; justify-content: space-between; gap: 14px; flex-wrap: wrap;
}
.quote-text { margin: 0; font-size: 16px; font-weight: 600; color: var(--text); max-width: 66ch; }

.hero-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; margin-top: 18px; }
.mini-stat { padding: 14px 16px; border-radius: 15px; background: var(--surface-soft, rgba(7, 12, 24, 0.56)); border: 1px solid var(--border); }
.mini-stat .k { font-size: 11px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); }
.mini-stat .v { font-size: 22px; font-weight: 800; margin-top: 3px; font-variant-numeric: tabular-nums; }

.two-cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; margin-top: 20px; }
.nav-card {
  text-align: left; display: flex; flex-direction: column; gap: 8px; padding: 24px;
  border-radius: 20px; background: linear-gradient(160deg, var(--surface-raised), var(--surface));
  border: 1px solid var(--border); min-height: 158px; box-shadow: var(--shadow);
}
.nav-card:hover { border-color: var(--cyan); transform: translateY(-2px); }
.nav-card .idx { font-size: 12px; font-weight: 800; letter-spacing: 0.14em; color: var(--cyan); }
.nav-card .title { font-size: 24px; font-weight: 850; }
.nav-card .desc { font-size: 13px; color: var(--muted); font-weight: 500; }

.grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 13px; }
.grid.two { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid.three { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.card { background: linear-gradient(180deg, var(--surface-raised), var(--surface)); border: 1px solid var(--border); border-radius: 18px; padding: 19px; min-width: 0; box-shadow: 0 10px 28px rgba(2, 6, 18, 0.35); }
.card h3, .card h4 { margin: 0 0 10px; }
.metric-label { font-size: 12px; color: var(--muted); }
.metric { font-size: 28px; font-weight: 800; letter-spacing: -0.03em; margin-top: 4px; font-variant-numeric: tabular-nums; }
.section-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; margin: 22px 0 12px; }
.section-head h2, .section-head h3 { margin: 0; }
.row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.between { justify-content: space-between; }
.muted { color: var(--muted); }
.tiny { font-size: 12px; color: var(--muted); }
.divider { height: 1px; background: var(--border); margin: 14px 0; }
.field { margin-bottom: 12px; }
.notice { padding: 12px 14px; border-radius: 12px; border: 1px solid rgba(245, 189, 97, 0.45); background: rgba(245, 189, 97, 0.1); color: var(--warning); font-size: 13px; }
.notice.ok { border-color: rgba(75, 212, 160, 0.45); background: rgba(75, 212, 160, 0.1); color: var(--success); }
.notice.err { border-color: rgba(241, 111, 124, 0.5); background: rgba(241, 111, 124, 0.12); color: var(--danger); }
.empty { padding: 24px; text-align: center; color: var(--muted); border: 1px dashed var(--border); border-radius: 13px; }
.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-size: 13px; }
th, td { text-align: left; padding: 10px 9px; border-bottom: 1px solid var(--border); vertical-align: top; }
th { color: var(--muted); font-weight: 700; white-space: nowrap; }
.form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0 13px; }
.wide { grid-column: 1 / -1; }
.timer { font-size: clamp(40px, 8vw, 70px); font-weight: 850; letter-spacing: -0.04em; font-variant-numeric: tabular-nums; text-align: center; margin: 10px 0; color: var(--cyan); }
.progress { height: 9px; border-radius: 999px; background: var(--surface-soft, #070d1a); overflow: hidden; border: 1px solid var(--border); }
.progress > span { display: block; height: 100%; background: linear-gradient(90deg, var(--primary), var(--cyan)); border-radius: 999px; }

.word-cloud { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 10px 16px; padding: 16px; min-height: 120px; }
.word-chip { display: inline-flex; align-items: baseline; gap: 6px; padding: 6px 12px; border-radius: 999px; background: rgba(93, 141, 255, 0.12); border: 1px solid rgba(93, 141, 255, 0.35); color: var(--text); max-width: 100%; overflow-wrap: anywhere; }
.word-chip.zero { opacity: 0.62; border-style: dashed; }

.toast-wrap { position: fixed; right: 16px; bottom: 16px; z-index: 60; display: flex; flex-direction: column; gap: 8px; max-width: 360px; }
.toast { padding: 11px 14px; border-radius: 12px; background: var(--surface-raised); border: 1px solid var(--cyan); box-shadow: var(--shadow); font-size: 13px; }

.modal-backdrop { position: fixed; inset: 0; background: rgba(3, 8, 20, 0.82); z-index: 40; display: flex; align-items: center; justify-content: center; padding: 16px; }
.modal { width: min(680px, 100%); max-height: 90vh; overflow-y: auto; background: var(--surface); border: 1px solid var(--border-strong); border-radius: 20px; padding: 22px; box-shadow: var(--shadow); }
.alert-banner { margin-bottom: 14px; padding: 12px 14px; border-radius: 12px; background: rgba(82, 216, 237, 0.14); border: 1px solid var(--cyan); display: flex; align-items: center; justify-content: space-between; gap: 12px; }

.footer { margin: 28px 0 10px; text-align: center; color: var(--muted); font-size: 12px; }

@media (max-width: 900px) {
  .two-cards, .hero-stats { grid-template-columns: 1fr 1fr; }
  .grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 600px) {
  .wrap { padding: 14px; }
  .two-cards, .hero-stats, .grid, .grid.two, .grid.three, .form-grid { grid-template-columns: 1fr; }
  .wide { grid-column: auto; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { transition: none !important; scroll-behavior: auto !important; }
}

.quote-orbit {
  margin-top: 16px;
  padding: 18px;
  border-radius: 20px;
  background: var(--surface-soft, rgba(7, 11, 20, 0.78));
  border: 1px solid var(--border);
}
.quote-orbit-head { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; margin-bottom: 12px; }
.quote-ring { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; }
.quote-slot {
  padding: 14px 16px;
  border-radius: 15px;
  background: var(--surface); color: var(--text);
  border: 1px solid var(--border);
  font-size: 14px;
  line-height: 1.5;
  transition: transform 0.25s ease, border-color 0.25s ease, opacity 0.25s ease;
}
.quote-slot.center {
  border-color: var(--cyan);
  background: linear-gradient(165deg, rgba(86, 224, 198, 0.14), rgba(107, 140, 255, 0.14));
  box-shadow: 0 0 0 1px rgba(86, 224, 198, 0.2);
  font-weight: 650;
}
.quote-slot.side { opacity: 0.76; }
.quote-slot .tag { display: inline-block; font-size: 10px; letter-spacing: 0.12em; text-transform: uppercase; color: var(--violet); margin-bottom: 6px; font-weight: 750; }
.filler-grid { display: grid; grid-template-columns: 1.35fr 1fr; gap: 14px; margin-top: 16px; }
.subject-pills { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }
.subject-chip { padding: 6px 10px; border-radius: 999px; font-size: 12px; background: rgba(107, 140, 255, 0.12); border: 1px solid var(--border); }
@media (max-width: 820px) { .quote-ring, .filler-grid { grid-template-columns: 1fr; } }


body.focus-mode .topbar,
body.focus-mode .subnav,
body.focus-mode .footer,
body.focus-mode #studyHistoryWrap,
body.focus-mode #overlapNotice { display: none !important; }
body.focus-mode .wrap { max-width: 820px; }


/* Interactive Homepage Grid (12-column responsive layout) */
#homeBlocksContainer {
  display: grid !important;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 16px;
  align-items: stretch;
}
#homeBlocksContainer > [data-home-block] {
  grid-column: span var(--span, 12);
  min-width: 0;
  width: 100%;
  margin: 0;
  display: flex;
  flex-direction: column;
}
#homeBlocksContainer > [data-home-block].nav-card {
  min-height: 158px;
  justify-content: flex-start;
}
#homeBlocksContainer > [data-home-block]#homeSettingsCardBtn {
  min-height: 120px;
}
.layout-preview-canvas {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 10px;
  padding: 14px;
  border-radius: 14px;
  background: var(--surface-soft);
  border: 1px dashed var(--border-strong);
  margin-bottom: 14px;
}
.layout-preview-tile {
  grid-column: span var(--span, 12);
  padding: 12px;
  border-radius: 12px;
  background: var(--surface);
  border: 1px solid var(--border);
  cursor: grab;
  display: flex;
  flex-direction: column;
  gap: 8px;
  transition: border-color 0.15s ease, opacity 0.15s ease;
}
.layout-preview-tile:active { cursor: grabbing; }
.layout-preview-tile.is-hidden { opacity: 0.45; border-style: dashed; }
.layout-preview-tile.drag-over { border-color: var(--cyan); box-shadow: 0 0 0 2px rgba(82, 216, 237, 0.25); }
.layout-tile-head { display: flex; align-items: center; justify-content: space-between; gap: 6px; flex-wrap: wrap; }
.layout-tile-controls { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.layout-tile-controls select { width: auto; padding: 4px 8px; font-size: 12px; }
.layout-tile-controls input[type="number"] { width: 72px; padding: 4px 7px; font-size: 12px; }
@media (max-width: 900px) {
  #homeBlocksContainer > [data-home-block] { grid-column: span 12 !important; }
  .layout-preview-tile { grid-column: span 12 !important; }
}


body.hud-editing #view-home {
  position: relative;
  outline: 2px dashed var(--cyan);
  outline-offset: 10px;
  border-radius: 24px;
}
body.hud-editing #homeBlocksContainer > [data-home-block] {
  position: relative;
  outline: 2px solid var(--primary);
  cursor: move;
  user-select: none;
}
body.hud-editing #homeBlocksContainer > [data-home-block].hud-selected {
  outline: 3px solid var(--cyan);
  box-shadow: 0 0 0 4px rgba(82, 216, 237, 0.22);
}
.hud-overlay-bar {
  position: sticky;
  top: 12px;
  z-index: 35;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
  padding: 12px 16px;
  margin-bottom: 14px;
  border-radius: 16px;
  background: var(--surface-glass);
  backdrop-filter: blur(14px);
  border: 1px solid var(--cyan);
  box-shadow: var(--shadow);
}
.hud-block-badge {
  position: absolute;
  top: 8px;
  right: 8px;
  z-index: 5;
  padding: 3px 9px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 800;
  background: var(--surface);
  border: 1px solid var(--cyan);
  color: var(--cyan);
  pointer-events: none;
}

</style>
</head>
<body>
<div class="wrap">
  <header class="topbar">
    <div class="brand">
      <div class="logo" aria-hidden="true">BM</div>
      <div>
        <h1 class="brand-title">STUDY TRACKER</h1>
        <p class="brand-sub">2026–27 · Standalone Local Command Centre</p>
      </div>
    </div>
    <div class="status-row">
      <span class="board-badge" aria-label="Board Mode Active"><span class="board-dot"></span>BOARD MODE · ACTIVE</span>
      <span class="pill" id="storageStatus">Empty · upload or add</span>
      <button type="button" class="small ghost" id="btnOpenShortcuts">Shortcuts (Alt+S)</button>
      <button type="button" class="small ghost" id="btnOpenSettings">Settings &amp; Backup</button>
    </div>
  </header>

  <nav class="subnav" id="subnav" aria-label="Section navigation" hidden>
    <div class="row">
      <button type="button" class="small" id="btnGoHome">Home</button>
      <span class="pill cyan" id="activeSectionBadge">SECTION</span>
    </div>
    <div class="subnav-links" id="subnavLinks"></div>
  </nav>

  <div id="examAlertBanner" class="alert-banner" role="status" aria-live="polite" hidden>
    <div>
      <strong id="examAlertTitle">Exam Alert</strong>
      <div class="tiny" id="examAlertSub"></div>
    </div>
    <button type="button" class="small" id="btnDismissAlert">Dismiss</button>
  </div>

  <main id="appMain">
    <!-- HOMEPAGE -->
    <section id="view-home" data-view="home">
            <div id="hudEditorBar" class="hud-overlay-bar" hidden>
        <div class="row" style="gap:8px">
          <span class="pill cyan">HUD EDIT MODE</span>
          <strong id="hudSelectedLabel" class="tiny">Click any block to select</strong>
        </div>
        <div class="row" style="gap:6px">
          <button type="button" class="small ghost" id="hudMoveUp">Move Earlier</button>
          <button type="button" class="small ghost" id="hudMoveDown">Move Later</button>
          <select id="hudSpanSelect" style="width:auto;padding:5px 8px;font-size:12px">
            <option value="3">Width 25% (3/12)</option>
            <option value="4">Width 33% (4/12)</option>
            <option value="6">Width 50% (6/12)</option>
            <option value="7">Width 58% (7/12)</option>
            <option value="5">Width 42% (5/12)</option>
            <option value="8">Width 67% (8/12)</option>
            <option value="12">Width 100% (12/12)</option>
          </select>
          <label class="row" style="margin:0;gap:4px"><span class="tiny">MinH</span><input type="number" id="hudMinHInput" min="0" max="600" step="10" style="width:74px;padding:4px 6px;font-size:12px"></label>
          <button type="button" class="small ghost" id="hudToggleVis">Hide Block</button>
          <button type="button" class="small ghost" id="hudResetAll">Reset</button>
          <button type="button" class="small primary" id="hudDoneBtn">Done Editing</button>
        </div>
      </div>
      <div id="homeBlocksContainer">
        <div class="home-hero" data-home-block="hero" style="--span:12">
          <div class="eyebrow" data-i18n="heroEyebrow">2026–27 Board Examination Preparation</div>
          <h2 data-i18n="heroTitle">Focused study, honest records, zero clutter.</h2>
          <div class="quote-orbit" aria-label="Circular study quotes">
            <div class="quote-orbit-head">
              <span class="eyebrow" style="margin:0" data-i18n="quoteHeading">Circular Quote Carousel</span>
              <div class="row">
                <span class="pill cyan" id="quoteCounter">1 / 500</span>
                <button type="button" class="small ghost" id="btnPrevQuote">Prev</button>
                <button type="button" class="small ghost" id="btnToggleOrbit">Pause orbit</button>
                <button type="button" class="small ghost" id="btnNextQuote">Next</button>
              </div>
            </div>
            <div class="quote-ring" id="quoteRing"></div>
          </div>
        </div>

        <div class="card" data-home-block="stats" style="--span:12">
          <div class="hero-stats" id="homeStats" style="margin-top:0"></div>
        </div>

        <button type="button" class="nav-card" data-home-block="cardStudy" data-route="studyRoom" style="--span:4">
          <span class="idx">01 · STUDY · Alt+1</span>
          <span class="title" data-i18n="cardStudy">STUDY</span>
          <span class="desc" data-i18n="cardStudyDesc">Study Room · Exam Simulator · Sample Paper Records · Error Tracker</span>
        </button>

        <button type="button" class="nav-card" data-home-block="cardLinks" data-route="studyLinks" style="--span:4">
          <span class="idx">02 · STUDY LINKS · Alt+2</span>
          <span class="title" data-i18n="cardLinks">STUDY LINKS</span>
          <span class="desc" data-i18n="cardLinksDesc">Study Website · Sample Paper Tracker · CBSE · NCERT · YouTube Playlists · Special Channels</span>
        </button>

        <button type="button" class="nav-card" data-home-block="cardAnalytics" data-route="overview" style="--span:4">
          <span class="idx">03 · ANALYTICS · Alt+3</span>
          <span class="title" data-i18n="cardAnalytics">ANALYTICS</span>
          <span class="desc" data-i18n="cardAnalyticsDesc">Summary Graphs · Assessments · Board Schedule · Progress Sharing</span>
        </button>

        <div class="card" data-home-block="countdown" style="--span:7">
          <div class="row between" style="margin-bottom:6px">
            <h3 style="margin:0" data-i18n="countdownTitle">Board Countdown Strip</h3>
            <span class="pill good">BOARD MODE</span>
          </div>
          <div id="homeCountdownStrip" class="tiny"></div>
        </div>

        <button type="button" class="card" id="homeSettingsCardBtn" data-home-block="settingsCard" data-route="settings" style="--span:5;text-align:left;justify-content:space-between;cursor:pointer">
          <div class="row between" style="width:100%;margin-bottom:6px">
            <h3 style="margin:0" data-i18n="settingsCardTitle">Settings &amp; Control Centre</h3>
            <span class="pill cyan">OPEN</span>
          </div>
          <div class="tiny" data-i18n="settingsCardDesc">Themes (5) · Shortcuts Editor · 6:00 PM Notification Centre · Language (EN / Hinglish) · Home Layout · Import/Export · Date Sheet</div>
        </button>
      </div>
    </section>

    <!-- STUDY ROOM -->
    <section id="view-studyRoom" data-view="studyRoom" hidden>
      <div class="section-head">
        <h2>Study Room</h2>
        <div class="row">
          <button type="button" class="small" id="btnUploadStudyData">Upload JSON</button>
          <button type="button" class="small" id="btnExtractWebData">Extract from Web URL</button>
          <input type="file" id="studyRoomFileInput" accept="application/json" hidden>
          <button type="button" class="small ghost" id="btnFocusStudy">Focus mode (F)</button>
          <span class="pill" id="studyStatePill">IDLE</span>
        </div>
      </div>
      <div id="overlapNotice" class="notice" hidden></div>
      <div class="grid two">
        <div class="card">
          <h3>Session Setup &amp; Timer</h3>
          <div class="field"><label for="studySubject">Subject</label><select id="studySubject"></select></div>
          <div class="field"><label for="studyTopic">Topic / chapter (optional)</label><input id="studyTopic" type="text" placeholder="e.g. Electricity numericals"></div>
          <div class="field"><label for="studyIntention">Study intention (optional)</label><input id="studyIntention" type="text" placeholder="e.g. Solve 15 competency questions"></div>
          <div class="timer" id="studyTimerDisplay">00:00:00</div>
          <p class="tiny" style="text-align:center;margin:0 0 14px" id="studyTimerMeta">Ready to start.</p>
          <div class="row" style="justify-content:center">
            <button type="button" class="primary" id="btnStartStudy">Start studying</button>
            <button type="button" id="btnPauseStudy" hidden>Pause</button>
            <button type="button" class="success" id="btnResumeStudy" hidden>Resume</button>
            <button type="button" class="danger" id="btnEndStudy" hidden>End session</button>
          </div>
          <div id="studySummaryPanel" class="notice ok" style="margin-top:16px" hidden>
            <strong>Session completed</strong>
            <div id="studySummaryText" class="tiny" style="margin-top:4px"></div>
            <div class="row" style="margin-top:10px">
              <button type="button" class="small primary" id="btnNewStudySession">New study session</button>
            </div>
          </div>
        </div>
        <div class="card">
          <div class="row between" style="margin-bottom:10px">
            <h3 style="margin:0">Session History &amp; Filters</h3>
            <button type="button" class="small primary" id="btnAddManualSession">+ Add Session</button>
          </div>
          <div class="form-grid">
            <div class="field"><label for="filterStudySubject">Subject</label><select id="filterStudySubject"></select></div>
            <div class="field"><label for="filterStudySource">Source</label><select id="filterStudySource"><option value="">All sources</option><option value="study-room">Study Room</option><option value="sample-paper">Sample Paper Practice</option><option value="historical-sample-paper">Historical Sample Paper</option><option value="manual">Manual entry</option></select></div>
            <div class="field"><label for="filterStudyDate">Date</label><input id="filterStudyDate" type="date"></div>
            <div class="field"><label for="filterStudyMinMin">Min duration (min)</label><input id="filterStudyMinMin" type="number" min="0" placeholder="0"></div>
          </div>
          <div class="table-wrap" id="studyHistoryWrap"></div>
        </div>
      </div>
    </section>

    <!-- EXAM SIMULATOR -->
    <section id="view-examSimulator" data-view="examSimulator" hidden>
      <div class="section-head">
        <h2>Exam / Sample Paper Simulator</h2>
        <button type="button" class="small ghost" id="btnFocusExam">Focus mode (F)</button>
        <span class="pill cyan" id="examPhasePill">IDLE</span>
      </div>
      <div class="grid two">
        <div class="card">
          <h3>Exam Setup</h3>
          <div class="form-grid">
            <div class="field"><label for="examSubject">Subject</label><select id="examSubject"></select></div>
            <div class="field"><label for="examName">Sample paper name / reference</label><input id="examName" type="text" placeholder="e.g. CBSE SQP Set 1"></div>
            <div class="field"><label for="examReadMin">Reading duration (minutes)</label><input id="examReadMin" type="number" min="0" value="15"></div>
            <div class="field"><label for="examWriteMin">Writing duration (minutes)</label><input id="examWriteMin" type="number" min="1" value="180"></div>
            <div class="field"><label for="examTotalMin">Custom total time (minutes, optional)</label><input id="examTotalMin" type="number" min="1" placeholder="Auto = read + write"></div>
            <div class="field"><label for="examMaxMarks">Custom maximum marks (optional)</label><input id="examMaxMarks" type="number" min="1" step="0.5" value="80"></div>
            <div class="field wide"><label for="examSource">Paper source (optional)</label><input id="examSource" type="text" placeholder="e.g. NCERT / Sample Book"></div>
          </div>
          <div class="card" style="padding:13px;margin-bottom:12px;background:rgba(7,13,26,0.55)">
            <div class="row between" style="margin-bottom:8px">
              <strong class="tiny" style="color:var(--cyan);text-transform:uppercase;letter-spacing:.08em">PYQ Deleted-Syllabus Time &amp; Marks Scaler</strong>
              <button type="button" class="small" id="btnApplyPyqScale">Apply (round to 5m)</button>
            </div>
            <div class="form-grid">
              <div class="field"><label for="pyqOrigMax">Original max marks</label><input id="pyqOrigMax" type="number" min="1" step="0.5" placeholder="80"></div>
              <div class="field"><label for="pyqDelMarks">Deleted / skipped marks</label><input id="pyqDelMarks" type="number" min="0" step="0.5" placeholder="0"></div>
              <div class="field"><label for="pyqOrigMin">Original duration (min)</label><input id="pyqOrigMin" type="number" min="1" placeholder="180"></div>
              <div class="field"><label for="pyqExcludedNote">Excluded Qs tag</label><input id="pyqExcludedNote" type="text" placeholder="e.g. Q6, Q7, Q19"></div>
            </div>
            <div class="tiny" id="pyqScalePreview">Enter original marks, deleted marks, and original minutes to preview scaled max &amp; 5-min rounded time.</div>
          </div>
          <div class="row" style="margin-bottom:12px">
            <label class="row" style="margin:0"><input type="checkbox" id="examSoundEnabled" checked style="width:auto"> Sound enabled</label>
            <label class="row" style="margin:0">Volume <input type="range" id="examVolume" min="0" max="1" step="0.05" value="0.5" style="width:110px"></label>
            <button type="button" class="small" id="btnTestSound">Test sound</button>
          </div>
          <span class="tiny" id="audioStatusText"></span>
          <div class="row" style="margin-top:12px"><button type="button" class="primary" id="btnStartExam">Start simulator</button></div>
        </div>
        <div class="card">
          <h3>Authoritative Exam Clock</h3>
          <div class="timer" id="examTimerDisplay">00:00:00</div>
          <p class="tiny" style="text-align:center" id="examInstruction">Configure and start when ready.</p>
          <div class="progress" style="margin:12px 0"><span id="examProgressBar" style="width:0%"></span></div>
          <div class="row" style="justify-content:center;margin-top:14px">
            <button type="button" id="btnEndEarly">End early</button>
            <button type="button" class="success" id="btnRecordFull">Record full time</button>
            <button type="button" class="danger" id="btnTerminateExam">Terminate session</button>
          </div>
          <div id="examFinishedPanel" class="notice ok" style="margin-top:14px" hidden></div>
        </div>
      </div>
    </section>

    <!-- SAMPLE PAPERS -->
    <section id="view-samplePapers" data-view="samplePapers" hidden>
      <div class="section-head">
        <h2>Sample Paper Records</h2>
        <div class="row"><button type="button" class="primary" id="btnAddPaper">+ Add paper</button></div>
      </div>
      <div class="grid" id="paperMetrics"></div>
      <div class="card" style="margin-top:14px">
        <div class="form-grid">
          <div class="field"><label for="paperFilterSubject">Subject</label><select id="paperFilterSubject"></select></div>
          <div class="field"><label for="paperFilterGraded">Grading status</label><select id="paperFilterGraded"><option value="">All</option><option value="graded">Graded</option><option value="ungraded">Ungraded</option></select></div>
          <div class="field"><label for="paperFilterCredited">Study credit</label><select id="paperFilterCredited"><option value="">All</option><option value="credited">Credited</option><option value="uncredited">Not credited</option></select></div>
          <div class="field"><label for="paperFilterMinPct">Min percentage</label><input id="paperFilterMinPct" type="number" min="0" max="100" placeholder="Any"></div>
        </div>
        <div class="table-wrap" id="paperTableWrap"></div>
      </div>
    </section>

    <!-- ERROR TRACKER -->
    <section id="view-errors" data-view="errors" hidden>
      <div class="section-head">
        <h2>Error Tracker</h2>
        <div class="row">
          <button type="button" class="small" id="btnManageErrorTypes">Manage Error Types</button>
          <button type="button" class="primary" id="btnAddError">+ Log error</button>
        </div>
      </div>
      <div class="grid" id="errorMetrics"></div>
      <div class="grid two" style="margin-top:14px">
        <div class="card"><h3>Error types</h3><div id="errorTypesList"></div></div>
        <div class="card"><h3>Chapters</h3><div id="errorChaptersList"></div></div>
      </div>
      <div class="card" style="margin-top:14px">
        <div class="form-grid">
          <div class="field"><label for="errFilterSubject">Subject</label><select id="errFilterSubject"></select></div>
          <div class="field"><label for="errFilterStatus">Status</label><select id="errFilterStatus"><option value="">All</option><option value="Open">Open</option><option value="Reviewing">Reviewing</option><option value="Resolved">Resolved</option></select></div>
          <div class="field"><label for="errFilterType">Type</label><input id="errFilterType" type="text" placeholder="Filter by error type"></div>
          <div class="field"><label for="errSearch">Search</label><input id="errSearch" type="text" placeholder="Chapter, description, correction"></div>
        </div>
        <div class="table-wrap" id="errorTableWrap"></div>
      </div>
    </section>

    <!-- STUDY LINKS -->
    <section id="view-studyLinks" data-view="studyLinks" hidden>
      <div class="section-head">
        <h2>Study Links</h2>
        <span class="pill cyan">Add your own links · No assumptions</span>
      </div>
      <div id="studyLinksBucketsWrap"></div>
    </section>

    <!-- ANALYTICS: OVERVIEW -->
    <section id="view-overview" data-view="overview" hidden>
      <div class="section-head">
        <h2>Analytics Overview</h2>
        <div class="row">
          <label for="analyticsRange" class="tiny" style="margin:0">Period</label>
          <select id="analyticsRange" style="width:auto">
            <option value="today">Today</option>
            <option value="7d">Last 7 days</option>
            <option value="30d">Last 30 days</option>
            <option value="all" selected>All time</option>
            <option value="custom">Custom range</option>
          </select>
          <input id="rangeStart" type="date" style="width:auto" hidden>
          <input id="rangeEnd" type="date" style="width:auto" hidden>
        </div>
      </div>
      <div class="grid" id="overviewCards"></div>
      <div class="grid two" style="margin-top:14px">
        <div class="card"><h3>Daily Study Graph (Actual vs. Effective Hours)</h3><div id="dailyChartWrap"></div></div>
        <div class="card"><h3>Subject-Wise Study Graph</h3><div id="subjectChartWrap"></div></div>
      </div>
    </section>

    <!-- ANALYTICS: GRAPHS -->
    <section id="view-graphs" data-view="graphs" hidden>
      <div class="section-head"><h2>Study Graphs &amp; Trends</h2></div>
      <div class="grid two">
        <div class="card"><h3>Daily Trend (Actual Hours)</h3><div id="graphsDailyWrap"></div></div>
        <div class="card"><h3>Sample Paper Percentage Trend</h3><div id="graphsPapersWrap"></div></div>
      </div>
    </section>

    <!-- ANALYTICS: WORD CLOUD -->
    <section id="view-wordCloud" data-view="wordCloud" hidden>
      <div class="section-head"><h2>Subject-Wise Study Word Cloud</h2><span class="tiny">Zero-time subjects remain visible</span></div>
      <div class="card"><div id="wordCloudBox" class="word-cloud"></div><div class="divider"></div><div id="wordCloudBreakdown"></div></div>
    </section>

    <!-- ANALYTICS: ASSESSMENTS -->
    <section id="view-assessments" data-view="assessments" hidden>
      <div class="section-head">
        <h2>Subject-Wise Assessments</h2>
        <button type="button" class="primary" id="btnEditAssessments">Edit PA / Half-Yearly / RT-1</button>
      </div>
      <div id="assessmentCardsWrap"></div>
      <div class="card" style="margin-top:14px"><h3>Subject-Wise Comparison</h3><div class="table-wrap" id="assessmentComparisonWrap"></div></div>
      <div class="card" style="margin-top:14px"><h3>Assessment Analytics</h3><div id="assessmentAnalyticsWrap"></div></div>
    </section>

    <!-- ANALYTICS: BOARD SCHEDULE -->
    <section id="view-boardSchedule" data-view="boardSchedule" hidden>
      <div class="section-head">
        <h2>Board Date Sheet · BOARD MODE</h2>
        <div class="row">
          <button type="button" class="small" id="btnAddBoardSubject">+ Add subject</button>
          <button type="button" class="small ghost" id="btnResetBoardSchedule">Reset to default schedule</button>
        </div>
      </div>
      <div class="notice" style="margin-bottom:12px">Single Board examination schedule. Historical study records remain preserved even if a subject is removed.</div>
      <div class="card" id="boardCountdownCard"></div>
      <div class="card" style="margin-top:14px"><div class="table-wrap" id="boardScheduleTable"></div></div>
    </section>

    <!-- ANALYTICS: PROGRESS SHARING -->
    <section id="view-sharing" data-view="sharing" hidden>
      <div class="section-head"><h2>Progress Sharing</h2><span class="pill">Manual · No AI API</span></div>
      <div class="card">
        <div class="field">
          <label for="shareLinkInput">Preferred AI chat HTTPS URL</label>
          <div class="row">
            <input id="shareLinkInput" type="url" value="https://share.gemini.google/uQwt7s8afN8a">
            <button type="button" class="primary" id="btnSaveShareLink">Save Link</button>
          </div>
          <div class="tiny" id="shareDestDomain" style="margin-top:6px"></div>
        </div>
        <div class="form-grid">
          <div class="field"><label for="sharePeriod">Reporting period</label><select id="sharePeriod"><option value="today">Today</option><option value="7d">Last 7 days</option><option value="30d">Last 30 days</option><option value="all" selected>All time</option></select></div>
          <div class="field"><label for="shareFormat">Format</label><select id="shareFormat"><option value="text" selected>Readable text report</option><option value="json">Structured JSON report</option></select></div>
        </div>
        <div class="row">
          <button type="button" class="primary" id="btnCopyProgress">Copy Progress</button>
          <button type="button" id="btnPreviewProgress">Preview Progress</button>
          <button type="button" id="btnOpenSavedLink">Open Saved Link</button>
        </div>
        <p class="tiny" style="margin-top:10px">You are responsible for reviewing the progress report before sharing it with an external AI service. This is a progress-sharing utility, not an AI integration.</p>
        <div id="shareFeedback" class="notice" style="margin-top:10px" hidden></div>
        <div class="field" style="margin-top:12px"><label for="sharePreview">Report preview</label><textarea id="sharePreview" style="min-height:220px" readonly></textarea></div>
      </div>
    </section>
    <!-- SETTINGS PAGE -->
    <section id="view-settings" data-view="settings" hidden>
      <div class="section-head">
        <h2 data-i18n="settingsPageTitle">Settings &amp; Control Centre</h2>
        <span class="pill cyan" id="settingsBackupAgePill">Last backup: —</span>
      </div>
      <div class="grid two">
        <div class="card">
          <h3>Colour Scheme (5 Distinct Themes)</h3>
          <div class="field">
            <label for="pageSetTheme">Active theme (Alt+Shift+1–5)</label>
            <select id="pageSetTheme"></select>
          </div>
          <div class="field">
            <label for="pageSetLang">Language</label>
            <select id="pageSetLang">
              <option value="en">English</option>
              <option value="hinglish">Hinglish (Casual)</option>
            </select>
          </div>
          <div class="field">
            <label class="row" style="margin:0"><input type="checkbox" id="pageSetSound" style="width:auto"> Exam audio alerts enabled</label>
          </div>
        </div>

        <div class="card">
          <h3>Notification Centre (Daily 6:00 PM Digest)</h3>
          <div class="field">
            <label class="row" style="margin:0"><input type="checkbox" id="pageSetDaily6pm" style="width:auto"> Enable daily 6:00 PM pending summary</label>
          </div>
          <div class="notice" id="pagePendingDigestBox" style="margin-bottom:10px"></div>
          <div class="row">
            <button type="button" class="small primary" id="btnTest6pmNotice">Preview 6:00 PM Notification</button>
          </div>
          <p class="tiny" style="margin-top:8px">Checks local clock while this tab is open and fires once per day at or after 18:00 (6:00 PM).</p>
        </div>

        <div class="card wide">
          <div class="row between" style="margin-bottom:6px">
            <h3 style="margin:0">Homepage Layout Arranger (Full Canvas Preview)</h3>
            <div class="row" style="gap:8px">
              <button type="button" class="small primary" id="btnEditLiveHud">Edit (Show Live Homepage)</button>
              <button type="button" class="small ghost" id="btnResetHomeLayout">Reset layout</button>
            </div>
          </div>
          <p class="tiny" style="margin-top:0">Drag tiles to reorder their location (or use ↑ / ↓), choose each block's width (12-column grid), set an optional min-height (px), or toggle visibility. Every change saves immediately.</p>
          <div id="homeLayoutEditorWrap"></div>
        </div>

        <div class="card">
          <h3>Import / Export &amp; Date Sheet</h3>
          <div class="row" style="margin-bottom:10px">
            <button type="button" class="primary" id="btnPageExport">Export JSON backup</button>
            <button type="button" id="btnPageImport">Import JSON</button>
            <button type="button" id="btnPageWebExtract">Extract from Web URL</button>
            <input type="file" id="pageImportFileInput" accept="application/json" hidden>
          </div>
          <div class="row" style="margin-bottom:10px">
            <button type="button" class="small" id="btnPageGoDateSheet">Edit Board Date Sheet</button>
          </div>
          <div class="divider"></div>
          <div class="notice err" style="margin-bottom:8px"><strong>Clear all data</strong> — Export a backup first.</div>
          <div class="row">
            <input id="pageConfirmDelete" type="text" placeholder="Type DELETE" style="max-width:160px">
            <button type="button" class="danger" id="btnPageWipeAll">Clear all data</button>
          </div>
        </div>
      </div>

      <div class="card" style="margin-top:16px">
        <div class="row between" style="margin-bottom:10px">
          <h3 style="margin:0">Keyboard Shortcuts Editor</h3>
          <button type="button" class="small ghost" id="btnResetShortcuts">Reset defaults</button>
        </div>
        <p class="tiny">Edit key combos (e.g. <code>Alt+H</code>, <code>Shift+S</code>, <code>Alt+Shift+E</code>). Changes apply immediately.</p>
        <div class="table-wrap" id="shortcutsEditorWrap"></div>
      </div>
    </section>

  </main>

  <footer class="footer">STUDY TRACKER · 2026–27 | BOARD MODE · Local browser storage only. Export backups before clearing site data.</footer>
</div>

<div class="toast-wrap" id="toastWrap" aria-live="polite"></div>

<div class="modal-backdrop" id="modalBackdrop" hidden>
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle" id="modalBox"></div>
</div>

<script>
(() => {
  "use strict";

  const APP_VERSION = "2.8.0-board-v13";
  const STORAGE_KEY = "studyTracker_board_2627_v2";
  const DEFAULT_SHARE_LINK = "https://share.gemini.google/uQwt7s8afN8a";
  const ASSESSMENT_NAMES = ["Periodic Assessment", "Half-Yearly", "RT-1"];

  const ERROR_TYPES = [
    "Conceptual error",
    "Silly mistake",
    "Calculation error",
    "Sign / unit error",
    "Question misinterpretation",
    "Skipped keyword / condition",
    "Memory / recall error",
    "Formula / law mix-up",
    "Diagram / labeling error",
    "Incomplete steps",
    "Time management",
    "Reading / OMR error",
    "Other"
  ];

  const DEFAULT_BOARD_SCHEDULE = [
    { name: "Mathematics Standard", date: "2027-02-17", max: 80, duration: 180 },
    { name: "Science", date: "2027-02-22", max: 80, duration: 180 },
    { name: "Artificial Intelligence", date: "2027-02-24", max: 50, duration: 120 },
    { name: "English Language and Literature", date: "2027-02-26", max: 80, duration: 180 },
    { name: "Hindi", date: "2027-03-03", max: 80, duration: 180 },
    { name: "Social Science", date: "2027-03-08", max: 80, duration: 180 },
    { name: "Elements of Book Keeping and Accountancy", date: "2027-03-09", max: 70, duration: 180 }
  ];

  const QUOTES = [
    'Consistency creates results.',
    'Make today count.',
    'Small progress is still progress.',
    'Discipline turns plans into results.',
    'Focus on the next step.',
    'A focused hour compounds.',
    'Measure the effort, refine the method.',
    'Clarity beats speed under exam pressure.',
    'Every reviewed error protects marks.',
    'Calm execution wins three-hour papers.',
    'Start with one honest block.',
    'Accuracy is built before exam day.',
    'Keep actual and effective time separate.',
    'Revise what you tend to skip.',
    'Short distractions cost long revisions.',
    'One completed paper teaches more than passive reading.',
    'Protect your attention window.',
    'Structure removes last-minute panic.',
    'Questions reveal what notes hide.',
    'Steady pacing finishes every section.',
    'Turn weak chapters into checklists.',
    'Confidence follows preparation.',
    'Honest logs build reliable habits.',
    'Finish the concept, then test recall.',
    'Board readiness is earned daily.',
    'Show up even when the chapter feels heavy.',
    'Quiet repetition builds unshakeable recall.',
    'Do the hardest problem while your mind is fresh.',
    'Completion beats perfection in revision cycles.',
    'An unfinished plan is just a wish; execute one task.',
    'Your future score is negotiating with your current hour.',
    'Treat every mock paper like a rehearsal, not a verdict.',
    'Read the question twice before touching the pen.',
    'Units, signs, and diagrams are free marks—never donate them.',
    'Active recall hurts slightly; passive rereading lies.',
    'One cleared doubt removes three future mistakes.',
    'Keep the desk clean so the mind can stay sharp.',
    'Momentum is built by lowering the friction to start.',
    'Stop negotiating with the clock; finish the block.',
    'A calm second pass catches what rushed eyes miss.',
    'Depth in core chapters beats skimming everything.',
    'Write full steps; examiners grade evidence, not telepathy.',
    "Compare today's accuracy with yesterday's, not someone else's.",
    'Re-solving a missed question locks the repair in.',
    'Energy management matters as much as timetable hours.',
    'Sleep consolidates the formulas you studied today.',
    'Turn vague guilt into a specific 30-minute target.',
    'Every NCERT line is a potential assertion-reason trap.',
    'Practice under constraints before exam day enforces them.',
    'You do not need ten resources; you need one mastered.',
    'Respect the reading window—it buys you accuracy.',
    'Time spent diagnosing errors is never wasted time.',
    'Keep your notes short enough to revise in 40 minutes.',
    'Precision in definitions earns effortless half-marks.',
    "Don't wait for motivation; initiate the timer.",
    'A 90-minute distraction-free block outperforms three fragmented hours.',
    'Check every calculation on the margin before moving on.',
    'Confidence is earned proof, not positive thinking.',
    'Switch subjects intentionally to prevent mental fatigue.',
    'Label every graph, axis, and case without shortcuts.',
    'When stuck for two minutes, mark it and keep moving.',
    "Review yesterday's formulas before opening today's exercises.",
    'Breathe, anchor to the first step, and let logic take over.',
    'Board exams reward clarity, structure, and restraint.',
    'Make the second attempt cleaner than the first.',
    "Your notes should answer 'why', not just 'what'.",
    'Avoid cramming new trivia in the final hour.',
    'A single verified derivation beats five copied solutions.',
    'Stay curious about exceptions—they are favorite test items.',
    "Ending a session on time preserves tomorrow's appetite.",
    'Treat every silly mistake as a systems bug to patch.',
    'Keep a dedicated log of traps so you stop falling for them.',
    'Speed is a byproduct of pattern recognition.',
    'Underline keywords in case-based passages immediately.',
    'Consistency is boring right up until results day.',
    'Do not confuse familiarity with mastery.',
    'Test yourself closed-book before celebrating a chapter.',
    'Every solved exemplar problem sharpens your ceiling.',
    'Check domains, conditions, and edge cases automatically.',
    'Your pace in the last 20 minutes decides your buffer.',
    'Small daily edits keep your whole syllabus alive.',
    'Focus on controllable inputs: method, timing, review.',
    'Let evidence from your own papers guide your next block.',
    'A disciplined morning sets the tone for the whole day.',
    'Never skip the worked examples in standard textbooks.',
    'Write legibly enough that a tired examiner can follow.',
    'Replace panic with a numbered sequence of actions.',
    'One honest review session prevents repeating a week of errors.',
    'Master the fundamentals; variations are just costumes.',
    'Stay firm on your revision schedule during peak weeks.',
    "Don't let one tough topic hijack the entire afternoon.",
    'Record the truth; improvement starts at baseline.',
    'Every minute of focused practice is compound interest.',
    'Keep your standards high and your excuses short.',
    'Finish the sentence, verify the logic, move forward.',
    'A sharp pencil and a clear mind beat frantic guessing.',
    'Build stamina gradually across full-length papers.',
    'Turn every weak subtopic into a targeted drill.',
    'Your calm is an advantage in the examination hall.',
    'Commit to the block in front of you.',
    'Pace the first hour so the third hour stays sharp. (Math check #1.)',
    'For Science: Close the book and reconstruct the proof from scratch — remember to verify steps.',
    "[Accuracy] Re-read the 'not', 'except', and 'incorrect' qualifiers before moving to the next block.",
    'Block 4 rule: A bad mock is diagnostic data, not identity.',
    'Quiet focus is stronger than loud intensity. (Hindi check #1.)',
    'For Social Science: Leave a ten-minute buffer for final verification — remember to verify steps.',
    '[Recall] Speak the core mechanism aloud to expose fuzzy spots before moving to the next block.',
    'Block 8 rule: Verify decimal placement before writing the final box.',
    "Reset after a missed question; don't carry it forward. (Science check #1.)",
    'For AI: Let preparation do the talking when the bell rings — remember to re-read prompts.',
    '[Pacing] Do not spend twenty minutes protecting a three-mark question before moving to the next block.',
    'Block 12 rule: Spaced retrieval turns fragile memory into reflex.',
    'Substitute a quick sanity value into your answer. (Social Science check #1.)',
    'For Accountancy: Recover lost marks by fixing the rule, not blaming luck — remember to re-read prompts.',
    "[Mindset] You don't need to know everything to score high—master the core before moving to the next block.",
    'Block 16 rule: Steady rhythm beats sprints followed by exhaustion.',
    'Flash your summary sheet before opening practice sets. (AI check #1.)',
    'For English: Match your final unit to what the question asked — remember to audit errors.',
    '[Recovery] One off-day does not erase weeks of preparation before moving to the next block.',
    'Block 1 rule: Stay grounded in the problem on your desk right now.',
    'Track time per section, not just total clock time. (Accountancy check #1.)',
    'For Math: Reconstruct exceptions before re-reading the chapter — remember to time your sets.',
    '[Accuracy] Check sign flips during transposition every single time before moving to the next block.',
    'Block 5 rule: Diagnose the exact step where your chain broke.',
    'Comparison steals focus; execution restores it. (English check #1.)',
    'For Hindi: Protect your finishing speed by practicing timed sets — remember to time your sets.',
    '[Recall] Test definitions without looking at bolded terms before moving to the next block.',
    'Block 9 rule: Keep intermediate rounding until the final line.',
    'Return to skipped chapters with fresh eyes and a timer. (Math check #2.)',
    'For Science: Choose clarity over noise in the final stretch — remember to revise core rules.',
    '[Pacing] A measured start prevents frantic last-page handwriting before moving to the next block.',
    'Block 13 rule: Draw the diagram first; let the explanation follow.',
    'Confirm boundary conditions before concluding a proof. (Hindi check #2.)',
    'For Social Science: Turn frustration into a specific line in your error log — remember to revise core rules.',
    '[Mindset] Trust the reps you put in when no one watched before moving to the next block.',
    'Block 17 rule: Check your watch at natural checkpoints, not every minute.',
    'Link new formulas back to the physical law behind them. (Science check #2.)',
    'For AI: Read both statements in assertion-reason items independently — remember to check units.',
    '[Recovery] Bounce back by completing one clean, modest drill before moving to the next block.',
    'Block 2 rule: Keep your breathing steady through unfamiliar phrasing.',
    'Keep long answers structured so time never runs away. (Social Science check #2.)',
    "For Accountancy: If you can't explain it simply, revisit the foundation — remember to check units.",
    "[Accuracy] Don't let a clean setup hide a sloppy arithmetic step before moving to the next block.",
    'Block 6 rule: Every comeback starts with opening the notebook again.',
    'Effort without reflection stalls; reflection without effort dreams. (AI check #2.)',
    'For English: Early momentum should never turn into carelessness — remember to summarize aloud.',
    '[Recall] Active recall is the shortest bridge to exam confidence before moving to the next block.',
    'Block 10 rule: Accuracy is a habit built on every two-mark question.',
    'Treat setbacks as tuition paid early. (Accountancy check #2.)',
    'For Math: Own your schedule like a craftsman, not a spectator — remember to drill weak spots.',
    '[Pacing] Pace the first hour so the third hour stays sharp before moving to the next block.',
    'Block 14 rule: Close the book and reconstruct the proof from scratch.',
    "Re-read the 'not', 'except', and 'incorrect' qualifiers. (English check #2.)",
    'For Hindi: A bad mock is diagnostic data, not identity — remember to drill weak spots.',
    '[Mindset] Quiet focus is stronger than loud intensity before moving to the next block.',
    'Block 18 rule: Leave a ten-minute buffer for final verification.',
    'Speak the core mechanism aloud to expose fuzzy spots. (Math check #3.)',
    'For Science: Verify decimal placement before writing the final box — remember to verify steps.',
    "[Recovery] Reset after a missed question; don't carry it forward before moving to the next block.",
    'Block 3 rule: Let preparation do the talking when the bell rings.',
    'Do not spend twenty minutes protecting a three-mark question. (Hindi check #3.)',
    'For Social Science: Spaced retrieval turns fragile memory into reflex — remember to verify steps.',
    '[Accuracy] Substitute a quick sanity value into your answer before moving to the next block.',
    'Block 7 rule: Recover lost marks by fixing the rule, not blaming luck.',
    "You don't need to know everything to score high—master the core. (Science check #3.)",
    'For AI: Steady rhythm beats sprints followed by exhaustion — remember to re-read prompts.',
    '[Recall] Flash your summary sheet before opening practice sets before moving to the next block.',
    'Block 11 rule: Match your final unit to what the question asked.',
    'One off-day does not erase weeks of preparation. (Social Science check #3.)',
    'For Accountancy: Stay grounded in the problem on your desk right now — remember to re-read prompts.',
    '[Pacing] Track time per section, not just total clock time before moving to the next block.',
    'Block 15 rule: Reconstruct exceptions before re-reading the chapter.',
    'Check sign flips during transposition every single time. (AI check #3.)',
    'For English: Diagnose the exact step where your chain broke — remember to audit errors.',
    '[Mindset] Comparison steals focus; execution restores it before moving to the next block.',
    'Block 19 rule: Protect your finishing speed by practicing timed sets.',
    'Test definitions without looking at bolded terms. (Accountancy check #3.)',
    'For Math: Keep intermediate rounding until the final line — remember to time your sets.',
    '[Recovery] Return to skipped chapters with fresh eyes and a timer before moving to the next block.',
    'Block 4 rule: Choose clarity over noise in the final stretch.',
    'A measured start prevents frantic last-page handwriting. (English check #3.)',
    'For Hindi: Draw the diagram first; let the explanation follow — remember to time your sets.',
    '[Accuracy] Confirm boundary conditions before concluding a proof before moving to the next block.',
    'Block 8 rule: Turn frustration into a specific line in your error log.',
    'Trust the reps you put in when no one watched. (Math check #4.)',
    'For Science: Check your watch at natural checkpoints, not every minute — remember to revise core rules.',
    '[Recall] Link new formulas back to the physical law behind them before moving to the next block.',
    'Block 12 rule: Read both statements in assertion-reason items independently.',
    'Bounce back by completing one clean, modest drill. (Hindi check #4.)',
    'For Social Science: Keep your breathing steady through unfamiliar phrasing — remember to revise core rules.',
    '[Pacing] Keep long answers structured so time never runs away before moving to the next block.',
    "Block 16 rule: If you can't explain it simply, revisit the foundation.",
    "Don't let a clean setup hide a sloppy arithmetic step. (Science check #4.)",
    'For AI: Every comeback starts with opening the notebook again — remember to check units.',
    '[Mindset] Effort without reflection stalls; reflection without effort dreams before moving to the next block.',
    'Block 1 rule: Early momentum should never turn into carelessness.',
    'Active recall is the shortest bridge to exam confidence. (Social Science check #4.)',
    'For Accountancy: Accuracy is a habit built on every two-mark question — remember to check units.',
    '[Recovery] Treat setbacks as tuition paid early before moving to the next block.',
    'Block 5 rule: Own your schedule like a craftsman, not a spectator.',
    'Pace the first hour so the third hour stays sharp. (AI check #4.)',
    'For English: Close the book and reconstruct the proof from scratch — remember to summarize aloud.',
    'Block 9 rule: A bad mock is diagnostic data, not identity.',
    'Quiet focus is stronger than loud intensity. (Accountancy check #4.)',
    'For Math: Leave a ten-minute buffer for final verification — remember to drill weak spots.',
    'Block 13 rule: Verify decimal placement before writing the final box.',
    "Reset after a missed question; don't carry it forward. (English check #4.)",
    'For Hindi: Let preparation do the talking when the bell rings — remember to drill weak spots.',
    'Block 17 rule: Spaced retrieval turns fragile memory into reflex.',
    'Substitute a quick sanity value into your answer. (Math check #5.)',
    'For Science: Recover lost marks by fixing the rule, not blaming luck — remember to verify steps.',
    'Block 2 rule: Steady rhythm beats sprints followed by exhaustion.',
    'Flash your summary sheet before opening practice sets. (Hindi check #5.)',
    'For Social Science: Match your final unit to what the question asked — remember to verify steps.',
    'Block 6 rule: Stay grounded in the problem on your desk right now.',
    'Track time per section, not just total clock time. (Science check #5.)',
    'For AI: Reconstruct exceptions before re-reading the chapter — remember to re-read prompts.',
    'Block 10 rule: Diagnose the exact step where your chain broke.',
    'Comparison steals focus; execution restores it. (Social Science check #5.)',
    'For Accountancy: Protect your finishing speed by practicing timed sets — remember to re-read prompts.',
    'Block 14 rule: Keep intermediate rounding until the final line.',
    'Return to skipped chapters with fresh eyes and a timer. (AI check #5.)',
    'For English: Choose clarity over noise in the final stretch — remember to audit errors.',
    'Block 18 rule: Draw the diagram first; let the explanation follow.',
    'Confirm boundary conditions before concluding a proof. (Accountancy check #5.)',
    'For Math: Turn frustration into a specific line in your error log — remember to time your sets.',
    'Block 3 rule: Check your watch at natural checkpoints, not every minute.',
    'Link new formulas back to the physical law behind them. (English check #5.)',
    'For Hindi: Read both statements in assertion-reason items independently — remember to time your sets.',
    'Block 7 rule: Keep your breathing steady through unfamiliar phrasing.',
    'Keep long answers structured so time never runs away. (Math check #6.)',
    "For Science: If you can't explain it simply, revisit the foundation — remember to revise core rules.",
    'Block 11 rule: Every comeback starts with opening the notebook again.',
    'Effort without reflection stalls; reflection without effort dreams. (Hindi check #6.)',
    'For Social Science: Early momentum should never turn into carelessness — remember to revise core rules.',
    'Block 15 rule: Accuracy is a habit built on every two-mark question.',
    'Treat setbacks as tuition paid early. (Science check #6.)',
    'For AI: Own your schedule like a craftsman, not a spectator — remember to check units.',
    'Block 19 rule: Close the book and reconstruct the proof from scratch.',
    "Re-read the 'not', 'except', and 'incorrect' qualifiers. (Social Science check #6.)",
    'For Accountancy: A bad mock is diagnostic data, not identity — remember to check units.',
    'Block 4 rule: Leave a ten-minute buffer for final verification.',
    'Speak the core mechanism aloud to expose fuzzy spots. (AI check #6.)',
    'For English: Verify decimal placement before writing the final box — remember to summarize aloud.',
    'Block 8 rule: Let preparation do the talking when the bell rings.',
    'Do not spend twenty minutes protecting a three-mark question. (Accountancy check #6.)',
    'For Math: Spaced retrieval turns fragile memory into reflex — remember to drill weak spots.',
    'Block 12 rule: Recover lost marks by fixing the rule, not blaming luck.',
    "You don't need to know everything to score high—master the core. (English check #6.)",
    'For Hindi: Steady rhythm beats sprints followed by exhaustion — remember to drill weak spots.',
    'Block 16 rule: Match your final unit to what the question asked.',
    'One off-day does not erase weeks of preparation. (Math check #7.)',
    'For Science: Stay grounded in the problem on your desk right now — remember to verify steps.',
    'Block 1 rule: Reconstruct exceptions before re-reading the chapter.',
    'Check sign flips during transposition every single time. (Hindi check #7.)',
    'For Social Science: Diagnose the exact step where your chain broke — remember to verify steps.',
    'Block 5 rule: Protect your finishing speed by practicing timed sets.',
    'Test definitions without looking at bolded terms. (Science check #7.)',
    'For AI: Keep intermediate rounding until the final line — remember to re-read prompts.',
    'Block 9 rule: Choose clarity over noise in the final stretch.',
    'A measured start prevents frantic last-page handwriting. (Social Science check #7.)',
    'For Accountancy: Draw the diagram first; let the explanation follow — remember to re-read prompts.',
    'Block 13 rule: Turn frustration into a specific line in your error log.',
    'Trust the reps you put in when no one watched. (AI check #7.)',
    'For English: Check your watch at natural checkpoints, not every minute — remember to audit errors.',
    'Block 17 rule: Read both statements in assertion-reason items independently.',
    'Bounce back by completing one clean, modest drill. (Accountancy check #7.)',
    'For Math: Keep your breathing steady through unfamiliar phrasing — remember to time your sets.',
    "Block 2 rule: If you can't explain it simply, revisit the foundation.",
    "Don't let a clean setup hide a sloppy arithmetic step. (English check #7.)",
    'For Hindi: Every comeback starts with opening the notebook again — remember to time your sets.',
    'Block 6 rule: Early momentum should never turn into carelessness.',
    'Active recall is the shortest bridge to exam confidence. (Math check #8.)',
    'For Science: Accuracy is a habit built on every two-mark question — remember to revise core rules.',
    'Block 10 rule: Own your schedule like a craftsman, not a spectator.',
    'Pace the first hour so the third hour stays sharp. (Hindi check #8.)',
    'For Social Science: Close the book and reconstruct the proof from scratch — remember to revise core rules.',
    'Block 14 rule: A bad mock is diagnostic data, not identity.',
    'Quiet focus is stronger than loud intensity. (Science check #8.)',
    'For AI: Leave a ten-minute buffer for final verification — remember to check units.',
    'Block 18 rule: Verify decimal placement before writing the final box.',
    "Reset after a missed question; don't carry it forward. (Social Science check #8.)",
    'For Accountancy: Let preparation do the talking when the bell rings — remember to check units.',
    'Block 3 rule: Spaced retrieval turns fragile memory into reflex.',
    'Substitute a quick sanity value into your answer. (AI check #8.)',
    'For English: Recover lost marks by fixing the rule, not blaming luck — remember to summarize aloud.',
    'Block 7 rule: Steady rhythm beats sprints followed by exhaustion.',
    'Flash your summary sheet before opening practice sets. (Accountancy check #8.)',
    'For Math: Match your final unit to what the question asked — remember to drill weak spots.',
    'Block 11 rule: Stay grounded in the problem on your desk right now.',
    'Track time per section, not just total clock time. (English check #8.)',
    'For Hindi: Reconstruct exceptions before re-reading the chapter — remember to drill weak spots.',
    'Block 15 rule: Diagnose the exact step where your chain broke.',
    'Comparison steals focus; execution restores it. (Math check #9.)',
    'For Science: Protect your finishing speed by practicing timed sets — remember to verify steps.',
    'Block 19 rule: Keep intermediate rounding until the final line.',
    'Return to skipped chapters with fresh eyes and a timer. (Hindi check #9.)',
    'For Social Science: Choose clarity over noise in the final stretch — remember to verify steps.',
    'Block 4 rule: Draw the diagram first; let the explanation follow.',
    'Confirm boundary conditions before concluding a proof. (Science check #9.)',
    'For AI: Turn frustration into a specific line in your error log — remember to re-read prompts.',
    'Block 8 rule: Check your watch at natural checkpoints, not every minute.',
    'Link new formulas back to the physical law behind them. (Social Science check #9.)',
    'For Accountancy: Read both statements in assertion-reason items independently — remember to re-read prompts.',
    'Block 12 rule: Keep your breathing steady through unfamiliar phrasing.',
    'Keep long answers structured so time never runs away. (AI check #9.)',
    "For English: If you can't explain it simply, revisit the foundation — remember to audit errors.",
    'Block 16 rule: Every comeback starts with opening the notebook again.',
    'Effort without reflection stalls; reflection without effort dreams. (Accountancy check #9.)',
    'For Math: Early momentum should never turn into carelessness — remember to time your sets.',
    'Block 1 rule: Accuracy is a habit built on every two-mark question.',
    'Treat setbacks as tuition paid early. (English check #9.)',
    'For Hindi: Own your schedule like a craftsman, not a spectator — remember to time your sets.',
    'Block 5 rule: Close the book and reconstruct the proof from scratch.',
    "Re-read the 'not', 'except', and 'incorrect' qualifiers. (Math check #10.)",
    'For Science: A bad mock is diagnostic data, not identity — remember to revise core rules.',
    'Block 9 rule: Leave a ten-minute buffer for final verification.',
    'Speak the core mechanism aloud to expose fuzzy spots. (Hindi check #10.)',
    'For Social Science: Verify decimal placement before writing the final box — remember to revise core rules.',
    'Block 13 rule: Let preparation do the talking when the bell rings.',
    'Do not spend twenty minutes protecting a three-mark question. (Science check #10.)',
    'For AI: Spaced retrieval turns fragile memory into reflex — remember to check units.',
    'Block 17 rule: Recover lost marks by fixing the rule, not blaming luck.',
    "You don't need to know everything to score high—master the core. (Social Science check #10.)",
    'For Accountancy: Steady rhythm beats sprints followed by exhaustion — remember to check units.',
    'Block 2 rule: Match your final unit to what the question asked.',
    'One off-day does not erase weeks of preparation. (AI check #10.)',
    'For English: Stay grounded in the problem on your desk right now — remember to summarize aloud.',
    'Block 6 rule: Reconstruct exceptions before re-reading the chapter.',
    'Check sign flips during transposition every single time. (Accountancy check #10.)',
    'For Math: Diagnose the exact step where your chain broke — remember to drill weak spots.',
    'Block 10 rule: Protect your finishing speed by practicing timed sets.',
    'Test definitions without looking at bolded terms. (English check #10.)',
    'For Hindi: Keep intermediate rounding until the final line — remember to drill weak spots.',
    'Block 14 rule: Choose clarity over noise in the final stretch.',
    'A measured start prevents frantic last-page handwriting. (Math check #11.)',
    'For Science: Draw the diagram first; let the explanation follow — remember to verify steps.',
    'Block 18 rule: Turn frustration into a specific line in your error log.',
    'Trust the reps you put in when no one watched. (Hindi check #11.)',
    'For Social Science: Check your watch at natural checkpoints, not every minute — remember to verify steps.',
    'Block 3 rule: Read both statements in assertion-reason items independently.',
    'Bounce back by completing one clean, modest drill. (Science check #11.)',
    'For AI: Keep your breathing steady through unfamiliar phrasing — remember to re-read prompts.',
    "Block 7 rule: If you can't explain it simply, revisit the foundation.",
    "Don't let a clean setup hide a sloppy arithmetic step. (Social Science check #11.)",
    'For Accountancy: Every comeback starts with opening the notebook again — remember to re-read prompts.',
    'Block 11 rule: Early momentum should never turn into carelessness.',
    'Active recall is the shortest bridge to exam confidence. (AI check #11.)',
    'For English: Accuracy is a habit built on every two-mark question — remember to audit errors.',
    'Block 15 rule: Own your schedule like a craftsman, not a spectator.',
    'Pace the first hour so the third hour stays sharp. (Accountancy check #11.)',
    'For Math: Close the book and reconstruct the proof from scratch — remember to time your sets.',
    'Block 19 rule: A bad mock is diagnostic data, not identity.',
    'Quiet focus is stronger than loud intensity. (English check #11.)',
    'For Hindi: Leave a ten-minute buffer for final verification — remember to time your sets.',
    'Block 4 rule: Verify decimal placement before writing the final box.',
    "Reset after a missed question; don't carry it forward. (Math check #12.)",
    'For Science: Let preparation do the talking when the bell rings — remember to revise core rules.',
    'Block 8 rule: Spaced retrieval turns fragile memory into reflex.',
    'Substitute a quick sanity value into your answer. (Hindi check #12.)',
    'For Social Science: Recover lost marks by fixing the rule, not blaming luck — remember to revise core rules.',
    'Block 12 rule: Steady rhythm beats sprints followed by exhaustion.',
    'Flash your summary sheet before opening practice sets. (Science check #12.)',
    'For AI: Match your final unit to what the question asked — remember to check units.',
    'Block 16 rule: Stay grounded in the problem on your desk right now.',
    'Track time per section, not just total clock time. (Social Science check #12.)',
    'For Accountancy: Reconstruct exceptions before re-reading the chapter — remember to check units.',
    'Block 1 rule: Diagnose the exact step where your chain broke.',
    'Comparison steals focus; execution restores it. (AI check #12.)',
    'For English: Protect your finishing speed by practicing timed sets — remember to summarize aloud.',
    'Block 5 rule: Keep intermediate rounding until the final line.',
    'Return to skipped chapters with fresh eyes and a timer. (Accountancy check #12.)',
    'For Math: Choose clarity over noise in the final stretch — remember to drill weak spots.',
    'Block 9 rule: Draw the diagram first; let the explanation follow.',
    'Confirm boundary conditions before concluding a proof. (English check #12.)',
    'For Hindi: Turn frustration into a specific line in your error log — remember to drill weak spots.',
    'Block 13 rule: Check your watch at natural checkpoints, not every minute.',
    'Link new formulas back to the physical law behind them. (Math check #13.)',
    'For Science: Read both statements in assertion-reason items independently — remember to verify steps.',
    'Block 17 rule: Keep your breathing steady through unfamiliar phrasing.',
    'Keep long answers structured so time never runs away. (Hindi check #13.)',
    "For Social Science: If you can't explain it simply, revisit the foundation — remember to verify steps.",
    'Block 2 rule: Every comeback starts with opening the notebook again.',
    'Effort without reflection stalls; reflection without effort dreams. (Science check #13.)',
    'For AI: Early momentum should never turn into carelessness — remember to re-read prompts.',
    'Block 6 rule: Accuracy is a habit built on every two-mark question.',
    'Treat setbacks as tuition paid early. (Social Science check #13.)',
    'For Accountancy: Own your schedule like a craftsman, not a spectator — remember to re-read prompts.',
    'Block 10 rule: Close the book and reconstruct the proof from scratch.',
    "Re-read the 'not', 'except', and 'incorrect' qualifiers. (AI check #13.)",
    'For English: A bad mock is diagnostic data, not identity — remember to audit errors.',
    'Block 14 rule: Leave a ten-minute buffer for final verification.',
    'Speak the core mechanism aloud to expose fuzzy spots. (Accountancy check #13.)',
    'For Math: Verify decimal placement before writing the final box — remember to time your sets.',
    'Block 18 rule: Let preparation do the talking when the bell rings.',
    'Do not spend twenty minutes protecting a three-mark question. (English check #13.)',
    'For Hindi: Spaced retrieval turns fragile memory into reflex — remember to time your sets.',
    'Block 3 rule: Recover lost marks by fixing the rule, not blaming luck.',
    "You don't need to know everything to score high—master the core. (Math check #14.)",
    'For Science: Steady rhythm beats sprints followed by exhaustion — remember to revise core rules.',
    'Block 7 rule: Match your final unit to what the question asked.',
    'One off-day does not erase weeks of preparation. (Hindi check #14.)',
    'For Social Science: Stay grounded in the problem on your desk right now — remember to revise core rules.',
    'Block 11 rule: Reconstruct exceptions before re-reading the chapter.',
    'Check sign flips during transposition every single time. (Science check #14.)',
    'For AI: Diagnose the exact step where your chain broke — remember to check units.',
    'Block 15 rule: Protect your finishing speed by practicing timed sets.',
    'Test definitions without looking at bolded terms. (Social Science check #14.)',
    'For Accountancy: Keep intermediate rounding until the final line — remember to check units.',
    'Block 19 rule: Choose clarity over noise in the final stretch.',
    'A measured start prevents frantic last-page handwriting. (AI check #14.)',
    'For English: Draw the diagram first; let the explanation follow — remember to summarize aloud.',
    'Block 4 rule: Turn frustration into a specific line in your error log.',
    'Trust the reps you put in when no one watched. (Accountancy check #14.)',
    'For Math: Check your watch at natural checkpoints, not every minute — remember to drill weak spots.',
    'Block 8 rule: Read both statements in assertion-reason items independently.',
    'Bounce back by completing one clean, modest drill. (English check #14.)',
    'For Hindi: Keep your breathing steady through unfamiliar phrasing — remember to drill weak spots.',
    "Block 12 rule: If you can't explain it simply, revisit the foundation.",
    "Don't let a clean setup hide a sloppy arithmetic step. (Math check #15.)",
    'For Science: Every comeback starts with opening the notebook again — remember to verify steps.',
    'Block 16 rule: Early momentum should never turn into carelessness.',
    'Active recall is the shortest bridge to exam confidence. (Hindi check #15.)',
    'For Social Science: Accuracy is a habit built on every two-mark question — remember to verify steps.',
    'Block 1 rule: Own your schedule like a craftsman, not a spectator.',
    'Pace the first hour so the third hour stays sharp. (Science check #15.)',
    'For AI: Close the book and reconstruct the proof from scratch — remember to re-read prompts.',
    'Block 5 rule: A bad mock is diagnostic data, not identity.',
    'Quiet focus is stronger than loud intensity. (Social Science check #15.)',
    'For Accountancy: Leave a ten-minute buffer for final verification — remember to re-read prompts.',
    'Block 9 rule: Verify decimal placement before writing the final box.',
    "Reset after a missed question; don't carry it forward. (AI check #15.)",
    'For English: Let preparation do the talking when the bell rings — remember to audit errors.',
    'Block 13 rule: Spaced retrieval turns fragile memory into reflex.',
    'Substitute a quick sanity value into your answer. (Accountancy check #15.)',
    'For Math: Recover lost marks by fixing the rule, not blaming luck — remember to time your sets.',
    'Block 17 rule: Steady rhythm beats sprints followed by exhaustion.',
    'Flash your summary sheet before opening practice sets. (English check #15.)',
    'For Hindi: Match your final unit to what the question asked — remember to time your sets.',
    'Block 2 rule: Stay grounded in the problem on your desk right now.',
    'Track time per section, not just total clock time. (Math check #16.)',
    'For Science: Reconstruct exceptions before re-reading the chapter — remember to revise core rules.',
    'Block 6 rule: Diagnose the exact step where your chain broke.',
    'Comparison steals focus; execution restores it. (Hindi check #16.)',
    'For Social Science: Protect your finishing speed by practicing timed sets — remember to revise core rules.',
    'Block 10 rule: Keep intermediate rounding until the final line.',
    'Return to skipped chapters with fresh eyes and a timer. (Science check #16.)',
    'For AI: Choose clarity over noise in the final stretch — remember to check units.',
    'Block 14 rule: Draw the diagram first; let the explanation follow.',
    'Confirm boundary conditions before concluding a proof. (Social Science check #16.)',
    'For Accountancy: Turn frustration into a specific line in your error log — remember to check units.',
    'Block 18 rule: Check your watch at natural checkpoints, not every minute.',
    'Link new formulas back to the physical law behind them. (AI check #16.)',
    'For English: Read both statements in assertion-reason items independently — remember to summarize aloud.',
    'Block 3 rule: Keep your breathing steady through unfamiliar phrasing.',
    'Keep long answers structured so time never runs away. (Accountancy check #16.)',
    "For Math: If you can't explain it simply, revisit the foundation — remember to drill weak spots.",
    'Block 7 rule: Every comeback starts with opening the notebook again.',
    'Effort without reflection stalls; reflection without effort dreams. (English check #16.)',
    'For Hindi: Early momentum should never turn into carelessness — remember to drill weak spots.',
    'Block 11 rule: Accuracy is a habit built on every two-mark question.',
    'Treat setbacks as tuition paid early. (Math check #17.)',
    'For Science: Own your schedule like a craftsman, not a spectator — remember to verify steps.',
    'Block 15 rule: Close the book and reconstruct the proof from scratch.',
    "Re-read the 'not', 'except', and 'incorrect' qualifiers. (Hindi check #17.)",
    'For Social Science: A bad mock is diagnostic data, not identity — remember to verify steps.',
    'Block 19 rule: Leave a ten-minute buffer for final verification.',
    'Speak the core mechanism aloud to expose fuzzy spots. (Science check #17.)',
    'For AI: Verify decimal placement before writing the final box — remember to re-read prompts.',
    'Block 4 rule: Let preparation do the talking when the bell rings.',
    'Do not spend twenty minutes protecting a three-mark question. (Social Science check #17.)',
    'For Accountancy: Spaced retrieval turns fragile memory into reflex — remember to re-read prompts.',
    'Block 8 rule: Recover lost marks by fixing the rule, not blaming luck.',
    "You don't need to know everything to score high—master the core. (AI check #17.)",
    'For English: Steady rhythm beats sprints followed by exhaustion — remember to audit errors.',
    'Block 12 rule: Match your final unit to what the question asked.',
    'One off-day does not erase weeks of preparation. (Accountancy check #17.)',
    'For Math: Stay grounded in the problem on your desk right now — remember to time your sets.',
    'Block 16 rule: Reconstruct exceptions before re-reading the chapter.',
    'Check sign flips during transposition every single time. (English check #17.)',
    'For Hindi: Diagnose the exact step where your chain broke — remember to time your sets.',
    'Block 1 rule: Protect your finishing speed by practicing timed sets.',
    'Test definitions without looking at bolded terms. (Math check #18.)',
    'For Science: Keep intermediate rounding until the final line — remember to revise core rules.',
    'Block 5 rule: Choose clarity over noise in the final stretch.',
    'A measured start prevents frantic last-page handwriting. (Hindi check #18.)',
    'For Social Science: Draw the diagram first; let the explanation follow — remember to revise core rules.',
    'Block 9 rule: Turn frustration into a specific line in your error log.',
    'Trust the reps you put in when no one watched. (Science check #18.)',
    'For AI: Check your watch at natural checkpoints, not every minute — remember to check units.',
    'Block 13 rule: Read both statements in assertion-reason items independently.',
    'Bounce back by completing one clean, modest drill. (Social Science check #18.)',
    'For Accountancy: Keep your breathing steady through unfamiliar phrasing — remember to check units.',
    "Block 17 rule: If you can't explain it simply, revisit the foundation.",
    "Don't let a clean setup hide a sloppy arithmetic step. (AI check #18.)",
    'For English: Every comeback starts with opening the notebook again — remember to summarize aloud.',
    'Block 2 rule: Early momentum should never turn into carelessness.',
    'Active recall is the shortest bridge to exam confidence. (Accountancy check #18.)',
    'For Math: Accuracy is a habit built on every two-mark question — remember to drill weak spots.',
    'Block 6 rule: Own your schedule like a craftsman, not a spectator.'
  ];

  const ROUTES = {
    home: null,
    studyRoom: "study",
    examSimulator: "study",
    samplePapers: "study",
    errors: "study",
    studyLinks: "links",
    overview: "analytics",
    graphs: "analytics",
    wordCloud: "analytics",
    assessments: "analytics",
    boardSchedule: "analytics",
    sharing: "analytics",
    settings: "settings"
  };

  const SECTION_SUBNAV = {
    study: [
      { route: "studyRoom", label: "Study Room" },
      { route: "examSimulator", label: "Exam Simulator" },
      { route: "samplePapers", label: "Sample Paper Records" },
      { route: "errors", label: "Error Tracker" }
    ],
    settings: [
      { route: "settings", label: "Settings Centre" }
    ],
    links: [
      { route: "studyLinks", label: "Study Links" }
    ],
    analytics: [
      { route: "overview", label: "Overview" },
      { route: "graphs", label: "Study Graphs" },
      { route: "wordCloud", label: "Subject Word Cloud" },
      { route: "assessments", label: "Assessments" },
      { route: "boardSchedule", label: "Board Date Sheet" },
      { route: "sharing", label: "Progress Sharing" }
    ]
  };

  function uid() {
    if (typeof crypto !== "undefined" && typeof crypto.randomUUID === "function") return crypto.randomUUID();
    return "id-" + Date.now().toString(36) + "-" + Math.random().toString(36).slice(2, 10);
  }

  function escapeHTML(v) {
    return String(v ?? "")
      .replaceAll("&", "&amp;")
      .replaceAll("<", "&lt;")
      .replaceAll(">", "&gt;")
      .replaceAll('"', "&quot;")
      .replaceAll("'", "&#039;");
  }

  function localDateFromISO(iso) {
    const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(iso || "").trim());
    if (!m) return null;
    return new Date(Number(m[1]), Number(m[2]) - 1, Number(m[3]));
  }

  function todayISO() {
    const d = new Date();
    return [d.getFullYear(), String(d.getMonth() + 1).padStart(2, "0"), String(d.getDate()).padStart(2, "0")].join("-");
  }

  function toDateTimeLocalValue(ms) {
    const d = new Date(Number(ms) || Date.now());
    const pad = n => String(n).padStart(2, "0");
    return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T${pad(d.getHours())}:${pad(d.getMinutes())}`;
  }

  function daysUntilISO(iso) {
    const target = localDateFromISO(iso);
    if (!target) return null;
    const now = new Date();
    const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
    return Math.round((target.getTime() - today.getTime()) / 86400000);
  }

  function fmtHMS(sec) {
    const s = Math.max(0, Math.floor(Number(sec) || 0));
    const h = Math.floor(s / 3600);
    const m = Math.floor((s % 3600) / 60);
    const rem = s % 60;
    return [h, m, rem].map(n => String(n).padStart(2, "0")).join(":");
  }

  function fmtHours(sec) {
    return ((Number(sec) || 0) / 3600).toFixed(1) + " h";
  }

  function validateHTTPS(value) {
    try {
      const url = new URL(String(value || "").trim());
      if (url.protocol !== "https:") return null;
      return url.href;
    } catch {
      return null;
    }
  }

  function emptyStore() {
    return {
      schemaVersion: 2,
      studySessions: [],
      papers: [],
      errors: [],
      customErrorTypes: [],
      studyLinks: {
        studyWebsite: [],
        samplePaperTracker: [],
        cbse: [],
        ncert: [],
        ytPlaylists: {},
        specialChannels: []
      },
      assessments: [],
      dateSheets: { board: DEFAULT_BOARD_SCHEDULE.map(s => ({ ...s })) },
      examHistory: [],
      activeStudy: null,
      activeExam: null,
      settings: {
        shareLink: DEFAULT_SHARE_LINK,
        soundEnabled: true,
        soundVolume: 0.5,
        quoteIndex: 0,
        theme: "oled",
        language: "en",
        daily6pmEnabled: true,
        last6pmDate: null,
        lastExportAt: null,
        last24hDigestAt: null,
        homeLayout: [
          { id: "hero", label: "Hero & Circular Quote Carousel", visible: true, span: 12, minHeight: 0 },
          { id: "stats", label: "Quick Stats Bar (4 Metrics)", visible: true, span: 12, minHeight: 0 },
          { id: "cardStudy", label: "01 · STUDY Card", visible: true, span: 4, minHeight: 158 },
          { id: "cardLinks", label: "02 · STUDY LINKS Card", visible: true, span: 4, minHeight: 158 },
          { id: "cardAnalytics", label: "03 · ANALYTICS Card", visible: true, span: 4, minHeight: 158 },
          { id: "countdown", label: "Board Countdown Strip", visible: true, span: 7, minHeight: 0 },
          { id: "settingsCard", label: "Settings & Control Centre Card", visible: true, span: 5, minHeight: 0 }
        ],
        shortcuts: {
          home: "Alt+H",
          studyRoom: "Alt+1",
          studyLinks: "Alt+2",
          analytics: "Alt+3",
          shortcuts: "Alt+S",
          toggleStudy: "Shift+S",
          pauseStudy: "Shift+P",
          endPaperEarly: "Shift+E",
          recordFullTime: "Shift+R",
          exportBackup: "Alt+Shift+E"
        }
      },
      migrations: {}
    };
  }

  function normalizeStore(raw) {
    const base = emptyStore();
    const src = raw && typeof raw === "object" ? raw : {};
    const out = { ...base, ...src, schemaVersion: 2 };
    delete out.goals;
    out.studySessions = Array.isArray(src.studySessions) ? src.studySessions.map(s => ({
      ...s,
      id: s.id || uid(),
      source: s.source || (s.examId ? "sample-paper" : s.paperId ? "historical-sample-paper" : "study-room"),
      actualSeconds: Math.max(0, Number(s.actualSeconds) || 0),
      effectiveSeconds: Math.max(0, Number(s.effectiveSeconds ?? ((Number(s.actualSeconds) || 0) * ((Number(s.focus ?? 100)) / 100)))),
      focus: s.focus === undefined || s.focus === null ? 100 : Number(s.focus)
    })) : [];
    out.papers = Array.isArray(src.papers) ? src.papers.map(p => ({ ...p, id: p.id || uid() })) : [];
    out.errors = Array.isArray(src.errors) ? src.errors.map(e => ({ ...e, id: e.id || uid(), status: e.status || "Open" })) : [];
    out.assessments = Array.isArray(src.assessments) ? src.assessments.map(a => ({ ...a })) : [];
    out.examHistory = Array.isArray(src.examHistory) ? src.examHistory.map(h => ({ ...h })) : [];
    const boardList = Array.isArray(src.dateSheets?.board) && src.dateSheets.board.length
      ? src.dateSheets.board
      : (Array.isArray(src.subjects) && src.subjects.length ? src.subjects : base.dateSheets.board);
    out.dateSheets = {
      board: boardList.map(s => ({
        name: String(s.name), date: String(s.date || ""),
        max: Math.max(1, Number(s.max) || 80), duration: Math.max(1, Number(s.duration) || 180)
      }))
    };
    const rawLinks = src.studyLinks && typeof src.studyLinks === "object" ? src.studyLinks : {};
    out.studyLinks = {
      studyWebsite: Array.isArray(rawLinks.studyWebsite) ? rawLinks.studyWebsite : (Array.isArray(rawLinks.pw) ? rawLinks.pw : []),
      samplePaperTracker: Array.isArray(rawLinks.samplePaperTracker) ? rawLinks.samplePaperTracker : [],
      cbse: Array.isArray(rawLinks.cbse) ? rawLinks.cbse : [],
      ncert: Array.isArray(rawLinks.ncert) ? rawLinks.ncert : [],
      ytPlaylists: rawLinks.ytPlaylists && typeof rawLinks.ytPlaylists === "object" ? rawLinks.ytPlaylists : {},
      specialChannels: Array.isArray(rawLinks.specialChannels) ? rawLinks.specialChannels : []
    };
    out.customErrorTypes = Array.isArray(src.customErrorTypes)
      ? [...new Set(src.customErrorTypes.map(t => String(t || "").trim()).filter(Boolean))]
      : [];
    out.settings = { ...base.settings, ...(src.settings || {}) };
    if (!validateHTTPS(out.settings.shareLink)) out.settings.shareLink = DEFAULT_SHARE_LINK;
    out.migrations = { ...(src.migrations || {}) };
    out.activeStudy = null;
    out.activeExam = null;
    return out;
  }

  const THEMES = {
    oled: {
      label: "1 · OLED Night (Pure Black)",
      font: 'system-ui, -apple-system, "Segoe UI", Roboto, sans-serif',
      vars: {
        "--bg": "#000000", "--surface": "#0a0a0a", "--surface-raised": "#141414",
        "--surface-glass": "rgba(10, 10, 10, 0.94)", "--surface-soft": "rgba(255, 255, 255, 0.05)",
        "--border": "rgba(255, 255, 255, 0.18)", "--border-strong": "rgba(16, 185, 129, 0.72)",
        "--text": "#ffffff", "--muted": "#c2c2c2", "--input-bg": "#0f0f0f",
        "--primary": "#10b981", "--primary-text": "#03150e", "--cyan": "#34d399", "--violet": "#6ee7b7",
        "--success": "#10b981", "--warning": "#fbbf24", "--danger": "#fb7185",
        "--bg-grad": "none", "--hero-bg": "linear-gradient(135deg, rgba(16, 185, 129, 0.14), rgba(10, 10, 10, 0.98))"
      }
    },
    parchment: {
      label: "2 · Warm Parchment (Light)",
      font: 'Georgia, "Times New Roman", serif',
      vars: {
        "--bg": "#f5efe0", "--surface": "#fcf8ee", "--surface-raised": "#ebe0c7",
        "--surface-glass": "rgba(252, 248, 238, 0.94)", "--surface-soft": "rgba(120, 82, 42, 0.08)",
        "--border": "rgba(92, 64, 34, 0.25)", "--border-strong": "rgba(180, 83, 9, 0.6)",
        "--text": "#1f160d", "--muted": "#5c4934", "--input-bg": "#fffdf7",
        "--primary": "#b45309", "--primary-text": "#ffffff", "--cyan": "#9a3412", "--violet": "#7c2d12",
        "--success": "#15803d", "--warning": "#b45309", "--danger": "#b91c1c",
        "--bg-grad": "radial-gradient(900px 420px at 10% -5%, rgba(217, 119, 6, 0.12), transparent 60%)",
        "--hero-bg": "linear-gradient(135deg, rgba(217, 119, 6, 0.14), rgba(252, 248, 238, 0.98))"
      }
    },
    forest: {
      label: "3 · Forest Pine (Rich Green)",
      font: 'system-ui, -apple-system, "Segoe UI", Roboto, sans-serif',
      vars: {
        "--bg": "#062116", "--surface": "#0d3524", "--surface-raised": "#144933",
        "--surface-glass": "rgba(13, 53, 36, 0.92)", "--surface-soft": "rgba(232, 212, 168, 0.08)",
        "--border": "rgba(134, 239, 172, 0.26)", "--border-strong": "rgba(74, 222, 128, 0.68)",
        "--text": "#f0fdf4", "--muted": "#bbf7d0", "--input-bg": "#08291b",
        "--primary": "#22c55e", "--primary-text": "#052e16", "--cyan": "#86efac", "--violet": "#e9d5a1",
        "--success": "#4ade80", "--warning": "#fde047", "--danger": "#fb7185",
        "--bg-grad": "radial-gradient(900px 500px at 15% -5%, rgba(34, 197, 94, 0.28), transparent 60%), radial-gradient(750px 420px at 90% 10%, rgba(16, 185, 129, 0.22), transparent 60%)",
        "--hero-bg": "linear-gradient(135deg, rgba(34, 197, 94, 0.28), rgba(13, 53, 36, 0.96))"
      }
    },
    terminal: {
      label: "4 · Retro Terminal (Cyber)",
      font: 'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace',
      vars: {
        "--bg": "#030704", "--surface": "#07140b", "--surface-raised": "#0c2113",
        "--surface-glass": "rgba(5, 16, 9, 0.94)", "--surface-soft": "rgba(0, 255, 136, 0.06)",
        "--border": "rgba(34, 197, 94, 0.36)", "--border-strong": "rgba(0, 255, 136, 0.85)",
        "--text": "#e2ffea", "--muted": "#72f5b4", "--input-bg": "#040d07",
        "--primary": "#00ff88", "--primary-text": "#02140a", "--cyan": "#00f0ff", "--violet": "#ff6eff",
        "--success": "#00ff88", "--warning": "#ffe600", "--danger": "#ff4d79",
        "--bg-grad": "linear-gradient(180deg, rgba(0, 255, 136, 0.06) 0%, transparent 45%)",
        "--hero-bg": "linear-gradient(135deg, rgba(0, 255, 136, 0.14), rgba(7, 20, 11, 0.98))"
      }
    },
    studio: {
      label: "5 · Studio White (Light)",
      font: 'system-ui, -apple-system, "Segoe UI", Roboto, sans-serif',
      vars: {
        "--bg": "#eef2f8", "--surface": "#ffffff", "--surface-raised": "#e2e8f2",
        "--surface-glass": "rgba(255, 255, 255, 0.95)", "--border": "rgba(15, 23, 42, 0.15)",
        "--border-strong": "rgba(37, 99, 235, 0.6)", "--text": "#0f172a", "--muted": "#334155",
        "--input-bg": "#f8fafc",
        "--primary": "#2563eb", "--primary-text": "#ffffff", "--cyan": "#0369a1", "--violet": "#6d28d9",
        "--success": "#047857", "--warning": "#b45309", "--danger": "#b91c1c",
        "--bg-grad": "radial-gradient(850px 420px at 80% -10%, rgba(37, 99, 235, 0.1), transparent 60%)",
        "--hero-bg": "linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(255, 255, 255, 0.98))"
      }
    }
  };

  function applyTheme(themeKey) {
    const key = Object.prototype.hasOwnProperty.call(THEMES, themeKey) ? themeKey : "oled";
    state.data.settings.theme = key;
    const root = document.documentElement;
    Object.entries(THEMES[key].vars).forEach(([k, v]) => root.style.setProperty(k, v));
    root.style.setProperty("--app-font", THEMES[key].font || 'system-ui, sans-serif');
  }

  const state = { route: "home", data: emptyStore(), timerHandle: null, orbitHandle: null, orbitPaused: false, audioCtx: null, activeNotice: null, hudEditing: false, hudSelectedId: "hero" };

  function toast(msg) {
    const wrap = document.getElementById("toastWrap");
    const el = document.createElement("div");
    el.className = "toast";
    el.textContent = msg;
    wrap.appendChild(el);
    setTimeout(() => el.remove(), 3400);
  }

  function updateStorageBadge() {
    const count = state.data.studySessions.length + state.data.papers.length + state.data.errors.length;
    document.getElementById("storageStatus").textContent = count > 0 ? `${count} records stored` : "Empty · upload or add";
  }

  function saveStorage(notifyError = true) {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state.data));
      updateStorageBadge();
      return true;
    } catch {
      document.getElementById("storageStatus").textContent = "Storage error";
      if (notifyError) toast("Could not save to localStorage. Export a backup.");
      return false;
    }
  }

  function initData() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const parsed = JSON.parse(raw);
        if (parsed && typeof parsed === "object") { state.data = normalizeStore(parsed); updateStorageBadge(); return; }
      }
    } catch {}
    state.data = emptyStore();
    updateStorageBadge();
  }

  function exportBackupJSON() {
    const payload = { schemaVersion: 2, mode: "BOARD_MODE", appVersion: APP_VERSION, exportedAt: new Date().toISOString(), ...state.data };
    const blob = new Blob([JSON.stringify(payload, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url; a.download = `study-tracker-backup-${todayISO()}.json`; a.click(); URL.revokeObjectURL(url);
    state.data.settings.lastExportAt = Date.now();
    saveStorage(false);
    toast("Backup exported.");
  }

  function mergeRecords(targetArr, incomingArr, keyFn) {
    const seen = new Set(targetArr.map(keyFn).filter(Boolean));
    let added = 0;
    for (const item of incomingArr || []) {
      const k = keyFn(item);
      if (k && seen.has(k)) continue;
      if (k) seen.add(k);
      targetArr.push(item); added++;
    }
    return added;
  }

  function openImportPayloadModal(parsed, sourceLabel) {
    if (!parsed || typeof parsed !== "object" || (!Array.isArray(parsed.studySessions) && !Array.isArray(parsed.papers) && !Array.isArray(parsed.errors))) {
      openModal("Incompatible JSON", `<div class="notice err">Expected tracker JSON arrays. No data was modified.</div><div class="row" style="margin-top:14px"><button type="button" class="primary" id="mClose">Close</button></div>`);
      return;
    }
    openModal(`Import from ${sourceLabel}`, `
      <p class="tiny">Source: ${escapeHTML(sourceLabel)} · Exported: ${escapeHTML(parsed.exportedAt || "Not specified")}</p>
      <p>Sessions: <strong>${(parsed.studySessions || []).length}</strong> · Papers: <strong>${(parsed.papers || []).length}</strong> · Errors: <strong>${(parsed.errors || []).length}</strong> · Assessments: <strong>${(parsed.assessments || []).length}</strong></p>
      <div class="row" style="margin-top:14px">
        <button type="button" class="primary" id="btnMergeImport">Merge (deduplicated)</button>
        <button type="button" class="danger" id="btnReplaceImport">Replace current data</button>
        <button type="button" id="mClose">Cancel</button>
      </div>
    `);
    document.getElementById("btnMergeImport").onclick = () => {
      const norm = normalizeStore(parsed);
      const addedS = mergeRecords(state.data.studySessions, norm.studySessions, x => x.examId ? "exam:" + x.examId : x.paperId ? "paper:" + x.paperId : x.id);
      const addedP = mergeRecords(state.data.papers, norm.papers, x => x.id);
      const addedE = mergeRecords(state.data.errors, norm.errors, x => x.id);
      if (Array.isArray(norm.assessments) && norm.assessments.length && !state.data.assessments.length) state.data.assessments = norm.assessments;
      saveStorage(); closeModal(); renderAll(); toast(`Merged: +${addedS} sessions, +${addedP} papers, +${addedE} errors.`);
    };
    document.getElementById("btnReplaceImport").onclick = () => {
      state.data = normalizeStore(parsed); saveStorage(); closeModal(); renderAll(); toast("Current data replaced.");
    };
  }

  function handleFileImport(file) {
    const reader = new FileReader();
    reader.onload = () => {
      try { openImportPayloadModal(JSON.parse(String(reader.result || "")), file.name || "JSON File"); }
      catch { openModal("Invalid JSON", `<div class="notice err">Malformed JSON file.</div><div class="row" style="margin-top:14px"><button type="button" class="primary" id="mClose">Close</button></div>`); }
    };
    reader.readAsText(file);
  }

  function openWebExtractModal() {
    openModal("Extract Study Data from Web URL", `
      <p class="tiny">Enter an HTTPS URL serving tracker JSON. If blocked by CORS, download the file and use <strong>Upload JSON</strong>.</p>
      <div class="field"><label for="webExtractUrl">HTTPS URL</label><input id="webExtractUrl" type="url" placeholder="https://example.com/backup.json"></div>
      <div id="webExtractStatus" class="tiny" style="margin-bottom:10px"></div>
      <div class="row"><button type="button" class="primary" id="btnFetchWebJson">Fetch &amp; Preview</button><button type="button" id="mClose">Cancel</button></div>
    `);
    document.getElementById("btnFetchWebJson").onclick = async () => {
      const url = validateHTTPS(document.getElementById("webExtractUrl").value);
      const st = document.getElementById("webExtractStatus");
      if (!url) { st.textContent = "Enter a valid HTTPS URL."; return; }
      st.textContent = "Fetching...";
      try {
        const res = await fetch(url);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json = await res.json();
        closeModal(); openImportPayloadModal(json, new URL(url).hostname);
      } catch (err) { st.textContent = `Could not extract JSON (${err.message}).`; }
    };
  }

  function openModal(title, bodyHtml) {
    const box = document.getElementById("modalBox");
    box.innerHTML = `<div class="row between" style="margin-bottom:10px"><h2 id="modalTitle" style="margin:0">${escapeHTML(title)}</h2><button type="button" class="small ghost" id="mCloseTop" aria-label="Close">✕</button></div>${bodyHtml}`;
    document.getElementById("modalBackdrop").hidden = false;
    document.getElementById("mCloseTop").onclick = closeModal;
    const mClose = document.getElementById("mClose");
    if (mClose) mClose.onclick = closeModal;
  }

  function closeModal() { document.getElementById("modalBackdrop").hidden = true; document.getElementById("modalBox").innerHTML = ""; }

  function navigate(routeName) {
    const target = Object.prototype.hasOwnProperty.call(ROUTES, routeName) ? routeName : "home";
    state.route = target;
    const section = ROUTES[target];
    document.querySelectorAll("[data-view]").forEach(v => { v.hidden = v.dataset.view !== target; });
    const nav = document.getElementById("subnav");
    if (!section) { nav.hidden = true; }
    else {
      nav.hidden = false;
      document.getElementById("activeSectionBadge").textContent = section.toUpperCase();
      const links = SECTION_SUBNAV[section] || [];
      document.getElementById("subnavLinks").innerHTML = links.map(l => `<button type="button" class="small ${l.route === target ? "active" : "ghost"}" data-route="${escapeHTML(l.route)}">${escapeHTML(l.label)}</button>`).join("");
      document.querySelectorAll("#subnavLinks [data-route]").forEach(btn => { btn.onclick = () => navigate(btn.dataset.route); });
    }
    renderCurrentView();
    window.scrollTo({ top: 0, behavior: "auto" });
  }

  function boardSubjects() { return state.data.dateSheets.board || []; }

  function populateSubjectSelects() {
    const subs = boardSubjects();
    const opts = subs.map(s => `<option value="${escapeHTML(s.name)}">${escapeHTML(s.name)}</option>`).join("");
    ["studySubject", "examSubject"].forEach(id => {
      const el = document.getElementById(id); if (!el) return;
      const prev = el.value; el.innerHTML = opts;
      if (subs.some(s => s.name === prev)) el.value = prev;
    });
    ["filterStudySubject", "paperFilterSubject", "errFilterSubject"].forEach(id => {
      const el = document.getElementById(id); if (!el) return;
      const prev = el.value; el.innerHTML = `<option value="">All subjects</option>` + opts;
      if (subs.some(s => s.name === prev)) el.value = prev;
    });
  }

  function getActiveStudySeconds(s, now = Date.now()) {
    if (!s) return 0;
    const base = Math.max(0, Number(s.activeSeconds) || 0);
    if (s.state === "running" && s.segmentStartedAt) return base + Math.max(0, (now - Number(s.segmentStartedAt)) / 1000);
    return base;
  }

  function checkTimerOverlap(forType) {
    const notice = document.getElementById("overlapNotice");
    if (forType === "study" && state.data.activeExam) {
      notice.hidden = false;
      notice.innerHTML = `Exam Simulator is active (${escapeHTML(state.data.activeExam.name)}). <button type="button" class="small" id="btnJumpExam">Go to Exam Simulator</button>`;
      document.getElementById("btnJumpExam").onclick = () => navigate("examSimulator");
      return true;
    }
    if (forType === "exam" && state.data.activeStudy) { toast("Study Room timer is active."); return true; }
    notice.hidden = true; return false;
  }

  function startStudySession() {
    if (state.data.activeStudy || checkTimerOverlap("study")) return;
    const now = Date.now();
    state.data.activeStudy = { id: uid(), subject: document.getElementById("studySubject").value, topic: document.getElementById("studyTopic").value.trim(), intention: document.getElementById("studyIntention").value.trim(), startedAt: now, segmentStartedAt: now, activeSeconds: 0, pausedAt: null, state: "running" };
    document.getElementById("studySummaryPanel").hidden = true;
    saveStorage(); renderStudyRoom(); toast("Study session started.");
  }

  function pauseStudySession() {
    const s = state.data.activeStudy; if (!s || s.state !== "running") return;
    const now = Date.now(); s.activeSeconds = getActiveStudySeconds(s, now); s.segmentStartedAt = null; s.pausedAt = now; s.state = "paused";
    saveStorage(); renderStudyRoom(); toast("Study session paused.");
  }

  function resumeStudySession() {
    const s = state.data.activeStudy; if (!s || s.state !== "paused") return;
    s.segmentStartedAt = Date.now(); s.pausedAt = null; s.state = "running";
    saveStorage(); renderStudyRoom(); toast("Study session resumed.");
  }

  function promptEndStudySession() {
    const s = state.data.activeStudy; if (!s) return;
    const actualSec = Math.floor(getActiveStudySeconds(s));
    openModal("End Study Session", `
      <p>Subject: <strong>${escapeHTML(s.subject)}</strong> · Actual active time: <strong>${fmtHMS(actualSec)}</strong></p>
      <div class="field"><label for="endFocusInput">Focus percentage (optional, 0–100)</label><input id="endFocusInput" type="number" min="0" max="100" value="90"></div>
      <div class="field"><label for="endOutcomeInput">Outcome / note (optional)</label><textarea id="endOutcomeInput"></textarea></div>
      <p class="tiny" id="endEffectivePreview"></p>
      <div class="row" style="margin-top:12px">
        <button type="button" class="primary" id="btnConfirmEndStudy">Save completed session</button>
        <button type="button" class="danger" id="btnTerminateStudy">Terminate session</button>
        <button type="button" id="mClose">Cancel</button>
      </div>
    `);
    const focusEl = document.getElementById("endFocusInput"), previewEl = document.getElementById("endEffectivePreview");
    const updatePrev = () => { const f = Number(focusEl.value); previewEl.textContent = (Number.isFinite(f) && f >= 0 && f <= 100) ? `Actual: ${fmtHMS(actualSec)} · Effective (${f}%): ${fmtHMS(actualSec * f / 100)}` : "Enter 0–100."; };
    focusEl.oninput = updatePrev; updatePrev();
    document.getElementById("btnTerminateStudy").onclick = () => {
      state.data.activeStudy = null;
      if (!saveStorage()) return;
      closeModal();
      renderStudyRoom();
      document.getElementById("studySummaryPanel").hidden = true;
      toast("Study session terminated without saving.");
    };
    document.getElementById("btnConfirmEndStudy").onclick = () => {
      const rawFocus = focusEl.value.trim(); const focus = rawFocus === "" ? 100 : Number(rawFocus);
      if (!Number.isFinite(focus) || focus < 0 || focus > 100) { toast("Focus must be 0–100."); return; }
      if (!state.data.studySessions.some(x => x.id === s.id)) {
        state.data.studySessions.push({ id: s.id, subject: s.subject, topic: s.topic || "", intention: s.intention || "", start: s.startedAt, end: Date.now(), actualSeconds: actualSec, focus, effectiveSeconds: actualSec * (focus / 100), outcome: document.getElementById("endOutcomeInput").value.trim(), source: "study-room" });
      }
      state.data.activeStudy = null; if (!saveStorage()) return; closeModal(); renderStudyRoom();
      const panel = document.getElementById("studySummaryPanel"); panel.hidden = false;
      document.getElementById("studySummaryText").textContent = `${s.subject} · Actual ${fmtHMS(actualSec)} · Effective ${fmtHMS(actualSec * (focus / 100))} (${focus}% focus)`;
      toast("Study session saved.");
    };
  }

  function openStudySessionModal(existing = null) {
    const subs = boardSubjects(), isEdit = Boolean(existing);
    const defaultStart = existing?.start || (Date.now() - 3600000);
    const defaultMins = existing ? ((existing.actualSeconds || 0) / 60).toFixed(1) : "60";
    const defaultFocus = existing?.focus ?? 100;
    openModal(isEdit ? "Edit Study Session" : "Add Study Session", `
      <div class="form-grid">
        <div class="field"><label for="ssmSub">Subject</label><select id="ssmSub">${subs.map(s => `<option value="${escapeHTML(s.name)}" ${existing?.subject === s.name ? "selected" : ""}>${escapeHTML(s.name)}</option>`).join("")}</select></div>
        <div class="field"><label for="ssmSrc">Source</label><select id="ssmSrc">${["study-room", "sample-paper", "historical-sample-paper", "manual"].map(src => `<option value="${src}" ${(existing?.source || "manual") === src ? "selected" : ""}>${src}</option>`).join("")}</select></div>
        <div class="field wide"><label for="ssmTopic">Topic / chapter (optional)</label><input id="ssmTopic" type="text" value="${escapeHTML(existing?.topic || "")}"></div>
        <div class="field"><label for="ssmStart">Start date &amp; time</label><input id="ssmStart" type="datetime-local" value="${toDateTimeLocalValue(defaultStart)}"></div>
        <div class="field"><label for="ssmMins">Duration (minutes)</label><input id="ssmMins" type="number" min="0" step="0.5" value="${defaultMins}"></div>
        <div class="field"><label for="ssmFocus">Focus % (0–100)</label><input id="ssmFocus" type="number" min="0" max="100" value="${defaultFocus}"></div>
        <div class="field"><label for="ssmOutcome">Outcome / notes (optional)</label><input id="ssmOutcome" type="text" value="${escapeHTML(existing?.outcome || "")}"></div>
      </div>
      <div class="tiny" id="ssmPreview" style="margin-bottom:10px"></div>
      <div class="row"><button type="button" class="primary" id="btnSaveStudySession">${isEdit ? "Save changes" : "Add session"}</button><button type="button" id="mClose">Cancel</button></div>
    `);
    const updatePrev = () => { const mins = Number(document.getElementById("ssmMins").value) || 0, focus = Number(document.getElementById("ssmFocus").value), sec = Math.max(0, Math.round(mins * 60)); document.getElementById("ssmPreview").textContent = `Actual: ${fmtHMS(sec)} · Effective: ${fmtHMS(Number.isFinite(focus) ? sec * (focus / 100) : 0)}`; };
    document.getElementById("ssmMins").oninput = updatePrev; document.getElementById("ssmFocus").oninput = updatePrev; updatePrev();
    document.getElementById("btnSaveStudySession").onclick = () => {
      const startMs = new Date(document.getElementById("ssmStart").value).getTime(), mins = Number(document.getElementById("ssmMins").value), focus = Number(document.getElementById("ssmFocus").value);
      if (!Number.isFinite(startMs) || !Number.isFinite(mins) || mins < 0 || !Number.isFinite(focus) || focus < 0 || focus > 100) { toast("Check inputs."); return; }
      const actualSec = Math.round(mins * 60);
      const record = { ...(existing || {}), id: existing?.id || uid(), subject: document.getElementById("ssmSub").value, source: document.getElementById("ssmSrc").value, topic: document.getElementById("ssmTopic").value.trim(), start: startMs, end: startMs + actualSec * 1000, actualSeconds: actualSec, focus, effectiveSeconds: actualSec * (focus / 100), outcome: document.getElementById("ssmOutcome").value.trim() };
      if (isEdit) state.data.studySessions = state.data.studySessions.map(x => x.id === existing.id ? record : x); else state.data.studySessions.push(record);
      saveStorage(); closeModal(); renderStudyRoom(); toast(isEdit ? "Session updated." : "Session added.");
    };
  }

  function ensureAudio() {
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return null;
      if (!state.audioCtx) state.audioCtx = new Ctx();
      if (state.audioCtx.state === "suspended") state.audioCtx.resume();
      return state.audioCtx;
    } catch { return null; }
  }

  function playTone() {
    if (!state.data.settings.soundEnabled) return;
    const ctx = ensureAudio(); if (!ctx) return;
    try {
      const osc = ctx.createOscillator(), gain = ctx.createGain();
      osc.type = "sine"; osc.frequency.value = 740;
      const vol = Math.max(0.01, Math.min(0.35, Number(state.data.settings.soundVolume) * 0.35));
      gain.gain.setValueAtTime(0.001, ctx.currentTime); gain.gain.exponentialRampToValueAtTime(vol, ctx.currentTime + 0.04); gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 0.45);
      osc.connect(gain); gain.connect(ctx.destination); osc.start(); osc.stop(ctx.currentTime + 0.48);
    } catch {}
  }

  function showExamAlert(title, sub) {
    state.activeNotice = { title, sub };
    document.getElementById("examAlertTitle").textContent = title;
    document.getElementById("examAlertSub").textContent = sub;
    document.getElementById("examAlertBanner").hidden = false;
    playTone();
  }

  function startExamSession() {
    if (state.data.activeExam || checkTimerOverlap("exam")) return;
    const name = document.getElementById("examName").value.trim();
    if (!name) { toast("Enter a paper reference."); return; }
    ensureAudio();
    const readSec = Math.max(0, Number(document.getElementById("examReadMin").value) || 0) * 60;
    const rawTotalMin = document.getElementById("examTotalMin").value.trim();
    const customTotalSec = rawTotalMin !== "" ? Math.max(60, Number(rawTotalMin) * 60) : null;
    const writeSec = customTotalSec !== null
      ? Math.max(60, customTotalSec - readSec)
      : Math.max(1, Number(document.getElementById("examWriteMin").value) || 180) * 60;
    const rawMax = document.getElementById("examMaxMarks").value.trim();
    const parsedMax = rawMax !== "" ? Number(rawMax) : null;
    const maxMarks = (parsedMax !== null && Number.isFinite(parsedMax) && parsedMax > 0) ? parsedMax : null;
    const exam = { id: uid(), subject: document.getElementById("examSubject").value, name, source: document.getElementById("examSource").value.trim(), maxMarks, startedAt: Date.now(), readSeconds: readSec, writeSeconds: writeSec, customTotalSeconds: customTotalSec, announcedMilestones: ["reading-start"] };
    state.data.activeExam = exam; saveStorage(); showExamAlert("Reading begins", `${exam.name} · Reading period started.`); renderExamSimulator();
  }

  function creditExamStudyOnce(exam, seconds, modeLabel) {
    if (!exam || seconds <= 0 || state.data.studySessions.some(s => s.examId === exam.id)) return false;
    state.data.studySessions.push({ id: uid(), examId: exam.id, subject: exam.subject, topic: `Sample Paper Practice ${exam.name}`, start: exam.startedAt, end: exam.startedAt + seconds * 1000, actualSeconds: seconds, effectiveSeconds: seconds, focus: 100, outcome: `Recorded examination practice (${modeLabel})`, source: "sample-paper" });
    return true;
  }

  function ensurePaperRecordForExam(exam, seconds, status) {
    const existing = state.data.papers.find(p => p.examId === exam.id); if (existing) return existing.id;
    const id = uid();
    state.data.papers.push({ id, examId: exam.id, subject: exam.subject, name: exam.name, source: exam.source || "Simulator", date: todayISO(), marks: null, max: exam.maxMarks || 80, durationSeconds: seconds, status, notes: "" });
    return id;
  }

  function finishExamFlow(mode) {
    const exam = state.data.activeExam; if (!exam) return;
    const elapsed = Math.max(0, Math.floor((Date.now() - exam.startedAt) / 1000)), total = exam.readSeconds + exam.writeSeconds;
    if (mode === "terminate") {
      openModal("Terminate Exam Session", `<div class="notice err">No study time will be credited.</div><div class="row" style="margin-top:14px"><button type="button" class="danger" id="btnConfirmTerminate">Confirm terminate</button><button type="button" id="mClose">Cancel</button></div>`);
      document.getElementById("btnConfirmTerminate").onclick = () => { state.data.examHistory.push({ ...exam, end: Date.now(), creditedSeconds: 0, status: "Terminated" }); state.data.activeExam = null; saveStorage(); closeModal(); renderExamSimulator(); toast("Exam terminated."); };
      return;
    }
    if (mode === "full") {
      openModal("Record Full Time", `<p>Configured duration: <strong>${fmtHMS(total)}</strong></p><div class="row" style="margin-top:14px"><button type="button" class="success" id="btnConfirmFull">Credit full time</button><button type="button" id="mClose">Cancel</button></div>`);
      document.getElementById("btnConfirmFull").onclick = () => { const credited = creditExamStudyOnce(exam, total, "full-time"); const paperId = ensurePaperRecordForExam(exam, total, "Completed (Full Time)"); state.data.examHistory.push({ ...exam, end: Date.now(), creditedSeconds: total, status: "Recorded full time", paperId }); state.data.activeExam = null; saveStorage(); closeModal(); renderExamSimulator(); toast(credited ? "Full time credited." : "Already credited."); };
      return;
    }
    const actualCredit = mode === "natural" ? total : Math.min(total, elapsed);
    const commit = () => {
      const credited = creditExamStudyOnce(exam, actualCredit, mode); const paperId = ensurePaperRecordForExam(exam, actualCredit, mode === "natural" ? "Completed" : "Ended early");
      state.data.examHistory.push({ ...exam, end: Date.now(), creditedSeconds: actualCredit, status: mode === "natural" ? "Completed" : "Ended early", paperId });
      state.data.activeExam = null; saveStorage(); closeModal(); renderExamSimulator();
      const panel = document.getElementById("examFinishedPanel"); panel.hidden = false;
      panel.innerHTML = `<strong>Exam recorded</strong> · Credited ${fmtHMS(actualCredit)} to ${escapeHTML(exam.subject)}. <button type="button" class="small" id="btnGoEnterMarks">Enter marks later</button>`;
      document.getElementById("btnGoEnterMarks").onclick = () => navigate("samplePapers");
      toast(credited ? "Exam practice credited once." : "Already credited.");
    };
    if (mode === "natural") { commit(); return; }
    openModal("End Exam Early", `<p>Actual elapsed time: <strong>${fmtHMS(actualCredit)}</strong></p><div class="row" style="margin-top:14px"><button type="button" class="primary" id="btnConfirmEarly">Confirm &amp; credit</button><button type="button" id="mClose">Cancel</button></div>`);
    document.getElementById("btnConfirmEarly").onclick = commit;
  }

  function tickExamClock() {
    const exam = state.data.activeExam; if (!exam) return;
    const elapsed = Math.max(0, Math.floor((Date.now() - exam.startedAt) / 1000)), total = exam.readSeconds + exam.writeSeconds;
    const phase = elapsed < exam.readSeconds ? "Reading" : elapsed < total ? "Writing" : "Finished";
    const displaySec = phase === "Reading" ? exam.readSeconds - elapsed : phase === "Writing" ? Math.max(0, total - elapsed) : 0;
    if (state.route === "examSimulator") {
      document.getElementById("examPhasePill").textContent = phase.toUpperCase();
      document.getElementById("examTimerDisplay").textContent = fmtHMS(displaySec);
      document.getElementById("examInstruction").textContent = phase === "Reading" ? "READING TIME" : phase === "Writing" ? "WRITING TIME" : "TIME IS UP";
      document.getElementById("examProgressBar").style.width = Math.min(100, (elapsed / Math.max(1, total)) * 100) + "%";
    }
    const milestones = [{ key: "writing-start", t: exam.readSeconds, title: "Writing begins" }, ...[90, 60, 30, 15, 10, 5, 1].filter(m => m * 60 <= exam.writeSeconds).map(m => ({ key: `rem-${m}`, t: total - m * 60, title: `${m} minute${m === 1 ? "" : "s"} remaining` })), { key: "time-up", t: total, title: "Time is up" }];
    exam.announcedMilestones = Array.isArray(exam.announcedMilestones) ? exam.announcedMilestones : [];
    const due = milestones.filter(m => elapsed >= m.t && !exam.announcedMilestones.includes(m.key));
    if (due.length) { due.forEach(m => exam.announcedMilestones.push(m.key)); const latest = due[due.length - 1]; saveStorage(false); showExamAlert(latest.title, `${exam.name} · ${fmtHMS(displaySec)} remaining.`); }
    if (elapsed >= total) finishExamFlow("natural");
  }

  function renderStudyRoom() {
    const s = state.data.activeStudy, st = s ? s.state : "idle";
    document.getElementById("studyStatePill").textContent = st.toUpperCase();
    document.getElementById("btnStartStudy").hidden = st !== "idle";
    document.getElementById("btnPauseStudy").hidden = st !== "running";
    document.getElementById("btnResumeStudy").hidden = st !== "paused";
    document.getElementById("btnEndStudy").hidden = !(st === "running" || st === "paused");
    document.getElementById("studyTimerDisplay").textContent = fmtHMS(getActiveStudySeconds(s));
    document.getElementById("studyTimerMeta").textContent = s ? `${s.subject}${s.topic ? " · " + s.topic : ""} (${st})` : "Ready to start.";
    checkTimerOverlap("study");
    const fSub = document.getElementById("filterStudySubject").value, fSrc = document.getElementById("filterStudySource").value, fDate = document.getElementById("filterStudyDate").value, fMin = Number(document.getElementById("filterStudyMinMin").value) || 0;
    const rows = state.data.studySessions.filter(x => (!fSub || x.subject === fSub) && (!fSrc || x.source === fSrc) && (!fDate || new Date(x.start).toISOString().slice(0, 10) === fDate) && !(fMin > 0 && (x.actualSeconds || 0) < fMin * 60)).slice().reverse();
    document.getElementById("studyHistoryWrap").innerHTML = rows.length
      ? `<table><thead><tr><th>Date</th><th>Subject / Topic</th><th>Actual</th><th>Effective</th><th>Source</th><th>Actions</th></tr></thead><tbody>${rows.map(x => `<tr><td>${escapeHTML(new Date(x.start).toLocaleDateString())}</td><td><strong>${escapeHTML(x.subject)}</strong><div class="tiny">${escapeHTML(x.topic || "")}</div></td><td>${fmtHMS(x.actualSeconds)}</td><td>${fmtHMS(x.effectiveSeconds)}</td><td><span class="pill">${escapeHTML(x.source || "study-room")}</span></td><td><div class="row" style="gap:6px"><button type="button" class="small" data-edit-session="${escapeHTML(x.id)}">Edit</button><button type="button" class="small danger" data-del-session="${escapeHTML(x.id)}">Delete</button></div></td></tr>`).join("")}</tbody></table>`
      : `<div class="empty">No study sessions yet. Start the timer, click <strong>+ Add Session</strong>, or use <strong>Upload JSON</strong> / <strong>Extract from Web URL</strong>.</div>`;
    document.querySelectorAll("[data-edit-session]").forEach(btn => { btn.onclick = () => { const target = state.data.studySessions.find(x => x.id === btn.dataset.editSession); if (target) openStudySessionModal(target); }; });
    document.querySelectorAll("[data-del-session]").forEach(btn => { btn.onclick = () => { const id = btn.dataset.delSession; openModal("Delete Study Session", `<p>Delete this session permanently?</p><div class="row"><button type="button" class="danger" id="btnOk">Delete</button><button type="button" id="mClose">Cancel</button></div>`); document.getElementById("btnOk").onclick = () => { state.data.studySessions = state.data.studySessions.filter(x => x.id !== id); saveStorage(); closeModal(); renderStudyRoom(); toast("Session deleted."); }; }; });
  }

  function renderExamSimulator() {
    const exam = state.data.activeExam;
    document.getElementById("btnStartExam").disabled = Boolean(exam); document.getElementById("btnEndEarly").disabled = !exam; document.getElementById("btnRecordFull").disabled = !exam; document.getElementById("btnTerminateExam").disabled = !exam;
    if (!exam) { document.getElementById("examPhasePill").textContent = "IDLE"; document.getElementById("examTimerDisplay").textContent = "00:00:00"; document.getElementById("examInstruction").textContent = "Configure and start when ready."; document.getElementById("examProgressBar").style.width = "0%"; }
    else tickExamClock();
  }

  function openPaperModal(existing = null) {
    const subs = boardSubjects();
    openModal(existing ? "Edit Sample Paper" : "Add Sample Paper", `
      <div class="form-grid">
        <div class="field"><label for="pmSub">Subject</label><select id="pmSub">${subs.map(s => `<option value="${escapeHTML(s.name)}" ${existing?.subject === s.name ? "selected" : ""}>${escapeHTML(s.name)}</option>`).join("")}</select></div>
        <div class="field"><label for="pmDate">Date</label><input id="pmDate" type="date" value="${escapeHTML(existing?.date || todayISO())}"></div>
        <div class="field wide"><label for="pmName">Paper name</label><input id="pmName" type="text" value="${escapeHTML(existing?.name || "")}"></div>
        <div class="field"><label for="pmMarks">Marks obtained (blank = ungraded)</label><input id="pmMarks" type="number" min="0" step="0.5" value="${existing?.marks ?? ""}"></div>
        <div class="field"><label for="pmMax">Maximum marks</label><input id="pmMax" type="number" min="1" step="0.5" value="${existing?.max ?? 80}"></div>
        <div class="field wide"><label for="pmNotes">Notes</label><textarea id="pmNotes">${escapeHTML(existing?.notes || "")}</textarea></div>
      </div>
      <div class="row"><button type="button" class="primary" id="btnSavePaper">Save</button><button type="button" id="mClose">Cancel</button></div>
    `);
    document.getElementById("btnSavePaper").onclick = () => {
      const name = document.getElementById("pmName").value.trim(), max = Number(document.getElementById("pmMax").value), rawM = document.getElementById("pmMarks").value.trim(), marks = rawM === "" ? null : Number(rawM);
      if (!name || !Number.isFinite(max) || max <= 0 || (marks !== null && (!Number.isFinite(marks) || marks < 0 || marks > max))) { toast("Check inputs."); return; }
      const record = { id: existing?.id || uid(), examId: existing?.examId, subject: document.getElementById("pmSub").value, date: document.getElementById("pmDate").value || todayISO(), name, marks, max, durationSeconds: existing?.durationSeconds || 0, status: marks === null ? "Ungraded" : "Graded", notes: document.getElementById("pmNotes").value.trim() };
      if (existing) state.data.papers = state.data.papers.map(p => p.id === existing.id ? record : p); else state.data.papers.push(record);
      saveStorage(); closeModal(); renderSamplePapers(); toast("Sample paper saved.");
    };
  }

  function renderSamplePapers() {
    const papers = state.data.papers, graded = papers.filter(p => typeof p.marks === "number" && Number.isFinite(p.marks) && p.max > 0);
    const avg = graded.length ? (graded.reduce((a, p) => a + (p.marks / p.max) * 100, 0) / graded.length).toFixed(1) + "%" : "—";
    const creditSec = state.data.studySessions.filter(s => s.source === "sample-paper" || s.source === "historical-sample-paper").reduce((a, s) => a + (s.actualSeconds || 0), 0);
    document.getElementById("paperMetrics").innerHTML = `<div class="card"><div class="metric-label">Attempted</div><div class="metric">${papers.length}</div></div><div class="card"><div class="metric-label">Graded</div><div class="metric">${graded.length}</div></div><div class="card"><div class="metric-label">Average %</div><div class="metric">${avg}</div></div><div class="card"><div class="metric-label">Practice Time</div><div class="metric">${fmtHours(creditSec)}</div></div>`;
    const fSub = document.getElementById("paperFilterSubject").value, fGr = document.getElementById("paperFilterGraded").value, fCr = document.getElementById("paperFilterCredited").value, fPct = Number(document.getElementById("paperFilterMinPct").value);
    const filtered = papers.filter(p => {
      const isGraded = typeof p.marks === "number" && Number.isFinite(p.marks) && p.max > 0;
      const isCredited = state.data.studySessions.some(s => (p.examId && s.examId === p.examId) || s.paperId === p.id);
      if (fSub && p.subject !== fSub) return false; if (fGr === "graded" && !isGraded) return false; if (fGr === "ungraded" && isGraded) return false;
      if (fCr === "credited" && !isCredited) return false; if (fCr === "uncredited" && isCredited) return false;
      if (Number.isFinite(fPct) && document.getElementById("paperFilterMinPct").value !== "" && (!isGraded || (p.marks / p.max) * 100 < fPct)) return false;
      return true;
    });
    document.getElementById("paperTableWrap").innerHTML = filtered.length
      ? `<table><thead><tr><th>Date</th><th>Subject / Paper</th><th>Marks</th><th>%</th><th>Credit</th><th>Notes</th><th>Actions</th></tr></thead><tbody>${filtered.map(p => { const isGraded = typeof p.marks === "number" && Number.isFinite(p.marks) && p.max > 0; const isCredited = state.data.studySessions.some(s => (p.examId && s.examId === p.examId) || s.paperId === p.id); return `<tr><td>${escapeHTML(p.date)}</td><td><strong>${escapeHTML(p.subject)}</strong><div class="tiny">${escapeHTML(p.name)}</div></td><td>${isGraded ? `${p.marks}/${p.max}` : "Ungraded"}</td><td>${isGraded ? ((p.marks / p.max) * 100).toFixed(1) + "%" : "—"}</td><td><span class="pill ${isCredited ? "good" : "warn"}">${isCredited ? "Credited" : "Not credited"}</span></td><td>${escapeHTML(p.notes || "—")}</td><td><button type="button" class="small" data-edit-paper="${escapeHTML(p.id)}">Edit</button> <button type="button" class="small danger" data-del-paper="${escapeHTML(p.id)}">Delete</button></td></tr>`; }).join("")}</tbody></table>`
      : `<div class="empty">No sample papers recorded yet.</div>`;
    document.querySelectorAll("[data-edit-paper]").forEach(b => { b.onclick = () => openPaperModal(state.data.papers.find(p => p.id === b.dataset.editPaper)); });
    document.querySelectorAll("[data-del-paper]").forEach(b => { b.onclick = () => { const id = b.dataset.delPaper; openModal("Delete Paper", `<p>Delete this paper?</p><div class="row"><button type="button" class="danger" id="btnOk">Delete</button><button type="button" id="mClose">Cancel</button></div>`); document.getElementById("btnOk").onclick = () => { state.data.papers = state.data.papers.filter(p => p.id !== id); saveStorage(); closeModal(); renderSamplePapers(); }; }; });
  }

  function openErrorModal(existing = null) {
    const subs = boardSubjects();
    openModal(existing ? "Edit Error" : "Log Error", `
      <div class="form-grid">
        <div class="field"><label for="emSub">Subject</label><select id="emSub">${subs.map(s => `<option value="${escapeHTML(s.name)}" ${existing?.subject === s.name ? "selected" : ""}>${escapeHTML(s.name)}</option>`).join("")}</select></div>
        <div class="field"><label for="emChap">Chapter</label><input id="emChap" type="text" value="${escapeHTML(existing?.chapter || "")}"></div>
        <div class="field"><label for="emType">Error type</label><select id="emType">${allErrorTypes().map(t => `<option value="${escapeHTML(t)}" ${existing?.type === t ? "selected" : ""}>${escapeHTML(t)}</option>`).join("")}</select></div>
        <div class="field"><label for="emStatus">Status</label><select id="emStatus">${["Open", "Reviewing", "Resolved"].map(st => `<option ${(existing?.status || "Open") === st ? "selected" : ""}>${st}</option>`).join("")}</select></div>
        <div class="field"><label for="emPaper">Paper reference</label><input id="emPaper" type="text" value="${escapeHTML(existing?.paper || "")}"></div>
        <div class="field"><label for="emQ">Question number</label><input id="emQ" type="text" value="${escapeHTML(existing?.question || "")}"></div>
        <div class="field wide"><label for="emDesc">Description</label><textarea id="emDesc">${escapeHTML(existing?.description || "")}</textarea></div>
        <div class="field wide"><label for="emCorr">Correct understanding / action</label><textarea id="emCorr">${escapeHTML(existing?.correction || "")}</textarea></div>
      </div>
      <div class="row"><button type="button" class="primary" id="btnSaveErr">Save</button><button type="button" id="mClose">Cancel</button></div>
    `);
    document.getElementById("btnSaveErr").onclick = () => {
      const desc = document.getElementById("emDesc").value.trim(); if (!desc) { toast("Description required."); return; }
      const item = { id: existing?.id || uid(), subject: document.getElementById("emSub").value, chapter: document.getElementById("emChap").value.trim() || "Unspecified", type: document.getElementById("emType").value, status: document.getElementById("emStatus").value, paper: document.getElementById("emPaper").value.trim(), question: document.getElementById("emQ").value.trim(), description: desc, correction: document.getElementById("emCorr").value.trim(), date: existing?.date || new Date().toISOString() };
      if (existing) state.data.errors = state.data.errors.map(e => e.id === existing.id ? item : e); else state.data.errors.push(item);
      saveStorage(); closeModal(); renderErrors(); toast("Error saved.");
    };
  }

  function renderErrors() {
    const errs = state.data.errors, openCount = errs.filter(e => e.status !== "Resolved").length, byType = {}, byChap = {};
    errs.forEach(e => { byType[e.type] = (byType[e.type] || 0) + 1; const k = `${e.subject} · ${e.chapter}`; byChap[k] = (byChap[k] || 0) + 1; });
    document.getElementById("errorMetrics").innerHTML = `<div class="card"><div class="metric-label">Total errors</div><div class="metric">${errs.length}</div></div><div class="card"><div class="metric-label">Open / Reviewing</div><div class="metric">${openCount}</div></div><div class="card"><div class="metric-label">Categories</div><div class="metric">${Object.keys(byType).length}</div></div><div class="card"><div class="metric-label">Recurring chapters</div><div class="metric">${Object.values(byChap).filter(n => n > 1).length}</div></div>`;
    document.getElementById("errorTypesList").innerHTML = Object.keys(byType).length ? Object.entries(byType).sort((a, b) => b[1] - a[1]).map(([k, v]) => `<div class="row between" style="padding:6px 0;border-bottom:1px solid var(--border)"><span>${escapeHTML(k)}</span><span class="pill">${v}</span></div>`).join("") : `<div class="empty">No errors logged.</div>`;
    document.getElementById("errorChaptersList").innerHTML = Object.keys(byChap).length ? Object.entries(byChap).sort((a, b) => b[1] - a[1]).map(([k, v]) => `<div class="row between" style="padding:6px 0;border-bottom:1px solid var(--border)"><span>${escapeHTML(k)}</span><span class="pill ${v > 1 ? "warn" : ""}">${v}</span></div>`).join("") : `<div class="empty">No chapter data.</div>`;
    const fSub = document.getElementById("errFilterSubject").value, fSt = document.getElementById("errFilterStatus").value, fTy = document.getElementById("errFilterType").value.trim().toLowerCase(), fQ = document.getElementById("errSearch").value.trim().toLowerCase();
    const rows = errs.filter(e => (!fSub || e.subject === fSub) && (!fSt || e.status === fSt) && (!fTy || String(e.type).toLowerCase().includes(fTy)) && (!fQ || `${e.chapter} ${e.description} ${e.correction}`.toLowerCase().includes(fQ))).slice().reverse();
    document.getElementById("errorTableWrap").innerHTML = rows.length
      ? `<table><thead><tr><th>Subject / Chapter</th><th>Type</th><th>Status</th><th>Description</th><th>Actions</th></tr></thead><tbody>${rows.map(e => `<tr><td><strong>${escapeHTML(e.subject)}</strong><div class="tiny">${escapeHTML(e.chapter)}</div></td><td>${escapeHTML(e.type)}</td><td><span class="pill ${e.status === "Resolved" ? "good" : "warn"}">${escapeHTML(e.status)}</span></td><td>${escapeHTML(e.description)}<div class="tiny">${escapeHTML(e.correction || "")}</div></td><td><button type="button" class="small" data-edit-err="${escapeHTML(e.id)}">Edit</button> <button type="button" class="small danger" data-del-err="${escapeHTML(e.id)}">Delete</button></td></tr>`).join("")}</tbody></table>`
      : `<div class="empty">No errors logged yet.</div>`;
    document.querySelectorAll("[data-edit-err]").forEach(b => { b.onclick = () => openErrorModal(state.data.errors.find(e => e.id === b.dataset.editErr)); });
    document.querySelectorAll("[data-del-err]").forEach(b => { b.onclick = () => { const id = b.dataset.delErr; openModal("Delete Error", `<p>Delete this error entry?</p><div class="row"><button type="button" class="danger" id="btnOk">Delete</button><button type="button" id="mClose">Cancel</button></div>`); document.getElementById("btnOk").onclick = () => { state.data.errors = state.data.errors.filter(e => e.id !== id); saveStorage(); closeModal(); renderErrors(); }; }; });
  }

  function filteredSessionsForRange() {
    const mode = document.getElementById("analyticsRange")?.value || "all", now = new Date(), todayStart = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime();
    let minTs = -Infinity, maxTs = Infinity;
    if (mode === "today") minTs = todayStart; else if (mode === "7d") minTs = todayStart - 6 * 86400000; else if (mode === "30d") minTs = todayStart - 29 * 86400000;
    else if (mode === "custom") { const s = localDateFromISO(document.getElementById("rangeStart").value), e = localDateFromISO(document.getElementById("rangeEnd").value); if (s) minTs = s.getTime(); if (e) maxTs = e.getTime() + 86400000 - 1; }
    return state.data.studySessions.filter(x => x.start >= minTs && x.start <= maxTs);
  }

  function renderOverview() {
    const mode = document.getElementById("analyticsRange").value;
    document.getElementById("rangeStart").hidden = mode !== "custom"; document.getElementById("rangeEnd").hidden = mode !== "custom";
    const sessions = filteredSessionsForRange(), actual = sessions.reduce((a, s) => a + (s.actualSeconds || 0), 0), eff = sessions.reduce((a, s) => a + (s.effectiveSeconds || 0), 0);
    const paperSec = sessions.filter(s => s.source === "sample-paper" || s.source === "historical-sample-paper").reduce((a, s) => a + (s.actualSeconds || 0), 0);
    const graded = state.data.papers.filter(p => typeof p.marks === "number" && Number.isFinite(p.marks) && p.max > 0);
    const avgPct = graded.length ? (graded.reduce((a, p) => a + (p.marks / p.max) * 100, 0) / graded.length).toFixed(1) + "%" : "—";
    const openErrs = state.data.errors.filter(e => e.status !== "Resolved").length;
    const nextExam = boardSubjects().filter(s => (daysUntilISO(s.date) ?? -1) >= 0).sort((a, b) => a.date.localeCompare(b.date))[0];
    document.getElementById("overviewCards").innerHTML = `<div class="card"><div class="metric-label">Actual study</div><div class="metric">${fmtHours(actual)}</div></div><div class="card"><div class="metric-label">Effective study</div><div class="metric">${fmtHours(eff)}</div></div><div class="card"><div class="metric-label">Paper practice</div><div class="metric">${fmtHours(paperSec)}</div></div><div class="card"><div class="metric-label">Sessions</div><div class="metric">${sessions.length}</div></div><div class="card"><div class="metric-label">Papers</div><div class="metric">${state.data.papers.length}</div></div><div class="card"><div class="metric-label">Avg paper %</div><div class="metric">${avgPct}</div></div><div class="card"><div class="metric-label">Open errors</div><div class="metric">${openErrs}</div></div><div class="card"><div class="metric-label">Next Board exam</div><div class="metric">${escapeHTML(nextExam ? daysUntilISO(nextExam.date) + "d" : "Ended")}</div></div>`;
    const subs = boardSubjects(), bySub = subs.map(s => ({ name: s.name, sec: sessions.filter(x => x.subject === s.name).reduce((a, x) => a + (x.actualSeconds || 0), 0) })), maxSub = Math.max(1, ...bySub.map(x => x.sec));
    document.getElementById("subjectChartWrap").innerHTML = bySub.map(x => `<div style="margin:10px 0"><div class="row between"><span class="tiny">${escapeHTML(x.name)}</span><span class="tiny">${fmtHours(x.sec)} (${actual ? ((x.sec / actual) * 100).toFixed(0) : 0}%)</span></div><div class="progress" style="margin-top:4px"><span style="width:${(x.sec / maxSub) * 100}%"></span></div></div>`).join("");
    const days = [];
    for (let i = 6; i >= 0; i--) { const d = new Date(); d.setHours(0, 0, 0, 0); d.setDate(d.getDate() - i); const iso = [d.getFullYear(), String(d.getMonth() + 1).padStart(2, "0"), String(d.getDate()).padStart(2, "0")].join("-"); const daySess = sessions.filter(x => new Date(x.start).toISOString().slice(0, 10) === iso); days.push({ iso, actH: daySess.reduce((a, x) => a + (x.actualSeconds || 0), 0) / 3600, effH: daySess.reduce((a, x) => a + (x.effectiveSeconds || 0), 0) / 3600 }); }
    const maxH = Math.max(1, ...days.map(x => x.actH));
    document.getElementById("dailyChartWrap").innerHTML = `<svg viewBox="0 0 500 185" style="width:100%;height:auto">${days.map((d, idx) => { const x = 30 + idx * 66, h = (d.actH / maxH) * 130, eh = (d.effH / maxH) * 130; return `<rect x="${x}" y="${150 - h}" width="24" height="${h}" rx="4" fill="#5d8dff"/><rect x="${x + 26}" y="${150 - eh}" width="16" height="${eh}" rx="4" fill="#52d8ed"/><text x="${x + 20}" y="170" fill="#91a4c2" font-size="10" text-anchor="middle">${d.iso.slice(5)}</text>`; }).join("")}</svg><div class="tiny">Blue: actual hours · Cyan: effective hours</div>`;
  }

  function renderGraphs() {
    const sessions = state.data.studySessions, days = [];
    for (let i = 13; i >= 0; i--) { const d = new Date(); d.setHours(0, 0, 0, 0); d.setDate(d.getDate() - i); const iso = [d.getFullYear(), String(d.getMonth() + 1).padStart(2, "0"), String(d.getDate()).padStart(2, "0")].join("-"); days.push({ iso, h: sessions.filter(x => new Date(x.start).toISOString().slice(0, 10) === iso).reduce((a, x) => a + (x.actualSeconds || 0), 0) / 3600 }); }
    const maxH = Math.max(1, ...days.map(d => d.h));
    document.getElementById("graphsDailyWrap").innerHTML = `<svg viewBox="0 0 560 175" style="width:100%;height:auto">${days.map((d, i) => `<rect x="${12 + i * 38}" y="${145 - (d.h / maxH) * 120}" width="26" height="${(d.h / maxH) * 120}" rx="4" fill="#9b7bff"/><text x="${25 + i * 38}" y="164" fill="#91a4c2" font-size="9" text-anchor="middle">${d.iso.slice(8)}</text>`).join("")}</svg>`;
    const graded = state.data.papers.filter(p => typeof p.marks === "number" && p.max > 0);
    document.getElementById("graphsPapersWrap").innerHTML = graded.length ? graded.map(p => `<div style="margin:8px 0"><div class="row between"><span class="tiny">${escapeHTML(p.name)}</span><span class="tiny">${((p.marks / p.max) * 100).toFixed(1)}%</span></div><div class="progress"><span style="width:${(p.marks / p.max) * 100}%"></span></div></div>`).join("") : `<div class="empty">No graded papers yet.</div>`;
  }

  function renderWordCloud() {
    const subs = boardSubjects(), totals = subs.map(s => ({ name: s.name, sec: state.data.studySessions.filter(x => x.subject === s.name).reduce((a, x) => a + (x.actualSeconds || 0), 0) })), maxSec = Math.max(0, ...totals.map(t => t.sec));
    document.getElementById("wordCloudBox").innerHTML = totals.map(t => `<span class="word-chip ${t.sec === 0 ? "zero" : ""}" style="font-size:${Math.round(14 + 22 * (maxSec ? Math.sqrt(t.sec / maxSec) : 0))}px" tabindex="0">${escapeHTML(t.name)} <small class="tiny">${fmtHours(t.sec)}</small></span>`).join("");
    document.getElementById("wordCloudBreakdown").innerHTML = totals.map(t => `<div class="row between" style="padding:5px 0;border-bottom:1px solid var(--border)"><span>${escapeHTML(t.name)}</span><span class="tiny">${fmtHMS(t.sec)} (${fmtHours(t.sec)})</span></div>`).join("");
  }

  function openAssessmentsModal() {
    const subs = boardSubjects();
    const body = ASSESSMENT_NAMES.map((name, i) => {
      const existing = state.data.assessments.find(a => a.name === name) || {}, sm = existing.subjectMarks || {};
      return `<div class="card" style="margin-bottom:12px"><h3>${escapeHTML(name)}</h3>${existing.legacyTotal ? `<div class="tiny" style="margin-bottom:8px">Legacy aggregate preserved: ${existing.legacyTotal.marks}/${existing.legacyTotal.max}</div>` : ""}${subs.map((s, j) => { const cur = sm[s.name] || {}, inc = cur.included !== false; return `<div class="form-grid" style="align-items:end;margin-bottom:6px"><div class="field"><label>${escapeHTML(s.name)} (obtained)</label><input id="am_${i}_${j}" type="number" min="0" step="0.5" value="${cur.marks ?? ""}"></div><div class="field"><label>Max marks &amp; include</label><div class="row"><input id="ax_${i}_${j}" type="number" min="1" step="0.5" value="${cur.max ?? s.max}"><label class="row" style="margin:0;white-space:nowrap"><input id="ai_${i}_${j}" type="checkbox" ${inc ? "checked" : ""} style="width:auto">Incl</label></div></div></div>`; }).join("")}</div>`;
    }).join("");
    openModal("Edit Subject-Wise Assessments", `${body}<div class="row"><button type="button" class="primary" id="btnSaveAssess">Save assessments</button><button type="button" id="mClose">Cancel</button></div>`);
    document.getElementById("btnSaveAssess").onclick = () => {
      const next = [];
      for (let i = 0; i < ASSESSMENT_NAMES.length; i++) {
        const name = ASSESSMENT_NAMES[i], prev = state.data.assessments.find(a => a.name === name) || {}, subjectMarks = {};
        let totM = 0, totX = 0, hasEntered = false;
        for (let j = 0; j < subs.length; j++) {
          const sName = subs[j].name, inc = document.getElementById(`ai_${i}_${j}`).checked, rawM = document.getElementById(`am_${i}_${j}`).value.trim(), rawX = document.getElementById(`ax_${i}_${j}`).value.trim();
          if (rawM === "") { subjectMarks[sName] = { marks: null, max: rawX === "" ? subs[j].max : Number(rawX), included: inc }; continue; }
          const m = Number(rawM), x = Number(rawX);
          if (!Number.isFinite(m) || m < 0 || !Number.isFinite(x) || x <= 0 || m > x) { toast(`Invalid marks for ${name} · ${sName}.`); return; }
          subjectMarks[sName] = { marks: m, max: x, included: inc }; if (inc) { totM += m; totX += x; hasEntered = true; }
        }
        const legacyTotal = prev.legacyTotal || (typeof prev.marks === "number" && !prev.subjectMarks ? { marks: prev.marks, max: prev.max } : undefined);
        next.push({ name, marks: hasEntered ? totM : null, max: hasEntered ? totX : null, subjectMarks, ...(legacyTotal ? { legacyTotal } : {}) });
      }
      state.data.assessments = next; saveStorage(); closeModal(); renderAssessments(); toast("Assessments saved.");
    };
  }

  function renderAssessments() {
    const list = state.data.assessments;
    document.getElementById("assessmentCardsWrap").innerHTML = `<div class="grid three">${ASSESSMENT_NAMES.map(name => { const a = list.find(x => x.name === name); const pct = a && typeof a.marks === "number" && a.max > 0 ? ((a.marks / a.max) * 100).toFixed(1) + "%" : "—"; return `<div class="card"><div class="metric-label">${escapeHTML(name)}</div><div class="metric">${pct}</div><div class="tiny">${a && typeof a.marks === "number" ? `${a.marks}/${a.max}` : "Not entered"}</div></div>`; }).join("")}</div>`;
    const subs = boardSubjects();
    document.getElementById("assessmentComparisonWrap").innerHTML = `<table><thead><tr><th>Subject</th>${ASSESSMENT_NAMES.map(n => `<th>${escapeHTML(n)}</th>`).join("")}<th>Change (pp)</th></tr></thead><tbody>${subs.map(s => { const vals = ASSESSMENT_NAMES.map(n => { const entry = list.find(a => a.name === n)?.subjectMarks?.[s.name]; if (!entry || entry.included === false || typeof entry.marks !== "number" || !entry.max) return null; return { pct: (entry.marks / entry.max) * 100, text: `${entry.marks}/${entry.max} (${((entry.marks / entry.max) * 100).toFixed(1)}%)` }; }); const valid = vals.filter(Boolean); const delta = valid.length >= 2 ? (valid[valid.length - 1].pct - valid[0].pct).toFixed(1) + " pp" : "Insufficient data"; return `<tr><td><strong>${escapeHTML(s.name)}</strong></td>${vals.map(v => `<td>${v ? escapeHTML(v.text) : "—"}</td>`).join("")}<td>${escapeHTML(delta)}</td></tr>`; }).join("")}</tbody></table>`;
    const legacyNotes = list.filter(a => a.legacyTotal).map(a => `<li>${escapeHTML(a.name)} legacy total: ${a.legacyTotal.marks}/${a.legacyTotal.max}</li>`).join("");
    document.getElementById("assessmentAnalyticsWrap").innerHTML = legacyNotes ? `<ul class="tiny">${legacyNotes}</ul>` : `<div class="tiny">No legacy aggregate records.</div>`;
  }

  function renderBoardSchedule() {
    const subs = boardSubjects(), upcoming = subs.filter(s => (daysUntilISO(s.date) ?? -1) >= 0).sort((a, b) => a.date.localeCompare(b.date)), next = upcoming[0];
    document.getElementById("boardCountdownCard").innerHTML = next ? `<div class="row between"><div><div class="eyebrow">Next Board Examination</div><div class="metric" style="font-size:22px">${escapeHTML(next.name)}</div><div class="tiny">Date: ${escapeHTML(next.date)} · ${daysUntilISO(next.date)} days remaining</div></div><span class="board-badge"><span class="board-dot"></span>BOARD MODE · ACTIVE</span></div>` : `<div class="notice">The Board schedule has ended.</div>`;
    document.getElementById("boardScheduleTable").innerHTML = `<table><thead><tr><th>Subject</th><th>Date</th><th>Countdown</th><th>Max Marks</th><th>Duration</th><th>Status</th><th>Actions</th></tr></thead><tbody>${subs.map((s, i) => { const d = daysUntilISO(s.date); const status = d === null ? "Unset" : d > 0 ? "Upcoming" : d === 0 ? "Today" : "Passed"; return `<tr><td><strong>${escapeHTML(s.name)}</strong></td><td>${escapeHTML(s.date)}</td><td>${d !== null && d >= 0 ? d + " days" : "—"}</td><td>${s.max}</td><td>${s.duration} min</td><td><span class="pill ${status === "Today" ? "good" : ""}">${status}</span></td><td><button type="button" class="small" data-edit-sub="${i}">Edit</button> <button type="button" class="small danger" data-del-sub="${i}">Remove</button></td></tr>`; }).join("")}</tbody></table>`;
    document.querySelectorAll("[data-edit-sub]").forEach(b => { b.onclick = () => openSubjectModal(Number(b.dataset.editSub)); });
    document.querySelectorAll("[data-del-sub]").forEach(b => { b.onclick = () => { const idx = Number(b.dataset.delSub), target = state.data.dateSheets.board[idx]; openModal("Remove Subject", `<p>Remove <strong>${escapeHTML(target.name)}</strong>?</p><div class="row"><button type="button" class="danger" id="btnOk">Remove</button><button type="button" id="mClose">Cancel</button></div>`); document.getElementById("btnOk").onclick = () => { state.data.dateSheets.board.splice(idx, 1); saveStorage(); closeModal(); populateSubjectSelects(); renderBoardSchedule(); }; }; });
  }

  function openSubjectModal(idx = null) {
    const s = idx !== null ? state.data.dateSheets.board[idx] : null;
    openModal(s ? "Edit Subject" : "Add Subject", `<div class="form-grid"><div class="field wide"><label for="bsName">Subject</label><input id="bsName" type="text" value="${escapeHTML(s?.name || "")}"></div><div class="field"><label for="bsDate">Date</label><input id="bsDate" type="date" value="${escapeHTML(s?.date || "")}"></div><div class="field"><label for="bsMax">Max marks</label><input id="bsMax" type="number" min="1" value="${s?.max ?? 80}"></div><div class="field"><label for="bsDur">Duration (min)</label><input id="bsDur" type="number" min="1" value="${s?.duration ?? 180}"></div></div><div class="row"><button type="button" class="primary" id="btnSaveSub">Save</button><button type="button" id="mClose">Cancel</button></div>`);
    document.getElementById("btnSaveSub").onclick = () => { const name = document.getElementById("bsName").value.trim(), date = document.getElementById("bsDate").value, max = Number(document.getElementById("bsMax").value), duration = Number(document.getElementById("bsDur").value); if (!name || !date || max <= 0 || duration <= 0) { toast("Complete all fields."); return; } const item = { name, date, max, duration }; if (s) state.data.dateSheets.board[idx] = item; else state.data.dateSheets.board.push(item); saveStorage(); closeModal(); populateSubjectSelects(); renderBoardSchedule(); };
  }

  function buildProgressReport() {
    const now = new Date(), tz = Intl.DateTimeFormat().resolvedOptions().timeZone, period = document.getElementById("sharePeriod").value, format = document.getElementById("shareFormat").value;
    const sessions = state.data.studySessions, totalAct = sessions.reduce((a, s) => a + (s.actualSeconds || 0), 0), totalEff = sessions.reduce((a, s) => a + (s.effectiveSeconds || 0), 0);
    const nextExam = boardSubjects().filter(s => (daysUntilISO(s.date) ?? -1) >= 0).sort((a, b) => a.date.localeCompare(b.date))[0];
    if (format === "json") return JSON.stringify({ header: { app: "STUDY TRACKER", mode: "BOARD MODE", localDate: todayISO(), localTime: now.toLocaleTimeString(), timezone: tz, period }, totals: { actualSeconds: totalAct, effectiveSeconds: totalEff, sessions: sessions.length, papers: state.data.papers.length, errors: state.data.errors.length }, assessments: state.data.assessments, nextExam: nextExam ? { subject: nextExam.name, date: nextExam.date, daysRemaining: daysUntilISO(nextExam.date) } : null }, null, 2);
    const subLines = boardSubjects().map(s => `- ${s.name}: ${fmtHours(sessions.filter(x => x.subject === s.name).reduce((a, x) => a + (x.actualSeconds || 0), 0))}`).join("\n");
    const paperLines = state.data.papers.map(p => `- ${p.date} · ${p.subject} · ${p.name}: ${p.marks ?? "Ungraded"}/${p.max}`).join("\n") || "- None";
    const errLines = state.data.errors.slice(-10).map(e => `- [${e.status}] ${e.subject} (${e.chapter}) · ${e.type}: ${e.description}`).join("\n") || "- None";
    const assessLines = state.data.assessments.map(a => `- ${a.name}: ${a.marks ?? "—"}/${a.max ?? "—"}`).join("\n") || "- None";
    return ["STUDY TRACKER · BOARD MODE", `Local date: ${todayISO()}`, `Local time: ${now.toLocaleTimeString()}`, `Timezone: ${tz}`, `Reporting period: ${period}`, "", "STUDY OVERVIEW", `- Total actual: ${fmtHMS(totalAct)}`, `- Total effective: ${fmtHMS(totalEff)}`, `- Completed sessions: ${sessions.length}`, "", "SUBJECT-WISE STUDY TIME", subLines, "", "SAMPLE PAPERS", paperLines, "", "RECENT ERRORS", errLines, "", "ASSESSMENTS", assessLines, "", "BOARD SCHEDULE", nextExam ? `- Next: ${nextExam.name} on ${nextExam.date} (${daysUntilISO(nextExam.date)} days)` : "- Schedule ended"].join("\n");
  }

  function renderSharing() {
    const inp = document.getElementById("shareLinkInput"); inp.value = state.data.settings.shareLink || DEFAULT_SHARE_LINK;
    const valid = validateHTTPS(inp.value);
    document.getElementById("shareDestDomain").textContent = valid ? `Destination: ${new URL(valid).hostname}` : "Invalid HTTPS URL";
    document.getElementById("sharePreview").value = buildProgressReport();
  }


  function formatBackupAge() {
    const ts = state.data.settings?.lastExportAt;
    if (!ts) return "Never exported";
    const diffH = Math.max(0, (Date.now() - Number(ts)) / 3600000);
    if (diffH < 1) return `${Math.max(1, Math.round(diffH * 60))} min ago`;
    if (diffH < 48) return `${diffH.toFixed(1)} hrs ago`;
    return `${Math.floor(diffH / 24)} days ago`;
  }

  function buildPendingDigestText() {
    const openErrs = state.data.errors.filter(e => e.status !== "Resolved").length;
    const ungraded = state.data.papers.filter(p => typeof p.marks !== "number" || !Number.isFinite(p.marks)).length;
    const nextExam = boardSubjects().filter(s => (daysUntilISO(s.date) ?? -1) >= 0).sort((a, b) => a.date.localeCompare(b.date))[0];
    const parts = [
      `Open errors: ${openErrs}`,
      `Ungraded papers: ${ungraded}`,
      `Backup age: ${formatBackupAge()}`
    ];
    if (nextExam) parts.push(`Next exam: ${nextExam.name} (${daysUntilISO(nextExam.date)}d)`);
    return "24h Pending Summary — " + parts.join(" · ");
  }

  function check24hPendingDigest() {
    const now = Date.now();
    const last = Number(state.data.settings?.last24hDigestAt || 0);
    if (!last || (now - last) >= 86400000) {
      state.data.settings.last24hDigestAt = now;
      saveStorage(false);
      toast(buildPendingDigestText());
    }
  }

  function computePyqScale() {
    const origMax = Number(document.getElementById("pyqOrigMax").value);
    const delMarks = Number(document.getElementById("pyqDelMarks").value) || 0;
    const origMin = Number(document.getElementById("pyqOrigMin").value);
    const readMin = Number(document.getElementById("examReadMin").value) || 0;
    if (!Number.isFinite(origMax) || origMax <= 0 || !Number.isFinite(origMin) || origMin <= 0 || delMarks < 0 || delMarks >= origMax) {
      return null;
    }
    const adjMax = origMax - delMarks;
    const rawTotal = origMin * (adjMax / origMax);
    const roundedTotal = Math.max(5, Math.round(rawTotal / 5) * 5);
    const writeMin = Math.max(5, roundedTotal - readMin);
    return { adjMax, roundedTotal, writeMin };
  }

  function openSettingsModal() {
    openModal("Settings & Backup", `
      <p class="tiny">Version: ${escapeHTML(APP_VERSION)} · Schema v2 · Local browser storage only. Last backup: <strong>${escapeHTML(formatBackupAge())}</strong></p>
      <div class="notice" style="margin-bottom:10px" id="settingsPendingDigest">${escapeHTML(buildPendingDigestText())}</div>
      <div class="row" style="margin:12px 0"><button type="button" class="primary" id="btnSetExport">Export backup</button><button type="button" id="btnSetImport">Import backup</button><button type="button" id="btnSetWebExtract">Extract from Web URL</button><input type="file" id="importFileInput" accept="application/json" hidden></div>
      <div class="field"><label for="setTheme">Website colour scheme</label><select id="setTheme">${Object.entries(THEMES).map(([k, v]) => `<option value="${k}" ${(state.data.settings.theme || "oled") === k ? "selected" : ""}>${escapeHTML(v.label)}</option>`).join("")}</select></div>
      <div class="field"><label class="row" style="margin:0"><input type="checkbox" id="setSound" ${state.data.settings.soundEnabled ? "checked" : ""} style="width:auto"> Exam audio alerts enabled</label></div>
      <div class="divider"></div>
      <div class="notice err"><strong>Clear all data</strong> — Export a backup first.</div>
      <div class="field" style="margin-top:10px"><label for="confirmResetWord">Type DELETE to confirm</label><input id="confirmResetWord" type="text" placeholder="DELETE"></div>
      <div class="row"><button type="button" class="danger" id="btnWipeAll">Clear all data</button><button type="button" id="mClose">Close</button></div>
    `);
    document.getElementById("btnSetExport").onclick = exportBackupJSON;
    document.getElementById("btnSetImport").onclick = () => document.getElementById("importFileInput").click();
    document.getElementById("btnSetWebExtract").onclick = () => { closeModal(); openWebExtractModal(); };
    document.getElementById("importFileInput").onchange = e => { if (e.target.files?.[0]) { closeModal(); handleFileImport(e.target.files[0]); } };
    document.getElementById("setTheme").onchange = e => { applyTheme(e.target.value); saveStorage(); toast("Colour scheme updated."); };
    document.getElementById("setSound").onchange = e => { state.data.settings.soundEnabled = e.target.checked; saveStorage(); };
    document.getElementById("btnWipeAll").onclick = () => { if (document.getElementById("confirmResetWord").value.trim() !== "DELETE") { toast("Type DELETE to confirm."); return; } state.data = emptyStore(); saveStorage(); closeModal(); populateSubjectSelects(); renderAll(); toast("All local data cleared."); };
  }

  function renderHomeStats() {
    const nextExam = boardSubjects().filter(s => (daysUntilISO(s.date) ?? -1) >= 0).sort((a, b) => a.date.localeCompare(b.date))[0];
    const totalSec = state.data.studySessions.reduce((a, s) => a + (s.actualSeconds || 0), 0);
    const openErrs = state.data.errors.filter(e => e.status !== "Resolved").length;
    document.getElementById("homeStats").innerHTML = `
      <div class="mini-stat"><div class="k">Next Exam</div><div class="v">${nextExam ? daysUntilISO(nextExam.date) + "d" : "Ended"}</div><div class="tiny">${escapeHTML(nextExam ? nextExam.name : "Schedule complete")}</div></div>
      <div class="mini-stat"><div class="k">Study Logged</div><div class="v">${fmtHours(totalSec)}</div><div class="tiny">${state.data.studySessions.length} sessions</div></div>
      <div class="mini-stat"><div class="k">Sample Papers</div><div class="v">${state.data.papers.length}</div><div class="tiny">Local records</div></div>
      <div class="mini-stat"><div class="k">Open Errors</div><div class="v">${openErrs}</div><div class="tiny">${ERROR_TYPES.length} error types</div></div>
    `;
  }


  const THEME_KEYS = ["oled", "parchment", "forest", "terminal", "studio"];

  function openShortcutsModal() {
    openModal("Keyboard Shortcuts", `
      <div class="table-wrap">
        <table>
          <thead><tr><th>Shortcut</th><th>Action</th></tr></thead>
          <tbody>
            <tr><td><span class="pill">Alt + H</span></td><td>Go to Home</td></tr>
            <tr><td><span class="pill">Alt + 1</span></td><td>Open Study Room</td></tr>
            <tr><td><span class="pill">Alt + 2</span></td><td>Open Study Links</td></tr>
            <tr><td><span class="pill">Alt + 3</span></td><td>Open Analytics Overview</td></tr>
            <tr><td><span class="pill">Alt + S</span></td><td>Open Shortcuts sheet</td></tr>
            <tr><td><span class="pill">Shift + S</span></td><td>Start or End Study Room session</td></tr>
            <tr><td><span class="pill">Shift + P</span></td><td>Pause or Resume Study Room session</td></tr>
            <tr><td><span class="pill">Shift + E</span></td><td>End active sample paper early</td></tr>
            <tr><td><span class="pill">Shift + R</span></td><td>Record full time for active sample paper</td></tr>
            <tr><td><span class="pill">Alt + Shift + 1–5</span></td><td>Switch between 5 colour schemes</td></tr>
            <tr><td><span class="pill">Alt + Shift + E</span></td><td>Export JSON backup</td></tr>
            <tr><td><span class="pill">F</span></td><td>Toggle Focus mode (Study Room / Exam Simulator)</td></tr>
            <tr><td><span class="pill">Esc</span></td><td>Close modal or exit Focus mode</td></tr>
          </tbody>
        </table>
      </div>
      <div class="row" style="margin-top:14px"><button type="button" class="primary" id="mClose">Close</button></div>
    `);
  }

  function renderLinkBucketCard(title, items, bucketKey, subjectKey = "") {
    const rows = items.length
      ? items.map((it, idx) => `
          <div class="row between" style="padding:8px 0;border-bottom:1px solid var(--border)">
            <div style="min-width:0">
              <a href="${escapeHTML(it.url)}" target="_blank" rel="noopener noreferrer" style="color:var(--cyan);font-weight:600;word-break:break-word">${escapeHTML(it.label || it.url)}</a>
              <div class="tiny" style="word-break:break-all">${escapeHTML(it.url)}</div>
            </div>
            <button type="button" class="small danger" data-del-link="${escapeHTML(bucketKey)}" data-del-sub="${escapeHTML(subjectKey)}" data-del-idx="${idx}">Delete</button>
          </div>
        `).join("")
      : `<div class="tiny" style="padding:8px 0">No links added yet.</div>`;
    return `
      <div class="card" style="margin-bottom:14px">
        <div class="row between" style="margin-bottom:8px">
          <h3 style="margin:0">${escapeHTML(title)}</h3>
          <button type="button" class="small primary" data-add-link="${escapeHTML(bucketKey)}" data-add-sub="${escapeHTML(subjectKey)}">+ Add link</button>
        </div>
        ${rows}
      </div>
    `;
  }

  function openAddLinkModal(bucketKey, subjectKey = "") {
    const titleLabel = subjectKey ? `Add YouTube Playlist · ${subjectKey}` : `Add Link`;
    openModal(titleLabel, `
      <div class="field"><label for="lnkLabel">Title / label</label><input id="lnkLabel" type="text" placeholder="e.g. One-shot revision / portal"></div>
      <div class="field"><label for="lnkUrl">URL (https://...)</label><input id="lnkUrl" type="url" placeholder="https://"></div>
      <div class="row"><button type="button" class="primary" id="btnSaveLink">Save link</button><button type="button" id="mClose">Cancel</button></div>
    `);
    document.getElementById("btnSaveLink").onclick = () => {
      const label = document.getElementById("lnkLabel").value.trim();
      const rawUrl = document.getElementById("lnkUrl").value.trim();
      const valid = validateHTTPS(rawUrl);
      if (!valid) { toast("Enter a valid HTTPS URL."); return; }
      const entry = { id: uid(), label: label || valid, url: valid };
      if (bucketKey === "ytPlaylists") {
        if (!state.data.studyLinks.ytPlaylists[subjectKey]) state.data.studyLinks.ytPlaylists[subjectKey] = [];
        state.data.studyLinks.ytPlaylists[subjectKey].push(entry);
      } else {
        state.data.studyLinks[bucketKey].push(entry);
      }
      saveStorage();
      closeModal();
      renderStudyLinks();
      toast("Link added.");
    };
  }

  function renderStudyLinks() {
    const sl = state.data.studyLinks;
    const generalHtml =
      renderLinkBucketCard("Physics Wallah (Study Website)", sl.studyWebsite || sl.pw || [], "studyWebsite") +
      renderLinkBucketCard("Sample Paper Tracker", sl.samplePaperTracker, "samplePaperTracker") +
      renderLinkBucketCard("CBSE Website", sl.cbse, "cbse") +
      renderLinkBucketCard("NCERT Textbooks", sl.ncert, "ncert") +
      renderLinkBucketCard("Special Channels", sl.specialChannels, "specialChannels");
    const ytHtml = boardSubjects().map(s => {
      const arr = Array.isArray(sl.ytPlaylists[s.name]) ? sl.ytPlaylists[s.name] : [];
      return renderLinkBucketCard(`YouTube Playlists · ${s.name}`, arr, "ytPlaylists", s.name);
    }).join("");
    document.getElementById("studyLinksBucketsWrap").innerHTML = generalHtml + `<h3 style="margin:20px 0 12px">YouTube Playlists (All Board Subjects)</h3>` + ytHtml;
    document.querySelectorAll("[data-add-link]").forEach(btn => {
      btn.onclick = () => openAddLinkModal(btn.dataset.addLink, btn.dataset.addSub);
    });
    document.querySelectorAll("[data-del-link]").forEach(btn => {
      btn.onclick = () => {
        const b = btn.dataset.delLink, sub = btn.dataset.delSub, idx = Number(btn.dataset.delIdx);
        if (b === "ytPlaylists") {
          state.data.studyLinks.ytPlaylists[sub].splice(idx, 1);
        } else {
          state.data.studyLinks[b].splice(idx, 1);
        }
        saveStorage();
        renderStudyLinks();
        toast("Link deleted.");
      };
    });
  }


  const I18N = {
    en: {
      heroEyebrow: "2026–27 Board Examination Preparation",
      heroTitle: "Focused study, honest records, zero clutter.",
      quoteHeading: "Circular Quote Carousel",
      cardStudy: "STUDY",
      cardStudyDesc: "Study Room · Exam Simulator · Sample Paper Records · Error Tracker",
      cardLinks: "STUDY LINKS",
      cardLinksDesc: "Study Website · Sample Paper Tracker · CBSE · NCERT · YouTube Playlists · Special Channels",
      cardAnalytics: "ANALYTICS",
      cardAnalyticsDesc: "Summary Graphs · Assessments · Board Schedule · Progress Sharing",
      countdownTitle: "Board Countdown Strip",
      settingsCardTitle: "Settings & Control Centre",
      settingsCardDesc: "Themes (5) · Shortcuts Editor · 6:00 PM Notification Centre · Language (EN / Hinglish) · Home Layout · Import/Export · Date Sheet",
      settingsPageTitle: "Settings & Control Centre"
    },
    hinglish: {
      heroEyebrow: "2026–27 Board Exam Taiyari",
      heroTitle: "Focused padhai, seedha hisaab, zero distraction.",
      quoteHeading: "Rotating Study Quotes",
      cardStudy: "PADHAI (STUDY)",
      cardStudyDesc: "Study Room · Exam Simulator · Sample Papers · Error Tracker",
      cardLinks: "STUDY LINKS",
      cardLinksDesc: "Study Website · Sample Paper Tracker · CBSE · NCERT · YT Playlists · Special Channels",
      cardAnalytics: "ANALYTICS",
      cardAnalyticsDesc: "Graphs · Assessments · Board Date Sheet · Progress Share",
      countdownTitle: "Board Exam Countdown",
      settingsCardTitle: "Settings aur Control Centre",
      settingsCardDesc: "5 Themes · Shortcuts Edit · 6:00 PM Notification · EN/Hinglish · Home Layout · Backup · Date Sheet",
      settingsPageTitle: "Settings aur Control Centre"
    }
  };

  function applyLanguage(lang) {
    const code = lang === "hinglish" ? "hinglish" : "en";
    state.data.settings.language = code;
    const dict = I18N[code];
    document.querySelectorAll("[data-i18n]").forEach(el => {
      const k = el.dataset.i18n;
      if (dict[k]) el.textContent = dict[k];
    });
  }

  function getNormalizedHomeLayout() {
    const defaults = emptyStore().settings.homeLayout;
    const raw = Array.isArray(state.data.settings.homeLayout) ? state.data.settings.homeLayout : [];
    const byId = new Map();
    raw.forEach(item => {
      if (item && item.id) byId.set(item.id, item);
    });
    // Keep user order for valid ids, append any missing default blocks
    const result = [];
    const seen = new Set();
    raw.forEach(item => {
      const def = defaults.find(d => d.id === item?.id);
      if (!def || seen.has(def.id)) return;
      seen.add(def.id);
      const span = Math.max(3, Math.min(12, Number(item.span) || def.span));
      const minHeight = Math.max(0, Math.min(600, Number(item.minHeight ?? def.minHeight) || 0));
      result.push({ id: def.id, label: def.label, visible: item.visible !== false, span, minHeight });
    });
    defaults.forEach(def => {
      if (!seen.has(def.id)) result.push({ ...def });
    });
    state.data.settings.homeLayout = result;
    return result;
  }


  function syncHudToolbar() {
    const bar = document.getElementById("hudEditorBar");
    if (!bar) return;
    bar.hidden = !state.hudEditing;
    document.body.classList.toggle("hud-editing", state.hudEditing);
    const layout = getNormalizedHomeLayout();
    const container = document.getElementById("homeBlocksContainer");
    container.querySelectorAll("[data-home-block]").forEach(el => {
      const id = el.dataset.homeBlock;
      let badge = el.querySelector(".hud-block-badge");
      if (state.hudEditing) {
        if (!badge) {
          badge = document.createElement("span");
          badge.className = "hud-block-badge";
          el.appendChild(badge);
        }
        const item = layout.find(x => x.id === id);
        badge.textContent = `${item?.label || id} · ${item?.span || 12}/12`;
        el.classList.toggle("hud-selected", state.hudSelectedId === id);
        el.draggable = true;
      } else {
        if (badge) badge.remove();
        el.classList.remove("hud-selected");
        el.draggable = false;
      }
    });
    const sel = layout.find(x => x.id === state.hudSelectedId) || layout[0];
    if (sel) {
      document.getElementById("hudSelectedLabel").textContent = `Selected: ${sel.label}`;
      document.getElementById("hudSpanSelect").value = String(sel.span);
      document.getElementById("hudMinHInput").value = String(sel.minHeight || 0);
      document.getElementById("hudToggleVis").textContent = sel.visible ? "Hide Block" : "Show Block";
    }
  }

  function enterLiveHudEdit() {
    state.hudEditing = true;
    navigate("home");
    syncHudToolbar();
    toast("HUD Edit Mode ON — click or drag blocks to customize.");
  }

  function exitLiveHudEdit() {
    state.hudEditing = false;
    syncHudToolbar();
    saveStorage();
    toast("HUD layout saved.");
  }

  function applyHomeLayout() {
    const container = document.getElementById("homeBlocksContainer");
    if (!container) return;
    const layout = getNormalizedHomeLayout();
    layout.forEach(item => {
      const el = container.querySelector(`[data-home-block="${item.id}"]`);
      if (!el) return;
      el.hidden = !item.visible;
      el.style.setProperty("--span", String(item.span || 12));
      el.style.minHeight = item.minHeight > 0 ? `${item.minHeight}px` : "";
      container.appendChild(el);
    });
  }

  function renderSettingsPage() {
    document.getElementById("settingsBackupAgePill").textContent = "Last backup: " + formatBackupAge();
    const themeSel = document.getElementById("pageSetTheme");
    themeSel.innerHTML = Object.entries(THEMES).map(([k, v]) => `<option value="${k}" ${(state.data.settings.theme || "oled") === k ? "selected" : ""}>${escapeHTML(v.label)}</option>`).join("");
    document.getElementById("pageSetLang").value = state.data.settings.language || "en";
    document.getElementById("pageSetSound").checked = Boolean(state.data.settings.soundEnabled);
    document.getElementById("pageSetDaily6pm").checked = state.data.settings.daily6pmEnabled !== false;
    document.getElementById("pagePendingDigestBox").textContent = buildPendingDigestText();

    // Home layout editor (full visual 12-column canvas with drag-and-drop, span/width, min-height, and visibility)
    const layout = getNormalizedHomeLayout();
    const spanOpts = [
      { v: 3, t: "25% (3/12)" },
      { v: 4, t: "33% (4/12)" },
      { v: 6, t: "50% (6/12)" },
      { v: 8, t: "67% (8/12)" },
      { v: 12, t: "100% (12/12)" }
    ];
    document.getElementById("homeLayoutEditorWrap").innerHTML = `
      <div class="layout-preview-canvas" id="layoutPreviewCanvas">
        ${layout.map((item, i) => `
          <div class="layout-preview-tile ${item.visible ? "" : "is-hidden"}" draggable="true" data-drag-idx="${i}" style="--span:${item.span}">
            <div class="layout-tile-head">
              <label class="row" style="margin:0;cursor:pointer;gap:6px">
                <input type="checkbox" style="width:auto" data-layout-vis="${i}" ${item.visible ? "checked" : ""}>
                <strong style="font-size:13px">${escapeHTML(item.label)}</strong>
              </label>
              <div class="row" style="gap:4px">
                <button type="button" class="small ghost" data-layout-up="${i}" ${i === 0 ? "disabled" : ""} title="Move earlier">↑</button>
                <button type="button" class="small ghost" data-layout-down="${i}" ${i === layout.length - 1 ? "disabled" : ""} title="Move later">↓</button>
              </div>
            </div>
            <div class="layout-tile-controls">
              <span class="tiny">Width:</span>
              <select data-layout-span="${i}">
                ${spanOpts.map(o => `<option value="${o.v}" ${item.span === o.v ? "selected" : ""}>${o.t}</option>`).join("")}
                ${!spanOpts.some(o => o.v === item.span) ? `<option value="${item.span}" selected>${item.span}/12</option>` : ""}
              </select>
              <span class="tiny">Min H (px):</span>
              <input type="number" min="0" max="600" step="10" data-layout-h="${i}" value="${item.minHeight || 0}" title="0 = auto">
            </div>
          </div>
        `).join("")}
      </div>
    `;

    let dragFromIdx = null;
    document.querySelectorAll("[data-drag-idx]").forEach(tile => {
      tile.ondragstart = e => {
        dragFromIdx = Number(tile.dataset.dragIdx);
        e.dataTransfer.effectAllowed = "move";
      };
      tile.ondragover = e => {
        e.preventDefault();
        tile.classList.add("drag-over");
      };
      tile.ondragleave = () => tile.classList.remove("drag-over");
      tile.ondrop = e => {
        e.preventDefault();
        tile.classList.remove("drag-over");
        const toIdx = Number(tile.dataset.dragIdx);
        if (dragFromIdx === null || dragFromIdx === toIdx) return;
        const [moved] = layout.splice(dragFromIdx, 1);
        layout.splice(toIdx, 0, moved);
        dragFromIdx = null;
        saveStorage(); renderSettingsPage(); applyHomeLayout();
      };
    });

    document.querySelectorAll("[data-layout-vis]").forEach(chk => {
      chk.onchange = () => {
        layout[Number(chk.dataset.layoutVis)].visible = chk.checked;
        saveStorage(); renderSettingsPage(); applyHomeLayout();
      };
    });
    document.querySelectorAll("[data-layout-span]").forEach(sel => {
      sel.onchange = () => {
        layout[Number(sel.dataset.layoutSpan)].span = Number(sel.value);
        saveStorage(); renderSettingsPage(); applyHomeLayout();
      };
    });
    document.querySelectorAll("[data-layout-h]").forEach(inp => {
      inp.onchange = () => {
        const val = Math.max(0, Math.min(600, Number(inp.value) || 0));
        layout[Number(inp.dataset.layoutH)].minHeight = val;
        saveStorage(); applyHomeLayout();
      };
    });
    document.querySelectorAll("[data-layout-up]").forEach(btn => {
      btn.onclick = () => {
        const i = Number(btn.dataset.layoutUp);
        if (i <= 0) return;
        [layout[i - 1], layout[i]] = [layout[i], layout[i - 1]];
        saveStorage(); renderSettingsPage(); applyHomeLayout();
      };
    });
    document.querySelectorAll("[data-layout-down]").forEach(btn => {
      btn.onclick = () => {
        const i = Number(btn.dataset.layoutDown);
        if (i >= layout.length - 1) return;
        [layout[i], layout[i + 1]] = [layout[i + 1], layout[i]];
        saveStorage(); renderSettingsPage(); applyHomeLayout();
      };
    });

    // Shortcuts editor
    const sc = { ...emptyStore().settings.shortcuts, ...(state.data.settings.shortcuts || {}) };
    state.data.settings.shortcuts = sc;
    const scLabels = {
      home: "Go to Home",
      studyRoom: "Open Study Room",
      studyLinks: "Open Study Links",
      analytics: "Open Analytics Overview",
      shortcuts: "Open Shortcuts Modal",
      toggleStudy: "Start / End Study Session",
      pauseStudy: "Pause / Resume Study Session",
      endPaperEarly: "End Sample Paper Early",
      recordFullTime: "Record Full Time",
      exportBackup: "Export JSON Backup"
    };
    document.getElementById("shortcutsEditorWrap").innerHTML = `<table><thead><tr><th>Action</th><th>Shortcut</th></tr></thead><tbody>${
      Object.entries(scLabels).map(([k, lbl]) => `<tr><td>${escapeHTML(lbl)}</td><td><input type="text" data-sc-key="${k}" value="${escapeHTML(sc[k] || "")}" style="max-width:180px"></td></tr>`).join("")
    }</tbody></table>`;
    document.querySelectorAll("[data-sc-key]").forEach(inp => {
      inp.onchange = () => {
        state.data.settings.shortcuts[inp.dataset.scKey] = inp.value.trim();
        saveStorage();
        toast("Shortcut saved.");
      };
    });
  }

  function eventComboString(e) {
    const parts = [];
    if (e.ctrlKey) parts.push("Ctrl");
    if (e.altKey) parts.push("Alt");
    if (e.shiftKey) parts.push("Shift");
    let key = e.key;
    if (key.length === 1) key = key.toUpperCase();
    parts.push(key);
    return parts.join("+");
  }

  function checkDaily6pmNotification() {
    if (state.data.settings.daily6pmEnabled === false) return;
    const now = new Date();
    const tISO = todayISO();
    if (now.getHours() >= 18 && state.data.settings.last6pmDate !== tISO) {
      state.data.settings.last6pmDate = tISO;
      saveStorage(false);
      toast("6:00 PM Digest — " + buildPendingDigestText());
    }
  }

  function renderCurrentView() {
    if (state.route === "home") { renderHomeStats(); renderHomeFillers(); syncHudToolbar(); }
    else if (state.route === "studyRoom") renderStudyRoom();
    else if (state.route === "studyLinks") renderStudyLinks();
    else if (state.route === "examSimulator") renderExamSimulator();
    else if (state.route === "samplePapers") renderSamplePapers();
    else if (state.route === "errors") renderErrors();
    else if (state.route === "overview") renderOverview();
    else if (state.route === "graphs") renderGraphs();
    else if (state.route === "wordCloud") renderWordCloud();
    else if (state.route === "assessments") renderAssessments();
    else if (state.route === "boardSchedule") renderBoardSchedule();
    else if (state.route === "sharing") renderSharing();
    else if (state.route === "settings") renderSettingsPage();
  }


  function allErrorTypes() {
    const custom = Array.isArray(state.data.customErrorTypes) ? state.data.customErrorTypes : [];
    return [...ERROR_TYPES, ...custom.filter(t => !ERROR_TYPES.includes(t))];
  }

  function openErrorTypesModal() {
    const custom = Array.isArray(state.data.customErrorTypes) ? state.data.customErrorTypes : [];
    const listHtml = custom.length
      ? custom.map(t => `<div class="row between" style="padding:8px 0;border-bottom:1px solid var(--border)"><span>${escapeHTML(t)}</span><button type="button" class="small danger" data-del-etype="${escapeHTML(t)}">Delete</button></div>`).join("")
      : `<div class="empty">No custom error types added yet. Built-in common types remain available.</div>`;
    openModal("Manage Custom Error Types", `
      <p class="tiny">Add custom error types (shown in <strong>Other</strong> / dropdown) or delete custom ones you created.</p>
      <div class="field"><label for="newErrorTypeName">New error type name</label><div class="row"><input id="newErrorTypeName" type="text" placeholder="e.g. Unit conversion forgot"><button type="button" class="primary" id="btnAddErrorType">Add</button></div></div>
      <div class="divider"></div>
      <h4>Custom error types</h4>
      <div id="customTypesList">${listHtml}</div>
      <div class="row" style="margin-top:14px"><button type="button" id="mClose">Close</button></div>
    `);
    document.getElementById("btnAddErrorType").onclick = () => {
      const val = document.getElementById("newErrorTypeName").value.trim();
      if (!val) { toast("Enter an error type name."); return; }
      if (allErrorTypes().some(x => x.toLowerCase() === val.toLowerCase())) { toast("Error type already exists."); return; }
      state.data.customErrorTypes = [...custom, val];
      saveStorage();
      openErrorTypesModal();
      toast("Custom error type added.");
    };
    document.querySelectorAll("[data-del-etype]").forEach(btn => {
      btn.onclick = () => {
        const target = btn.dataset.delEtype;
        state.data.customErrorTypes = custom.filter(x => x !== target);
        saveStorage();
        openErrorTypesModal();
        toast("Custom error type deleted.");
      };
    });
  }

  function renderQuoteOrbit() {
    const qIdx = Math.abs(Number(state.data.settings.quoteIndex || 0)) % QUOTES.length;
    const prevIdx = (qIdx - 1 + QUOTES.length) % QUOTES.length;
    const nextIdx = (qIdx + 1) % QUOTES.length;
    const slots = [
      { idx: prevIdx, label: "Previous", cls: "side" },
      { idx: qIdx, label: "Active Focus", cls: "center" },
      { idx: nextIdx, label: "Up Next", cls: "side" }
    ];
    document.getElementById("quoteRing").innerHTML = slots.map(s =>
      `<div class="quote-slot ${s.cls}"><span class="tag">${s.label} · #${s.idx + 1}</span><div>${escapeHTML(QUOTES[s.idx])}</div></div>`
    ).join("");
    document.getElementById("quoteCounter").textContent = `${qIdx + 1} / ${QUOTES.length}`;
  }

  function renderHomeFillers() {
    const subs = boardSubjects().slice().sort((a, b) => a.date.localeCompare(b.date));
    const chips = subs.map(s => {
      const d = daysUntilISO(s.date);
      const label = d !== null && d >= 0 ? `${s.name} · ${d}d` : `${s.name} · done`;
      return `<span class="subject-chip">${escapeHTML(label)}</span>`;
    }).join("");
    document.getElementById("homeCountdownStrip").innerHTML = `<div class="subject-pills">${chips}</div>`;
    applyHomeLayout();
  }

  function renderAll() {
    populateSubjectSelects();
    const qIdx = Math.abs(Number(state.data.settings.quoteIndex || 0)) % QUOTES.length;
    renderQuoteOrbit();
    renderCurrentView();
  }

  function bindEvents() {
    document.getElementById("btnOpenShortcuts").onclick = openShortcutsModal;
    document.getElementById("btnOpenSettings").onclick = () => navigate("settings");
    document.getElementById("btnGoHome").onclick = () => navigate("home");
    const homeSetBtn = document.getElementById("homeSettingsCardBtn");
    document.getElementById("pageSetTheme").onchange = e => { applyTheme(e.target.value); saveStorage(); toast("Colour scheme updated."); };
    document.getElementById("pageSetLang").onchange = e => { applyLanguage(e.target.value); saveStorage(); toast("Language updated."); };
    document.getElementById("pageSetSound").onchange = e => { state.data.settings.soundEnabled = e.target.checked; saveStorage(); };
    document.getElementById("pageSetDaily6pm").onchange = e => { state.data.settings.daily6pmEnabled = e.target.checked; saveStorage(); };
    document.getElementById("btnTest6pmNotice").onclick = () => toast("6:00 PM Digest — " + buildPendingDigestText());
    document.getElementById("btnResetHomeLayout").onclick = () => {
      state.data.settings.homeLayout = emptyStore().settings.homeLayout;
      saveStorage(); renderSettingsPage(); applyHomeLayout(); toast("Homepage layout reset.");
    };
    document.getElementById("btnPageExport").onclick = exportBackupJSON;
    document.getElementById("btnPageImport").onclick = () => document.getElementById("pageImportFileInput").click();
    document.getElementById("pageImportFileInput").onchange = e => { if (e.target.files?.[0]) { handleFileImport(e.target.files[0]); e.target.value = ""; } };
    document.getElementById("btnPageWebExtract").onclick = openWebExtractModal;
    document.getElementById("btnPageGoDateSheet").onclick = () => navigate("boardSchedule");
    document.getElementById("btnPageWipeAll").onclick = () => {
      if (document.getElementById("pageConfirmDelete").value.trim() !== "DELETE") { toast("Type DELETE to confirm."); return; }
      state.data = emptyStore(); saveStorage(); populateSubjectSelects(); renderAll(); applyHomeLayout(); applyLanguage("en"); toast("All local data cleared.");
    };
    document.getElementById("btnResetShortcuts").onclick = () => {
      state.data.settings.shortcuts = emptyStore().settings.shortcuts;
      saveStorage(); renderSettingsPage(); toast("Shortcuts reset to defaults.");
    };

    document.querySelectorAll("[data-home-block]").forEach(blk => {
      blk.addEventListener("click", e => {
        if (!state.hudEditing) return;
        e.preventDefault();
        e.stopPropagation();
        state.hudSelectedId = blk.dataset.homeBlock;
        syncHudToolbar();
      }, true);
      blk.addEventListener("dragstart", e => {
        if (!state.hudEditing) return;
        state.hudSelectedId = blk.dataset.homeBlock;
        e.dataTransfer.setData("text/plain", blk.dataset.homeBlock);
      });
      blk.addEventListener("dragover", e => {
        if (!state.hudEditing) return;
        e.preventDefault();
      });
      blk.addEventListener("drop", e => {
        if (!state.hudEditing) return;
        e.preventDefault();
        const fromId = e.dataTransfer.getData("text/plain") || state.hudSelectedId;
        const toId = blk.dataset.homeBlock;
        if (!fromId || !toId || fromId === toId) return;
        const layout = getNormalizedHomeLayout();
        const fromIdx = layout.findIndex(x => x.id === fromId);
        const toIdx = layout.findIndex(x => x.id === toId);
        if (fromIdx < 0 || toIdx < 0) return;
        const [moved] = layout.splice(fromIdx, 1);
        layout.splice(toIdx, 0, moved);
        saveStorage();
        applyHomeLayout();
        syncHudToolbar();
      });
    });
    document.querySelectorAll(".nav-card[data-route]").forEach(b => {
      b.onclick = () => { if (!state.hudEditing) navigate(b.dataset.route); };
    });
    if (homeSetBtn) {
      homeSetBtn.onclick = () => { if (!state.hudEditing) navigate("settings"); };
    }
    document.getElementById("btnEditLiveHud").onclick = enterLiveHudEdit;
    document.getElementById("hudDoneBtn").onclick = exitLiveHudEdit;
    document.getElementById("hudResetAll").onclick = () => {
      state.data.settings.homeLayout = emptyStore().settings.homeLayout;
      saveStorage(); applyHomeLayout(); syncHudToolbar(); toast("HUD layout reset.");
    };
    document.getElementById("hudSpanSelect").onchange = e => {
      const layout = getNormalizedHomeLayout();
      const item = layout.find(x => x.id === state.hudSelectedId);
      if (!item) return;
      item.span = Number(e.target.value) || 12;
      saveStorage(); applyHomeLayout(); syncHudToolbar();
    };
    document.getElementById("hudMinHInput").onchange = e => {
      const layout = getNormalizedHomeLayout();
      const item = layout.find(x => x.id === state.hudSelectedId);
      if (!item) return;
      item.minHeight = Math.max(0, Math.min(600, Number(e.target.value) || 0));
      saveStorage(); applyHomeLayout(); syncHudToolbar();
    };
    document.getElementById("hudToggleVis").onclick = () => {
      const layout = getNormalizedHomeLayout();
      const item = layout.find(x => x.id === state.hudSelectedId);
      if (!item) return;
      item.visible = !item.visible;
      saveStorage(); applyHomeLayout(); syncHudToolbar();
    };
    const shiftHud = dir => {
      const layout = getNormalizedHomeLayout();
      const i = layout.findIndex(x => x.id === state.hudSelectedId);
      const j = i + dir;
      if (i < 0 || j < 0 || j >= layout.length) return;
      [layout[i], layout[j]] = [layout[j], layout[i]];
      saveStorage(); applyHomeLayout(); syncHudToolbar();
    };
    document.getElementById("hudMoveUp").onclick = () => shiftHud(-1);
    document.getElementById("hudMoveDown").onclick = () => shiftHud(1);
    const stepQuote = delta => {
      state.data.settings.quoteIndex = (Number(state.data.settings.quoteIndex || 0) + delta + QUOTES.length) % QUOTES.length;
      saveStorage(false); renderQuoteOrbit();
    };
    document.getElementById("btnNextQuote").onclick = () => stepQuote(1);
    document.getElementById("btnPrevQuote").onclick = () => stepQuote(-1);
    document.getElementById("btnToggleOrbit").onclick = () => {
      state.orbitPaused = !state.orbitPaused;
      document.getElementById("btnToggleOrbit").textContent = state.orbitPaused ? "Resume orbit" : "Pause orbit";
    };
    document.getElementById("btnManageErrorTypes").onclick = openErrorTypesModal;
    document.getElementById("btnUploadStudyData").onclick = () => document.getElementById("studyRoomFileInput").click();
    document.getElementById("studyRoomFileInput").onchange = e => { if (e.target.files?.[0]) { handleFileImport(e.target.files[0]); e.target.value = ""; } };
    document.getElementById("btnExtractWebData").onclick = openWebExtractModal;
    document.getElementById("btnAddManualSession").onclick = () => openStudySessionModal(null);
    document.getElementById("btnStartStudy").onclick = startStudySession;
    document.getElementById("btnPauseStudy").onclick = pauseStudySession;
    document.getElementById("btnResumeStudy").onclick = resumeStudySession;
    document.getElementById("btnEndStudy").onclick = promptEndStudySession;
    document.getElementById("btnNewStudySession").onclick = () => { document.getElementById("studySummaryPanel").hidden = true; };
    ["filterStudySubject", "filterStudySource", "filterStudyDate", "filterStudyMinMin"].forEach(id => { document.getElementById(id).oninput = renderStudyRoom; });
    document.getElementById("btnTestSound").onclick = () => { ensureAudio(); playTone(); toast("Test tone triggered."); };
    document.getElementById("examSoundEnabled").checked = Boolean(state.data.settings.soundEnabled);
    document.getElementById("examVolume").value = String(state.data.settings.soundVolume ?? 0.5);
    document.getElementById("examSoundEnabled").onchange = e => { state.data.settings.soundEnabled = e.target.checked; saveStorage(false); };
    document.getElementById("examVolume").oninput = e => { state.data.settings.soundVolume = Number(e.target.value); saveStorage(false); };
    document.getElementById("btnStartExam").onclick = startExamSession;
    document.getElementById("btnEndEarly").onclick = () => finishExamFlow("early");
    document.getElementById("btnRecordFull").onclick = () => finishExamFlow("full");
    document.getElementById("btnTerminateExam").onclick = () => finishExamFlow("terminate");
    document.getElementById("btnDismissAlert").onclick = () => { state.activeNotice = null; document.getElementById("examAlertBanner").hidden = true; };
    document.getElementById("btnAddPaper").onclick = () => openPaperModal(null);
    ["paperFilterSubject", "paperFilterGraded", "paperFilterCredited", "paperFilterMinPct"].forEach(id => { document.getElementById(id).oninput = renderSamplePapers; });
    document.getElementById("btnAddError").onclick = () => openErrorModal(null);
    ["errFilterSubject", "errFilterStatus", "errFilterType", "errSearch"].forEach(id => { document.getElementById(id).oninput = renderErrors; });
    ["analyticsRange", "rangeStart", "rangeEnd"].forEach(id => { document.getElementById(id).onchange = renderOverview; });
    document.getElementById("btnEditAssessments").onclick = openAssessmentsModal;
    document.getElementById("btnAddBoardSubject").onclick = () => openSubjectModal(null);
    document.getElementById("btnResetBoardSchedule").onclick = () => { state.data.dateSheets.board = DEFAULT_BOARD_SCHEDULE.map(s => ({ ...s })); saveStorage(); populateSubjectSelects(); renderBoardSchedule(); toast("Reset to default Board schedule."); };
    document.getElementById("btnSaveShareLink").onclick = () => { const valid = validateHTTPS(document.getElementById("shareLinkInput").value); if (!valid) { toast("Enter a valid HTTPS URL."); return; } state.data.settings.shareLink = valid; saveStorage(); renderSharing(); toast("Link saved."); };
    document.getElementById("btnPreviewProgress").onclick = renderSharing;
    document.getElementById("btnCopyProgress").onclick = async () => {
      const report = buildProgressReport(); document.getElementById("sharePreview").value = report; const fb = document.getElementById("shareFeedback");
      try { await navigator.clipboard.writeText(report); fb.hidden = false; fb.className = "notice ok"; fb.textContent = "Progress copied to clipboard."; }
      catch { fb.hidden = false; fb.className = "notice"; fb.textContent = "Clipboard blocked. Copy manually from the preview box below."; }
    };
    document.getElementById("btnOpenSavedLink").onclick = () => { const valid = validateHTTPS(state.data.settings.shareLink); if (!valid) { toast("Save a valid HTTPS link first."); return; } const win = window.open(valid, "_blank", "noopener,noreferrer"); if (!win) toast("Popup blocked."); };
    const totalMinEl = document.getElementById("examTotalMin");
    const readMinEl = document.getElementById("examReadMin");
    const writeMinEl = document.getElementById("examWriteMin");
    totalMinEl.oninput = () => {
      const t = Number(totalMinEl.value);
      const r = Number(readMinEl.value) || 0;
      if (totalMinEl.value.trim() !== "" && Number.isFinite(t) && t > 0) {
        writeMinEl.value = String(Math.max(1, Math.round(t - r)));
      }
    };

        const pyqInputs = ["pyqOrigMax", "pyqDelMarks", "pyqOrigMin", "examReadMin"];
    const updatePyqPreview = () => {
      const res = computePyqScale();
      const el = document.getElementById("pyqScalePreview");
      if (!el) return;
      el.textContent = res
        ? `Scaled max: ${res.adjMax} · Rounded total: ${res.roundedTotal} min (Writing: ${res.writeMin} min)`
        : "Enter original marks, deleted marks, and original minutes to preview scaled max & 5-min rounded time.";
    };
    pyqInputs.forEach(id => { document.getElementById(id).oninput = updatePyqPreview; });
    document.getElementById("btnApplyPyqScale").onclick = () => {
      const res = computePyqScale();
      if (!res) { toast("Check original marks, deleted marks, and minutes."); return; }
      document.getElementById("examMaxMarks").value = String(res.adjMax);
      document.getElementById("examTotalMin").value = String(res.roundedTotal);
      document.getElementById("examWriteMin").value = String(res.writeMin);
      updatePyqPreview();
      toast(`Applied ${res.adjMax} marks & ${res.roundedTotal} min (rounded to 5).`);
    };

    const toggleFocusMode = () => {
      document.body.classList.toggle("focus-mode");
      toast(document.body.classList.contains("focus-mode") ? "Focus mode ON (press F to exit)." : "Focus mode OFF.");
    };
    document.getElementById("btnFocusStudy").onclick = toggleFocusMode;
    document.getElementById("btnFocusExam").onclick = toggleFocusMode;

    document.addEventListener("keydown", e => {
      if (e.key === "Escape") {
        if (!document.getElementById("modalBackdrop").hidden) closeModal();
        else if (document.body.classList.contains("focus-mode")) toggleFocusMode();
        return;
      }

      const tag = (e.target && e.target.tagName) || "";
      const typing = ["INPUT", "TEXTAREA", "SELECT"].includes(tag);
      const modalOpen = !document.getElementById("modalBackdrop").hidden;

      // Alt + Shift + 1..5 theme switch
      if (e.altKey && e.shiftKey) {
        const digitMap = { "1": 0, "2": 1, "3": 2, "4": 3, "5": 4, "!": 0, "@": 1, "#": 2, "$": 3, "%": 4 };
        if (Object.prototype.hasOwnProperty.call(digitMap, e.key)) {
          e.preventDefault();
          const key = THEME_KEYS[digitMap[e.key]];
          if (key) { applyTheme(key); saveStorage(); toast(`Theme: ${THEMES[key].label}`); }
          return;
        }
      }

      if (typing || modalOpen) return;

      const sc = { ...emptyStore().settings.shortcuts, ...(state.data.settings.shortcuts || {}) };
      const combo = eventComboString(e).toLowerCase();
      const match = k => sc[k] && sc[k].trim().toLowerCase() === combo;

      if (match("home")) { e.preventDefault(); navigate("home"); return; }
      if (match("studyRoom")) { e.preventDefault(); navigate("studyRoom"); return; }
      if (match("studyLinks")) { e.preventDefault(); navigate("studyLinks"); return; }
      if (match("analytics")) { e.preventDefault(); navigate("overview"); return; }
      if (match("shortcuts")) { e.preventDefault(); openShortcutsModal(); return; }
      if (match("exportBackup")) { e.preventDefault(); exportBackupJSON(); return; }
      if (match("toggleStudy")) {
        e.preventDefault();
        if (state.data.activeStudy) promptEndStudySession();
        else { navigate("studyRoom"); startStudySession(); }
        return;
      }
      if (match("pauseStudy")) {
        e.preventDefault();
        const s = state.data.activeStudy;
        if (!s) { toast("No active study session."); return; }
        if (s.state === "running") pauseStudySession();
        else if (s.state === "paused") resumeStudySession();
        return;
      }
      if (match("endPaperEarly")) {
        e.preventDefault();
        if (state.data.activeExam) finishExamFlow("early");
        else toast("No active sample paper session.");
        return;
      }
      if (match("recordFullTime")) {
        e.preventDefault();
        if (state.data.activeExam) finishExamFlow("full");
        else toast("No active sample paper session.");
        return;
      }
      if (e.key.toLowerCase() === "f" && !e.altKey && !e.shiftKey && !e.ctrlKey && (state.route === "studyRoom" || state.route === "examSimulator")) {
        e.preventDefault(); toggleFocusMode();
      }
    });

    window.addEventListener("beforeunload", e => {
      if (state.data.activeStudy || state.data.activeExam) {
        e.preventDefault();
        e.returnValue = "";
      }
    });
  }

  initData();
  check24hPendingDigest();
  applyTheme(state.data.settings.theme || "oled");
  bindEvents();
  navigate("home");
  renderAll();
  applyLanguage(state.data.settings.language || "en");
  applyHomeLayout();
  checkDaily6pmNotification();
  state.timerHandle = setInterval(() => {
    if (state.data.activeStudy && state.route === "studyRoom") document.getElementById("studyTimerDisplay").textContent = fmtHMS(getActiveStudySeconds(state.data.activeStudy));
    if (state.data.activeExam) tickExamClock();
    checkDaily6pmNotification();
  }, 1000);
  state.orbitHandle = setInterval(() => {
    if (!state.orbitPaused && state.route === "home") {
      state.data.settings.quoteIndex = (Number(state.data.settings.quoteIndex || 0) + 1) % QUOTES.length;
      renderQuoteOrbit();
    }
  }, 9000);
})();
</script>
</body>
</html>


