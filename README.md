<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, viewport-fit=cover">
<title>Экзамен ИГиГГ — Инженерная геология и гидрогеология</title>
<style>
  :root {
    --bg: #f6f8fa;
    --surface: #ffffff;
    --surface-2: #eef2f6;
    --text: #1c2430;
    --muted: #5b6777;
    --border: #d6dde6;
    --accent: #2f5d8a;
    --accent-hover: #244a70;
    --accent-soft: #e6eff8;
    --note-bg: #fff4e0;
    --note-border: #e5b869;
    --note-text: #4a3512;
    --ok: #2e7d4f;
    --ok-soft: #e3f3ea;
    --danger: #b43c3c;
    --radius: 14px;
    --shadow: 0 2px 10px rgba(20, 35, 55, 0.06);
    --font-size: 15px;
  }

  [data-theme="dark"] {
    --bg: #0f141b;
    --surface: #18202b;
    --surface-2: #212b3a;
    --text: #e6ecf2;
    --muted: #98a6b8;
    --border: #2c384a;
    --accent: #5e9ad4;
    --accent-hover: #7ab0e3;
    --accent-soft: #1d2f44;
    --note-bg: #2e2515;
    --note-border: #8a6a32;
    --note-text: #f3dfb8;
    --ok: #4cb87a;
    --ok-soft: #173324;
    --danger: #e06c6c;
    --shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
  }

  /* Режим для часов (Samsung Galaxy Watch / AMOLED) */
  body.watch-mode {
    --bg: #000000;
    --surface: #0a0a0a;
    --surface-2: #141414;
    --text: #ffffff;
    --muted: #b0b8c4;
    --border: #2a2a2a;
    --accent: #6eb5ff;
    --accent-hover: #90c8ff;
    --accent-soft: #10243a;
    --note-bg: #1c1508;
    --note-border: #9e752c;
    --note-text: #ffe6b3;
    --ok: #5ce092;
    --ok-soft: #0c2b19;
    background: #000 !important;
    font-size: var(--watch-font, 16px);
  }

  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.55;
    font-size: var(--font-size);
    transition: background 0.2s ease, color 0.2s ease;
  }

  /* Шапка */
  header.topbar {
    position: sticky;
    top: 0;
    z-index: 50;
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    box-shadow: var(--shadow);
  }
  .topbar-inner {
    max-width: 1080px;
    margin: 0 auto;
    padding: 10px 14px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 10px;
    justify-content: space-between;
  }
  .brand {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }
  .brand h1 {
    margin: 0;
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--accent);
    letter-spacing: -0.01em;
  }
  .progress-wrap {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.78rem;
    color: var(--muted);
  }
  .progress-bar {
    width: 110px;
    height: 7px;
    background: var(--surface-2);
    border-radius: 99px;
    overflow: hidden;
    border: 1px solid var(--border);
  }
  .progress-fill {
    height: 100%;
    width: 0%;
    background: var(--ok);
    transition: width 0.25s ease;
  }
  .header-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    align-items: center;
  }

  /* Кнопки */
  button, .btn {
    appearance: none;
    border: 1px solid var(--border);
    background: var(--surface-2);
    color: var(--text);
    padding: 7px 12px;
    border-radius: 10px;
    font-size: 0.84rem;
    font-weight: 600;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    transition: background 0.15s, border-color 0.15s, transform 0.08s;
  }
  button:hover { border-color: var(--accent); }
  button:active { transform: scale(0.97); }
  button.primary {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }
  button.primary:hover { background: var(--accent-hover); }
  button.active {
    background: var(--accent-soft);
    border-color: var(--accent);
    color: var(--accent);
  }
  button.ok-btn.active {
    background: var(--ok-soft);
    border-color: var(--ok);
    color: var(--ok);
  }

  /* Вкладки */
  nav.tabs {
    max-width: 1080px;
    margin: 0 auto;
    padding: 0 14px 8px;
    display: flex;
    gap: 6px;
    overflow-x: auto;
    scrollbar-width: none;
  }
  nav.tabs::-webkit-scrollbar { display: none; }
  nav.tabs button {
    white-space: nowrap;
    padding: 6px 12px;
    border-radius: 99px;
    font-size: 0.82rem;
    background: transparent;
    border-color: transparent;
  }
  nav.tabs button.active {
    background: var(--accent);
    color: #fff;
  }

  /* Основной контейнер */
  main {
    max-width: 1080px;
    margin: 0 auto;
    padding: 16px 14px 80px;
  }

  /* Панель инструментов */
  .toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 14px;
    align-items: center;
  }
  .search-box {
    flex: 1 1 220px;
    position: relative;
  }
  .search-box input {
    width: 100%;
    padding: 9px 12px 9px 34px;
    border-radius: 10px;
    border: 1px solid var(--border);
    background: var(--surface);
    color: var(--text);
    font-size: 0.9rem;
    outline: none;
  }
  .search-box input:focus { border-color: var(--accent); }
  .search-icon {
    position: absolute;
    left: 11px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--muted);
    font-size: 0.9rem;
    pointer-events: none;
  }

  /* Карточки */
  .card-list {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    overflow: hidden;
  }
  .card.learned {
    border-left: 4px solid var(--ok);
  }
  .card-header {
    padding: 13px 15px;
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    user-select: none;
  }
  .card-header:hover { background: var(--surface-2); }
  .card-code {
    font-weight: 800;
    font-size: 0.78rem;
    padding: 3px 8px;
    border-radius: 8px;
    background: var(--accent-soft);
    color: var(--accent);
    white-space: nowrap;
  }
  .card-title {
    flex: 1;
    font-weight: 700;
    font-size: 0.98rem;
  }
  .card-chevron {
    color: var(--muted);
    font-size: 0.85rem;
    transition: transform 0.2s;
  }
  .card.open .card-chevron { transform: rotate(180deg); }
  .card-check {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 0.78rem;
    color: var(--muted);
    padding: 4px 8px;
    border-radius: 8px;
    background: var(--surface-2);
    border: 1px solid var(--border);
    cursor: pointer;
  }
  .card-check input { accent-color: var(--ok); width: 16px; height: 16px; cursor: pointer; }
  .card.learned .card-check {
    background: var(--ok-soft);
    border-color: var(--ok);
    color: var(--ok);
    font-weight: 600;
  }
  .card-body {
    display: none;
    padding: 0 16px 16px;
    border-top: 1px solid var(--border);
  }
  .card.open .card-body { display: block; }
  .card-body p { margin: 10px 0; }
  .card-body ul { margin: 8px 0; padding-left: 20px; }
  .card-body li { margin: 4px 0; }

  /* Формулы и заметки */
  .formula {
    background: var(--surface-2);
    border: 1px solid var(--border);
    border-left: 4px solid var(--accent);
    border-radius: 10px;
    padding: 10px 13px;
    margin: 10px 0;
    font-family: "Cambria Math", "Times New Roman", Georgia, serif;
    font-size: 1.03rem;
    overflow-x: auto;
  }
  .note {
    background: var(--note-bg);
    border: 1px solid var(--note-border);
    border-radius: 10px;
    padding: 10px 13px;
    margin: 10px 0;
    color: var(--note-text);
    font-size: 0.9rem;
  }
  .note strong { display: block; margin-bottom: 2px; }
  .source {
    font-size: 0.78rem;
    color: var(--muted);
    margin-top: 10px;
    padding-top: 8px;
    border-top: 1px dashed var(--border);
  }

  /* Таблицы */
  .table-wrap { overflow-x: auto; margin: 10px 0; }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.86rem;
  }
  th, td {
    border: 1px solid var(--border);
    padding: 7px 9px;
    text-align: left;
  }
  th { background: var(--surface-2); font-weight: 700; }

  /* SVG-схемы */
  .svg-box {
    background: var(--surface-2);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px;
    margin: 10px 0;
    text-align: center;
  }
  .svg-box svg {
    width: 100%;
    max-width: 460px;
    height: auto;
    display: block;
    margin: 0 auto;
  }
  .svg-caption {
    font-size: 0.78rem;
    color: var(--muted);
    margin-top: 6px;
  }

  /* Решение задачи */
  .solution {
    display: none;
    margin-top: 10px;
    padding: 12px;
    border-radius: 10px;
    background: var(--accent-soft);
    border: 1px solid var(--accent);
  }
  .solution.open { display: block; }

  /* Таймер и сетка */
  .info-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 12px;
  }
  .panel {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px;
    box-shadow: var(--shadow);
  }
  .countdown {
    font-size: 1.9rem;
    font-weight: 800;
    color: var(--accent);
    font-variant-numeric: tabular-nums;
    margin: 8px 0;
  }
  .ticket-box {
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 12px;
  }
  .timer-pill {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 14px;
    border-radius: 99px;
    background: var(--accent-soft);
    color: var(--accent);
    font-weight: 800;
    font-size: 1.2rem;
    font-variant-numeric: tabular-nums;
  }

  /* ===== РЕЖИМ ДЛЯ ЧАСОВ ===== */
  .watch-ui { display: none; }
  body.watch-mode header.topbar,
  body.watch-mode main,
  body.watch-mode .desktop-only {
    display: none !important;
  }
  body.watch-mode .watch-ui {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    padding: 18% 12% 24%; /* Безопасные отступы для круглого экрана */
    gap: 10px;
    background: #000;
    color: #fff;
  }
  .watch-top {
    display: flex;
    justify-content: center;
    gap: 6px;
    flex-wrap: wrap;
  }
  .watch-top button {
    background: #141414;
    border: 1px solid #333;
    color: #fff;
    padding: 6px 10px;
    font-size: 0.78rem;
    border-radius: 99px;
  }
  .watch-top button.active {
    background: #6eb5ff;
    color: #000;
    border-color: #6eb5ff;
  }
  .watch-card {
    background: #0a0a0a;
    border: 1px solid #2a2a2a;
    border-radius: 16px;
    padding: 14px;
  }
  .watch-card-code {
    color: #6eb5ff;
    font-weight: 800;
    font-size: 0.85em;
    margin-bottom: 4px;
  }
  .watch-card-title {
    font-weight: 800;
    font-size: 1.05em;
    margin-bottom: 8px;
    line-height: 1.25;
  }
  .watch-card-content {
    font-size: 0.95em;
    line-height: 1.45;
  }
  .watch-card-content .note {
    background: #1c1508;
    border-color: #9e752c;
    color: #ffe6b3;
  }
  .watch-card-content .formula {
    background: #111;
    border-color: #333;
    border-left-color: #6eb5ff;
    color: #fff;
  }
  .watch-nav {
    display: flex;
    gap: 8px;
    justify-content: space-between;
  }
  .watch-nav button {
    flex: 1;
    justify-content: center;
    padding: 12px 8px;
    font-size: 0.95rem;
    background: #181818;
    border: 1px solid #383838;
    color: #fff;
    border-radius: 14px;
  }
  .watch-tools {
    display: flex;
    gap: 6px;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 4px;
  }
  .watch-tools button {
    padding: 6px 10px;
    font-size: 0.78rem;
    background: #111;
    border: 1px solid #333;
    color: #fff;
    border-radius: 99px;
  }
  .watch-float-font {
    position: fixed;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    flex-direction: column;
    gap: 6px;
    z-index: 90;
  }
  .watch-float-font button {
    width: 34px;
    height: 34px;
    padding: 0;
    justify-content: center;
    border-radius: 50%;
    background: rgba(25,25,25,0.88);
    border: 1px solid #555;
    color: #fff;
    font-size: 0.75rem;
    font-weight: 800;
  }
  .empty-state {
    text-align: center;
    padding: 30px;
    color: var(--muted);
    background: var(--surface);
    border: 1px dashed var(--border);
    border-radius: var(--radius);
  }
