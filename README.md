# cetos-project-sprint

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cetos Water — 60-Day Sprint Dashboard</title>
<style>
  :root {
    --ocean:   #001433;
    --trident: #0066FF;
    --foam:    #F5F9FF;
    --n1:      #E5E8EB;
    --n2:      #B2B9C2;
    --n3:      #667285;
    --n4:      #33435C;
    --cyan:    #00D1FF;
    --green:   #19E590;
    --purple:  #7000FF;
    --pink:    #E51979;
    --white:   #FFFFFF;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    background: var(--foam);
    color: var(--ocean);
    font-size: 13px;
    line-height: 1.4;
  }

  /* ── TOP BAR ─────────────────────────────────────────── */
  .topbar {
    background: var(--ocean);
    padding: 14px 40px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .topbar-logo {
    font-size: 18px;
    font-weight: 400;
    color: var(--foam);
    letter-spacing: 0.15em;
  }
  .topbar-logo span { color: var(--trident); }
  .topbar-meta {
    font-size: 11px;
    color: var(--n2);
    letter-spacing: 0.08em;
    text-align: right;
  }
  .topbar-meta strong { color: var(--foam); }

  /* ── HERO SECTION ─────────────────────────────────────── */
  .hero {
    background: var(--ocean);
    padding: 48px 40px 40px;
    border-bottom: 1px solid var(--n4);
  }
  .hero-label {
    font-size: 11px;
    color: var(--trident);
    letter-spacing: 0.14em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .hero-headline {
    font-size: 32px;
    font-weight: 300;
    color: var(--foam);
    letter-spacing: -0.02em;
    line-height: 1.1;
    max-width: 700px;
    margin-bottom: 20px;
  }
  .hero-sub {
    font-size: 14px;
    color: var(--n2);
    max-width: 680px;
    line-height: 1.6;
  }

  /* ── STATS ROW ───────────────────────────────────────── */
  .stats-row {
    background: var(--ocean);
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    border-top: 1px solid var(--n4);
    padding: 0 40px 40px;
    gap: 0;
  }
  .stat {
    padding: 20px 24px 20px 0;
  }
  .stat-number {
    font-size: 42px;
    font-weight: 300;
    color: var(--trident);
    letter-spacing: -0.04em;
    line-height: 1;
    margin-bottom: 4px;
  }
  .stat-label {
    font-size: 11px;
    color: var(--n3);
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  /* ── MAIN CONTENT ────────────────────────────────────── */
  .main {
    padding: 32px 40px;
  }

  .section-label {
    font-size: 10px;
    color: var(--trident);
    letter-spacing: 0.14em;
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  /* ── STREAM CARDS GRID ───────────────────────────────── */
  .streams-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 12px;
    margin-bottom: 36px;
  }

  .stream-card {
    background: var(--white);
    border: 1px solid var(--n1);
    border-top: 3px solid var(--trident);
    padding: 16px;
    border-radius: 2px;
    cursor: pointer;
    transition: box-shadow 0.15s;
  }
  .stream-card:hover { box-shadow: 0 2px 12px rgba(0,0,0,0.08); }
  .stream-card.s1 { border-top-color: var(--ocean); }
  .stream-card.s2 { border-top-color: var(--trident); }
  .stream-card.s3 { border-top-color: var(--cyan); }
  .stream-card.s4 { border-top-color: var(--green); }
  .stream-card.s5 { border-top-color: var(--purple); }

  .stream-card-num {
    font-size: 10px;
    color: var(--n2);
    letter-spacing: 0.1em;
    margin-bottom: 6px;
  }
  .stream-card-title {
    font-size: 12px;
    color: var(--ocean);
    font-weight: 400;
    margin-bottom: 10px;
    line-height: 1.4;
  }
  .stream-card-goal {
    font-size: 11px;
    color: var(--n3);
    line-height: 1.5;
    margin-bottom: 12px;
  }

  .progress-bar-wrap {
    background: var(--n1);
    height: 3px;
    border-radius: 2px;
    margin-bottom: 6px;
    overflow: hidden;
  }
  .progress-bar-fill {
    height: 100%;
    border-radius: 2px;
    background: var(--trident);
    transition: width 0.6s ease;
  }
  .s1 .progress-bar-fill { background: var(--ocean); }
  .s2 .progress-bar-fill { background: var(--trident); }
  .s3 .progress-bar-fill { background: var(--cyan); }
  .s4 .progress-bar-fill { background: var(--green); }
  .s5 .progress-bar-fill { background: var(--purple); }

  .progress-pct {
    font-size: 10px;
    color: var(--n2);
    text-align: right;
  }

  .stream-status {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 10px;
    margin-top: 8px;
    padding: 3px 8px;
    border-radius: 2px;
    letter-spacing: 0.06em;
  }
  .status-active {
    background: rgba(25, 229, 144, 0.12);
    color: #0c8a4c;
  }
  .status-planning {
    background: rgba(0, 102, 255, 0.1);
    color: var(--trident);
  }
  .status-dot {
    width: 5px; height: 5px;
    border-radius: 50%;
    background: currentColor;
  }

  /* ── GANTT CHART ─────────────────────────────────────── */
  .gantt-section {
    background: var(--white);
    border: 1px solid var(--n1);
    border-radius: 2px;
    overflow: hidden;
    margin-bottom: 36px;
  }

  .gantt-header {
    display: grid;
    grid-template-columns: 220px repeat(9, 1fr);
    background: var(--ocean);
    border-bottom: 1px solid var(--n4);
  }
  .gantt-header-stream {
    padding: 10px 16px;
    font-size: 10px;
    color: var(--n3);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }
  .gantt-week-header {
    padding: 10px 8px;
    font-size: 10px;
    color: var(--n2);
    letter-spacing: 0.05em;
    border-left: 1px solid var(--n4);
    text-align: center;
  }
  .gantt-week-header .wk-num {
    display: block;
    color: var(--foam);
    font-size: 12px;
    margin-bottom: 2px;
  }
  .gantt-week-header .wk-date {
    display: block;
    color: var(--n3);
    font-size: 9px;
  }

  .gantt-row {
    display: grid;
    grid-template-columns: 220px repeat(9, 1fr);
    border-bottom: 1px solid var(--n1);
    min-height: 48px;
  }
  .gantt-row:last-child { border-bottom: none; }
  .gantt-row:hover { background: rgba(0,20,51,0.015); }

  .gantt-stream-label {
    padding: 8px 16px;
    display: flex;
    align-items: center;
    gap: 8px;
    border-right: 1px solid var(--n1);
  }
  .gantt-stream-dot {
    width: 8px; height: 8px;
    border-radius: 1px;
    flex-shrink: 0;
  }
  .gantt-stream-name {
    font-size: 11px;
    color: var(--ocean);
    line-height: 1.35;
  }

  .gantt-cell {
    border-left: 1px solid var(--n1);
    padding: 6px 4px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .gantt-bar {
    width: 100%;
    min-height: 28px;
    border-radius: 2px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 9px;
    font-weight: 400;
    letter-spacing: 0.05em;
    color: rgba(255,255,255,0.85);
    padding: 0 4px;
    text-align: center;
    line-height: 1.3;
  }

  .gantt-bar.active { opacity: 1; }
  .gantt-bar.dim    { opacity: 0.25; }
  .gantt-bar.phase  { opacity: 0.65; }

  .bar-s1 { background: var(--ocean); }
  .bar-s2 { background: var(--trident); }
  .bar-s3 { background: var(--cyan); color: var(--ocean); }
  .bar-s4 { background: var(--green); color: var(--ocean); }
  .bar-s5 { background: var(--purple); }

  .gantt-milestone {
    width: 100%;
    min-height: 28px;
    border-radius: 2px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 9px;
    letter-spacing: 0.04em;
    border: 1px dashed;
    padding: 0 4px;
    text-align: center;
    line-height: 1.3;
  }

  /* ── MILESTONES TABLE ────────────────────────────────── */
  .milestones-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    margin-bottom: 36px;
  }

  .milestone-card {
    background: var(--white);
    border: 1px solid var(--n1);
    border-radius: 2px;
    padding: 16px;
  }
  .milestone-card-week {
    font-size: 10px;
    color: var(--trident);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-bottom: 6px;
  }
  .milestone-card-title {
    font-size: 13px;
    color: var(--ocean);
    margin-bottom: 8px;
    font-weight: 400;
  }
  .milestone-list {
    list-style: none;
  }
  .milestone-list li {
    font-size: 11px;
    color: var(--n3);
    padding: 3px 0;
    display: flex;
    gap: 8px;
    align-items: flex-start;
    border-bottom: 1px solid var(--n1);
    line-height: 1.4;
  }
  .milestone-list li:last-child { border-bottom: none; }
  .milestone-list li::before {
    content: '–';
    color: var(--n2);
    flex-shrink: 0;
  }

  /* ── PRIORITY TRACKER ───────────────────────────────── */
  .priority-table {
    width: 100%;
    border-collapse: collapse;
    background: var(--white);
    border: 1px solid var(--n1);
    border-radius: 2px;
    overflow: hidden;
    margin-bottom: 36px;
    font-size: 12px;
  }
  .priority-table th {
    background: var(--ocean);
    color: var(--foam);
    padding: 10px 16px;
    text-align: left;
    font-weight: 400;
    font-size: 10px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }
  .priority-table td {
    padding: 10px 16px;
    border-bottom: 1px solid var(--n1);
    color: var(--n4);
    vertical-align: top;
  }
  .priority-table tr:last-child td { border-bottom: none; }
  .priority-table tr:hover td { background: rgba(0,20,51,0.02); }
  .priority-table .td-stream {
    color: var(--ocean);
    font-size: 11px;
  }
  .priority-table .td-owner {
    font-size: 11px;
    color: var(--n2);
  }
  .priority-table .priority-tag {
    display: inline-block;
    font-size: 9px;
    padding: 2px 7px;
    border-radius: 2px;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }
  .tag-critical { background: rgba(229, 25, 121, 0.1); color: var(--pink); }
  .tag-high     { background: rgba(0, 102, 255, 0.1); color: var(--trident); }
  .tag-medium   { background: rgba(0, 209, 255, 0.1); color: #007fa8; }

  .status-pill {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 10px;
    padding: 2px 8px;
    border-radius: 10px;
    cursor: pointer;
    transition: background 0.1s;
  }
  .pill-not-started { background: var(--n1); color: var(--n3); }
  .pill-in-progress { background: rgba(0,102,255,0.1); color: var(--trident); }
  .pill-complete    { background: rgba(25,229,144,0.15); color: #0c8a4c; }
  .pill-blocked     { background: rgba(229,25,121,0.1); color: var(--pink); }

  /* ── FOOTER ──────────────────────────────────────────── */
  .footer {
    background: var(--ocean);
    padding: 20px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .footer-quote {
    font-size: 12px;
    color: var(--n3);
    font-style: normal;
    max-width: 600px;
    line-height: 1.5;
  }
  .footer-quote em { color: var(--n2); font-style: normal; }
  .footer-meta {
    font-size: 10px;
    color: var(--n4);
    text-align: right;
  }

  /* ── TOGGLE STATUS ───────────────────────────────────── */
  .clickable-pill { user-select: none; }
  .toggle-hint {
    font-size: 10px;
    color: var(--n2);
    margin-bottom: 8px;
    font-style: italic;
  }

  /* ── DIVIDER ─────────────────────────────────────────── */
  .divider {
    height: 1px;
    background: var(--n1);
    margin: 0 0 32px;
  }

  @media print {
    body { background: white; }
    .hero, .stats-row { background: var(--ocean) !important; -webkit-print-color-adjust: exact; }
  }
</style>
</head>
<body>

<!-- TOP BAR -->
<div class="topbar">
  <div class="topbar-logo">C<span>E</span>TOS <span style="color:var(--n4);margin:0 8px">///</span> 60-Day Sprint</div>
  <div class="topbar-meta">
    <strong>April 6 – June 4, 2026</strong><br>
    Confidential &amp; Proprietary
  </div>
</div>

<!-- HERO -->
<div class="hero">
  <div class="hero-label">The North Star</div>
  <div class="hero-headline">Pilot-validated performance across multiple real-world brines.</div>
  <div class="hero-sub">Demonstrate pilot readiness and real-world performance across multiple brines to unlock fundraising and customer traction. In 60 days, move from lab promise to repeatable proof.</div>
</div>

<!-- STATS -->
<div class="stats-row">
  <div class="stat">
    <div class="stat-number">60</div>
    <div class="stat-label">Days to Proof</div>
  </div>
  <div class="stat">
    <div class="stat-number">4–5</div>
    <div class="stat-label">Customer Brines on Pilot</div>
  </div>
  <div class="stat">
    <div class="stat-number">5</div>
    <div class="stat-label">Parallel Workstreams</div>
  </div>
  <div class="stat">
    <div class="stat-number">01</div>
    <div class="stat-label">Pilot System (AVN) Online</div>
  </div>
</div>

<!-- MAIN -->
<div class="main">

  <!-- STREAM CARDS -->
  <div class="section-label">Workstreams</div>
  <div class="streams-grid">
    <div class="stream-card s1">
      <div class="stream-card-num">01 ///</div>
      <div class="stream-card-title">Pilot Build &amp; Commissioning</div>
      <div class="stream-card-goal">AVN pilot operational with stable baseline. Instrumented for scale-up + TEA data capture.</div>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:15%"></div></div>
      <div class="progress-pct">Wks 1–6</div>
      <div class="stream-status status-active"><div class="status-dot"></div> In Progress</div>
    </div>
    <div class="stream-card s2">
      <div class="stream-card-num">02 ///</div>
      <div class="stream-card-title">Brine Readiness &amp; Validation</div>
      <div class="stream-card-goal">4–5 brines selected, characterized, and bench-validated before entering the pilot.</div>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:10%"></div></div>
      <div class="progress-pct">Wks 1–7</div>
      <div class="stream-status status-active"><div class="status-dot"></div> In Progress</div>
    </div>
    <div class="stream-card s3">
      <div class="stream-card-num">03 ///</div>
      <div class="stream-card-title">Pilot Campaign Preparation</div>
      <div class="stream-card-goal">Sequence and stage brines so pilot runs are continuous. Minimize downtime between runs.</div>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:5%"></div></div>
      <div class="progress-pct">Wks 2–8</div>
      <div class="stream-status status-planning"><div class="status-dot"></div> Planning</div>
    </div>
    <div class="stream-card s4">
      <div class="stream-card-num">04 ///</div>
      <div class="stream-card-title">Lab → Pilot Translation</div>
      <div class="stream-card-goal">Structured framework: predict pilot outcomes from lab data. Quantify variance. Build predictive capability.</div>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:5%"></div></div>
      <div class="progress-pct">Wks 3–9</div>
      <div class="stream-status status-planning"><div class="status-dot"></div> Planning</div>
    </div>
    <div class="stream-card s5">
      <div class="stream-card-num">05 ///</div>
      <div class="stream-card-title">Data Capture &amp; Fundraising</div>
      <div class="stream-card-goal">Standardized test reports, cross-brine insights, investor deck, case studies. Ready before data lands.</div>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:5%"></div></div>
      <div class="progress-pct">Wks 2–9</div>
      <div class="stream-status status-planning"><div class="status-dot"></div> Planning</div>
    </div>
  </div>

  <!-- GANTT CHART -->
  <div class="section-label">9-Week Sprint Timeline</div>
  <div class="gantt-section">
    <div class="gantt-header">
      <div class="gantt-header-stream">Stream</div>
      <div class="gantt-week-header"><span class="wk-num">Wk 1</span><span class="wk-date">Apr 6</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 2</span><span class="wk-date">Apr 13</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 3</span><span class="wk-date">Apr 20</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 4</span><span class="wk-date">Apr 27</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 5</span><span class="wk-date">May 4</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 6</span><span class="wk-date">May 11</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 7</span><span class="wk-date">May 18</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 8</span><span class="wk-date">May 25</span></div>
      <div class="gantt-week-header"><span class="wk-num">Wk 9</span><span class="wk-date">Jun 1</span></div>
    </div>

    <!-- Stream 01: Pilot Build & Commissioning -->
    <div class="gantt-row">
      <div class="gantt-stream-label">
        <div class="gantt-stream-dot" style="background:var(--ocean)"></div>
        <div class="gantt-stream-name">01 · Pilot Build &amp;<br>Commissioning</div>
      </div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s1" title="Hardware assembly">Assembly</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s1" title="Hardware assembly cont.">Assembly</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s1" title="System integration">Integration</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s1" title="Pre-commissioning checks">Pre-Comm.</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s1" title="Commissioning begins">Commissioning</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s1" title="Stable baseline operation">✓ Baseline</div></div>
      <div class="gantt-cell"><div class="gantt-bar phase bar-s1" title="Monitoring">Monitor</div></div>
      <div class="gantt-cell"><div class="gantt-bar phase bar-s1" title="Ongoing ops">Ops</div></div>
      <div class="gantt-cell"><div class="gantt-bar phase bar-s1" title="Ongoing ops">Ops</div></div>
    </div>

    <!-- Stream 02: Brine Readiness -->
    <div class="gantt-row">
      <div class="gantt-stream-label">
        <div class="gantt-stream-dot" style="background:var(--trident)"></div>
        <div class="gantt-stream-name">02 · Brine Readiness<br>&amp; Validation</div>
      </div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s2" title="Brine identification">ID Brines</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s2" title="Chemistry characterization">Characterize</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s2" title="Bench validation begins">Bench Val.</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s2" title="Brines 1-2 validation">Val. 1–2</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s2" title="Brines 3-4 validation">Val. 3–4</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s2" title="Brine 5 + benchmarks">Val. 5 + BMK</div></div>
      <div class="gantt-cell"><div class="gantt-bar phase bar-s2" title="Benchmark finalization">Finalize</div></div>
      <div class="gantt-cell"><div class="gantt-bar dim bar-s2"></div></div>
      <div class="gantt-cell"><div class="gantt-bar dim bar-s2"></div></div>
    </div>

    <!-- Stream 03: Campaign Prep -->
    <div class="gantt-row">
      <div class="gantt-stream-label">
        <div class="gantt-stream-dot" style="background:var(--cyan)"></div>
        <div class="gantt-stream-name">03 · Pilot Campaign<br>Preparation</div>
      </div>
      <div class="gantt-cell"><div class="gantt-bar dim bar-s3"></div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Sequence design">Sequence</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Logistics planning">Logistics</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Pre-treatment setup">Pre-treat.</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Volume and timing confirmed">Confirm</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Campaign 1 ready">Cmpgn 1↑</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Campaign 2 ready">Cmpgn 2↑</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s3" title="Campaign 3 ready">Cmpgn 3↑</div></div>
      <div class="gantt-cell"><div class="gantt-bar phase bar-s3" title="Final campaign">Final Run</div></div>
    </div>

    <!-- Stream 04: Translation Framework -->
    <div class="gantt-row">
      <div class="gantt-stream-label">
        <div class="gantt-stream-dot" style="background:var(--green)"></div>
        <div class="gantt-stream-name">04 · Lab → Pilot<br>Translation</div>
      </div>
      <div class="gantt-cell"><div class="gantt-bar dim bar-s4"></div></div>
      <div class="gantt-cell"><div class="gantt-bar dim bar-s4"></div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="Framework design">Design</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="Data model build">Data Model</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="Capture lab inputs">Lab Inputs</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="First predictions vs pilot">Predict</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="Expected vs actual analysis">Exp vs Act</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="Variance analysis">Variance</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s4" title="Final translation model">Model v1</div></div>
    </div>

    <!-- Stream 05: Data & Narrative -->
    <div class="gantt-row">
      <div class="gantt-stream-label">
        <div class="gantt-stream-dot" style="background:var(--purple)"></div>
        <div class="gantt-stream-name">05 · Data Capture<br>&amp; Fundraising</div>
      </div>
      <div class="gantt-cell"><div class="gantt-bar dim bar-s5"></div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Template design">Templates</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Protocol codification">Protocols</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Data structure + storage">Data Infra</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Investor deck framework">Deck Frame</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="First brine case study">Case Study 1</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Performance visuals">Visuals</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Cross-brine insights">Insights</div></div>
      <div class="gantt-cell"><div class="gantt-bar active bar-s5" title="Full artifact package ready">✓ Artifacts</div></div>
    </div>
  </div>

  <!-- MILESTONE CARDS -->
  <div class="section-label">Phase Gates &amp; Key Milestones</div>
  <div class="milestones-grid">
    <div class="milestone-card">
      <div class="milestone-card-week">Phase 1 — Weeks 1–3</div>
      <div class="milestone-card-title">Build &amp; Baseline</div>
      <ul class="milestone-list">
        <li>Pilot hardware fully assembled</li>
        <li>4–5 candidate brines identified and sampled</li>
        <li>Chemistry characterization initiated on all brines</li>
        <li>Translation framework design complete</li>
        <li>Standardized test report template finalized</li>
        <li>Campaign sequencing drafted</li>
      </ul>
    </div>
    <div class="milestone-card">
      <div class="milestone-card-week">Phase 2 — Weeks 4–6</div>
      <div class="milestone-card-title">Commission &amp; Validate</div>
      <ul class="milestone-list">
        <li>Pre-commissioning checks passed</li>
        <li>Pilot achieves stable continuous baseline operation</li>
        <li>Commissioning report issued</li>
        <li>Operating playbook drafted</li>
        <li>Brines 1–3 bench-validated with defined performance envelopes</li>
        <li>Investor deck framework in place</li>
      </ul>
    </div>
    <div class="milestone-card">
      <div class="milestone-card-week">Phase 3 — Weeks 7–9</div>
      <div class="milestone-card-title">Campaign &amp; Prove</div>
      <ul class="milestone-list">
        <li>3–5 customer brine campaigns completed on pilot</li>
        <li>Brine Benchmark dataset complete for each sample</li>
        <li>Expected vs. Actual comparison published per brine</li>
        <li>Translation model v1 with quantified variance</li>
        <li>Per-brine case studies complete</li>
        <li>Full investor + customer artifact package ready</li>
      </ul>
    </div>
  </div>

  <!-- PRIORITY TRACKER -->
  <div class="section-label">Weekly Priority Tracker</div>
  <p class="toggle-hint">Click a status pill to cycle through states: Not Started → In Progress → Complete → Blocked</p>
  <table class="priority-table">
    <thead>
      <tr>
        <th style="width:28%">Priority / Deliverable</th>
        <th style="width:12%">Stream</th>
        <th style="width:10%">Target Week</th>
        <th style="width:10%">Owner</th>
        <th style="width:10%">Priority</th>
        <th style="width:15%">Status</th>
        <th style="width:15%">Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>AVN pilot hardware fully assembled</td>
        <td class="td-stream" style="color:var(--ocean)">01</td>
        <td>Wk 2</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-in-progress clickable-pill" onclick="cyclePill(this)">● In Progress</span></td>
        <td></td>
      </tr>
      <tr>
        <td>4–5 brine candidates identified and sampled</td>
        <td class="td-stream" style="color:var(--trident)">02</td>
        <td>Wk 2</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-in-progress clickable-pill" onclick="cyclePill(this)">● In Progress</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Full chemistry characterization — all brines</td>
        <td class="td-stream" style="color:var(--trident)">02</td>
        <td>Wk 3</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Translation framework design finalized</td>
        <td class="td-stream" style="color:var(--green)">04</td>
        <td>Wk 3</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Standardized test report template ready</td>
        <td class="td-stream" style="color:var(--purple)">05</td>
        <td>Wk 2</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Pilot campaign sequencing plan complete</td>
        <td class="td-stream" style="color:#007fa8">03</td>
        <td>Wk 3</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Bench-scale validation — Brines 1 &amp; 2</td>
        <td class="td-stream" style="color:var(--trident)">02</td>
        <td>Wk 4</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Pre-commissioning checks complete</td>
        <td class="td-stream" style="color:var(--ocean)">01</td>
        <td>Wk 4</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Investor deck framework drafted</td>
        <td class="td-stream" style="color:var(--purple)">05</td>
        <td>Wk 5</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Pilot achieves stable baseline operation</td>
        <td class="td-stream" style="color:var(--ocean)">01</td>
        <td>Wk 6</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Commissioning report issued</td>
        <td class="td-stream" style="color:var(--ocean)">01</td>
        <td>Wk 6</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Bench-scale validation — Brines 3–5</td>
        <td class="td-stream" style="color:var(--trident)">02</td>
        <td>Wk 6</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>First customer brine campaign on pilot</td>
        <td class="td-stream" style="color:#007fa8">03</td>
        <td>Wk 7</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Expected vs. Actual comparison — Brine 1</td>
        <td class="td-stream" style="color:var(--green)">04</td>
        <td>Wk 7</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Brine campaign runs 2–3 complete</td>
        <td class="td-stream" style="color:#007fa8">03</td>
        <td>Wk 8</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Cross-brine insights published internally</td>
        <td class="td-stream" style="color:var(--purple)">05</td>
        <td>Wk 8</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-medium">Medium</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Translation model v1 complete</td>
        <td class="td-stream" style="color:var(--green)">04</td>
        <td>Wk 9</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-high">High</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
      <tr>
        <td>Full investor + customer artifact package</td>
        <td class="td-stream" style="color:var(--purple)">05</td>
        <td>Wk 9</td>
        <td class="td-owner">—</td>
        <td><span class="priority-tag tag-critical">Critical</span></td>
        <td><span class="status-pill pill-not-started clickable-pill" onclick="cyclePill(this)">○ Not Started</span></td>
        <td></td>
      </tr>
    </tbody>
  </table>

</div><!-- /main -->

<!-- FOOTER -->
<div class="footer">
  <div class="footer-quote">
    <em>"In 60 days, we will move from lab promise to pilot-validated performance across multiple real-world brines — and turn that into repeatable proof for customers and investors."</em>
  </div>
  <div class="footer-meta">
    Cetos Water /// Sprint Plan<br>
    April 2026
  </div>
</div>

<script>
// Pill cycling logic
const PILL_STATES = [
  { cls: 'pill-not-started', label: '○ Not Started' },
  { cls: 'pill-in-progress', label: '● In Progress' },
  { cls: 'pill-complete',    label: '✓ Complete'    },
  { cls: 'pill-blocked',     label: '✕ Blocked'     },
];

function cyclePill(el) {
  const currentCls = PILL_STATES.find(s => el.classList.contains(s.cls));
  const idx = PILL_STATES.indexOf(currentCls);
  const next = PILL_STATES[(idx + 1) % PILL_STATES.length];
  PILL_STATES.forEach(s => el.classList.remove(s.cls));
  el.classList.add(next.cls);
  el.textContent = next.label;
}

// Animate progress bars on load
window.addEventListener('load', () => {
  document.querySelectorAll('.progress-bar-fill').forEach(bar => {
    const w = bar.style.width;
    bar.style.width = '0%';
    setTimeout(() => { bar.style.width = w; }, 200);
  });
});
</script>
</body>
</html>
