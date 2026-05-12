[Pedagogische-thermometer-volledig-fixed4.html](https://github.com/user-attachments/files/27656993/Pedagogische-thermometer-volledig-fixed4.html)
# rafbuckx.github.io
Pedagogische Thermometer
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pedagogische Thermometer</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Barlow+Condensed:wght@600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --blue-dark: #1a3a6b;
    --blue-mid: #2356a8;
    --blue-light: #e8f0fb;
    --teal-bg: #dff0ee;
    --green: #2e7d32;
    --green-light: #4caf50;
    --amber: #f59e0b;
    --red: #d32f2f;
    --text: #1a1a2e;
    --border: #b0c4de;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Nunito', sans-serif;
    background: #b8cfe8;
    color: var(--text);
    min-height: 100vh;
  }

  /* ── NAV BAR ── */
  .navbar {
    background: var(--blue-dark);
    padding: 0 24px;
    display: flex;
    align-items: center;
    gap: 0;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 12px rgba(0,0,0,0.3);
  }
  .navbar-brand {
    color: #fff;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 20px;
    font-weight: 800;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 14px 0;
    margin-right: 24px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .nav-tabs {
    display: flex;
    gap: 2px;
    flex: 1;
  }
  .nav-tab {
    padding: 14px 20px;
    color: rgba(255,255,255,0.65);
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    border-bottom: 3px solid transparent;
    transition: all 0.2s;
    user-select: none;
    white-space: nowrap;
  }
  .nav-tab:hover { color: rgba(255,255,255,0.9); }
  .nav-tab.active {
    color: #fff;
    border-bottom-color: #60a5fa;
  }
  .nav-actions {
    display: flex;
    gap: 8px;
    align-items: center;
  }
  .btn-print {
    background: rgba(255,255,255,0.15);
    color: #fff;
    border: 1px solid rgba(255,255,255,0.3);
    border-radius: 8px;
    padding: 7px 14px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.2s;
    font-family: 'Nunito', sans-serif;
  }
  .btn-print:hover { background: rgba(255,255,255,0.25); }

  /* ── VIEWS ── */
  .view { display: none; }
  .view.active { display: block; }

  /* ══════════════════════════════
     INTRO VIEW
  ══════════════════════════════ */
  .intro-shell {
    max-width: 780px;
    margin: 32px auto;
    padding: 0 16px 48px;
    display: flex;
    flex-direction: column;
    gap: 20px;
  }
  .intro-hero {
    background: var(--blue-dark);
    border-radius: 20px;
    padding: 40px 40px 32px;
    display: flex;
    align-items: center;
    gap: 40px;
    color: #fff;
    box-shadow: 0 8px 32px rgba(0,0,0,0.25);
  }
  .intro-hero-text h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 38px;
    font-weight: 800;
    letter-spacing: 2px;
    text-transform: uppercase;
    line-height: 1.1;
    margin-bottom: 12px;
  }
  .intro-hero-text p {
    font-size: 14px;
    color: rgba(255,255,255,0.8);
    line-height: 1.65;
    max-width: 360px;
  }
  .intro-hero-thermo { flex-shrink: 0; }
  .intro-cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
  }
  .intro-card {
    background: #fff;
    border-radius: 14px;
    padding: 18px 18px;
    border-top: 5px solid var(--blue-mid);
    box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  }
  .intro-card h3 {
    font-size: 12px;
    font-weight: 800;
    color: var(--blue-dark);
    text-transform: uppercase;
    letter-spacing: 0.8px;
    margin-bottom: 8px;
  }
  .intro-card p {
    font-size: 12.5px;
    color: #445;
    line-height: 1.6;
  }
  .intro-levels {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .intro-level {
    background: #fff;
    border-radius: 14px;
    padding: 16px 20px;
    display: flex;
    gap: 16px;
    align-items: flex-start;
    box-shadow: 0 2px 10px rgba(0,0,0,0.07);
  }
  .intro-level-dot {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 10px;
    font-weight: 800;
    color: #fff;
    text-align: center;
    line-height: 1.2;
  }
  .intro-level h4 { font-size: 14px; font-weight: 800; margin-bottom: 5px; }
  .intro-level p { font-size: 12px; color: #445; line-height: 1.6; }
  .intro-cta {
    display: flex;
    justify-content: center;
    padding: 8px 0;
  }
  .btn-start {
    background: var(--blue-mid);
    color: #fff;
    border: none;
    border-radius: 50px;
    padding: 14px 40px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
    cursor: pointer;
    box-shadow: 0 4px 18px rgba(35,86,168,0.35);
    transition: transform 0.15s, box-shadow 0.15s;
  }
  .btn-start:hover {
    transform: translateY(-2px);
    box-shadow: 0 7px 24px rgba(35,86,168,0.45);
  }

  /* ══════════════════════════════
     FORMULIER VIEW
  ══════════════════════════════ */
  .form-shell {
    max-width: 820px;
    margin: 28px auto;
    padding: 0 16px 48px;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  /* Meta bar */
  .meta-bar {
    background: #fff;
    border-radius: 14px;
    padding: 14px 20px;
    display: flex;
    gap: 12px;
    align-items: center;
    box-shadow: 0 2px 10px rgba(0,0,0,0.08);
    flex-wrap: wrap;
  }
  .meta-field {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12.5px;
    font-weight: 700;
    color: var(--blue-dark);
    flex: 1;
    min-width: 160px;
  }
  .meta-field input {
    border: none;
    border-bottom: 2px solid var(--border);
    background: transparent;
    font-family: 'Nunito', sans-serif;
    font-size: 13px;
    padding: 3px 6px;
    flex: 1;
    outline: none;
    color: var(--text);
    transition: border-color 0.2s;
  }
  .meta-field input:focus { border-bottom-color: var(--blue-mid); }

  /* Main form row */
  .form-main-row {
    display: flex;
    gap: 14px;
    align-items: stretch;
  }

  /* Thermometer panel */
  .thermo-panel {
    background: #fff;
    border-radius: 14px;
    border: 2.5px solid var(--blue-mid);
    padding: 20px 16px;
    width: 190px;
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  }
  .thermo-panel-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 22px;
    font-weight: 800;
    color: var(--blue-dark);
    align-self: flex-start;
  }
  .thermo-interactive {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
  }
  .level-option {
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    padding: 4px;
    border-radius: 10px;
    transition: background 0.15s;
  }
  .level-option:hover { background: rgba(0,0,0,0.04); }
  .level-checkbox {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2.5px solid #ccc;
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
    background: #fff;
  }
  .level-checkbox.checked {
    border-color: #fff;
    box-shadow: 0 0 0 3px rgba(0,0,0,0.15);
  }
  .level-checkbox.checked::after {
    content: '✓';
    color: #fff;
    font-size: 14px;
    font-weight: 900;
  }
  .level-badge {
    flex: 1;
    padding: 9px 10px;
    border-radius: 9px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 14.5px;
    font-weight: 700;
    color: #fff;
    text-align: center;
    opacity: 0.45;
    transition: opacity 0.2s, transform 0.15s, box-shadow 0.15s;
    box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    line-height: 1.25;
  }
  .level-option.selected .level-badge {
    opacity: 1;
    transform: scale(1.04);
    box-shadow: 0 4px 14px rgba(0,0,0,0.2);
  }
  .level-option.selected .level-checkbox.checked { background: transparent; }
  .badge-red   { background: var(--red); }
  .badge-amber { background: var(--amber); }
  .badge-green { background: var(--green); }
  .opt-red   .level-checkbox.checked  { border-color: var(--red);   background: var(--red); }
  .opt-amber .level-checkbox.checked  { border-color: var(--amber); background: var(--amber); }
  .opt-green .level-checkbox.checked  { border-color: var(--green); background: var(--green); }

  /* Live SVG thermometer */
  .thermo-live { margin: 4px 0; }

  /* Toelichting panel */
  .toelichting-panel {
    background: #fff;
    border-radius: 14px;
    border: 2.5px solid var(--blue-mid);
    padding: 18px 20px;
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 12px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  }
  .panel-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 22px;
    font-weight: 800;
    color: var(--blue-dark);
  }
  .panel-subtitle {
    font-size: 12px;
    color: #667;
    font-weight: 600;
    font-style: italic;
    margin-top: -4px;
  }
  .panel-textarea {
    flex: 1;
    border: 1.5px solid var(--border);
    border-radius: 10px;
    padding: 12px 14px;
    font-family: 'Nunito', sans-serif;
    font-size: 13px;
    color: var(--text);
    resize: none;
    min-height: 160px;
    outline: none;
    line-height: 1.7;
    transition: border-color 0.2s;
    background: #fafbff;
  }
  .panel-textarea:focus { border-color: var(--blue-mid); background: #fff; }

  /* Two-col row */
  .form-two-col {
    display: flex;
    gap: 14px;
  }
  .form-two-col .toelichting-panel {
    flex: 1;
  }
  .form-two-col .panel-textarea { min-height: 90px; }

  /* Teamreflectie */
  .reflectie-panel {
    background: #fff;
    border-radius: 14px;
    border: 2.5px solid var(--blue-mid);
    padding: 18px 20px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  }
  .reflectie-cols {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-top: 14px;
  }
  .reflectie-col label {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    font-weight: 700;
    color: var(--blue-dark);
    margin-bottom: 8px;
  }
  .reflectie-col label .dot {
    width: 11px;
    height: 11px;
    border-radius: 50%;
    flex-shrink: 0;
  }
  .dot-green  { background: var(--green); }
  .dot-amber  { background: var(--amber); }
  .dot-blue   { background: var(--blue-mid); }

  /* Save button */
  .form-actions {
    display: flex;
    gap: 12px;
    justify-content: flex-end;
    align-items: center;
  }
  .btn-reset {
    background: transparent;
    border: 2px solid var(--border);
    border-radius: 10px;
    padding: 10px 22px;
    font-family: 'Nunito', sans-serif;
    font-size: 13px;
    font-weight: 700;
    color: #667;
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-reset:hover { border-color: var(--red); color: var(--red); }
  .btn-save {
    background: var(--blue-mid);
    color: #fff;
    border: none;
    border-radius: 10px;
    padding: 12px 32px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 17px;
    font-weight: 700;
    letter-spacing: 0.5px;
    cursor: pointer;
    box-shadow: 0 4px 14px rgba(35,86,168,0.3);
    transition: transform 0.15s, box-shadow 0.15s;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .btn-save:hover {
    transform: translateY(-1px);
    box-shadow: 0 6px 20px rgba(35,86,168,0.4);
  }
  .save-toast {
    background: var(--green);
    color: #fff;
    border-radius: 10px;
    padding: 10px 18px;
    font-size: 13px;
    font-weight: 700;
    display: none;
    align-items: center;
    gap: 6px;
  }
  .save-toast.show { display: flex; }

  /* ══════════════════════════════
     GESCHIEDENIS VIEW
  ══════════════════════════════ */
  .history-shell {
    max-width: 820px;
    margin: 28px auto;
    padding: 0 16px 48px;
  }
  .history-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 16px;
    flex-wrap: wrap;
    gap: 10px;
  }
  .history-header h2 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 26px;
    font-weight: 800;
    color: var(--blue-dark);
    letter-spacing: 1px;
  }
  .btn-export {
    background: #fff;
    border: 2px solid var(--blue-mid);
    border-radius: 10px;
    padding: 8px 18px;
    font-family: 'Nunito', sans-serif;
    font-size: 12px;
    font-weight: 700;
    color: var(--blue-mid);
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-export:hover { background: var(--blue-light); }
  .history-empty {
    background: #fff;
    border-radius: 14px;
    padding: 40px;
    text-align: center;
    color: #889;
    font-size: 14px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.07);
  }
  .history-empty .big { font-size: 48px; margin-bottom: 12px; }
  .history-list {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .history-card {
    background: #fff;
    border-radius: 14px;
    padding: 0;
    box-shadow: 0 2px 10px rgba(0,0,0,0.08);
    overflow: hidden;
    border: 2px solid transparent;
    transition: border-color 0.2s;
  }
  .history-card:hover { border-color: var(--blue-mid); }
  .history-card-header {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 14px 18px;
    cursor: pointer;
  }
  .history-level-badge {
    padding: 5px 14px;
    border-radius: 50px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 13px;
    font-weight: 700;
    color: #fff;
    flex-shrink: 0;
    white-space: nowrap;
  }
  .history-card-meta {
    flex: 1;
  }
  .history-card-meta .subject {
    font-size: 14px;
    font-weight: 800;
    color: var(--blue-dark);
  }
  .history-card-meta .detail {
    font-size: 11.5px;
    color: #889;
    margin-top: 2px;
  }
  .history-card-actions {
    display: flex;
    gap: 6px;
  }
  .btn-icon {
    background: none;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 5px 10px;
    font-size: 13px;
    cursor: pointer;
    transition: all 0.2s;
    color: #667;
  }
  .btn-icon:hover { border-color: var(--blue-mid); color: var(--blue-mid); }
  .btn-icon.delete:hover { border-color: var(--red); color: var(--red); }
  .history-card-body {
    padding: 0 18px 16px;
    display: none;
    border-top: 1.5px dashed var(--border);
    margin-top: 0;
  }
  .history-card-body.open { display: block; }
  .history-body-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    padding-top: 14px;
  }
  .history-field label {
    font-size: 11px;
    font-weight: 800;
    color: var(--blue-dark);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 4px;
    display: block;
  }
  .history-field p {
    font-size: 12.5px;
    color: #334;
    line-height: 1.55;
    white-space: pre-wrap;
  }
  .history-field.full { grid-column: 1/-1; }

  /* Stats bar */
  .stats-bar {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
    margin-bottom: 20px;
  }
  .stat-card {
    background: #fff;
    border-radius: 14px;
    padding: 14px 16px;
    text-align: center;
    box-shadow: 0 2px 10px rgba(0,0,0,0.07);
  }
  .stat-card .stat-number {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 32px;
    font-weight: 800;
    line-height: 1;
  }
  .stat-card .stat-label {
    font-size: 11px;
    color: #889;
    font-weight: 700;
    margin-top: 4px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .stat-total { color: var(--blue-dark); }
  .stat-green { color: var(--green); }
  .stat-amber { color: #b45309; }
  .stat-red   { color: var(--red); }

  /* ── Print ── */
  @media print {
    .navbar, .form-actions, .history-card-actions, .stats-bar { display: none !important; }
    body { background: white; }
    .view { display: block !important; }
    .view:not(.print-target) { display: none !important; }
  }

  /* ── Responsive tweaks ── */
  @media (max-width: 640px) {
    .intro-hero { flex-direction: column; gap: 20px; }
    .intro-cards { grid-template-columns: 1fr; }
    .form-main-row { flex-direction: column; }
    .thermo-panel { width: 100%; flex-direction: row; flex-wrap: wrap; }
    .form-two-col { flex-direction: column; }
    .reflectie-cols { grid-template-columns: 1fr; }
    .stats-bar { grid-template-columns: repeat(2, 1fr); }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav class="navbar">
  <div class="navbar-brand">🌡️ Pedagogische Thermometer</div>
  <div class="nav-tabs">
    <div class="nav-tab active" data-view="intro" onclick="switchView('intro')">Info</div>
    <div class="nav-tab" data-view="formulier" onclick="switchView('formulier')">✏️ Meten</div>
    <div class="nav-tab" data-view="geschiedenis" onclick="switchView('geschiedenis')">📋 Geschiedenis</div>
  </div>
  <div class="nav-actions">
    <button class="btn-print" onclick="printCurrent()">🖨️ Afdrukken</button>
  </div>
</nav>

<!-- ══════════ VIEW: INTRO ══════════ -->
<div id="view-intro" class="view active">
  <div class="intro-shell">
    <div class="intro-hero">
      <div class="intro-hero-text">
        <h1>Pedagogische<br>Thermometer</h1>
        <p>Een praktisch hulpmiddel om pedagogisch handelen binnen de groep <strong>zichtbaar, bespreekbaar en eenduidig</strong> te maken. Vul de thermometer in bij elke overdracht en bespreek de uitkomsten tijdens het teamoverleg.</p>
      </div>
      <div class="intro-hero-thermo">
        <svg width="72" height="260" viewBox="0 0 80 280" xmlns="http://www.w3.org/2000/svg">
          <rect x="30" y="20" width="20" height="200" rx="10" fill="rgba(0,0,0,0.12)"/>
          <rect x="28" y="18" width="24" height="200" rx="12" fill="#e8e8e8" stroke="#bbb" stroke-width="2"/>
          <g stroke="#999" stroke-width="1.2">
            <line x1="20" y1="48"  x2="28" y2="48"/>
            <line x1="20" y1="68"  x2="28" y2="68"/>
            <line x1="20" y1="88"  x2="28" y2="88"/>
            <line x1="20" y1="108" x2="28" y2="108"/>
            <line x1="20" y1="128" x2="28" y2="128"/>
            <line x1="20" y1="148" x2="28" y2="148"/>
            <line x1="20" y1="168" x2="28" y2="168"/>
            <line x1="20" y1="188" x2="28" y2="188"/>
            <line x1="20" y1="208" x2="28" y2="208"/>
          </g>
          <rect x="32" y="148" width="16" height="72" rx="2" fill="#2e7d32"/>
          <rect x="32" y="98"  width="16" height="50" rx="0" fill="#f59e0b"/>
          <rect x="32" y="28"  width="16" height="70" rx="8" fill="#d32f2f"/>
          <rect x="28" y="18" width="24" height="200" rx="12" fill="none" stroke="#999" stroke-width="2"/>
          <circle cx="40" cy="248" r="22" fill="#1a3a1a" stroke="#555" stroke-width="2"/>
          <circle cx="40" cy="248" r="17" fill="#2e7d32"/>
          <circle cx="34" cy="242" r="4" fill="rgba(255,255,255,0.35)"/>
          <ellipse cx="40" cy="22" rx="12" ry="7" fill="rgba(255,255,255,0.5)" stroke="#bbb" stroke-width="1.5"/>
        </svg>
      </div>
    </div>

    <div class="intro-cards">
      <div class="intro-card">
        <h3>🎯 Doel</h3>
        <p>Met de pedagogische thermometer maak je zichtbaar of begeleiders consistent in één lijn handelen binnen de behandelgroep.</p>
      </div>
      <div class="intro-card">
        <h3>💬 Gesprek</h3>
        <p>De thermometer is geen beoordelingsinstrument, maar een aanleiding voor een open en constructief teamgesprek.</p>
      </div>
      <div class="intro-card">
        <h3>🔄 Gebruik</h3>
        <p>Vul de thermometer in bij elke overdracht en bespreek bevindingen regelmatig met het team tijdens reflectie.</p>
      </div>
    </div>

    <div class="intro-levels">
      <div class="intro-level">
        <div class="intro-level-dot" style="background:var(--green)">EEN&shy;<br>DUIDIG</div>
        <div>
          <h4 style="color:var(--green)">🟢 Eenduidig: Volgens afspraak</h4>
          <p>Alle begeleiders handelen vanuit dezelfde afspraken, methoden en pedagogische visie. Er is sprake van voorspelbare structuur voor de cliënt. De teamafspraken worden actief toegepast en gevolgd, waarbij er ruimte blijft om kleine aanpassingen te doen als de situatie daarom vraagt.</p>
        </div>
      </div>
      <div class="intro-level">
        <div class="intro-level-dot" style="background:var(--amber)">NOG<br>NIET</div>
        <div>
          <h4 style="color:#b45309">🟡 Nog niet eenduidig: Aandacht nodig</h4>
          <p>Je ziet dat begeleiders soms verschillend handelen. Afspraken worden niet altijd hetzelfde toegepast of zijn niet voor iedereen even duidelijk. Dit is geen groot probleem, maar wel een signaal dat het goed is om hier samen over in gesprek te gaan.</p>
        </div>
      </div>
      <div class="intro-level">
        <div class="intro-level-dot" style="background:var(--red)">INCON&shy;<br>SISTENT</div>
        <div>
          <h4 style="color:var(--red)">🔴 Inconsistent: Actie vereist</h4>
          <p>Begeleiders pakken situaties vaak verschillend aan. Dit kan voor cliënten verwarrend zijn en een onveilig gevoel geven. Het is daarom belangrijk om hier samen naar te kijken, duidelijke afspraken te maken en waar nodig hulp in te schakelen van een leidinggevende of gedragsdeskundige.</p>
        </div>
      </div>
    </div>

    <div class="intro-cta">
      <button class="btn-start" onclick="switchView('formulier')">▶ Nieuwe meting starten</button>
    </div>
  </div>
</div>

<!-- ══════════ VIEW: FORMULIER ══════════ -->
<div id="view-formulier" class="view">
  <div class="form-shell">

    <!-- Meta bar -->
    <div class="meta-bar">
      <div class="meta-field" style="flex:3;min-width:200px">
        <span>📌 Situatie / onderwerp:</span>
        <input type="text" id="f-subject" placeholder="bijv. grenzen stellen, dagstructuur…">
      </div>
      <div class="meta-field" style="flex:1.5">
        <span>📅 Datum:</span>
        <input type="date" id="f-date">
      </div>
      <div class="meta-field" style="flex:2">
        <span>👤 Ingevuld door:</span>
        <input type="text" id="f-author" placeholder="naam begeleider">
      </div>
    </div>

    <!-- Main row: thermometer + toelichting -->
    <div class="form-main-row">
      <div class="thermo-panel">
        <div class="thermo-panel-title">Meten</div>

        <!-- Live SVG -->
        <svg id="thermo-live" class="thermo-live" width="56" height="190" viewBox="0 0 56 190" xmlns="http://www.w3.org/2000/svg">
          <rect x="18" y="8" width="20" height="130" rx="10" fill="rgba(0,0,0,0.1)"/>
          <rect x="16" y="6" width="24" height="130" rx="12" fill="#e8e8e8" stroke="#bbb" stroke-width="1.5"/>
          <g stroke="#bbb" stroke-width="1">
            <line x1="10" y1="24" x2="16" y2="24"/>
            <line x1="10" y1="40" x2="16" y2="40"/>
            <line x1="10" y1="56" x2="16" y2="56"/>
            <line x1="10" y1="72" x2="16" y2="72"/>
            <line x1="10" y1="88" x2="16" y2="88"/>
            <line x1="10" y1="104" x2="16" y2="104"/>
            <line x1="10" y1="120" x2="16" y2="120"/>
          </g>
          <!-- fill segments — updated by JS -->
          <rect id="fill-green" x="20" y="88"  width="12" height="50" rx="2" fill="#2e7d32" opacity="0.35"/>
          <rect id="fill-amber" x="20" y="52"  width="12" height="36" fill="#f59e0b" opacity="0.35"/>
          <rect id="fill-red"   x="20" y="10"  width="12" height="42" rx="6" fill="#d32f2f" opacity="0.35"/>
          <rect x="16" y="6" width="24" height="130" rx="12" fill="none" stroke="#999" stroke-width="1.5"/>
          <circle cx="28" cy="163" r="18" fill="#1a3a1a" stroke="#555" stroke-width="1.5"/>
          <circle id="bulb-fill" cx="28" cy="163" r="13" fill="#2e7d32"/>
          <circle cx="23" cy="158" r="3.5" fill="rgba(255,255,255,0.35)"/>
        </svg>

        <!-- Options -->
        <div class="thermo-interactive">
          <div class="level-option opt-red" data-level="red" onclick="selectLevel('red')">
            <div class="level-checkbox" id="cb-red"></div>
            <div class="level-badge badge-red">Inconsistent</div>
          </div>
          <div class="level-option opt-amber" data-level="amber" onclick="selectLevel('amber')">
            <div class="level-checkbox" id="cb-amber"></div>
            <div class="level-badge badge-amber">Nog niet<br>eenduidig</div>
          </div>
          <div class="level-option opt-green" data-level="green" onclick="selectLevel('green')">
            <div class="level-checkbox" id="cb-green"></div>
            <div class="level-badge badge-green">Eenduidig</div>
          </div>
        </div>
      </div>

      <!-- Toelichting -->
      <div class="toelichting-panel">
        <div class="panel-title">Toelichting</div>
        <div class="panel-subtitle">Waarom staat de thermometer op dit niveau? Wat viel op?</div>
        <textarea class="panel-textarea" id="f-toelichting" placeholder="Beschrijf kort wat je hebt waargenomen in de groep of bij je collega's…"></textarea>
      </div>
    </div>

    <!-- Teamreflectie -->
    <div class="reflectie-panel toelichting-panel">
      <div class="panel-title" style="font-size:20px">Teamreflectie</div>
      <div class="reflectie-cols">
        <div class="reflectie-col">
          <label><span class="dot dot-green"></span>Wat ging er goed?</label>
          <textarea class="panel-textarea" id="f-goed" placeholder="Positieve momenten, successen…"></textarea>
        </div>
        <div class="reflectie-col">
          <label><span class="dot dot-amber"></span>Wat kan beter?</label>
          <textarea class="panel-textarea" id="f-beter" placeholder="Verbeterpunten, knelpunten…"></textarea>
        </div>
        <div class="reflectie-col">
          <label><span class="dot dot-blue"></span>Afstemming & leerpunten</label>
          <textarea class="panel-textarea" id="f-leer" placeholder="Wat leren we als team hiervan?"></textarea>
        </div>
      </div>
    </div>

    <!-- Actions -->
    <div class="form-actions">
      <div class="save-toast" id="save-toast">✅ Meting opgeslagen!</div>
      <button class="btn-reset" onclick="resetForm()">↺ Nieuw formulier</button>
      <button class="btn-save" onclick="saveEntry()">💾 Opslaan in geschiedenis</button>
    </div>

  </div>
</div>

<!-- ══════════ VIEW: GESCHIEDENIS ══════════ -->
<div id="view-geschiedenis" class="view">
  <div class="history-shell">
    <div class="history-header">
      <h2>📋 Geschiedenis</h2>
      <button class="btn-export" onclick="exportCSV()">⬇️ Exporteer als CSV</button>
    </div>

    <div class="stats-bar" id="stats-bar"></div>
    <div id="history-list"></div>
  </div>
</div>

<script>
  // ── State ──
  let currentLevel = null;
  const STORAGE_KEY = 'ped_thermo_entries';
  const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbyYeON3YPA51o3n9jYF9KY_kzMFqETBf-y0N2RC7xwvkHPSBc5TniYc6kY4908MSqopIw/exec";

  // ── Init ──
  document.addEventListener('DOMContentLoaded', () => {
    document.getElementById('f-date').value = todayISO();
    renderHistory();
  });

  // ── View switching ──
  function switchView(name) {
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
    document.getElementById('view-' + name).classList.add('active');
    document.querySelector('[data-view="' + name + '"]').classList.add('active');
    if (name === 'geschiedenis') renderHistory();
  }

  // ── Level selection ──
  function selectLevel(level) {
    currentLevel = level;
    ['red','amber','green'].forEach(l => {
      const opt = document.querySelector('.opt-' + l);
      const cb  = document.getElementById('cb-' + l);
      if (l === level) {
        opt.classList.add('selected');
        cb.classList.add('checked');
      } else {
        opt.classList.remove('selected');
        cb.classList.remove('checked');
      }
    });
    updateThermoSVG(level);
  }

  function updateThermoSVG(level) {
    const colors = { red: '#d32f2f', amber: '#f59e0b', green: '#2e7d32' };
    const c = colors[level] || '#2e7d32';

    const fillGreen = document.getElementById('fill-green');
    const fillAmber = document.getElementById('fill-amber');
    const fillRed   = document.getElementById('fill-red');
    const bulb      = document.getElementById('bulb-fill');

    // Reset opacity
    fillGreen.setAttribute('opacity', '0.25');
    fillAmber.setAttribute('opacity', '0.25');
    fillRed.setAttribute('opacity', '0.25');

    if (level === 'green') {
      fillGreen.setAttribute('opacity', '1');
      fillAmber.setAttribute('opacity', '0.25');
      fillRed.setAttribute('opacity', '0.15');
    } else if (level === 'amber') {
      fillGreen.setAttribute('opacity', '0.25');
      fillAmber.setAttribute('opacity', '1');
      fillRed.setAttribute('opacity', '0.25');
    } else if (level === 'red') {
      fillGreen.setAttribute('opacity', '0.15');
      fillAmber.setAttribute('opacity', '0.35');
      fillRed.setAttribute('opacity', '1');
    }
    bulb.setAttribute('fill', c);
  }

  // ── Save ──
 function saveEntry() {
  if (!currentLevel) {
    alert('Selecteer eerst een niveau (rood, oranje of groen).');
    return;
  }

  const entry = {
    date: document.getElementById('f-date').value || todayISO(),
    author: document.getElementById('f-author').value.trim(),
    subject: document.getElementById('f-subject').value.trim(),
    level: currentLevel,
    toelichting: document.getElementById('f-toelichting').value.trim(),
    goed: document.getElementById('f-goed').value.trim(),
    beter: document.getElementById('f-beter').value.trim(),
    leer: document.getElementById('f-leer').value.trim(),
  };

  fetch("https://script.google.com/macros/s/AKfycbyYeON3YPA51o3n9jYF9KY_kzMFqETBf-y0N2RC7xwvkHPSBc5TniYc6kY4908MSqopIw/exec", {
    method: "POST",
    mode: "no-cors",
    body: JSON.stringify(entry)
  });

  const toast = document.getElementById('save-toast');
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 2800);

  alert("Meting opgeslagen in Google Sheets.");
}

  function resetForm() {
    if (!confirm('Wil je een nieuw formulier starten? Het huidige formulier wordt gewist.')) return;
    currentLevel = null;
    ['red','amber','green'].forEach(l => {
      document.querySelector('.opt-' + l).classList.remove('selected');
      document.getElementById('cb-' + l).classList.remove('checked');
    });
    updateThermoSVG(null);
    document.getElementById('f-subject').value = '';
    document.getElementById('f-date').value = todayISO();
    document.getElementById('f-author').value = '';
    ['toelichting','goed','beter','leer'].forEach(id => {
      document.getElementById('f-' + id).value = '';
    });
  }

  // ── History ──
  function getEntries() {
  return new Promise((resolve, reject) => {
    const callbackName = "jsonpCallback_" + Date.now();

    window[callbackName] = function(data) {
      resolve(data || []);
      delete window[callbackName];
      script.remove();
    };

    const script = document.createElement("script");
    script.src = GOOGLE_SCRIPT_URL + "?callback=" + callbackName;
    script.onerror = function() {
      reject("Geschiedenis ophalen mislukt");
      delete window[callbackName];
      script.remove();
    };

    document.body.appendChild(script);
  });
}
async function renderHistory() {
  const entries = await getEntries();
  renderStats(entries);
  const list = document.getElementById('history-list');

  if (entries.length === 0) {
    list.innerHTML = `<div class="history-empty"><div class="big">📋</div><p>Nog geen metingen opgeslagen.<br>Start een nieuwe meting via het tabblad <strong>Meten</strong>.</p></div>`;
    return;
  }

  list.innerHTML = entries.map((e, i) => {
    const lvl = levelMeta(e.level);
    return `
      <div class="history-card">
        <div class="history-card-header" onclick="toggleCard(${e.id})">
          <span class="history-level-badge" style="background:${lvl.color}">${lvl.label}</span>
          <div class="history-card-meta">
            <div class="subject">${e.subject || '(geen onderwerp)'}</div>
            <div class="detail">${formatDate(e.date)}${e.author ? ' · ' + e.author : ''}</div>
          </div>
        </div>
        <div class="history-card-body" id="hcb-${e.id}">
          <div class="history-body-grid">
            ${field('Toelichting', e.toelichting, true)}
            ${field('Wat ging goed?', e.goed)}
            ${field('Wat kan beter?', e.beter)}
            ${field('Afstemming & leerpunten', e.leer)}
          </div>
        </div>
      </div>`;
  }).join('');
}

  function field(label, value, full) {
    if (!value) return '';
    return `<div class="history-field${full ? ' full' : ''}"><label>${label}</label><p>${escHtml(value)}</p></div>`;
  }

  function renderStats(entries) {
    const total = entries.length;
    const counts = { green: 0, amber: 0, red: 0 };
    entries.forEach(e => { if (counts[e.level] !== undefined) counts[e.level]++; });
    document.getElementById('stats-bar').innerHTML = `
      <div class="stat-card"><div class="stat-number stat-total">${total}</div><div class="stat-label">Totaal</div></div>
      <div class="stat-card"><div class="stat-number stat-green">${counts.green}</div><div class="stat-label">🟢 Eenduidig</div></div>
      <div class="stat-card"><div class="stat-number stat-amber">${counts.amber}</div><div class="stat-label">🟡 Nog niet</div></div>
      <div class="stat-card"><div class="stat-number stat-red">${counts.red}</div><div class="stat-label">🔴 Inconsistent</div></div>
    `;
  }

  function toggleCard(id) {
    const el = document.getElementById('hcb-' + id);
    if (el) el.classList.toggle('open');
  }

  async function deleteEntry(id) {
  alert("Verwijderen via Google Sheets moet je handmatig doen.");
}

  async function loadEntry(id) {
    const entries = await getEntries();
    const entry = entries.find(e => String(e.id) === String(id));
    if (!entry) return;
    document.getElementById('f-subject').value = entry.subject || '';
    document.getElementById('f-date').value = entry.date || todayISO();
    document.getElementById('f-author').value = entry.author || '';
    document.getElementById('f-toelichting').value = entry.toelichting || '';
    document.getElementById('f-goed').value = entry.goed || '';
    document.getElementById('f-beter').value = entry.beter || '';
    document.getElementById('f-leer').value = entry.leer || '';
    selectLevel(entry.level);
    switchView('formulier');
  }

  // ── Export CSV ──
  function buildCSV(entries) {
    const cols = ['datum','auteur','onderwerp','niveau','toelichting','goed','beter','leerpunten'];
    const rows = entries.map(e => [
      e.date, e.author, e.subject, levelMeta(e.level).label,
      e.toelichting, e.goed, e.beter, e.leer
    ].map(v => '"' + (v || '').replace(/"/g, '""') + '"').join(';'));
    return [cols.join(';'), ...rows].join('\n');
  }

  function downloadCSV(entries) {
    const blob = new Blob(['﻿' + buildCSV(entries)], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'pedagogische-thermometer.csv';
    a.click(); URL.revokeObjectURL(url);
  }

  async function exportCSV() {
  const entries = await getEntries();
  if (!entries.length) {
    alert('Geen metingen om te exporteren.');
    return;
  }
  downloadCSV(entries);
}

  // ── Print ──
  function printCurrent() {
    window.print();
  }

  // ── Helpers ──
  function todayISO() {
    return new Date().toISOString().slice(0, 10);
  }
  function formatDate(iso) {
    if (!iso) return '';
    const [y,m,d] = iso.split('-');
    return `${d}-${m}-${y}`;
  }
  function levelMeta(level) {
    return {
      red:   { label: 'Inconsistent',     color: '#d32f2f' },
      amber: { label: 'Nog niet eenduidig', color: '#f59e0b' },
      green: { label: 'Eenduidig',         color: '#2e7d32' },
    }[level] || { label: level, color: '#888' };
  }
  function escHtml(s) {
    return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }
</script>
</body>
</html>