</style>
</head>
<body>

<!-- ===== ОБЫЧНЫЙ ИНТЕРФЕЙС ===== -->
<header class="topbar">
  <div class="topbar-inner">
    <div class="brand">
      <h1>Инженерная геология и гидрогеология</h1>
      <div class="progress-wrap">
        <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
        <span id="progressText">0 / 42 выучено (0%)</span>
      </div>
    </div>
    <div class="header-actions">
      <button id="watchToggleBtn" title="Режим для Samsung Galaxy Watch">⌚ Часы</button>
      <button id="themeToggleBtn" title="Переключить тему">🌓 Тема</button>
    </div>
  </div>
  <nav class="tabs" id="tabNav">
    <button class="active" data-tab="sec1">I. Теория (16)</button>
    <button data-tab="sec2">II. Гидрогеология (14)</button>
    <button data-tab="formulas">Формулы (A–J)</button>
    <button data-tab="tasks">Задачи (12)</button>
    <button data-tab="ticket">🎲 Случайный билет</button>
    <button data-tab="guide">Как писать</button>
    <button data-tab="plan">План и таймер</button>
  </nav>
</header>

<main>
  <div class="toolbar" id="toolbar">
    <div class="search-box">
      <span class="search-icon">🔍</span>
      <input type="text" id="searchInput" placeholder="Поиск по карточкам, терминам, формулам...">
    </div>
    <button id="expandAllBtn">Раскрыть все</button>
    <button id="collapseAllBtn">Свернуть все</button>
    <button id="onlyUnlearnedBtn" class="ok-btn">Только невыученные</button>
  </div>

  <div id="contentArea"></div>
</main>

