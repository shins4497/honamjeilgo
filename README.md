<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>호남제일고등학교 · 2022 개정 교육과정 학업설계</title>
  <style>
    :root {
      --navy: #14213a;
      --navy-mid: #263f70;
      --blue: #3458d4;
      --blue-dark: #2849bb;
      --sky: #edf3ff;
      --teal: #25746c;
      --teal-bg: #e3f3ef;
      --crimson: #c43246;
      --crimson-dark: #aa2337;
      --ink: #1e2c44;
      --muted: #52647e;
      --line: #cbd7e8;
      --bg: #edf2f9;
      --white: #ffffff;
      color-scheme: light;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--ink);
      font-family: 'Pretendard', 'Apple SD Gothic Neo', 'Malgun Gothic', system-ui, sans-serif;
      font-size: 15px;
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }

    button, input, select {
      font: inherit;
      transition: background .18s, border-color .18s, box-shadow .18s, transform .18s;
    }
    button { cursor: pointer; }
    button:focus-visible, input:focus-visible, select:focus-visible {
      outline: 3px solid #3067c7;
      outline-offset: 2px;
    }
    [hidden] { display: none !important; }

    /* 상단 헤더 (Masthead) */
    .merge-mast {
      background: radial-gradient(ellipse at 88% 40%, #6185d442, transparent 47%),
                  linear-gradient(115deg, #14213a, #203457 64%, #324d78);
      color: #fff;
      padding: 26px 0 32px;
      border-bottom: 3px solid #8da8f2;
    }
    .merge-wrap {
      max-width: 1100px;
      margin: auto;
      padding: 0 20px;
    }
    .merge-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 13px;
      color: #d2def2;
    }
    .merge-top .badge-pill {
      background: #ffffff12;
      border: 1px solid #b1c4e845;
      padding: 4px 12px;
      border-radius: 999px;
      font-weight: 600;
    }
    .merge-heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
      margin-top: 20px;
    }
    .merge-heading h1 {
      font-size: clamp(26px, 4vw, 40px);
      font-weight: 800;
      letter-spacing: -1.2px;
      line-height: 1.28;
      margin: 0 0 10px;
    }
    .merge-heading p {
      margin: 0;
      max-width: 640px;
      color: #d0dbef;
      font-size: 15px;
      word-break: keep-all;
    }
    .school-emblem {
      flex: 0 0 auto;
      background: #ffffff14;
      border: 1px solid #9bb6eb55;
      border-radius: 16px;
      padding: 14px 18px;
      text-align: center;
      backdrop-filter: blur(6px);
    }
    .school-emblem strong {
      display: block;
      font-size: 16px;
      color: #fff;
      letter-spacing: -0.4px;
    }
    .school-emblem span {
      display: block;
      font-size: 12px;
      color: #bfd2f5;
      margin-top: 2px;
    }

    /* 탭 내비게이션 */
    .merge-nav {
      position: sticky;
      top: 0;
      z-index: 30;
      background: #fffffffa;
      border-bottom: 1px solid #c4d0e2;
      box-shadow: 0 6px 20px #252a3b0a;
      backdrop-filter: blur(12px);
    }
    .merge-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      padding: 12px 0;
    }
    .merge-tab {
      min-height: 68px;
      display: flex;
      align-items: center;
      text-align: left;
      gap: 14px;
      border: 1.5px solid #a5bee8;
      border-radius: 13px;
      background: #f3f7ff;
      color: #24416e;
      padding: 12px 18px;
      font-size: 16px;
      font-weight: 800;
      position: relative;
    }
    .merge-tab:hover {
      border-color: #497bda;
      background: #e9f1ff;
    }
    .merge-tab[aria-selected="true"] {
      background: #2455cd;
      border-color: #1746b5;
      color: #fff;
      box-shadow: 0 6px 18px #2455cd33;
    }
    .merge-tab[aria-selected="true"]::after {
      content: '';
      position: absolute;
      left: 20px;
      right: 20px;
      bottom: -5px;
      height: 4px;
      border-radius: 4px;
      background: #7eb7ff;
    }
    .merge-tab-icon {
      display: flex;
      justify-content: center;
      align-items: center;
      width: 38px;
      height: 38px;
      flex: 0 0 38px;
      background: #dde8fc;
      color: #2455cd;
      border-radius: 10px;
      font-size: 18px;
    }
    .merge-tab[aria-selected="true"] .merge-tab-icon {
      background: #ffffff24;
      color: #fff;
    }
    .merge-tab-label {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }
    .merge-tab-label small {
      font-size: 12px;
      font-weight: 500;
      color: #526782;
    }
    .merge-tab[aria-selected="true"] small {
      color: #e4edff;
    }

    /* 공통 버튼 스타일 */
    .btn-primary {
      background: var(--blue);
      color: #fff;
      border: 1px solid var(--blue-dark);
      border-radius: 10px;
      padding: 10px 16px;
      font-weight: 800;
      box-shadow: 0 4px 10px #3458d422;
    }
    .btn-primary:hover { background: var(--blue-dark); transform: translateY(-1px); }
    .btn-crimson {
      background: var(--crimson);
      color: #fff;
      border: 1px solid var(--crimson-dark);
      border-radius: 9px;
      padding: 8px 14px;
      font-weight: 800;
    }
    .btn-crimson:hover:not(:disabled) { background: var(--crimson-dark); }
    .btn-crimson:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-secondary {
      background: #fff;
      color: var(--navy-mid);
      border: 1px solid #b5c1d6;
      border-radius: 9px;
      padding: 8px 13px;
      font-weight: 700;
    }
    .btn-secondary:hover { background: #e8effa; border-color: #7086ad; }

    /* 전공 탐색 영역 (#explorer) */
    #explorer .top {
      padding: 34px 20px 44px;
      text-align: center;
    }
    #explorer .hero {
      max-width: 820px;
      margin: auto;
    }
    #explorer .hero h2 {
      font-size: clamp(22px, 3.5vw, 28px);
      color: var(--navy-mid);
      margin: 0 0 18px;
      letter-spacing: -0.7px;
    }
    .searchbox {
      position: relative;
      display: flex;
      background: #fff;
      padding: 7px;
      border: 1px solid #aebfdb;
      border-radius: 15px;
      box-shadow: 0 8px 24px #263f700d;
    }
    .searchbox input {
      border: 0;
      outline: 0;
      flex: 1;
      min-width: 0;
      padding: 12px 15px;
      font-size: 16px;
      color: var(--ink);
    }
    .searchbox .go {
      border: 0;
      background: var(--blue);
      color: #fff;
      border-radius: 10px;
      padding: 0 24px;
      font-weight: 800;
    }
    .searchbox .go:hover { background: var(--blue-dark); }

    .container {
      max-width: 1100px;
      margin: 0 auto 50px;
      padding: 0 20px;
    }
    .card {
      background: #fff;
      border: 1px solid #c7d4e6;
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 5px 18px #233b6406;
      margin-bottom: 18px;
    }
    .quick-title {
      display: block;
      margin-bottom: 10px;
      color: #284575;
      font-size: 15px;
      font-weight: 800;
    }
    .quick-title small {
      color: var(--muted);
      font-weight: 500;
      margin-left: 6px;
    }
    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    .chip {
      background: #eef3ff;
      border: 1px solid #bdcdec;
      color: #2c4f96;
      border-radius: 999px;
      padding: 7px 14px;
      font-size: 13px;
      font-weight: 700;
    }
    .chip:nth-child(3n+2) {
      background: #f1efff;
      color: #5b4a94;
      border-color: #cdc5ed;
    }
    .chip:nth-child(3n) {
      background: #eaf4fa;
      color: #35687c;
      border-color: #bcd7e3;
    }
    .chip:hover, .chip.active {
      background: var(--navy-mid);
      color: #fff;
      border-color: var(--navy-mid);
    }

    /* 전공 상세 결과 패널 */
    .result-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
      border-bottom: 1px solid var(--line);
      padding-bottom: 16px;
      margin-bottom: 16px;
    }
    .eyebrow {
      color: var(--blue);
      font-size: 13px;
      font-weight: 800;
    }
    .result-head h2 {
      font-size: clamp(24px, 3.5vw, 32px);
      margin: 2px 0 6px;
      color: var(--navy);
      letter-spacing: -0.8px;
    }
    .desc {
      color: var(--muted);
      margin: 0;
      max-width: 720px;
    }
    .hero-choice {
      margin: 16px 0;
      background: linear-gradient(110deg, #e2eaf9, #ecf1fa);
      border: 1px solid #b2c5e6;
      border-radius: 13px;
      padding: 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 14px;
    }
    .hero-choice .label {
      font-size: 12.5px;
      font-weight: 800;
      color: #3f5d94;
    }
    .hero-choice .choice {
      font-size: 20px;
      font-weight: 900;
      color: var(--navy);
      margin-top: 2px;
    }
    .rating-groups {
      display: grid;
      gap: 12px;
      margin-top: 14px;
    }
    .rating-group {
      border-radius: 12px;
      padding: 14px;
    }
    .rating-group.a {
      background: #e5edfa;
      border: 1px solid #aac1e9;
    }
    .rating-group.b {
      background: #edf7f1;
      border: 1px solid #b5d9c3;
    }
    .rating-group h4 {
      margin: 0 0 8px;
      font-size: 14.5px;
      color: var(--navy);
    }
    .subject-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }
    .subject-tag {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #fff;
      border: 1px solid #cfd8e6;
      border-radius: 7px;
      padding: 5px 10px;
      font-size: 13px;
      font-weight: 700;
      color: var(--ink);
    }
    .subject-tag .badge-avail {
      font-size: 11px;
      padding: 1px 6px;
      border-radius: 4px;
      background: #e3f3ef;
      color: #194941;
    }
    .subject-tag .badge-miss {
      font-size: 11px;
      padding: 1px 6px;
      border-radius: 4px;
      background: #fce8e6;
      color: #8a2828;
    }

    /* 대학 권장과목 표 */
    .excel-filters {
      display: grid;
      grid-template-columns: 1fr 1.5fr auto;
      gap: 10px;
      margin-bottom: 14px;
    }
    .excel-filters select, .excel-filters input {
      width: 100%;
      border: 1px solid #bacbe3;
      border-radius: 10px;
      padding: 10px 12px;
      background: #fff;
      color: var(--ink);
    }
    .excel-table-wrap {
      border: 1px solid #c5d2e5;
      border-radius: 12px;
      max-height: 440px;
      overflow: auto;
    }
    .excel-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }
    .excel-table th {
      position: sticky;
      top: 0;
      background: var(--navy-mid);
      color: #fff;
      padding: 11px 10px;
      text-align: left;
      font-weight: 700;
    }
    .excel-table td {
      padding: 10px;
      border-bottom: 1px solid #dce4ef;
      vertical-align: top;
    }
    .excel-table tbody tr:nth-child(even) { background: #f4f7fc; }
    .excel-table tbody tr:hover { background: #e8effb; }

    /* 학업설계 플래너 영역 (#planner) */
    .merge-recs {
      border: 1px solid #b0c1dd;
      border-top: 4px solid #3e6dbe;
      border-radius: 16px;
      background: #fff;
      padding: 20px;
      margin-top: 20px;
      margin-bottom: 18px;
      box-shadow: 0 8px 25px #233b6407;
    }
    .merge-recommend-head {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 10px;
    }
    .merge-recommend-head h2 {
      margin: 0;
      font-size: 20px;
      color: var(--navy-mid);
    }
    .stats {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      margin-top: 14px;
    }
    .stat {
      background: #f3f6fc;
      border: 1px solid #d0dced;
      border-radius: 12px;
      padding: 14px;
    }
    .stat span.stat-label {
      font-size: 12.5px;
      color: var(--muted);
      font-weight: 700;
    }
    .stat b {
      display: block;
      font-size: 23px;
      color: var(--navy);
      margin-top: 2px;
    }
    .meter {
      height: 8px;
      background: #d4dded;
      border-radius: 999px;
      overflow: hidden;
      margin: 8px 0 4px;
    }
    .meter > div {
      height: 100%;
      background: #3458d4;
      width: 0%;
      transition: width 0.25s ease;
    }
    .meter.over > div { background: #dc2626; }
    .stat.over-box {
      background: #fff2f2;
      border-color: #f1b5b5;
    }
    .stat.over-box b { color: #982323; }

    /* 학기별 편성표 */
    .term-list {
      display: flex;
      flex-direction: column;
      gap: 18px;
      margin-top: 14px;
    }
    .fixedTermGroup {
      border: 1px solid #c6d1e0;
      border-radius: 14px;
      background: #fff;
      overflow: hidden;
      --term-ink: #344762;
    }
    .fixedTermGroup[data-grade="2"] { --term-ink: #245b84; }
    .fixedTermGroup[data-grade="3"] { --term-ink: #544575; }
    .fixedTermHead {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 11px 15px;
      background: var(--term-ink);
      color: #fff;
    }
    .fixedTermTitle {
      display: flex;
      align-items: center;
      gap: 9px;
      margin: 0;
      font-size: 18px;
      font-weight: 800;
    }
    .term-grade {
      padding: 2px 8px;
      border: 1px solid #ffffff76;
      border-radius: 6px;
      background: #ffffff22;
      font-size: 12px;
    }
    .fixedTermCredit {
      font-size: 13px;
      font-weight: 800;
      background: #ffffff24;
      padding: 4px 10px;
      border-radius: 999px;
    }
    .fixed-section {
      padding: 12px 14px;
    }
    .subhead-label {
      font-size: 13px;
      font-weight: 800;
      color: var(--navy-mid);
      margin: 0 0 8px;
    }
    .fixedList {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(175px, 1fr));
      gap: 8px;
    }
    .fixedItem {
      border: 1px solid #d3ddec;
      border-radius: 10px;
      padding: 8px 10px;
      background: #f8fafd;
      font-size: 13px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .fixedItem span { color: var(--muted); font-size: 12px; font-weight: 700; }

    .semester-choice-section {
      display: grid;
      gap: 12px;
      padding: 12px 14px;
      border-top: 1px solid #d5dfef;
      background: #f7f9fc;
    }
    .choice-group {
      border: 1px solid #cbd9e8;
      border-radius: 11px;
      background: #fff;
      overflow: hidden;
    }
    .groupHead {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      padding: 9px 12px;
      border-left: 4px solid #376997;
      border-bottom: 1px solid #cbd9e8;
      background: #eaf1f8;
    }
    .groupHead h5 {
      margin: 0;
      font-size: 14.5px;
      color: #1e2c44;
    }
    .group-badge {
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 12px;
      font-weight: 800;
      background: #fff;
      color: #475569;
      border: 1px solid #cbd5e1;
    }
    .group-badge.ok {
      background: #e2e9f6;
      border-color: #a8bcdf;
      color: #244a8d;
    }
    .group-badge.err {
      background: #fef2f2;
      border-color: #fecaca;
      color: #b91c1c;
    }
    .subjects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(215px, 1fr));
      gap: 8px;
      padding: 10px;
    }
    label.subject {
      border: 1px solid #d2d9e6;
      border-radius: 12px;
      padding: 9px 11px;
      display: flex;
      align-items: flex-start;
      gap: 9px;
      cursor: pointer;
      background: #fff;
    }
    label.subject:hover {
      border-color: #778eb7;
      background: #f2f6fc;
    }
    label.subject.selected {
      background: var(--teal-bg);
      border-color: var(--teal);
    }
    label.subject.corePick {
      box-shadow: inset 4px 0 #c43246;
    }
    label.subject.recommendedPick {
      box-shadow: inset 4px 0 #3458d4;
    }
    label.subject input[type="checkbox"] {
      width: 18px;
      height: 18px;
      margin-top: 2px;
      accent-color: var(--teal);
      cursor: pointer;
    }
    .subName {
      font-size: 14.5px;
      font-weight: 800;
      color: var(--ink);
      line-height: 1.3;
    }
    label.subject.selected .subName { color: #194941; }
    .subMeta {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      margin-top: 5px;
    }
    .tag {
      font-size: 10.5px;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 999px;
      background: #f1f5f9;
      color: #334155;
      border: 1px solid #cbd5e1;
    }
    .tag.credit { background: #dfe8f8; border-color: #aac0e6; color: #2849bb; }
    .tag.core { background: #fee2e2; border-color: #fecaca; color: #991b1b; }
    .tag.rec { background: #e0f2fe; border-color: #bae6fd; color: #075985; }

    /* 필수 이수 기준 점검 표 */
    .tableWrap {
      overflow-x: auto;
      border: 1px solid #c9d3e4;
      border-radius: 12px;
      margin-top: 10px;
    }
    table.req-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }
    table.req-table th, table.req-table td {
      border-bottom: 1px solid #dce4ef;
      padding: 9px 11px;
      text-align: left;
    }
    table.req-table th {
      background: #ecf1fa;
      color: #263f70;
      font-weight: 800;
    }
    .reqStatus {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 800;
    }
    .reqStatus.ok { background: #e3f3ef; color: #194941; }
    .reqStatus.err { background: #fee2e2; color: #b91c1c; }

    /* PDF 제출 및 인쇄 영역 */
    .pdf-submit-box {
      margin-top: 16px;
      border: 1px solid #c2d2eb;
      background: #f5f8fe;
      border-radius: 12px;
      padding: 16px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
    }
    .student-inputs {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      align-items: center;
    }
    .student-inputs input {
      border: 1px solid #bacbe3;
      border-radius: 9px;
      padding: 8px 12px;
      background: #fff;
      width: 150px;
    }

    .merge-foot {
      text-align: center;
      color: var(--muted);
      font-size: 12.5px;
      padding: 20px 20px 36px;
    }

    /* A4 인쇄 전용 스타일 */
    #printSummary { display: none; }
    @media print {
      @page { size: A4 portrait; margin: 12mm; }
      body { background: #fff !important; }
      .merge-mast, .merge-nav, .merge-foot, #explorer, .no-print { display: none !important; }
      #planner { display: block !important; padding: 0 !important; }
      #printSummary {
        display: block !important;
        color: #111;
        font-size: 11px;
      }
      #printSummary h1 {
        font-size: 20px;
        color: #152b4e;
        margin: 0 0 6px;
      }
      .printMeta {
        display: flex;
        justify-content: space-between;
        border-bottom: 2px solid #263f70;
        padding-bottom: 8px;
        margin-bottom: 14px;
        font-weight: 700;
      }
      .report-table {
        width: 100%;
        border-collapse: collapse;
        margin-bottom: 16px;
        font-size: 10.5px;
      }
      .report-table th, .report-table td {
        border: 1px solid #94a3b8;
        padding: 6px 8px;
        text-align: left;
      }
      .report-table th {
        background: #e8edf6 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
    }

    @media (max-width: 720px) {
      .merge-tabs { grid-template-columns: 1fr; }
      .stats { grid-template-columns: 1fr 1fr; }
      .excel-filters { grid-template-columns: 1fr; }
      .merge-heading { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>

  <!-- 상단 헤더 -->
  <header class="merge-mast">
    <div class="merge-wrap">
      <div class="merge-top">
        <span class="badge-pill">제주중앙여자고등학교 · 2022 개정 교육과정</span>
        <span>진로 맞춤형 과목 선택 & 학업설계 시스템</span>
      </div>
      <div class="merge-heading">
        <div>
          <h1>진로에서 시작하는<br>나의 학업설계</h1>
          <p>관심 전공의 대학 권장과목을 탐색하고, 1~3학년 학기별 선택과목과 이수학점을 하나의 학업설계 계획으로 연결하세요.</p>
        </div>
        <div class="school-emblem">
          <strong>제주중앙여자고등학교</strong>
          <span>2027학년도 입학생 교육과정 편성표 기준</span>
        </div>
      </div>
    </div>
  </header>

  <!-- 탭 내비게이션 -->
  <nav class="merge-nav" aria-label="주요 메뉴">
    <div class="merge-wrap">
      <div class="merge-tabs" role="tablist">
        <button class="merge-tab" id="tab-explorer" role="tab" aria-selected="true" aria-controls="explorer" onclick="switchTab('explorer')">
          <span class="merge-tab-icon">🔍</span>
          <span class="merge-tab-label">
            1단계 · 전공 탐색 및 권장과목
            <small>희망 계열·학과별 핵심·일반 권장과목 조회</small>
          </span>
        </button>
        <button class="merge-tab" id="tab-planner" role="tab" aria-selected="false" aria-controls="planner" onclick="switchTab('planner')">
          <span class="merge-tab-icon">📋</span>
          <span class="merge-tab-label">
            2단계 · 학기별 학업설계 플래너
            <small>과목 선택, 이수학점 및 필수 기준 자동 점검</small>
          </span>
        </button>
      </div>
    </div>
  </nav>

  <!-- 1단계: 전공 탐색 영역 -->
  <section id="explorer" role="tabpanel" aria-labelledby="tab-explorer">
    <div class="top">
      <div class="hero">
        <h2>어떤 전공이나 진로에 관심이 있나요?</h2>
        <div class="searchbox">
          <input type="text" id="majorSearchInput" placeholder="예: 컴퓨터공학, 의학, 경영학, 교육학, 생명과학, 미디어..." aria-label="전공 검색">
          <button class="go" type="button" onclick="searchMajor()">탐색하기</button>
        </div>
      </div>
    </div>

    <div class="container">
      <!-- 빠른 선택 칩 -->
      <div class="card">
        <span class="quick-title">대표 계열·전공 바로보기 <small>클릭하면 권장과목과 우리 학교 개설 여부를 바로 확인합니다</small></span>
        <div class="chips" id="quickChips"></div>
      </div>

      <!-- 선택된 전공 상세 결과 -->
      <div class="card" id="majorResultCard" hidden>
        <div class="result-head">
          <div>
            <span class="eyebrow" id="resField">계열</span>
            <h2 id="resTitle">전공명</h2>
            <p class="desc" id="resDesc">전공 설명</p>
          </div>
          <button class="btn-secondary" type="button" onclick="resetMajorView()">닫기</button>
        </div>

        <div class="hero-choice">
          <div>
            <div class="label">추천 학업설계 조합</div>
            <div class="choice" id="resHeroCombo">핵심 과목 중심 설계</div>
          </div>
          <button class="btn-crimson" type="button" onclick="applyMajorToPlanner()">
            이 전공 권장과목 학업설계에 반영하기 →
          </button>
        </div>

        <div class="rating-groups">
          <div class="rating-group a">
            <h4>핵심 권장과목 (이수 강력 권장)</h4>
            <div class="subject-tags" id="resCoreSubjects"></div>
          </div>
          <div class="rating-group b">
            <h4>일반 권장과목 (진로 심화 권장)</h4>
            <div class="subject-tags" id="resRecSubjects"></div>
          </div>
        </div>
      </div>

      <!-- 대학·학과별 권장과목 전체 표 -->
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:12px;">
          <div>
            <h3 style="margin:0; font-size:18px; color:var(--navy-mid);">전공별 대학 권장과목 데이터베이스</h3>
            <p style="margin:2px 0 0; font-size:13px; color:var(--muted);">계열을 선택하거나 키워드로 검색하여 상세 권장과목을 비교해 보세요.</p>
          </div>
          <span id="tableCountBadge" style="background:var(--sky); color:var(--blue-dark); padding:5px 12px; border-radius:999px; font-size:12.5px; font-weight:800;">총 0개 전공</span>
        </div>

        <div class="excel-filters">
          <select id="fieldFilter" onchange="renderMajorTable()" aria-label="계열 필터">
            <option value="ALL">전체 계열 보기</option>
            <option value="공학계열">공학계열</option>
            <option value="자연·생명계열">자연·생명계열</option>
            <option value="의약·보건계열">의약·보건계열</option>
            <option value="인문·사회·상경계열">인문·사회·상경계열</option>
            <option value="교육·예체능계열">교육·예체능계열</option>
          </select>
          <input type="text" id="tableKeyword" placeholder="학과명 또는 과목명 필터링..." oninput="renderMajorTable()" aria-label="표 내 검색">
          <button class="btn-secondary" type="button" onclick="clearTableFilter()">필터 초기화</button>
        </div>

        <div class="excel-table-wrap">
          <table class="excel-table">
            <thead>
              <tr>
                <th style="width:15%;">계열</th>
                <th style="width:18%;">전공(학과)</th>
                <th style="width:27%;">핵심 권장과목</th>
                <th style="width:27%;">일반 권장과목</th>
                <th style="width:13%;">연계 설계</th>
              </tr>
            </thead>
            <tbody id="majorTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- 2단계: 학기별 학업설계 플래너 영역 -->
  <section id="planner" role="tabpanel" aria-labelledby="tab-planner" hidden>
    <div class="container no-print">

      <!-- 목표 전공 연계 배너 -->
      <div class="merge-recs" id="plannerGoalBanner">
        <div class="merge-recommend-head">
          <h2 id="goalPlanTitle">목표 전공: 미설정 (자유 설계 모드)</h2>
          <button class="btn-crimson" id="applyGoalBtn" type="button" onclick="applyMajorToPlanner()" disabled>권장과목 자동 체크</button>
          <button class="btn-secondary" type="button" onclick="clearAllSelections()">선택 초기화</button>
          <button class="btn-secondary" type="button" onclick="switchTab('explorer')" style="margin-left:auto;">← 전공 변경하기</button>
        </div>
        <p id="goalPlanDesc" style="margin:0; font-size:13.5px; color:var(--muted);">
          1단계 [전공 탐색]에서 희망 학과를 선택하면, 해당 학과의 핵심·일반 권장과목이 아래 선택과목 카드에 표시됩니다.
        </p>
      </div>

      <!-- 실시간 이수학점 현황 대시보드 -->
      <div class="card">
        <h2 style="margin:0 0 4px; font-size:20px; color:var(--navy-mid);">이수학점 현황 및 졸업 요건 점검</h2>
        <p style="margin:0; font-size:13px; color:var(--muted);">2022 개정 교육과정 기준 교과 이수학점 174학점(창의적 체험활동 18학점 별도, 총 192학점) 충족 여부를 실시간으로 확인합니다.</p>

        <div class="stats">
          <div class="stat" id="statTotalBox">
            <span class="stat-label">총 교과 이수학점 (기준 174)</span>
            <b id="statTotalCredit">0학점</b>
            <div class="meter" id="meterTotal"><div id="barTotal"></div></div>
            <small id="statTotalNote" style="color:var(--muted); font-size:11.5px;">지정 + 선택 합계</small>
          </div>
          <div class="stat">
            <span class="stat-label">1~3학년 학교 지정학점</span>
            <b id="statFixedCredit">0학점</b>
            <div class="meter"><div style="width:100%; background:#52647e;"></div></div>
            <small style="color:var(--muted); font-size:11.5px;">공통 및 필수 지정 과목</small>
          </div>
          <div class="stat">
            <span class="stat-label">학생 선택 이수학점</span>
            <b id="statElectiveCredit">0학점</b>
            <div class="meter"><div id="barElective" style="background:var(--teal);"></div></div>
            <small id="statElectiveNote" style="color:var(--muted); font-size:11.5px;">선택과목 그룹 합계</small>
          </div>
          <div class="stat">
            <span class="stat-label">선택 그룹 조건 충족</span>
            <b id="statGroupValid">0 / 0</b>
            <div class="meter"><div id="barGroup" style="background:#2455cd;"></div></div>
            <small id="statGroupNote" style="color:var(--muted); font-size:11.5px;">학기별 선택 규칙 점검</small>
          </div>
        </div>
      </div>

      <!-- 학기별 교육과정 편성표 (지정 + 선택) -->
      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px;">
          <div>
            <h2 style="margin:0 0 4px; font-size:20px; color:var(--navy-mid);">학년·학기별 교육과정 편성 및 과목 선택</h2>
            <p style="margin:0; font-size:13px; color:var(--muted);">각 학기별 선택과목군의 안내(택N)에 맞게 희망 과목을 체크하세요.</p>
          </div>
          <div style="display:flex; gap:8px; font-size:12px; font-weight:700;">
            <span style="padding:3px 9px; border-radius:6px; background:#fff; border:1px solid #cbd5e1; border-left:4px solid #c43246;">핵심 권장</span>
            <span style="padding:3px 9px; border-radius:6px; background:#fff; border:1px solid #cbd5e1; border-left:4px solid #3458d4;">일반 권장</span>
            <span style="padding:3px 9px; border-radius:6px; background:var(--teal-bg); border:1px solid var(--teal); color:#194941;">선택 완료</span>
          </div>
        </div>

        <div class="term-list" id="semesterContainer"></div>
      </div>

      <!-- 교과 영역별 필수 이수학점 점검표 -->
      <div class="card">
        <h2 style="margin:0 0 4px; font-size:19px; color:var(--navy-mid);">교과(군)별 필수 이수학점 충족 현황</h2>
        <p style="margin:0; font-size:13px; color:var(--muted);">2022 개정 교육과정 최소 필수 이수학점 기준 달성 여부를 자동으로 계산합니다.</p>
        <div class="tableWrap">
          <table class="req-table">
            <thead>
              <tr>
                <th>교과 영역</th>
                <th>최소 필수 기준</th>
                <th>현재 이수학점</th>
                <th>충족 여부</th>
              </tr>
            </thead>
            <tbody id="requiredTableBody"></tbody>
          </table>
        </div>
      </div>

      <!-- 학생 정보 입력 및 PDF 인쇄 제출 -->
      <div class="card">
        <div class="pdf-submit-box">
          <div>
            <h3 style="margin:0 0 4px; font-size:16.5px; color:var(--navy-mid);">학업설계 결과서 PDF 저장 및 인쇄</h3>
            <p style="margin:0; font-size:13px; color:var(--muted);">학번과 이름을 입력한 뒤 인쇄 버튼을 누르면 A4 제출용 양식으로 PDF 저장이 가능합니다.</p>
          </div>
          <div class="student-inputs">
            <input type="text" id="studentId" placeholder="학번 (예: 10101)" aria-label="학번">
            <input type="text" id="studentName" placeholder="이름 (예: 홍길동)" aria-label="이름">
            <button class="btn-crimson" type="button" onclick="printStudyPlan()">PDF 저장 / 인쇄하기</button>
          </div>
        </div>
      </div>

    </div>

    <!-- A4 인쇄 전용 레이아웃 -->
    <div id="printSummary">
      <h1>제주중앙여자고등학교 개인별 학업설계 계획서</h1>
      <div class="printMeta">
        <span id="printStudentInfo">학번: ____________  성명: ____________</span>
        <span id="printGoalInfo">희망 전공: 미설정</span>
        <span id="printDateInfo">작성일: 2026년</span>
      </div>

      <h3 style="margin:10px 0 6px;">1. 학기별 이수 과목 편성표</h3>
      <table class="report-table">
        <thead>
          <tr>
            <th style="width:14%;">학년·학기</th>
            <th style="width:36%;">학교 지정과목</th>
            <th style="width:38%;">학생 선택과목</th>
            <th style="width:12%;">학기 학점</th>
          </tr>
        </thead>
        <tbody id="printSemesterBody"></tbody>
      </table>

      <h3 style="margin:14px 0 6px;">2. 교과 영역별 필수 이수학점 점검 결과</h3>
      <table class="report-table">
        <thead>
          <tr>
            <th>교과 영역</th>
            <th>최소 필수 기준</th>
            <th>설계 이수학점</th>
            <th>판정</th>
          </tr>
        </thead>
        <tbody id="printReqBody"></tbody>
      </table>
      <p style="text-align:right; margin-top:20px; font-weight:700;">위와 같이 나의 진로와 적성에 따른 학업설계 계획을 수립합니다. &nbsp;&nbsp; 학생 서명: _______________ (인)</p>
    </div>
  </section>

  <footer class="merge-foot">
    제주중앙여자고등학교 · 2022 개정 교육과정 진로·학업설계 지원 시스템
  </footer>

  <script>
    // 1. 전공 및 대학 권장과목 데이터
    const MAJORS_DATA = [
      {
        id: 'cs',
        field: '공학계열',
        name: '컴퓨터공학·소프트웨어학과',
        desc: '알고리즘, 인공지능, 데이터 구조 및 소프트웨어 시스템을 설계하고 구현하는 학문입니다.',
        heroCombo: '미적분Ⅱ + 기하 + 물리학 + 인공지능 기초',
        core: ['미적분Ⅰ', '미적분Ⅱ', '확률과 통계', '기하', '물리학'],
        rec: ['인공지능 수학', '인공지능 기초', '데이터 과학', '정보과학']
      },
      {
        id: 'ee',
        field: '공학계열',
        name: '전기·전자·반도체공학과',
        desc: '반도체 소자, 회로 설계, 통신 및 제어 시스템을 연구하는 첨단 공학 분야입니다.',
        heroCombo: '미적분Ⅱ + 기하 + 물리학 + 전자기와 양자',
        core: ['미적분Ⅰ', '미적분Ⅱ', '기하', '물리학', '전자기와 양자'],
        rec: ['확률과 통계', '화학', '물질과 에너지', '역학과 에너지']
      },
      {
        id: 'bio',
        field: '자연·생명계열',
        name: '생명과학·바이오공학과',
        desc: '유전자, 세포, 생체 분자 원리를 탐구하여 신약과 바이오 기술을 개발합니다.',
        heroCombo: '미적분Ⅰ + 생명과학 + 화학 + 세포와 물질대사',
        core: ['미적분Ⅰ', '화학', '생명과학', '세포와 물질대사'],
        rec: ['미적분Ⅱ', '확률과 통계', '물질과 에너지', '생물의 유전']
      },
      {
        id: 'med',
        field: '의약·보건계열',
        name: '의예·약학·간호학과',
        desc: '인체의 생리·병리적 원리를 이해하고 질병 예방과 치료, 보건 의료를 담당합니다.',
        heroCombo: '미적분Ⅰ + 확률과 통계 + 화학 + 생명과학',
        core: ['미적분Ⅰ', '확률과 통계', '화학', '생명과학', '세포와 물질대사'],
        rec: ['미적분Ⅱ', '물리학', '생물의 유전', '보건']
      },
      {
        id: 'biz',
        field: '인문·사회·상경계열',
        name: '경영·경제학과',
        desc: '기업의 의사결정, 시장 원리, 금융 및 데이터 기반 경영 전략을 탐구합니다.',
        heroCombo: '확률과 통계 + 미적분Ⅰ + 경제 + 정치와 법',
        core: ['확률과 통계', '미적분Ⅰ', '경제'],
        rec: ['사회와 문화', '정치와 법', '세계시민과 지리', '인공지능 수학']
      },
      {
        id: 'media',
        field: '인문·사회·상경계열',
        name: '미디어·언론홍보학과',
        desc: '디지털 미디어 콘텐츠 기획, 저널리즘, 커뮤니케이션과 여론 형성을 연구합니다.',
        heroCombo: '사회와 문화 + 정치와 법 + 화법과 언어 + 문학과 영상',
        core: ['사회와 문화', '정치와 법', '화법과 언어'],
        rec: ['확률과 통계', '현대사회와 윤리', '문학과 영상', '세계사']
      },
      {
        id: 'edu',
        field: '교육·예체능계열',
        name: '교육학·초등교육과',
        desc: '교육 철학, 학습 심리, 교육과정 설계 및 미래 인재 양성을 연구합니다.',
        heroCombo: '사회와 문화 + 윤리와 사상 + 확률과 통계 + 심리학',
        core: ['사회와 문화', '윤리와 사상', '확률과 통계'],
        rec: ['화법과 언어', '독서와 작문', '심리학', '교육학']
      },
      {
        id: 'env',
        field: '자연·생명계열',
        name: '지구환경·기후에너지학과',
        desc: '기후 변화, 해양·대기 시스템, 신재생 에너지와 지속가능한 환경을 연구합니다.',
        heroCombo: '미적분Ⅰ + 지구과학 + 물리학 + 기후변화와 환경생태',
        core: ['미적분Ⅰ', '지구과학', '물리학'],
        rec: ['화학', '지구시스템과학', '기후변화와 환경생태', '확률과 통계']
      }
    ];

    // 2. 제주중앙여고 2022 개정 교육과정 편성 모델 (학기별 지정 + 선택과목군)
    const CURRICULUM_TERMS = [
      {
        termId: '1-1',
        grade: 1,
        label: '1학년 1학기',
        fixed: [
          { name: '공통국어1', credit: 4, area: '국·수·영' },
          { name: '공통수학1', credit: 4, area: '국·수·영' },
          { name: '공통영어1', credit: 4, area: '국·수·영' },
          { name: '한국사1', credit: 3, area: '탐구' },
          { name: '통합사회1', credit: 4, area: '탐구' },
          { name: '통합과학1', credit: 4, area: '탐구' },
          { name: '과학탐구실험1', credit: 1, area: '탐구' },
          { name: '체육1', credit: 2, area: '체육·예술' },
          { name: '음악', credit: 3, area: '체육·예술' }
        ],
        choiceGroups: []
      },
      {
        termId: '1-2',
        grade: 1,
        label: '1학년 2학기',
        fixed: [
          { name: '공통국어2', credit: 4, area: '국·수·영' },
          { name: '공통수학2', credit: 4, area: '국·수·영' },
          { name: '공통영어2', credit: 4, area: '국·수·영' },
          { name: '한국사2', credit: 3, area: '탐구' },
          { name: '통합사회2', credit: 4, area: '탐구' },
          { name: '통합과학2', credit: 4, area: '탐구' },
          { name: '과학탐구실험2', credit: 1, area: '탐구' },
          { name: '체육2', credit: 2, area: '체육·예술' },
          { name: '미술', credit: 3, area: '체육·예술' }
        ],
        choiceGroups: []
      },
      {
        termId: '2-1',
        grade: 2,
        label: '2학년 1학기',
        fixed: [
          { name: '문학', credit: 4, area: '국·수·영' },
          { name: '대수', credit: 4, area: '국·수·영' },
          { name: '영어Ⅰ', credit: 4, area: '국·수·영' },
          { name: '운동과 건강', credit: 2, area: '체육·예술' }
        ],
        choiceGroups: [
          {
            groupId: '2-1-A',
            title: '2학년 1학기 일반선택(탐구·수학)',
            pickCount: 3,
            options: [
              { name: '미적분Ⅰ', credit: 4, area: '국·수·영' },
              { name: '세계시민과 지리', credit: 4, area: '탐구' },
              { name: '세계사', credit: 4, area: '탐구' },
              { name: '사회와 문화', credit: 4, area: '탐구' },
              { name: '현대사회와 윤리', credit: 4, area: '탐구' },
              { name: '물리학', credit: 4, area: '탐구' },
              { name: '화학', credit: 4, area: '탐구' },
              { name: '생명과학', credit: 4, area: '탐구' },
              { name: '지구과학', credit: 4, area: '탐구' }
            ]
          },
          {
            groupId: '2-1-B',
            title: '2학년 1학기 생활·교양·정보 선택',
            pickCount: 1,
            options: [
              { name: '일본어', credit: 3, area: '생활·교양' },
              { name: '중국어', credit: 3, area: '생활·교양' },
              { name: '정보', credit: 3, area: '생활·교양' },
              { name: '인공지능 기초', credit: 3, area: '생활·교양' }
            ]
          }
        ]
      },
      {
        termId: '2-2',
        grade: 2,
        label: '2학년 2학기',
        fixed: [
          { name: '독서와 작문', credit: 4, area: '국·수·영' },
          { name: '영어Ⅱ', credit: 4, area: '국·수·영' },
          { name: '스포츠 문화', credit: 2, area: '체육·예술' }
        ],
        choiceGroups: [
          {
            groupId: '2-2-A',
            title: '2학년 2학기 심화·진로 선택군',
            pickCount: 4,
            options: [
              { name: '확률과 통계', credit: 4, area: '국·수·영' },
              { name: '미적분Ⅱ', credit: 4, area: '국·수·영' },
              { name: '기하', credit: 4, area: '국·수·영' },
              { name: '정치와 법', credit: 4, area: '탐구' },
              { name: '경제', credit: 4, area: '탐구' },
              { name: '윤리와 사상', credit: 4, area: '탐구' },
              { name: '역학과 에너지', credit: 4, area: '탐구' },
              { name: '물질과 에너지', credit: 4, area: '탐구' },
              { name: '세포와 물질대사', credit: 4, area: '탐구' },
              { name: '지구시스템과학', credit: 4, area: '탐구' }
            ]
          },
          {
            groupId: '2-2-B',
            title: '2학년 2학기 생활·교양 심화',
            pickCount: 1,
            options: [
              { name: '일본어 회화', credit: 3, area: '생활·교양' },
              { name: '중국어 회화', credit: 3, area: '생활·교양' },
              { name: '데이터 과학', credit: 3, area: '생활·교양' },
              { name: '심리학', credit: 3, area: '생활·교양' }
            ]
          }
        ]
      },
      {
        termId: '3-1',
        grade: 3,
        label: '3학년 1학기',
        fixed: [
          { name: '스포츠 과학', credit: 2, area: '체육·예술' },
          { name: '음악 연주와 창작', credit: 2, area: '체육·예술' }
        ],
        choiceGroups: [
          {
            groupId: '3-1-A',
            title: '3학년 1학기 진로·융합 선택군',
            pickCount: 5,
            options: [
              { name: '화법과 언어', credit: 4, area: '국·수·영' },
              { name: '영어 독해와 작문', credit: 4, area: '국·수·영' },
              { name: '인공지능 수학', credit: 4, area: '국·수·영' },
              { name: '전자기와 양자', credit: 4, area: '탐구' },
              { name: '생물의 유전', credit: 4, area: '탐구' },
              { name: '기후변화와 환경생태', credit: 4, area: '탐구' },
              { name: '국제 관계의 이해', credit: 4, area: '탐구' },
              { name: '사회문제 탐구', credit: 4, area: '탐구' }
            ]
          },
          {
            groupId: '3-1-B',
            title: '3학년 1학기 교양 선택',
            pickCount: 1,
            options: [
              { name: '교육학', credit: 3, area: '생활·교양' },
              { name: '보건', credit: 3, area: '생활·교양' },
              { name: '진로와 직업', credit: 3, area: '생활·교양' }
            ]
          }
        ]
      },
      {
        termId: '3-2',
        grade: 3,
        label: '3학년 2학기',
        fixed: [
          { name: '체육과 진로 탐구', credit: 2, area: '체육·예술' }
        ],
        choiceGroups: [
          {
            groupId: '3-2-A',
            title: '3학년 2학기 진로 마무리 선택군',
            pickCount: 5,
            options: [
              { name: '문학과 영상', credit: 4, area: '국·수·영' },
              { name: '심화 영어', credit: 4, area: '국·수·영' },
              { name: '경제 수학', credit: 4, area: '국·수·영' },
              { name: '과학사와 문화', credit: 4, area: '탐구' },
              { name: '인문학과 윤리', credit: 4, area: '탐구' },
              { name: '융합과학 탐구', credit: 4, area: '탐구' }
            ]
          },
          {
            groupId: '3-2-B',
            title: '3학년 2학기 교양 마무리',
            pickCount: 1,
            options: [
              { name: '논리와 사고', credit: 3, area: '생활·교양' },
              { name: '생태와 환경', credit: 3, area: '생활·교양' }
            ]
          }
        ]
      }
    ];

    // 2022 개정 교육과정 최소 필수 이수학점 기준
    const REQUIRED_STANDARDS = [
      { area: '국·수·영', label: '국어·수학·영어 교과(군)', min: 81 },
      { area: '탐구', label: '사회(역사/도덕 포함)·과학 교과(군)', min: 32 },
      { area: '체육·예술', label: '체육·예술 교과(군)', min: 20 },
      { area: '생활·교양', label: '기술·가정/정보/제2외국어/교양', min: 16 }
    ];

    // 상태 관리
    let currentMajor = null;
    let selectedSubjects = new Set(); // key: `${groupId}::${subjectName}`

    // 모든 개설 과목 목록 추출 (유무 판별용)
    const ALL_OFFERED_NAMES = new Set();
    CURRICULUM_TERMS.forEach(t => {
      t.fixed.forEach(s => ALL_OFFERED_NAMES.add(s.name));
      t.choiceGroups.forEach(g => g.options.forEach(o => ALL_OFFERED_NAMES.add(o.name)));
    });

    // 초기화
    function init() {
      renderQuickChips();
      renderMajorTable();
      renderPlanner();
      updateCalculations();

      document.getElementById('majorSearchInput').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') searchMajor();
      });
    }

    // 탭 전환
    function switchTab(tabName) {
      const isExp = tabName === 'explorer';
      document.getElementById('explorer').hidden = !isExp;
      document.getElementById('planner').hidden = isExp;
      document.getElementById('tab-explorer').setAttribute('aria-selected', isExp);
      document.getElementById('tab-planner').setAttribute('aria-selected', !isExp);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // 빠른 선택 칩 렌더링
    function renderQuickChips() {
      const wrap = document.getElementById('quickChips');
      wrap.innerHTML = MAJORS_DATA.map(m => `
        <button type="button" class="chip" onclick="selectMajor('${m.id}')">${m.name}</button>
      `).join('');
    }

    // 검색 실행
    function searchMajor() {
      const q = document.getElementById('majorSearchInput').value.trim();
      if (!q) return;
      const found = MAJORS_DATA.find(m =>
        m.name.includes(q) || m.field.includes(q) || m.desc.includes(q)
      );
      if (found) {
        selectMajor(found.id);
      } else {
        document.getElementById('tableKeyword').value = q;
        renderMajorTable();
        document.getElementById('majorTableBody').scrollIntoView({ behavior: 'smooth' });
      }
    }

    // 전공 선택 및 상세 패널 표시
    function selectMajor(majorId) {
      const major = MAJORS_DATA.find(m => m.id === majorId);
      if (!major) return;
      currentMajor = major;

      document.getElementById('resField').textContent = major.field;
      document.getElementById('resTitle').textContent = major.name;
      document.getElementById('resDesc').textContent = major.desc;
      document.getElementById('resHeroCombo').textContent = major.heroCombo;

      document.getElementById('resCoreSubjects').innerHTML = major.core.map(sub => {
        const offered = ALL_OFFERED_NAMES.has(sub);
        return `<span class="subject-tag">${sub} <span class="${offered ? 'badge-avail' : 'badge-miss'}">${offered ? '본교 개설' : '미개설'}</span></span>`;
      }).join('');

      document.getElementById('resRecSubjects').innerHTML = major.rec.map(sub => {
        const offered = ALL_OFFERED_NAMES.has(sub);
        return `<span class="subject-tag">${sub} <span class="${offered ? 'badge-avail' : 'badge-miss'}">${offered ? '본교 개설' : '미개설'}</span></span>`;
      }).join('');

      const card = document.getElementById('majorResultCard');
      card.hidden = false;
      card.scrollIntoView({ behavior: 'smooth', block: 'nearest' });

      // 플래너 상단 배너 업데이트
      document.getElementById('goalPlanTitle').textContent = `목표 전공: ${major.name} (${major.field})`;
      document.getElementById('goalPlanDesc').textContent = `핵심 권장: ${major.core.join(', ')} / 일반 권장: ${major.rec.join(', ')}`;
      document.getElementById('applyGoalBtn').disabled = false;

      renderPlanner();
      updateCalculations();
    }

    function resetMajorView() {
      document.getElementById('majorResultCard').hidden = true;
    }

    // 전공 데이터베이스 표 렌더링
    function renderMajorTable() {
      const field = document.getElementById('fieldFilter').value;
      const kw = document.getElementById('tableKeyword').value.trim().toLowerCase();

      const filtered = MAJORS_DATA.filter(m => {
        const matchField = (field === 'ALL' || m.field === field);
        const fullText = `${m.field} ${m.name} ${m.core.join(' ')} ${m.rec.join(' ')}`.toLowerCase();
        const matchKw = !kw || fullText.includes(kw);
        return matchField && matchKw;
      });

      document.getElementById('tableCountBadge').textContent = `총 ${filtered.length}개 전공`;
      const tbody = document.getElementById('majorTableBody');

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:24px; color:var(--muted);">검색 조건에 일치하는 전공이 없습니다.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(m => `
        <tr>
          <td><strong>${m.field}</strong></td>
          <td><strong>${m.name}</strong></td>
          <td>${m.core.join(', ')}</td>
          <td>${m.rec.join(', ')}</td>
          <td>
            <button type="button" class="btn-crimson" style="font-size:11.5px; padding:5px 9px;" onclick="selectMajorAndGo('${m.id}')">
              설계 반영
            </button>
          </td>
        </tr>
      `).join('');
    }

    function clearTableFilter() {
      document.getElementById('fieldFilter').value = 'ALL';
      document.getElementById('tableKeyword').value = '';
      renderMajorTable();
    }

    function selectMajorAndGo(majorId) {
      selectMajor(majorId);
      switchTab('planner');
    }

    // 선택한 전공의 권장과목을 학업설계 플래너에 자동 반영
    function applyMajorToPlanner() {
      if (!currentMajor) return;
      const targets = new Set([...currentMajor.core, ...currentMajor.rec]);

      CURRICULUM_TERMS.forEach(term => {
        term.choiceGroups.forEach(group => {
          // 현재 그룹에서 이미 선택된 수 계산
          let currentCount = group.options.filter(o => selectedSubjects.has(`${group.groupId}::${o.name}`)).length;

          // 핵심 권장과목 우선 체크, 이후 일반 권장과목 체크
          const orderedOptions = [...group.options].sort((a, b) => {
            const aCore = currentMajor.core.includes(a.name) ? 0 : (currentMajor.rec.includes(a.name) ? 1 : 2);
            const bCore = currentMajor.core.includes(b.name) ? 0 : (currentMajor.rec.includes(b.name) ? 1 : 2);
            return aCore - bCore;
          });

          orderedOptions.forEach(opt => {
            const key = `${group.groupId}::${opt.name}`;
            if (targets.has(opt.name) && !selectedSubjects.has(key) && currentCount < group.pickCount) {
              selectedSubjects.add(key);
              currentCount++;
            }
          });
        });
      });

      switchTab('planner');
      renderPlanner();
      updateCalculations();
    }

    function clearAllSelections() {
      selectedSubjects.clear();
      renderPlanner();
      updateCalculations();
    }

    // 2단계: 학기별 편성표 렌더링
    function renderPlanner() {
      const container = document.getElementById('semesterContainer');
      const coreSet = new Set(currentMajor ? currentMajor.core : []);
      const recSet = new Set(currentMajor ? currentMajor.rec : []);

      container.innerHTML = CURRICULUM_TERMS.map(term => {
        const fixedCredit = term.fixed.reduce((acc, s) => acc + s.credit, 0);
        let electiveCredit = 0;

        const choiceHTML = term.choiceGroups.map(group => {
          const pickedInGroup = group.options.filter(o => selectedSubjects.has(`${group.groupId}::${o.name}`));
          const count = pickedInGroup.length;
          electiveCredit += pickedInGroup.reduce((acc, o) => acc + o.credit, 0);

          const isMatch = count === group.pickCount;
          const isOver = count > group.pickCount;
          const badgeClass = isMatch ? 'ok' : (isOver ? 'err' : '');

          const optionsHTML = group.options.map(opt => {
            const key = `${group.groupId}::${opt.name}`;
            const checked = selectedSubjects.has(key);
            const isCore = coreSet.has(opt.name);
            const isRec = !isCore && recSet.has(opt.name);

            let extraClass = checked ? ' selected' : '';
            if (isCore) extraClass += ' corePick';
            else if (isRec) extraClass += ' recommendedPick';

            return `
              <label class="subject${extraClass}">
                <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleSubject('${key}')">
                <div>
                  <div class="subName">${opt.name}</div>
                  <div class="subMeta">
                    <span class="tag credit">${opt.credit}학점</span>
                    <span class="tag">${opt.area}</span>
                    ${isCore ? '<span class="tag core">핵심권장</span>' : ''}
                    ${isRec ? '<span class="tag rec">일반권장</span>' : ''}
                  </div>
                </div>
              </label>
            `;
          }).join('');

          return `
            <div class="choice-group">
              <div class="groupHead">
                <h5>${group.title} <small style="color:var(--muted); font-weight:600;">(${group.pickCount}과목 선택)</small></h5>
                <span class="group-badge ${badgeClass}">${count} / ${group.pickCount}과목 선택됨</span>
              </div>
              <div class="subjects-grid">${optionsHTML}</div>
            </div>
          `;
        }).join('');

        return `
          <div class="fixedTermGroup" data-grade="${term.grade}">
            <div class="fixedTermHead">
              <h3 class="fixedTermTitle">
                <span class="term-grade">${term.grade}학년</span>
                ${term.label}
              </h3>
              <span class="fixedTermCredit">학기 총 ${fixedCredit + electiveCredit}학점 (지정 ${fixedCredit} + 선택 ${electiveCredit})</span>
            </div>

            <div class="fixed-section">
              <div class="subhead-label">학교 지정과목 (필수 이수)</div>
              <div class="fixedList">
                ${term.fixed.map(s => `
                  <div class="fixedItem">
                    <strong>${s.name}</strong>
                    <span>${s.area} · ${s.credit}학점</span>
                  </div>
                `).join('')}
              </div>
            </div>

            ${term.choiceGroups.length > 0 ? `
              <div class="semester-choice-section">
                <div class="subhead-label" style="margin-bottom:0;">학생 선택과목군</div>
                ${choiceHTML}
              </div>
            ` : ''}
          </div>
        `;
      }).join('');
    }

    function toggleSubject(key) {
      if (selectedSubjects.has(key)) {
        selectedSubjects.delete(key);
      } else {
        selectedSubjects.add(key);
      }
      renderPlanner();
      updateCalculations();
    }

    // 실시간 학점 및 필수 이수 기준 계산
    function updateCalculations() {
      let fixedTotal = 0;
      let electiveTotal = 0;
      let totalGroups = 0;
      let validGroups = 0;

      const areaTotals = {
        '국·수·영': 0,
        '탐구': 0,
        '체육·예술': 0,
        '생활·교양': 0
      };

      CURRICULUM_TERMS.forEach(term => {
        term.fixed.forEach(s => {
          fixedTotal += s.credit;
          if (areaTotals[s.area] !== undefined) areaTotals[s.area] += s.credit;
        });

        term.choiceGroups.forEach(group => {
          totalGroups++;
          let count = 0;
          group.options.forEach(opt => {
            if (selectedSubjects.has(`${group.groupId}::${opt.name}`)) {
              count++;
              electiveTotal += opt.credit;
              if (areaTotals[opt.area] !== undefined) areaTotals[opt.area] += opt.credit;
            }
          });
          if (count === group.pickCount) validGroups++;
        });
      });

      const grandTotal = fixedTotal + electiveTotal;
      const targetTotal = 174;

      document.getElementById('statTotalCredit').textContent = `${grandTotal}학점`;
      document.getElementById('statFixedCredit').textContent = `${fixedTotal}학점`;
      document.getElementById('statElectiveCredit').textContent = `${electiveTotal}학점`;
      document.getElementById('statGroupValid').textContent = `${validGroups} / ${totalGroups} 그룹`;

      const pct = Math.min(100, Math.round((grandTotal / targetTotal) * 100));
      document.getElementById('barTotal').style.width = `${pct}%`;

      const totalBox = document.getElementById('statTotalBox');
      const meterTotal = document.getElementById('meterTotal');
      if (grandTotal > targetTotal) {
        totalBox.classList.add('over-box');
        meterTotal.classList.add('over');
        document.getElementById('statTotalNote').textContent = `기준(174학점)보다 ${grandTotal - targetTotal}학점 초과`;
      } else {
        totalBox.classList.remove('over-box');
        meterTotal.classList.remove('over');
        document.getElementById('statTotalNote').textContent = grandTotal === targetTotal
          ? '교과 이수학점 174학점 충족 완료!'
          : `기준(174학점)까지 ${targetTotal - grandTotal}학점 남음`;
      }

      document.getElementById('barElective').style.width = `${Math.min(100, Math.round((electiveTotal / 96) * 100))}%`;
      document.getElementById('barGroup').style.width = `${totalGroups ? Math.round((validGroups / totalGroups) * 100) : 0}%`;

      // 필수 이수 기준 표 업데이트
      const reqBody = document.getElementById('requiredTableBody');
      reqBody.innerHTML = REQUIRED_STANDARDS.map(std => {
        const earned = areaTotals[std.area] || 0;
        const ok = earned >= std.min;
        return `
          <tr>
            <td><strong>${std.label}</strong></td>
            <td>${std.min}학점 이상</td>
            <td><strong>${earned}학점</strong></td>
            <td><span class="reqStatus ${ok ? 'ok' : 'err'}">${ok ? '충족 완료' : `${std.min - earned}학점 부족`}</span></td>
          </tr>
        `;
      }).join('');
    }

    // A4 인쇄 양식 채우기 및 출력 호출
    function printStudyPlan() {
      const sid = document.getElementById('studentId').value.trim() || '____________';
      const sname = document.getElementById('studentName').value.trim() || '____________';

      document.getElementById('printStudentInfo').textContent = `학번: ${sid}   성명: ${sname}`;
      document.getElementById('printGoalInfo').textContent = currentMajor
        ? `희망 전공: ${currentMajor.name} (${currentMajor.field})`
        : '희망 전공: 자유 설계';
      document.getElementById('printDateInfo').textContent = `작성일: ${new Date().toLocaleDateString('ko-KR')}`;

      const areaTotals = { '국·수·영': 0, '탐구': 0, '체육·예술': 0, '생활·교양': 0 };

      document.getElementById('printSemesterBody').innerHTML = CURRICULUM_TERMS.map(term => {
        const fixedNames = term.fixed.map(s => {
          areaTotals[s.area] += s.credit;
          return `${s.name}(${s.credit})`;
        });
        const fixedSum = term.fixed.reduce((a, s) => a + s.credit, 0);

        const pickedNames = [];
        let pickedSum = 0;
        term.choiceGroups.forEach(g => {
          g.options.forEach(o => {
            if (selectedSubjects.has(`${g.groupId}::${o.name}`)) {
              pickedNames.push(`${o.name}(${o.credit})`);
              pickedSum += o.credit;
              areaTotals[o.area] += o.credit;
            }
          });
        });

        return `
          <tr>
            <td><strong>${term.label}</strong></td>
            <td>${fixedNames.join(', ')}</td>
            <td>${pickedNames.length ? pickedNames.join(', ') : '-'}</td>
            <td><strong>${fixedSum + pickedSum}학점</strong></td>
          </tr>
        `;
      }).join('');

      document.getElementById('printReqBody').innerHTML = REQUIRED_STANDARDS.map(std => {
        const earned = areaTotals[std.area] || 0;
        const ok = earned >= std.min;
        return `
          <tr>
            <td>${std.label}</td>
            <td>${std.min}학점 이상</td>
            <td>${earned}학점</td>
            <td>${ok ? '충족' : `부족 (-${std.min - earned})`}</td>
          </tr>
        `;
      }).join('');

      window.print();
    }

    init();
  </script>
</body>
</html>