<!-- ===== РЕЖИМ ДЛЯ ЧАСОВ ===== -->
<div class="watch-ui" id="watchUI">
  <div class="watch-float-font">
    <button id="watchFontPlus" title="Крупнее">A+</button>
    <button id="watchFontMinus" title="Мельче">A−</button>
  </div>

  <div class="watch-top" id="watchTabs">
    <button data-wtab="sec1" class="active">I</button>
    <button data-wtab="sec2">II</button>
    <button data-wtab="formulas">ƒ</button>
    <button data-wtab="tasks">Зад</button>
    <button data-wtab="ticket">Бил</button>
  </div>

  <div class="watch-card" id="watchCard">
    <div class="watch-card-code" id="watchCardCode">I.1</div>
    <div class="watch-card-title" id="watchCardTitle">Загрузка...</div>
    <div class="watch-card-content" id="watchCardContent"></div>
  </div>

  <div class="watch-nav">
    <button id="watchPrevBtn">◀ Назад</button>
    <button id="watchNextBtn">Вперёд ▶</button>
  </div>

  <div class="watch-tools">
    <button id="watchAutoBtn">▶ Авто</button>
    <button id="watchWakeBtn">💡 Не гасить</button>
    <button id="watchLearnBtn">✓ Знаю</button>
    <button id="watchExitBtn">✕ Выйти</button>
  </div>
</div>

<script>
// ==================== ДАННЫЕ ====================
const SEC1_CARDS = [
  {
    id: "I.1",
    code: "I.1",
    title: "Предмет и задачи инженерной геологии. Состав и строение земной коры",
    body: `
      <p><b>Инженерная геология</b> — наука, изучающая верхнюю часть литосферы (земной коры) в связи с инженерно-строительной деятельностью человека.</p>
      <ul>
        <li><b>3 основные задачи:</b> оценка свойств грунтов, прогноз инженерно-геологических процессов, обоснование мероприятий по устойчивости сооружений.</li>
        <li><b>Строение Земли:</b> ядро (внутреннее и внешнее), мантия (до 2900 км), земная кора (континентальная 35–70 км: осадочный, гранитный, базальтовый слои; океаническая 5–10 км: без гранитного слоя).</li>
      </ul>
      <div class="note"><strong>Пометка преподавателя:</strong>Обязательно указывать границу Мохоровичича (Мохо) между корой и мантией.</div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.2",
    code: "I.2",
    title: "Геологические процессы: эндогенные и экзогенные",
    body: `
      <p><b>Эндогенные</b> (внутренняя энергия Земли): тектонические движения, землетрясения, магматизм, метаморфизм.</p>
      <p><b>Экзогенные</b> (энергия Солнца и сила тяжести): выветривание, денудация, работа поверхностных и подземных вод, ветра, ледников, гравитационные процессы.</p>
      <div class="table-wrap"><table>
        <tr><th>Процесс</th><th>Источник</th><th>Пример для строительства</th></tr>
        <tr><td>Эндогенный</td><td>Тепло недр</td><td>Сейсмичность, разломы</td></tr>
        <tr><td>Экзогенный</td><td>Солнце, гравитация</td><td>Оползни, карст, размыв</td></tr>
      </table></div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.3a",
    code: "I.3а",
    title: "Породообразующие минералы и их физические свойства",
    body: `
      <p><b>Минерал</b> — природное химическое соединение или самородный элемент с определённой кристаллической структурой и составом.</p>
      <ul>
        <li><b>Главные свойства:</b> цвет, черта, блеск, спайность, излом, твёрдость (шкала Мооса 1–10), плотность, реакция с HCl (кальцит вскипает).</li>
        <li><b>Классы:</b> силикаты (кварц, полевые шпаты, слюды), карбонаты (кальцит, доломит), сульфаты (гипс, ангидрит), галогениды (галит).</li>
      </ul>
      <div class="note"><strong>Пометка преподавателя:</strong>Знать эталоны шкалы Мооса: 1 — тальк, 2 — гипс, 3 — кальцит, 7 — кварц, 10 — алмаз.</div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.3b",
    code: "I.3б",
    title: "Горные породы: генетическая классификация (магматические, осадочные, метаморфические)",
    body: `
      <ul>
        <li><b>Магматические:</b> интрузивные (гранит, габбро — полнокристаллические) и эффузивные (базальт, андезит — мелкокристаллические/стекловатые).</li>
        <li><b>Осадочные:</b> обломочные (песчаник, конгломерат, песок, глина), хемогенные (гипс, каменная соль), органогенные (известняк, мел, торф).</li>
        <li><b>Метаморфические:</b> образованы при изменении P и T (мрамор из известняка, кварцит из песчаника, гнейс из гранита, сланцы).</li>
      </ul>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.4",
    code: "I.4",
    title: "Возраст горных пород и геохронологическая шкала",
    body: `
      <p><b>Относительный возраст</b> — последовательность залегания (стратиграфия, руководящие окаменелости). <b>Абсолютный возраст</b> — в годах (радиометрический метод по распаду изотопов U, K, C-14).</p>
      <p><b>Эры фанерозоя:</b> Палеозой (PZ) → Мезозой (MZ) → Кайнозой (KZ: палеоген, неоген, четвертичный Q).</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.5",
    code: "I.5",
    title: "Формы залегания горных пород. Элементы залегания",
    body: `
      <p>Элементы залегания пласта определяются горным компасом:</p>
      <ul>
        <li><b>Простирание</b> — линия пересечения пласта с горизонтальной плоскостью.</li>
        <li><b>Падение</b> — направление наибольшего уклона пласта (перпендикулярно простиранию).</li>
        <li><b>Угол падения (α)</b> — угол между плоскостью пласта и горизонталью.</li>
      </ul>
      <div class="svg-box">
        <svg viewBox="0 0 360 150" xmlns="http://www.w3.org/2000/svg">
          <rect x="0" y="0" width="360" height="150" fill="none"/>
          <line x1="20" y1="40" x2="340" y2="40" stroke="currentColor" stroke-dasharray="4 4" stroke-width="1.5"/>
          <polygon points="40,40 240,40 290,120 90,120" fill="#2f5d8a" fill-opacity="0.22" stroke="#2f5d8a" stroke-width="2"/>
          <line x1="140" y1="40" x2="165" y2="80" stroke="#b43c3c" stroke-width="2.5"/>
          <text x="148" y="32" font-size="12" fill="currentColor">Линия простирания</text>
          <text x="172" y="78" font-size="12" fill="#b43c3c">Падение (α)</text>
          <path d="M 240,40 A 25 25 0 0 1 253,61" fill="none" stroke="#2e7d4f" stroke-width="2"/>
          <text x="258" y="57" font-size="12" fill="#2e7d4f">α</text>
        </svg>
        <div class="svg-caption">Схема элементов залегания наклонного пласта</div>
      </div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.6",
    code: "I.6",
    title: "Складчатые и разрывные нарушения (тектоника)",
    body: `
      <ul>
        <li><b>Складки (пликат.):</b> антиклиналь (выпуклая вверх, в ядре древние породы) и синклиналь (вогнутая вниз, в ядре молодые породы).</li>
        <li><b>Разрывы (дизъюнкт.):</b> сброс (висячее крыло опущено), взброс (висячее крыло поднято), сдвиг (горизонтальное смещение).</li>
      </ul>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.7",
    code: "I.7",
    title: "Выветривание горных пород и его инженерно-геологическое значение",
    body: `
      <p><b>Типы:</b> физическое (температурное, морозное), химическое (окисление, растворение, гидролиз, гидратация), биологическое.</p>
      <p>Снижает прочность пород, увеличивает трещиноватость и водопроницаемость, формирует кору выветривания (элювий).</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.8",
    code: "I.8",
    title: "Классификация грунтов по ГОСТ 25100",
    body: `
      <p><b>Два класса грунтов:</b></p>
      <ul>
        <li><b>Скальные</b> (с жёсткими структурными связями — кристаллизационными и цементационными): скальные, полускальные.</li>
        <li><b>Дисперсные</b> (без жёстких связей): крупнообломочные, пески, пылевато-глинистые (супеси, суглинки, глины).</li>
      </ul>
      <div class="note"><strong>Пометка преподавателя:</strong>Помнить разграничение по числу пластичности I<sub>p</sub>: супесь 1–7, суглинок 7–17, глина &gt; 17.</div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.9",
    code: "I.9",
    title: "Гранулометрический состав дисперсных грунтов",
    body: `
      <p>Относительное содержание частиц разного диаметра (% по массе). Методы: ситовой анализ (частицы &gt; 0,1 мм) и ареометрический/пипеточный (&lt; 0,1 мм).</p>
      <div class="formula">C<sub>u</sub> = d<sub>60</sub> / d<sub>10</sub> &nbsp;— коэффициент неоднородности песка</div>
      <p>Если C<sub>u</sub> &lt; 3 — песок однородный; C<sub>u</sub> ≥ 3 — неоднородный.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.10",
    code: "I.10",
    title: "Физические свойства грунтов (плотность, пористость, влажность)",
    body: `
      <div class="formula">ρ = m / V &nbsp;|&nbsp; ρ<sub>d</sub> = ρ / (1 + w) &nbsp;|&nbsp; e = (ρ<sub>s</sub> / ρ<sub>d</sub>) − 1 &nbsp;|&nbsp; n = e / (1 + e)</div>
      <p><b>Степень влажности:</b> S<sub>r</sub> = (w · ρ<sub>s</sub>) / (e · ρ<sub>w</sub>). При S<sub>r</sub> ≤ 0,5 — маловлажный; 0,5–0,8 — влажный; &gt; 0,8 — насыщенный водой.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.11",
    code: "I.11",
    title: "Водные свойства грунтов. Консистенция глинистых грунтов",
    body: `
      <p>Водные свойства: влагоёмкость, водопроницаемость, размягчаемость, набухание, усадка, просадочность.</p>
      <div class="formula">I<sub>p</sub> = w<sub>L</sub> − w<sub>p</sub> &nbsp;&nbsp;|&nbsp;&nbsp; I<sub>L</sub> = (w − w<sub>p</sub>) / I<sub>p</sub></div>
      <p>По I<sub>L</sub> глинистые грунты делятся на: твёрдые (&lt;0), полутвёрдые (0–0,25), тугопластичные (0,25–0,5), мягкопластичные (0,5–0,75), текучепластичные (0,75–1), текучие (&gt;1).</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.12",
    code: "I.12",
    title: "Механические свойства грунтов: прочность и деформируемость",
    body: `
      <p><b>Закон Кулона (прочность на сдвиг):</b></p>
      <div class="formula">τ = σ · tg φ + c</div>
      <p>Где φ — угол внутреннего трения, c — удельное сцепление, σ — нормальное напряжение.</p>
      <p><b>Деформируемость:</b> характеризуется модулем деформации E (МПа) и коэффициентом сжимаемости m<sub>0</sub> по компрессионной кривой.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.13",
    code: "I.13",
    title: "Особые грунты (лёссы, набухающие, заторфованные, вечномёрзлые)",
    body: `
      <ul>
        <li><b>Просадочные (лёссы):</b> при замачивании под нагрузкой дают резкую дополнительную осадку (ε<sub>sl</sub> ≥ 0,01).</li>
        <li><b>Набухающие:</b> увеличивают объём при увлажнении и дают усадку при высыхании.</li>
        <li><b>Мёрзлые грунты:</b> опасны пучением при промерзании и осадкой при оттаивании.</li>
      </ul>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.14",
    code: "I.14",
    title: "Инженерно-геологические изыскания: стадии и методы",
    body: `
      <p>Основные методы: инженерно-геологическая съёмка, бурение и горные выработки, полевые испытания (штампы, статическое/динамическое зондирование), лабораторные испытания, геофизика, стационарные наблюдения.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  },
  {
    id: "I.15",
    code: "I.15",
    title: "Инженерно-геологическая документация и отчётность",
    body: `
      <p>Итоговый отчёт содержит: текстовую часть, каталоги выработок, колонки скважин, инженерно-геологические разрезы с выделением ИГЭ (инженерно-геологических элементов), карты и таблицы нормативных/расчётных характеристик грунтов.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. I</div>
    `
  }
];

const SEC2_CARDS = [
  {
    id: "II.1",
    code: "II.1",
    title: "Виды воды в горных породах и их свойства",
    body: `
      <p>Парообразная, химически связанная (кристаллизационная), физически связанная (прочно- и рыхлосвязанная), свободная (гравитационная и капиллярная), твёрдая (лёд).</p>
      <p>Для гидрогеологии и расчёта притоков главную роль играет <b>гравитационная вода</b>.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.2",
    code: "II.2",
    title: "Коллекторы и водоупоры. Гидрогеологический разрез",
    body: `
      <p><b>Водоносный горизонт</b> — проницаемый слой породы, насыщенный гравитационной водой. <b>Водоупор</b> — практически непроницаемая порода (глина, нетрещиноватый гранит).</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.3",
    code: "II.3",
    title: "Классификация подземных вод по условиям залегания",
    body: `
      <ul>
        <li><b>Верховодка:</b> временные воды в зоне аэрации на линзах водоупоров.</li>
        <li><b>Грунтовые воды:</b> первый от поверхности постоянный безнапорный горизонт.</li>
        <li><b>Межпластовые (напорные / артезианские):</b> залегают между двумя водоупорами, имеют пьезометрический уровень выше кровли.</li>
      </ul>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.4",
    code: "II.4",
    title: "Физические свойства и химический состав подземных вод",
    body: `
      <p>Минерализация (пресные &lt; 1 г/л, солоноватые 1–10, солёные 10–50, рассолы &gt; 50 г/л), жёсткость (Ca²⁺, Mg²⁺), pH, агрессивность к бетону и металлам (общекислотная, углекислая, сульфатная, магнезиальная, выщелачивающая).</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.5",
    code: "II.5",
    title: "Закон Дарси. Коэффициент фильтрации и гидравлический градиент",
    body: `
      <div class="formula">v = k · i = k · (ΔH / L) &nbsp;&nbsp;|&nbsp;&nbsp; Q = k · i · F</div>
      <p>Где <b>v</b> — скорость фильтрации (м/сут), <b>k</b> — коэффициент фильтрации (м/сут), <b>i</b> — гидравлический градиент, <b>F</b> — площадь поперечного сечения потока.</p>
      <div class="svg-box">
        <svg viewBox="0 0 360 130" xmlns="http://www.w3.org/2000/svg">
          <line x1="30" y1="100" x2="330" y2="100" stroke="currentColor" stroke-width="2"/>
          <line x1="70" y1="30" x2="70" y2="100" stroke="#2f5d8a" stroke-width="3"/>
          <line x1="270" y1="65" x2="270" y2="100" stroke="#2f5d8a" stroke-width="3"/>
          <line x1="70" y1="30" x2="270" y2="65" stroke="#2f5d8a" stroke-width="2" stroke-dasharray="5 3"/>
          <line x1="70" y1="65" x2="270" y2="65" stroke="#b43c3c" stroke-width="1.5" stroke-dasharray="3 3"/>
          <text x="50" y="24" font-size="12" fill="currentColor">H₁</text>
          <text x="275" y="65" font-size="12" fill="currentColor">H₂</text>
          <text x="155" y="118" font-size="12" fill="currentColor">L</text>
          <text x="45" y="52" font-size="12" fill="#b43c3c">ΔH</text>
        </svg>
        <div class="svg-caption">Напор H₁, H₂ и гидравлический градиент i = ΔH / L</div>
      </div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.6",
    code: "II.6",
    title: "Движение подземных вод к совершенным и несовершенным скважинам",
    body: `
      <p><b>Формула Дюпюи (напорный горизонт):</b></p>
      <div class="formula">Q = (2π · k · m · S) / ln(R / r<sub>0</sub>)</div>
      <p><b>Формула Дюпюи (безнапорный горизонт):</b></p>
      <div class="formula">Q = π · k · (H² − h²) / ln(R / r<sub>0</sub>)</div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.7",
    code: "II.7",
    title: "Водопонижение и дренаж в строительстве и подземных выработках",
    body: `
      <p>Способы защиты котлованов и тоннелей: открытый водоотлив, иглофильтры, вакуумное водопонижение, глубинные скважины, барражные стены и инъекционные завесы.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.8=II.12",
    code: "II.8 = II.12",
    title: "Откачки воды, определение k и радиуса влияния R (объединённый вопрос)",
    body: `
      <p>Опытно-фильтрационные работы (ОФР): одиночные и кустовые откачки, наливы в шурфы и скважины. По результатам строят график S(t) и вычисляют водопроводимость T = k·m и радиус влияния R (например, по Кусакину: <b>R = 10·S·√k</b>).</p>
      <div class="note"><strong>Важно:</strong>Вопросы II.8 и II.12 объединены в один билетный блок.</div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.9",
    code: "II.9",
    title: "Суффозия и плывуны",
    body: `
      <p><b>Суффозия</b> — вынос мелких частиц грунта фильтрационным потоком (при i &gt; i<sub>кр</sub>). <b>Плывуны</b> — водонасыщенные пески/супеси, переходящие в текучее состояние.</p>
      <div class="formula">i<sub>кр</sub> = (ρ<sub>s</sub> − ρ<sub>w</sub>) / (ρ<sub>w</sub> · (1 + e))</div>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.10",
    code: "II.10",
    title: "Карст и инженерная защита от него",
    body: `
      <p><b>Карст</b> — растворение горных пород (известняк, доломит, гипс, соль) подземными водами с образованием пустот, воронок и провалов. Меры защиты: обход опасных зон, тампонаж, глубокое заложение свай, перекрытие воронок ж/б плитами.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.11",
    code: "II.11",
    title: "Оползни: причины, типы и меры борьбы",
    body: `
      <p>Причины: подрезка склона, увлажнение и снижение сцепления c, сейсмические толчки, пригрузка бровки. Меры: дренаж, террасирование, подпорные стены, анкеры, контрбанкеты.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.13",
    code: "II.13",
    title: "Устойчивость горных выработок и подземных сооружений",
    body: `
      <p>Зависит от прочности пород, трещиноватости, напряжённого состояния массива, притока воды и типа крепи. При оценке используют коэффициент крепости по Протодьяконову f ≈ σ<sub>сж</sub> / 10 (в МПа).</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.14",
    code: "II.14",
    title: "Сейсмические явления и сейсмическое микрорайонирование",
    body: `
      <p>Интенсивность землетрясений оценивается по 12-балльной шкале MSK-64. Обводнённые рыхлые грунты увеличивают сейсмичность на 1–2 балла по сравнению со скальным основанием.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  },
  {
    id: "II.15",
    code: "II.15",
    title: "Охрана подземных вод и экологический мониторинг",
    body: `
      <p>Зоны санитарной охраны (3 пояса), противофильтрационные экраны, контроль уровня и химического состава воды по наблюдательным скважинам.</p>
      <div class="source">Источник: Экзамен_ИГиГГ.html / разд. II</div>
    `
  }
];

const FORMULAS = [
  { id: "F.A", code: "A", title: "Плотность и сухой грунт", body: `<div class="formula">ρ = m / V &nbsp;|&nbsp; ρ<sub>d</sub> = ρ / (1 + w)</div><p>m — масса, V — объём, w — природная влажность (в долях ед.).</p>` },
  { id: "F.B", code: "B", title: "Пористость и коэффициент пористости", body: `<div class="formula">e = (ρ<sub>s</sub> − ρ<sub>d</sub>) / ρ<sub>d</sub> &nbsp;|&nbsp; n = e / (1 + e)</div><p>ρ<sub>s</sub> — плотность частиц грунта.</p>` },
  { id: "F.C", code: "C", title: "Степень влажности", body: `<div class="formula">S<sub>r</sub> = (w · ρ<sub>s</sub>) / (e · ρ<sub>w</sub>)</div><p>ρ<sub>w</sub> = 1 г/см³.</p>` },
  { id: "F.D", code: "D", title: "Число пластичности и показатель текучести", body: `<div class="formula">I<sub>p</sub> = w<sub>L</sub> − w<sub>p</sub> &nbsp;|&nbsp; I<sub>L</sub> = (w − w<sub>p</sub>) / I<sub>p</sub></div><p>w<sub>L</sub> — граница текучести, w<sub>p</sub> — граница раскатывания.</p>` },
  { id: "F.E", code: "E", title: "Неоднородность гранулометрического состава", body: `<div class="formula">C<sub>u</sub> = d<sub>60</sub> / d<sub>10</sub></div><p>d<sub>60</sub>, d<sub>10</sub> — диаметры частиц, меньше которых 60% и 10% массы грунта.</p>` },
  { id: "F.F", code: "F", title: "Закон Кулона (прочность на сдвиг)", body: `<div class="formula">τ = σ · tg φ + c</div><p>φ — угол внутреннего трения, c — удельное сцепление.</p>` },
  { id: "F.G", code: "G", title: "Закон Дарси", body: `<div class="formula">v = k · i &nbsp;|&nbsp; i = ΔH / L &nbsp;|&nbsp; Q = k · i · F</div><p>k — коэффициент фильтрации, F — площадь сечения.</p>` },
  { id: "F.H", code: "H", title: "Приток к скважине (Дюпюи)", body: `<div class="formula">Напорн.: Q = 2πkmS / ln(R/r₀)<br>Безнап.: Q = πk(H²−h²) / ln(R/r₀)</div><p>S — понижение, R — радиус влияния, r₀ — радиус скважины.</p>` },
  { id: "F.I", code: "I", title: "Критический градиент суффозии", body: `<div class="formula">i<sub>кр</sub> = (ρ<sub>s</sub> − ρ<sub>w</sub>) / (ρ<sub>w</sub> · (1 + e))</div><p>Условие отсутствия выпора/суффозии: i &lt; i<sub>кр</sub>.</p>` },
  { id: "F.J", code: "J", title: "Крепость по Протодьяконову", body: `<div class="formula">f ≈ σ<sub>сж</sub> / 10 &nbsp;(σ<sub>сж</sub> в МПа)</div><p>Используется при расчёте устойчивости подземных выработок.</p>` }
];

const TASKS = [
  { id: "T.1", code: "З.1", title: "Определить плотность сухого грунта", q: "ρ = 1,92 г/см³, w = 0,20. Найти ρ_d.", a: "ρ_d = 1,92 / (1 + 0,20) = <b>1,60 г/см³</b>." },
  { id: "T.2", code: "З.2", title: "Найти коэффициент пористости e", q: "ρ_s = 2,68 г/см³, ρ_d = 1,60 г/см³. Найти e и n.", a: "e = (2,68 / 1,60) − 1 = <b>0,675</b>; n = 0,675 / 1,675 = <b>0,403 (40,3%)</b>." },
  { id: "T.3", code: "З.3", title: "Степень влажности S_r", q: "w = 0,18, ρ_s = 2,65, e = 0,65. Найти S_r.", a: "S_r = (0,18 · 2,65) / (0,65 · 1) = <b>0,73</b> (влажный грунт)." },
  { id: "T.4", code: "З.4", title: "Определить вид глинистого грунта", q: "w_L = 0,34, w_p = 0,21, w = 0,28. Найти I_p и I_L.", a: "I_p = 0,34 − 0,21 = <b>0,13 (суглинок)</b>; I_L = (0,28 − 0,21) / 0,13 = <b>0,54 (мягкопластичный)</b>." },
  { id: "T.5", code: "З.5", title: "Коэффициент неоднородности песка", q: "d_60 = 0,8 мм, d_10 = 0,2 мм. Оценить однородность.", a: "C_u = 0,8 / 0,2 = <b>4,0 ≥ 3</b> (песок неоднородный)." },
  { id: "T.6", code: "З.6", title: "Сопротивление сдвигу по Кулону", q: "σ = 200 кПа, φ = 26° (tg 26° ≈ 0,488), c = 15 кПа. Найти τ.", a: "τ = 200 · 0,488 + 15 = <b>112,6 кПа</b>." },
  { id: "T.7", code: "З.7", title: "Скорость фильтрации по Дарси", q: "k = 5 м/сут, ΔH = 4 м, L = 100 м. Найти i и v.", a: "i = 4 / 100 = 0,04; v = 5 · 0,04 = <b>0,20 м/сут</b>." },
  { id: "T.8", code: "З.8", title: "Расход подземного потока", q: "k = 8 м/сут, i = 0,02, F = 50 м². Найти Q.", a: "Q = 8 · 0,02 · 50 = <b>8 м³/сут</b>." },
  { id: "T.9", code: "З.9", title: "Дебит напорной скважины", q: "k = 6 м/сут, m = 10 м, S = 4 м, R = 100 м, r_0 = 0,1 м (ln 1000 ≈ 6,91). Найти Q.", a: "Q = (2 · 3,14 · 6 · 10 · 4) / 6,91 ≈ <b>218 м³/сут</b>." },
  { id: "T.10", code: "З.10", title: "Радиус влияния по Кусакину", q: "S = 5 м, k = 9 м/сут. Найти R.", a: "R = 10 · 5 · √9 = <b>150 м</b>." },
  { id: "T.11", code: "З.11", title: "Критический градиент суффозии", q: "ρ_s = 2,65 г/см³, ρ_w = 1,0, e = 0,65. Найти i_кр.", a: "i_кр = (2,65 − 1) / (1 · 1,65) = <b>1,00</b>." },
  { id: "T.12", code: "З.12", title: "Коэффициент крепости по Протодьяконову", q: "Предел прочности известняка на одноосное сжатие σ_сж = 80 МПа. Найти f.", a: "f = 80 / 10 = <b>8</b> (крепкая порода)." }
];

const ALL_ITEMS_COUNT = SEC1_CARDS.length + SEC2_CARDS.length + TASKS.length;

// ==================== СОСТОЯНИЕ ====================
let state = {
  tab: "sec1",
  onlyUnlearned: false,
  search: "",
  learned: JSON.parse(localStorage.getItem("igigg_learned") || "{}"),
  theme: localStorage.getItem("igigg_theme") || (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light"),
  watchTab: "sec1",
  watchIndex: 0,
  watchFont: parseInt(localStorage.getItem("igigg_watch_font") || "16", 10)
};

let autoScrollTimer = null;
let wakeLock = null;
let ticketTimer = null;
let ticketSeconds = 30 * 60;
let currentTicket = null;

// ==================== ИНИЦИАЛИЗАЦИЯ ====================
function applyTheme() {
  document.documentElement.setAttribute("data-theme", state.theme);
  localStorage.setItem("igigg_theme", state.theme);
}

function saveLearned() {
  localStorage.setItem("igigg_learned", JSON.stringify(state.learned));
  updateProgress();
}

function updateProgress() {
  const keys = [...SEC1_CARDS, ...SEC2_CARDS, ...TASKS].map(x => x.id);
  const done = keys.filter(k => state.learned[k]).length;
  const pct = Math.round((done / ALL_ITEMS_COUNT) * 100);
  document.getElementById("progressFill").style.width = pct + "%";
  document.getElementById("progressText").textContent = `${done} / ${ALL_ITEMS_COUNT} выучено (${pct}%)`;
}

function generateTicket() {
  const q1 = SEC1_CARDS[Math.floor(Math.random() * SEC1_CARDS.length)];
  const q2 = SEC2_CARDS[Math.floor(Math.random() * SEC2_CARDS.length)];
  const t = TASKS[Math.floor(Math.random() * TASKS.length)];
  currentTicket = { q1, q2, t };
  ticketSeconds = 30 * 60;
  clearInterval(ticketTimer);
  render();
  if (document.body.classList.contains("watch-mode")) renderWatch();
}

function formatMMSS(sec) {
  const m = String(Math.floor(sec / 60)).padStart(2, "0");
  const s = String(sec % 60).padStart(2, "0");
  return `${m}:${s}`;
}

function renderCardHTML(item, isTask = false) {
  const isLearned = !!state.learned[item.id];
  const label = isTask ? "решил сам" : "выучил";
  const bodyContent = isTask
    ? `<p><b>Условие:</b> ${item.q}</p><button class="primary" onclick="this.nextElementSibling.classList.toggle('open')">Показать / скрыть решение</button><div class="solution">${item.a}</div>`
    : item.body;
  return `
    <article class="card ${isLearned ? "learned" : ""}" data-id="${item.id}">
      <div class="card-header" onclick="toggleCard(event, '${item.id}')">
        <span class="card-code">${item.code}</span>
        <span class="card-title">${item.title}</span>
        <label class="card-check" onclick="event.stopPropagation()">
          <input type="checkbox" ${isLearned ? "checked" : ""} onchange="toggleLearned('${item.id}', this.checked)">
          <span>${label}</span>
        </label>
        <span class="card-chevron">▼</span>
      </div>
      <div class="card-body">${bodyContent}</div>
    </article>
  `;
}

function toggleCard(e, id) {
  const card = e.currentTarget.closest(".card");
  if (card) card.classList.toggle("open");
}

function toggleLearned(id, val) {
  state.learned[id] = val;
  saveLearned();
  render();
}

function matchesSearch(item) {
  if (!state.search) return true;
  const hay = (item.code + " " + item.title + " " + (item.body || "") + " " + (item.q || "")).toLowerCase();
  return hay.includes(state.search.toLowerCase());
}

function render() {
  const area = document.getElementById("contentArea");
  const toolbar = document.getElementById("toolbar");
  const showToolbar = ["sec1", "sec2", "formulas", "tasks"].includes(state.tab);
  toolbar.style.display = showToolbar ? "flex" : "none";

  document.querySelectorAll("#tabNav button").forEach(btn => {
    btn.classList.toggle("active", btn.dataset.tab === state.tab);
  });
  document.getElementById("onlyUnlearnedBtn").classList.toggle("active", state.onlyUnlearned);

  if (state.tab === "sec1" || state.tab === "sec2") {
    const src = state.tab === "sec1" ? SEC1_CARDS : SEC2_CARDS;
    const filtered = src.filter(x => (!state.onlyUnlearned || !state.learned[x.id]) && matchesSearch(x));
    area.innerHTML = filtered.length
      ? `<div class="card-list">${filtered.map(x => renderCardHTML(x, false)).join("")}</div>`
      : `<div class="empty-state">Ничего не найдено. Попробуйте сбросить поиск или фильтр.</div>`;
  } else if (state.tab === "formulas") {
    const filtered = FORMULAS.filter(matchesSearch);
    area.innerHTML = filtered.length
      ? `<div class="card-list">${filtered.map(f => `
          <article class="card open">
            <div class="card-header"><span class="card-code">${f.code}</span><span class="card-title">${f.title}</span></div>
            <div class="card-body">${f.body}</div>
          </article>`).join("")}</div>`
      : `<div class="empty-state">Формулы не найдены.</div>`;
  } else if (state.tab === "tasks") {
    const filtered = TASKS.filter(x => (!state.onlyUnlearned || !state.learned[x.id]) && matchesSearch(x));
    area.innerHTML = filtered.length
      ? `<div class="card-list">${filtered.map(x => renderCardHTML(x, true)).join("")}</div>`
      : `<div class="empty-state">Задачи не найдены.</div>`;
  } else if (state.tab === "ticket") {
    if (!currentTicket) generateTicket();
    area.innerHTML = `
      <div class="panel">
        <div style="display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between;">
          <div>
            <h2 style="margin:0 0 4px;">Случайный экзаменационный билет</h2>
            <span style="color:var(--muted);font-size:0.88rem;">2 вопроса (раздел I + раздел II) и 1 практическая задача</span>
          </div>
          <div style="display:flex;gap:8px;align-items:center;">
            <span class="timer-pill" id="ticketTimerDisplay">${formatMMSS(ticketSeconds)}</span>
            <button class="primary" onclick="startTicketTimer()">▶ Старт 30 мин</button>
            <button onclick="generateTicket()">🎲 Новый билет</button>
          </div>
        </div>
        <div class="ticket-box">
          ${renderCardHTML(currentTicket.q1, false)}
          ${renderCardHTML(currentTicket.q2, false)}
          ${renderCardHTML(currentTicket.t, true)}
        </div>
      </div>
    `;
  } else if (state.tab === "guide") {
    area.innerHTML = `
      <div class="info-grid">
        <div class="panel">
          <h3>Как отвечать на отлично</h3>
          <ul>
            <li><b>Определение → классификация → схема → формула → инженерный смысл.</b></li>
            <li>Всегда подписывайте единицы измерения (м/сут, кПа, г/см³, доли ед.).</li>
            <li>Если забыли точное число — дайте качественную оценку и покажите знание метода расчёта.</li>
            <li>Рисуйте схемы карандашом крупно и аккуратно (разрез, напор, пласт).</li>
          </ul>
        </div>
        <div class="panel">
          <h3>План на 30 минут ответа</h3>
          <div class="table-wrap"><table>
            <tr><th>Минуты</th><th>Действие</th></tr>
            <tr><td>0–3 мин</td><td>Прочитать билет, набросать план тезисов</td></tr>
            <tr><td>3–12 мин</td><td>Вопрос I: определения, таблицы, схема</td></tr>
            <tr><td>12–21 мин</td><td>Вопрос II: закон Дарси/Дюпюи, процессы</td></tr>
            <tr><td>21–27 мин</td><td>Задача: дано → формула → расчёт → вывод</td></tr>
            <tr><td>27–30 мин</td><td>Проверка размерностей и ключевых фраз</td></tr>
          </table></div>
        </div>
      </div>
    `;
  } else if (state.tab === "plan") {
    area.innerHTML = `
      <div class="info-grid">
        <div class="panel">
          <h3>До экзамена (Пн, 21 декабря, 9:00 МСК)</h3>
          <div class="countdown" id="examCountdown">Вычисляем...</div>
          <p style="color:var(--muted);font-size:0.86rem;">Таймер автоматически ориентируется на ближайший понедельник 21 декабря 9:00 МСК.</p>
        </div>
        <div class="panel">
          <h3>Рекомендуемое расписание</h3>
          <ul>
            <li><b>Утро:</b> Раздел I (грунты, свойства, классификация ГОСТ 25100).</li>
            <li><b>День:</b> Раздел II (подземные воды, Дарси, Дюпюи, карст, оползни).</li>
            <li><b>Вечер:</b> 12 задач руками + 3 случайных билета по таймеру.</li>
            <li><b>Перед сном / в дороге:</b> Режим часов для повторения формул A–J.</li>
          </ul>
        </div>
      </div>
    `;
    updateExamCountdown();
  }
}

function startTicketTimer() {
  clearInterval(ticketTimer);
  ticketTimer = setInterval(() => {
    if (ticketSeconds > 0) {
      ticketSeconds--;
      const el = document.getElementById("ticketTimerDisplay");
      if (el) el.textContent = formatMMSS(ticketSeconds);
    } else {
      clearInterval(ticketTimer);
    }
  }, 1000);
}

function updateExamCountdown() {
  const el = document.getElementById("examCountdown");
  if (!el) return;
  const now = new Date();
  // 21 декабря 09:00 МСК (UTC+3 = 06:00 UTC)
  let target = new Date(Date.UTC(now.getUTCFullYear(), 11, 21, 6, 0, 0));
  if (now >= target) {
    el.textContent = "Экзамен идёт / завершён";
    return;
  }
  const diff = target - now;
  const d = Math.floor(diff / 86400000);
  const h = Math.floor((diff % 86400000) / 3600000);
  const m = Math.floor((diff % 3600000) / 60000);
  const s = Math.floor((diff % 60000) / 1000);
  el.textContent = `${d}д ${String(h).padStart(2,"0")}:${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
}
setInterval(updateExamCountdown, 1000);

// ==================== РЕЖИМ ДЛЯ ЧАСОВ ====================
function getWatchList() {
  if (state.watchTab === "sec1") return SEC1_CARDS;
  if (state.watchTab === "sec2") return SEC2_CARDS;
  if (state.watchTab === "formulas") return FORMULAS;
  if (state.watchTab === "tasks") return TASKS;
  if (state.watchTab === "ticket") {
    if (!currentTicket) generateTicket();
    return [currentTicket.q1, currentTicket.q2, currentTicket.t];
  }
  return SEC1_CARDS;
}

function renderWatch() {
  const list = getWatchList();
  if (state.watchIndex >= list.length) state.watchIndex = 0;
  if (state.watchIndex < 0) state.watchIndex = list.length - 1;
  const item = list[state.watchIndex];

  document.documentElement.style.setProperty("--watch-font", state.watchFont + "px");
  document.querySelectorAll("#watchTabs button").forEach(b => b.classList.toggle("active", b.dataset.wtab === state.watchTab));

  document.getElementById("watchCardCode").textContent = `${item.code}  (${state.watchIndex + 1}/${list.length})`;
  document.getElementById("watchCardTitle").textContent = item.title;
  document.getElementById("watchCardContent").innerHTML = item.body
    ? item.body
    : `<p><b>Условие:</b> ${item.q}</p><div class="note"><strong>Ответ:</strong>${item.a}</div>`;

  const learnBtn = document.getElementById("watchLearnBtn");
  learnBtn.textContent = state.learned[item.id] ? "✓ Выучено" : "○ Знаю";
  learnBtn.style.borderColor = state.learned[item.id] ? "#5ce092" : "#333";
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function setWatchMode(on) {
  document.body.classList.toggle("watch-mode", on);
  if (on) renderWatch();
  else stopAutoScroll();
}

function stopAutoScroll() {
  clearInterval(autoScrollTimer);
  autoScrollTimer = null;
  document.getElementById("watchAutoBtn").textContent = "▶ Авто";
}

// ==================== СОБЫТИЯ ====================
document.getElementById("tabNav").addEventListener("click", e => {
  if (e.target.tagName === "BUTTON") {
    state.tab = e.target.dataset.tab;
    render();
  }
});

document.getElementById("searchInput").addEventListener("input", e => {
  state.search = e.target.value;
  render();
});

document.getElementById("expandAllBtn").addEventListener("click", () => {
  document.querySelectorAll("#contentArea .card").forEach(c => c.classList.add("open"));
});

document.getElementById("collapseAllBtn").addEventListener("click", () => {
  document.querySelectorAll("#contentArea .card").forEach(c => c.classList.remove("open"));
});

document.getElementById("onlyUnlearnedBtn").addEventListener("click", () => {
  state.onlyUnlearned = !state.onlyUnlearned;
  render();
});

document.getElementById("themeToggleBtn").addEventListener("click", () => {
  state.theme = state.theme === "dark" ? "light" : "dark";
  applyTheme();
});

document.getElementById("watchToggleBtn").addEventListener("click", () => setWatchMode(true));
document.getElementById("watchExitBtn").addEventListener("click", () => setWatchMode(false));

document.getElementById("watchTabs").addEventListener("click", e => {
  if (e.target.tagName === "BUTTON") {
    state.watchTab = e.target.dataset.wtab;
    state.watchIndex = 0;
    renderWatch();
  }
});

document.getElementById("watchPrevBtn").addEventListener("click", () => { state.watchIndex--; renderWatch(); });
document.getElementById("watchNextBtn").addEventListener("click", () => { state.watchIndex++; renderWatch(); });

document.getElementById("watchFontPlus").addEventListener("click", () => {
  state.watchFont = Math.min(26, state.watchFont + 1);
  localStorage.setItem("igigg_watch_font", state.watchFont);
  document.documentElement.style.setProperty("--watch-font", state.watchFont + "px");
});
document.getElementById("watchFontMinus").addEventListener("click", () => {
  state.watchFont = Math.max(12, state.watchFont - 1);
  localStorage.setItem("igigg_watch_font", state.watchFont);
  document.documentElement.style.setProperty("--watch-font", state.watchFont + "px");
});

document.getElementById("watchLearnBtn").addEventListener("click", () => {
  const item = getWatchList()[state.watchIndex];
  if (item && item.id) {
    state.learned[item.id] = !state.learned[item.id];
    saveLearned();
    renderWatch();
  }
});

document.getElementById("watchAutoBtn").addEventListener("click", () => {
  if (autoScrollTimer) {
    stopAutoScroll();
  } else {
    document.getElementById("watchAutoBtn").textContent = "⏸ Стоп";
    autoScrollTimer = setInterval(() => {
      state.watchIndex++;
      renderWatch();
    }, 9000);
  }
});

document.getElementById("watchWakeBtn").addEventListener("click", async () => {
  const btn = document.getElementById("watchWakeBtn");
  try {
    if (!wakeLock && "wakeLock" in navigator) {
      wakeLock = await navigator.wakeLock.request("screen");
      btn.textContent = "💡 Вкл";
      wakeLock.addEventListener("release", () => { wakeLock = null; btn.textContent = "💡 Не гасить"; });
    } else if (wakeLock) {
      await wakeLock.release();
      wakeLock = null;
      btn.textContent = "💡 Не гасить";
    } else {
      btn.textContent = "💡 Нет API";
    }
  } catch (err) {
    btn.textContent = "💡 Ошибка";
  }
});

// Старт
applyTheme();
updateProgress();
render();

// Авто-включение режима часов по ?watch=1 или ширине <= 420px
const params = new URLSearchParams(window.location.search);
if (params.get("watch") === "1" || window.innerWidth <= 420) {
  setWatchMode(true);
}
</script>
</body>
</html>
