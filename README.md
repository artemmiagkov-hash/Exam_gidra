<!DOCTYPE html>
<html lang="ru" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Шпаргалка ОЭиЭл (31 вопрос)</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Font: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
        },
      },
    };
  </script>
  <style>
    /* Плавное раскрытие аккордеона */
    .accordion-content {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows 0.25s ease-out;
    }
    .accordion-item.open .accordion-content {
      grid-template-rows: 1fr;
    }
    .accordion-inner {
      overflow: hidden;
    }
    .accordion-item.open .chevron {
      transform: rotate(180deg);
    }
    /* Подсветка формул */
    .formula-block {
      font-family: 'JetBrains Mono', monospace;
    }

    /* =====================================================================
       РЕЖИМ ДЛЯ ЧАСОВ (AMOLED #000000, безопасные поля под круглый экран)
       ===================================================================== */
    body.watch-mode {
      background-color: #000000 !important;
      color: #f8fafc !important;
      overflow: hidden;
    }
    body.watch-mode > header,
    body.watch-mode > main,
    body.watch-mode > footer {
      display: none !important;
    }
    #watch-view {
      display: none;
    }
    body.watch-mode #watch-view {
      display: flex;
      flex-direction: column;
      height: 100dvh;
      width: 100vw;
      background-color: #000000;
      color: #f8fafc;
      /* Безопасные отступы, чтобы текст не обрезался на круглых часах */
      padding: env(safe-area-inset-top, 10px) env(safe-area-inset-right, 14px) env(safe-area-inset-bottom, 10px) env(safe-area-inset-left, 14px);
    }
    /* Адаптация содержимого формул и таблиц внутри режима часов */
    #watch-body .formula-block {
      background-color: #0a0a0a !important;
      border-color: #262626 !important;
      color: #93c5fd !important;
      font-size: 13px !important;
      line-height: 1.45 !important;
      padding: 8px 10px !important;
      word-break: break-word;
    }
    #watch-body table {
      font-size: 12px !important;
    }
    #watch-body th,
    #watch-body td {
      padding: 6px 8px !important;
      background-color: #000000 !important;
      color: #e2e8f0 !important;
      border-color: #262626 !important;
    }
    #watch-body ul,
    #watch-body ol {
      padding-left: 1.1rem;
    }
    #watch-body svg {
      max-width: 100%;
      height: auto;
      background: #0a0a0a;
      border-radius: 12px;
      border: 1px solid #262626;
      padding: 4px;
    }
    #watch-body .exam-tip {
      background-color: #1c1917 !important;
      border-color: #78350f !important;
      color: #fde68a !important;
    }
    #watch-body .example-box {
      background-color: #052e16 !important;
      border-color: #166534 !important;
      color: #bbf7d0 !important;
    }
    /* Скрываем полосу прокрутки для более чистого вида на часах */
    .watch-scroll::-webkit-scrollbar {
      width: 3px;
    }
    .watch-scroll::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 font-sans antialiased transition-colors duration-200 min-h-screen">

  <!-- Фиксированная верхняя панель -->
  <header class="sticky top-0 z-40 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 shadow-sm">
    <div class="max-w-5xl mx-auto px-4 py-3 space-y-3">
      <!-- Верхняя строка: заголовок, счётчик прогресса, переключатель темы -->
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-blue-600 text-white flex items-center justify-center font-bold text-sm shadow-sm">
            Ω
          </div>
          <div>
            <h1 class="text-lg sm:text-xl font-bold tracking-tight leading-tight">
              Шпаргалка ОЭиЭл <span class="text-slate-500 dark:text-slate-400 font-medium text-base">(31 вопрос)</span>
            </h1>
            <p class="text-xs text-slate-500 dark:text-slate-400">Основы электротехники и электроники</p>
          </div>
        </div>

        <div class="flex items-center gap-2 sm:gap-3">
          <!-- Счётчик выученных вопросов -->
          <div class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-emerald-50 dark:bg-emerald-950/60 border border-emerald-200 dark:border-emerald-800/70">
            <span class="text-xs sm:text-sm font-semibold text-emerald-700 dark:text-emerald-300" id="progress-text">
              Выучено: 0 / 31
            </span>
          </div>

          <!-- Переключатель режима для часов -->
          <button id="watch-mode-toggle" type="button" aria-label="Режим для часов" title="Режим для часов (AMOLED)"
            class="inline-flex items-center gap-1.5 px-2.5 py-2 rounded-xl bg-slate-900 text-white hover:bg-slate-800 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-700 text-xs sm:text-sm font-medium transition">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="12" cy="12" r="7" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3l2 1.5M9 2h6m-6 20h6" />
            </svg>
            <span class="hidden sm:inline">Часы</span>
          </button>

          <!-- Переключатель светлой / тёмной темы -->
          <button id="theme-toggle" type="button" aria-label="Переключить тему"
            class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition">
            <!-- Иконка солнца (показывается в тёмной теме) -->
            <svg id="icon-sun" class="w-5 h-5 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m8.66-9h-1M4.34 12h-1m15.07-6.07l-.7.7M6.34 17.66l-.7.7m12.73 0l-.7-.7M6.34 6.34l-.7-.7M12 7a5 5 0 100 10 5 5 0 000-10z" />
            </svg>
            <!-- Иконка луны (показывается в светлой теме) -->
            <svg id="icon-moon" class="w-5 h-5 block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3a7 7 0 009.79 9.79z" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Полоса прогресса -->
      <div class="w-full h-1.5 bg-slate-200 dark:bg-slate-800 rounded-full overflow-hidden">
        <div id="progress-bar" class="h-full bg-emerald-500 transition-all duration-300" style="width: 0%"></div>
      </div>

      <!-- Поиск и кнопки управления -->
      <div class="flex flex-col sm:flex-row gap-2">
        <div class="relative flex-1">
          <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 10a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          <input id="search-input" type="search" placeholder="Поиск по вопросам и ответам (например: Кирхгоф, резонанс, диод)..."
            class="w-full pl-9 pr-4 py-2 text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-blue-500 placeholder:text-slate-400" />
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button id="expand-all" type="button"
            class="px-3 py-2 text-xs sm:text-sm font-medium rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 transition">
            Развернуть все
          </button>
          <button id="collapse-all" type="button"
            class="px-3 py-2 text-xs sm:text-sm font-medium rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 transition">
            Свернуть все
          </button>
        </div>
      </div>

      <!-- Вкладки фильтрации -->
      <nav class="flex flex-wrap gap-2" aria-label="Фильтр по категориям">
        <button data-filter="all" class="filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-blue-600 text-white">
          Все (31)
        </button>
        <button data-filter="cat1" class="filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-slate-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700">
          Категория 1: Постоянный ток (14)
        </button>
        <button data-filter="cat2" class="filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-slate-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700">
          Категория 2: Переменный ток и электроника (17)
        </button>
      </nav>
    </div>
  </header>

  <!-- Основной контент -->
  <main class="max-w-5xl mx-auto px-4 py-6">
    <div id="questions-container" class="space-y-3"></div>
    <div id="empty-state" class="hidden text-center py-12">
      <p class="text-slate-500 dark:text-slate-400 text-base">Ничего не найдено по вашему запросу.</p>
    </div>
  </main>

  <footer class="max-w-5xl mx-auto px-4 py-6 text-center text-xs text-slate-400 dark:text-slate-500">
    Прогресс изучения сохраняется автоматически в браузере (localStorage).
  </footer>

  <!-- =====================================================================
       ИНТЕРФЕЙС РЕЖИМА ДЛЯ ЧАСОВ
       ===================================================================== -->
  <section id="watch-view" aria-label="Режим для часов">
    <!-- Верхняя компактная панель: счётчик, фильтр и кнопка выхода -->
    <div class="shrink-0 flex flex-col items-center gap-1.5 pt-2 pb-1.5 px-4 border-b border-neutral-800">
      <div class="w-full max-w-[320px] flex items-center justify-between gap-2">
        <span id="watch-counter" class="text-sm font-bold text-white tracking-tight">1 / 31</span>
        <span id="watch-badge" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-neutral-900 text-neutral-300 border border-neutral-700">Кат. 1</span>
        <button id="watch-exit-btn" type="button" aria-label="Выйти из режима часов"
          class="px-2.5 py-1 rounded-full bg-neutral-900 hover:bg-neutral-800 border border-neutral-700 text-[11px] font-semibold text-neutral-200 transition">
          Выход
        </button>
      </div>
      <!-- Быстрый фильтр для часов: Все / Кат. 1 / Кат. 2 -->
      <div class="w-full max-w-[320px] flex items-center justify-center gap-1.5">
        <button data-watch-filter="all" class="watch-filter-btn flex-1 py-1 rounded-full text-[11px] font-semibold bg-blue-600 text-white transition">Все</button>
        <button data-watch-filter="cat1" class="watch-filter-btn flex-1 py-1 rounded-full text-[11px] font-semibold bg-neutral-900 text-neutral-300 border border-neutral-800 transition">Кат. 1</button>
        <button data-watch-filter="cat2" class="watch-filter-btn flex-1 py-1 rounded-full text-[11px] font-semibold bg-neutral-900 text-neutral-300 border border-neutral-800 transition">Кат. 2</button>
      </div>
    </div>

    <!-- Прокручиваемая область текущего вопроса (безопасные отступы по бокам) -->
    <div id="watch-scroll-area" class="watch-scroll flex-1 overflow-y-auto px-5 sm:px-8 py-3">
      <div class="w-full max-w-[360px] mx-auto space-y-3 text-center sm:text-left">
        <h2 id="watch-title" class="text-base font-bold text-white leading-snug"></h2>
        <div id="watch-body" class="text-[15px] text-neutral-200 leading-relaxed text-left space-y-2.5"></div>
        <!-- Крупная кнопка «Выучено» -->
        <div class="pt-2 pb-1">
          <button id="watch-learned-btn" type="button"
            class="w-full py-3 rounded-2xl text-sm font-bold border transition flex items-center justify-center gap-2">
            Отметить «Выучено»
          </button>
        </div>
      </div>
    </div>

    <!-- Нижняя панель навигации: крупные кнопки ← Назад и Вперёд → -->
    <div class="shrink-0 flex items-center justify-center gap-2 pt-2 pb-3 px-6 border-t border-neutral-800 bg-black">
      <div class="w-full max-w-[320px] flex items-center gap-2">
        <button id="watch-prev-btn" type="button"
          class="flex-1 py-3 rounded-2xl bg-neutral-900 hover:bg-neutral-800 active:scale-95 border border-neutral-700 text-white text-sm font-bold transition">
          ← Назад
        </button>
        <button id="watch-next-btn" type="button"
          class="flex-1 py-3 rounded-2xl bg-blue-600 hover:bg-blue-500 active:scale-95 text-white text-sm font-bold transition">
          Вперёд →
        </button>
      </div>
    </div>
  </section>

  <script>
    // Полная расширенная база из 31 вопроса по двум категориям
    const QUESTIONS = [
      // КАТЕГОРИЯ 1. Цепи постоянного тока (14 вопросов)
      {
        id: 1,
        cat: 'cat1',
        num: 1,
        title: 'Что такое электрическая цепь и каковы её основные характеристики? Что такое схема электрической цепи и каковы её основные элементы? Приведите примеры классификаций электрических цепей.',
        body: `
          <p><strong>Электрическая цепь</strong> — совокупность устройств, объектов и проводников, образующих замкнутый путь для электрического тока, электромагнитные процессы в которых можно описать с помощью понятий об электродвижущей силе (ЭДС), электрическом токе и напряжении.</p>
          <p><strong>Схема электрической цепи</strong> — графическое изображение цепи с помощью условных графических обозначений (УГО) элементов и соединяющих их линий (идеальных проводников с нулевым сопротивлением).</p>

          <h3 class="font-semibold text-slate-900 dark:text-slate-100 mt-3 mb-1">Основные физические характеристики (СИ)</h3>
          <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 mb-3">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-100 dark:bg-slate-800">
                <tr>
                  <th class="px-3 py-2 font-semibold">Величина</th>
                  <th class="px-3 py-2 font-semibold">Формула</th>
                  <th class="px-3 py-2 font-semibold">Ед. изм.</th>
                  <th class="px-3 py-2 font-semibold">Физический смысл</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 dark:divide-slate-700">
                <tr><td class="px-3 py-2 font-medium">Ток (I, i)</td><td class="px-3 py-2 font-mono text-xs">I = dq/dt</td><td class="px-3 py-2">А (Ампер)</td><td class="px-3 py-2">Направленное движение заряда через поперечное сечение за 1 с</td></tr>
                <tr><td class="px-3 py-2 font-medium">Напряжение (U, u)</td><td class="px-3 py-2 font-mono text-xs">U = A_эл/q = φ_a − φ_b</td><td class="px-3 py-2">В (Вольт)</td><td class="px-3 py-2">Работа электрического поля по переносу единичного заряда между точками</td></tr>
                <tr><td class="px-3 py-2 font-medium">ЭДС (E, e)</td><td class="px-3 py-2 font-mono text-xs">E = A_стор/q</td><td class="px-3 py-2">В (Вольт)</td><td class="px-3 py-2">Работа сторонних сил внутри источника по переносу единичного заряда</td></tr>
                <tr><td class="px-3 py-2 font-medium">Потенциал (φ)</td><td class="px-3 py-2 font-mono text-xs">φ = W_п/q</td><td class="px-3 py-2">В (Вольт)</td><td class="px-3 py-2">Потенциальная энергия единичного заряда относительно нулевой точки</td></tr>
                <tr><td class="px-3 py-2 font-medium">Мощность (P, p)</td><td class="px-3 py-2 font-mono text-xs">P = U·I = dW/dt</td><td class="px-3 py-2">Вт (Ватт)</td><td class="px-3 py-2">Скорость преобразования или передачи электрической энергии</td></tr>
              </tbody>
            </table>
          </div>

          <h3 class="font-semibold text-slate-900 dark:text-slate-100 mt-3 mb-1">Основные элементы схемы</h3>
          <ul class="list-disc pl-5 space-y-1">
            <li><strong>Активные элементы (источники энергии):</strong> идеальный источник ЭДС (<em>E</em>), идеальный источник тока (<em>J</em>).</li>
            <li><strong>Пассивные элементы (приёмники и накопители):</strong> резистивный элемент (<em>R</em> — необратимо преобразует энергию в тепло), индуктивный элемент (<em>L</em> — накапливает энергию магнитного поля), ёмкостный элемент (<em>C</em> — накапливает энергию электрического поля).</li>
          </ul>

          <h3 class="font-semibold text-slate-900 dark:text-slate-100 mt-3 mb-1">Классификация электрических цепей</h3>
          <ul class="list-disc pl-5 space-y-1">
            <li><strong>По роду тока:</strong> постоянного тока (DC) и переменного тока (AC, чаще всего синусоидального).</li>
            <li><strong>По виду ВАХ элементов:</strong> <em>линейные</em> (R, L, C не зависят от U и I) и <em>нелинейные</em> (диоды, транзисторы, лампы накаливания).</li>
            <li><strong>По конфигурации:</strong> <em>неразветвлённые</em> (один контур, нет узлов) и <em>разветвлённые</em> (есть узлы).</li>
            <li><strong>По распределению параметров:</strong> с <em>сосредоточенными</em> параметрами (размеры цепи ≪ длины электромагнитной волны) и с <em>распределёнными</em> (длинные линии электропередачи, коаксиальные кабели).</li>
          </ul>

          <div class="exam-tip mt-3 p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Запомни / частая ошибка:</strong> Направление ЭДС внутри источника указывают от «−» к «+» (куда движется положительный заряд под действием сторонних сил), а напряжение — от большего потенциала к меньшему (от «+» к «−»).
          </div>
        `
      },
      {
        id: 2,
        cat: 'cat1',
        num: 2,
        title: 'Что такое узел, ветвь и контур электрической цепи? Бывают ли схемы без узлов и каково минимальное количество узлов в разветвленной цепи? Изобразите схему, указав в ней узлы, ветви и контуры.',
        body: `
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Узел</strong> — точка электрической цепи, в которой сходятся <strong>три и более ветвей</strong>. (Точку соединения двух ветвей называют <em>потенциальным узлом</em>, но при составлении уравнений Кирхгофа её не учитывают).</li>
            <li><strong>Ветвь</strong> — участок цепи, состоящий из одного или нескольких последовательно соединённых элементов, по которому протекает <strong>один и тот же ток</strong>. Ветвь начинается и заканчивается в узлах.</li>
            <li><strong>Контур</strong> — любой замкнутый путь, проходящий по нескольким ветвям и узлам, причём каждый узел и каждая ветвь встречаются в нём <strong>не более одного раза</strong>.</li>
          </ul>
          <p class="mb-3"><strong>Ответы на дополнительные вопросы:</strong></p>
          <ul class="list-disc pl-5 space-y-1 mb-3">
            <li><strong>Бывают ли схемы без узлов?</strong> Да — это <em>неразветвлённые (одноконтурные)</em> цепи, где все элементы соединены последовательно и ток во всех точках одинаков.</li>
            <li><strong>Минимальное число узлов в разветвлённой цепи:</strong> <strong>2 узла</strong> (между ними включено не менее 3 параллельных ветвей).</li>
          </ul>

          <div class="my-3 flex justify-center">
            <svg viewBox="0 0 420 200" class="w-full max-w-md rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-2" xmlns="http://www.w3.org/2000/svg">
              <!-- Контур (внешняя рамка) -->
              <polyline points="60,40 360,40 360,160 60,160 60,40" fill="none" stroke="currentColor" stroke-width="2.5" class="text-slate-700 dark:text-slate-200"/>
              <!-- Средняя ветвь -->
              <line x1="210" y1="40" x2="210" y2="160" stroke="currentColor" stroke-width="2.5" class="text-slate-700 dark:text-slate-200"/>
              <!-- Резистор R1 -->
              <rect x="48" y="65" width="24" height="36" fill="white" stroke="currentColor" stroke-width="2" class="dark:fill-slate-900 text-slate-800 dark:text-slate-100"/>
              <text x="20" y="88" font-size="13" font-weight="bold" fill="currentColor" class="text-slate-800 dark:text-slate-100">R₁</text>
              <!-- Источник E1 -->
              <circle cx="60" cy="128" r="14" fill="white" stroke="currentColor" stroke-width="2" class="dark:fill-slate-900 text-slate-800 dark:text-slate-100"/>
              <line x1="60" y1="137" x2="60" y2="119" stroke="currentColor" stroke-width="1.8" class="text-blue-600 dark:text-blue-400"/>
              <polygon points="60,116 56,123 64,123" fill="currentColor" class="text-blue-600 dark:text-blue-400"/>
              <text x="22" y="133" font-size="13" font-weight="bold" fill="currentColor" class="text-blue-600 dark:text-blue-400">E₁</text>
              <!-- Резистор R2 -->
              <rect x="198" y="82" width="24" height="36" fill="white" stroke="currentColor" stroke-width="2" class="dark:fill-slate-900 text-slate-800 dark:text-slate-100"/>
              <text x="228" y="105" font-size="13" font-weight="bold" fill="currentColor" class="text-slate-800 dark:text-slate-100">R₂</text>
              <!-- Резистор R3 -->
              <rect x="348" y="65" width="24" height="36" fill="white" stroke="currentColor" stroke-width="2" class="dark:fill-slate-900 text-slate-800 dark:text-slate-100"/>
              <text x="380" y="88" font-size="13" font-weight="bold" fill="currentColor" class="text-slate-800 dark:text-slate-100">R₃</text>
              <!-- Источник E3 -->
              <circle cx="360" cy="128" r="14" fill="white" stroke="currentColor" stroke-width="2" class="dark:fill-slate-900 text-slate-800 dark:text-slate-100"/>
              <line x1="360" y1="137" x2="360" y2="119" stroke="currentColor" stroke-width="1.8" class="text-blue-600 dark:text-blue-400"/>
              <polygon points="360,116 356,123 364,123" fill="currentColor" class="text-blue-600 dark:text-blue-400"/>
              <text x="380" y="133" font-size="13" font-weight="bold" fill="currentColor" class="text-blue-600 dark:text-blue-400">E₃</text>
              <!-- Узлы A и B -->
              <circle cx="210" cy="40" r="6" fill="#ef4444"/>
              <text x="192" y="25" font-size="13" font-weight="bold" fill="#ef4444">Узел A</text>
              <circle cx="210" cy="160" r="6" fill="#ef4444"/>
              <text x="192" y="182" font-size="13" font-weight="bold" fill="#ef4444">Узел B</text>
              <!-- Подписи ветвей -->
              <text x="95" y="30" font-size="12" fill="currentColor" class="text-blue-600 dark:text-blue-400">Ветвь 1 (I₁)</text>
              <text x="270" y="30" font-size="12" fill="currentColor" class="text-blue-600 dark:text-blue-400">Ветвь 3 (I₃)</text>
              <text x="226" y="128" font-size="11" fill="currentColor" class="text-blue-600 dark:text-blue-400">Ветвь 2 (I₂)</text>
              <!-- Контуры I и II -->
              <path d="M 110 100 A 25 25 0 1 1 135 125" fill="none" stroke="#10b981" stroke-width="2"/>
              <polygon points="135,127 130,120 139,120" fill="#10b981"/>
              <text x="108" y="106" font-size="12" font-weight="bold" fill="#10b981">I</text>
              <path d="M 275 100 A 25 25 0 1 1 300 125" fill="none" stroke="#10b981" stroke-width="2"/>
              <polygon points="300,127 295,120 304,120" fill="#10b981"/>
              <text x="273" y="106" font-size="12" font-weight="bold" fill="#10b981">II</text>
            </svg>
          </div>

          <div class="exam-tip mt-3 p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Запомни:</strong> В данной схеме 2 узла (A и B), 3 ветви (с токами I₁, I₂, I₃) и 3 всего контура (левый I, правый II и внешний), из которых <strong>независимых — 2</strong> (по формуле n_к = n_в − n_у + 1 = 3 − 2 + 1 = 2).
          </div>
        `
      },
      {
        id: 3,
        cat: 'cat1',
        num: 3,
        title: 'Виды соединений пассивных элементов в электрической цепи и их свойства.',
        body: `
          <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 mb-3">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">
                <tr>
                  <th class="px-3 py-2 font-semibold">Вид соединения</th>
                  <th class="px-3 py-2 font-semibold">Токи</th>
                  <th class="px-3 py-2 font-semibold">Напряжения</th>
                  <th class="px-3 py-2 font-semibold">Эквивалентные параметры</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 dark:divide-slate-700">
                <tr>
                  <td class="px-3 py-2 font-medium">Последовательное</td>
                  <td class="px-3 py-2 font-mono text-xs">I = I₁ = I₂ = ... = Iₙ</td>
                  <td class="px-3 py-2 font-mono text-xs">U = U₁ + U₂ + ... + Uₙ</td>
                  <td class="px-3 py-2 font-mono text-xs">R_экв = ΣRₖ; L_экв = ΣLₖ; 1/C_экв = Σ(1/Cₖ)</td>
                </tr>
                <tr>
                  <td class="px-3 py-2 font-medium">Параллельное</td>
                  <td class="px-3 py-2 font-mono text-xs">I = I₁ + I₂ + ... + Iₙ</td>
                  <td class="px-3 py-2 font-mono text-xs">U = U₁ = U₂ = ... = Uₙ</td>
                  <td class="px-3 py-2 font-mono text-xs">1/R_экв = Σ(1/Rₖ), G_экв = ΣGₖ; C_экв = ΣCₖ; 1/L_экв = Σ(1/Lₖ)</td>
                </tr>
                <tr>
                  <td class="px-3 py-2 font-medium">Смешанное</td>
                  <td class="px-3 py-2" colspan="3">Поэтапное сворачивание последовательных и параллельных участков от конца схемы к источнику</td>
                </tr>
              </tbody>
            </table>
          </div>
          <p class="text-sm mb-2"><strong>Полезные частные формулы:</strong> для двух параллельных резисторов <span class="font-mono">R_экв = (R₁·R₂)/(R₁ + R₂)</span>; для <em>n</em> одинаковых параллельных резисторов <span class="font-mono">R_экв = R/n</span>. Делитель напряжения: <span class="font-mono">U₁ = U·R₁/(R₁+R₂)</span>. Делитель тока: <span class="font-mono">I₁ = I·R₂/(R₁+R₂)</span>.</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 space-y-1 mb-3">
            <div class="font-semibold font-sans text-xs uppercase tracking-wider text-blue-700 dark:text-blue-400">Преобразование «звезда ↔ треугольник» (Δ ↔ Y)</div>
            <div>Δ → Y: R₁ = (R₁₂·R₃₁) / (R₁₂ + R₂₃ + R₃₁) (аналогично R₂, R₃)</div>
            <div>Y → Δ: R₁₂ = R₁ + R₂ + (R₁·R₂) / R₃ (аналогично R₂₃, R₃₁)</div>
          </div>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm">
            <strong>Пример Δ → Y:</strong> пусть стороны треугольника одинаковы: R₁₂ = R₂₃ = R₃₁ = 30 Ом. Тогда каждый луч звезды равен: <span class="font-mono">R₁ = (30·30)/(30+30+30) = 900/90 = 10 Ом</span> (в 3 раза меньше).
          </div>
        `
      },
      {
        id: 4,
        cat: 'cat1',
        num: 4,
        title: 'Основные законы электрических цепей. Дайте определения и приведите примеры применения законов в цепях постоянного тока.',
        body: `
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 mb-3 space-y-1">
            <div><strong>Закон Ома для участка цепи:</strong> I = U / R  (U = I·R; R = U/I)</div>
            <div><strong>Закон Ома для полной цепи:</strong> I = E / (R + R_вн)</div>
          </div>
          <ul class="list-disc pl-5 space-y-2 mb-3">
            <li><strong>Закон Ома для участка цепи:</strong> сила тока прямо пропорциональна напряжению на участке и обратно пропорциональна его сопротивлению.</li>
            <li><strong>Закон Ома для полной (замкнутой) цепи:</strong> ток равен ЭДС источника, делённой на сумму внешнего сопротивления нагрузки <em>R</em> и внутреннего сопротивления источника <em>R_вн</em>.</li>
            <li><strong>Первый закон Кирхгофа (закон сохранения электрического заряда):</strong> алгебраическая сумма токов в любом узле равна нулю: <span class="font-mono">ΣI = 0</span>. Правило знаков: втекающие в узел токи берут со знаком «+», вытекающие — со знаком «−».</li>
            <li><strong>Второй закон Кирхгофа (закон сохранения энергии):</strong> в любом замкнутом контуре алгебраическая сумма ЭДС равна алгебраической сумме падений напряжений на элементах контура: <span class="font-mono">ΣE = Σ(I·R)</span>. Правило знаков: выбирают направление обхода контура; если стрелка E или I совпадает с обходом — берут «+», если противоположна — «−».</li>
          </ul>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm space-y-1">
            <div><strong>Пример (1-й закон Кирхгофа):</strong> к узлу подходят токи I₁ = 2 А и I₃ = 3 А, а уходит ток I₂. Уравнение: <span class="font-mono">I₁ + I₃ − I₂ = 0 ⇒ I₂ = 2 + 3 = 5 А</span>.</div>
            <div><strong>Пример (2-й закон Кирхгофа):</strong> контур содержит E = 12 В, R₁ = 2 Ом, R₂ = 4 Ом. По обходу: <span class="font-mono">12 = I·2 + I·4 ⇒ 6I = 12 ⇒ I = 2 А</span>. Падения: U₁ = 4 В, U₂ = 8 В (сумма 12 В).</div>
          </div>
        `
      },
      {
        id: 5,
        cat: 'cat1',
        num: 5,
        title: 'Виды вольт-амперных характеристик резистивных элементов, а также идеальных и неидеальных источников электрической энергии.',
        body: `
          <p class="mb-2"><strong>Вольт-амперная характеристика (ВАХ)</strong> — графическая или аналитическая зависимость напряжения на элементе от тока через него (или тока от напряжения).</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Линейный резистор:</strong> прямая, проходящая через начало координат, <span class="font-mono">U = I·R</span> (наклон постоянен и равен R).</li>
            <li><strong>Нелинейный резистор:</strong> кривая линия (лампа накаливания, варистор, термистор). Статическое сопротивление <span class="font-mono">R = U/I</span> меняется в зависимости от рабочей точки.</li>
            <li><strong>Идеальный источник ЭДС (напряжения):</strong> <span class="font-mono">R_вн = 0, U = E = const</span> — напряжение не зависит от тока нагрузки (горизонтальная прямая).</li>
            <li><strong>Неидеальный (реальный) источник ЭДС:</strong> <span class="font-mono">R_вн &gt; 0, U = E − I·R_вн</span> — падающая прямая. При <em>холостом ходе (ХХ)</em>: I = 0, U_хх = E. При <em>коротком замыкании (КЗ)</em>: U = 0, I_кз = E/R_вн.</li>
            <li><strong>Идеальный источник тока:</strong> <span class="font-mono">G_вн = 0 (R_вн = ∞), I = J = const</span> (вертикальная прямая).</li>
            <li><strong>Неидеальный (реальный) источник тока:</strong> <span class="font-mono">G_вн &gt; 0, I = J − U·G_вн</span>.</li>
          </ul>
          <div class="my-3 grid grid-cols-1 sm:grid-cols-2 gap-2">
            <svg viewBox="0 0 220 130" class="w-full rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-1">
              <line x1="25" y1="105" x2="205" y2="105" stroke="currentColor" stroke-width="1.5" class="text-slate-400"/>
              <line x1="25" y1="105" x2="25" y2="15" stroke="currentColor" stroke-width="1.5" class="text-slate-400"/>
              <text x="195" y="122" font-size="11" fill="currentColor" class="text-slate-500">I</text>
              <text x="10" y="22" font-size="11" fill="currentColor" class="text-slate-500">U</text>
              <line x1="25" y1="105" x2="185" y2="25" stroke="#2563eb" stroke-width="2.2"/>
              <path d="M 25 105 Q 115 100 185 20" fill="none" stroke="#ef4444" stroke-width="2.2" stroke-dasharray="5,3"/>
              <text x="40" y="30" font-size="10" fill="#2563eb">Линейный R</text>
              <text x="40" y="44" font-size="10" fill="#ef4444">Нелинейный R</text>
            </svg>
            <svg viewBox="0 0 220 130" class="w-full rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-1">
              <line x1="25" y1="105" x2="205" y2="105" stroke="currentColor" stroke-width="1.5" class="text-slate-400"/>
              <line x1="25" y1="105" x2="25" y2="15" stroke="currentColor" stroke-width="1.5" class="text-slate-400"/>
              <text x="195" y="122" font-size="11" fill="currentColor" class="text-slate-500">I</text>
              <text x="10" y="22" font-size="11" fill="currentColor" class="text-slate-500">U</text>
              <line x1="25" y1="35" x2="185" y2="35" stroke="#10b981" stroke-width="2.2"/>
              <line x1="25" y1="35" x2="180" y2="105" stroke="#a855f7" stroke-width="2.2" stroke-dasharray="5,3"/>
              <text x="5" y="38" font-size="10" fill="#10b981">E</text>
              <text x="168" y="120" font-size="10" fill="#a855f7">I_кз</text>
              <text x="70" y="28" font-size="10" fill="#10b981">Идеальный ист. ЭДС</text>
              <text x="65" y="65" font-size="10" fill="#a855f7">Реальный (R_вн &gt; 0)</text>
            </svg>
          </div>
          <div class="exam-tip mt-2 p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Запомни:</strong> Для реальных источников режим КЗ опасен (максимальный ток вызывает перегрев).
          </div>
        `
      },
      {
        id: 6,
        cat: 'cat1',
        num: 6,
        title: 'Какими приборами измеряются ток, напряжение, мощность? Как они включаются в цепь? Укажите схемы замещения идеальных и реальных приборов, измеряющих ток и напряжение.',
        body: `
          <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 mb-3">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">
                <tr>
                  <th class="px-3 py-2 font-semibold">Величина</th>
                  <th class="px-3 py-2 font-semibold">Прибор и включение</th>
                  <th class="px-3 py-2 font-semibold">Идеальный</th>
                  <th class="px-3 py-2 font-semibold">Реальный (схема замещения)</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 dark:divide-slate-700">
                <tr>
                  <td class="px-3 py-2 font-medium">Ток (I)</td>
                  <td class="px-3 py-2">Амперметр (A), <strong>последовательно</strong> в разрыв ветви</td>
                  <td class="px-3 py-2 font-mono text-xs">R_A = 0 (перемычка)</td>
                  <td class="px-3 py-2 font-mono text-xs">идеальный A + малый R_A последовательно</td>
                </tr>
                <tr>
                  <td class="px-3 py-2 font-medium">Напряжение (U)</td>
                  <td class="px-3 py-2">Вольтметр (V), <strong>параллельно</strong> участку</td>
                  <td class="px-3 py-2 font-mono text-xs">R_V = ∞ (разрыв)</td>
                  <td class="px-3 py-2 font-mono text-xs">идеальный V ∥ большой R_V</td>
                </tr>
                <tr>
                  <td class="px-3 py-2 font-medium">Мощность (P)</td>
                  <td class="px-3 py-2">Ваттметр (W): токовая обмотка — последовательно, напряжения — параллельно</td>
                  <td class="px-3 py-2 font-mono text-xs">R_I = 0, R_U = ∞</td>
                  <td class="px-3 py-2">малое R_I и большое R_U</td>
                </tr>
              </tbody>
            </table>
          </div>
          <p class="text-sm mb-2"><strong>Расширение пределов измерения (в n раз):</strong></p>
          <ul class="list-disc pl-5 space-y-1 text-sm">
            <li>Для <strong>амперметра</strong> параллельно подключают <em>шунт</em>: <span class="font-mono">R_ш = R_A / (n − 1)</span>, где <span class="font-mono">n = I / I_A</span>.</li>
            <li>Для <strong>вольтметра</strong> последовательно подключают <em>добавочный резистор</em>: <span class="font-mono">R_д = R_V · (n − 1)</span>, где <span class="font-mono">n = U / U_V</span>.</li>
          </ul>
          <div class="exam-tip mt-3 p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Частая ошибка:</strong> Нельзя подключать амперметр параллельно источнику — из-за очень малого R_A произойдёт короткое замыкание и прибор сгорит.
          </div>
        `
      },
      {
        id: 7,
        cat: 'cat1',
        num: 7,
        title: 'Как ведут себя катушка индуктивности и конденсатор в цепях постоянного тока? Запишите компонентные уравнения для катушки индуктивности и конденсатора.',
        body: `
          <p class="mb-2">В <strong>установившемся режиме постоянного тока</strong> токи и напряжения не меняются во времени (<span class="font-mono">di/dt = 0</span>, <span class="font-mono">du/dt = 0</span>):</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Катушка индуктивности (L):</strong> <span class="font-mono">u_L = L·(di/dt) = 0</span> — идеальная катушка ведёт себя как <strong>идеальный проводник (короткое замыкание)</strong>. Реальная катушка обладает активным сопротивлением провода R_L.</li>
            <li><strong>Конденсатор (C):</strong> <span class="font-mono">i_C = C·(du/dt) = 0</span> — конденсатор ведёт себя как <strong>разрыв цепи (бесконечное сопротивление)</strong>, при этом он заряжен до напряжения на зажимах участка.</li>
          </ul>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 space-y-1 mb-3">
            <div><strong>Прямые уравнения:</strong> u_L = L·(di_L/dt)  |  i_C = C·(du_C/dt)</div>
            <div><strong>Обратные уравнения:</strong> i_L(t) = (1/L)∫u_L dt  |  u_C(t) = (1/C)∫i_C dt</div>
            <div><strong>Энергия поля:</strong> W_L = L·I² / 2  (Дж)  |  W_C = C·U² / 2  (Дж)</div>
          </div>
          <p class="text-sm"><strong>Законы коммутации (переходный процесс):</strong> ток в катушке <span class="font-mono">i_L</span> и напряжение на конденсаторе <span class="font-mono">u_C</span> не могут изменяться скачком, так как это потребовало бы бесконечно большой мощности.</p>
        `
      },
      {
        id: 8,
        cat: 'cat1',
        num: 8,
        title: 'Как определять численное значение потенциала в электрической цепи? Приведите примеры для последовательного участка цепи с источником ЭДС и R-элементом.',
        body: `
          <p class="mb-2">Абсолютное значение потенциала в точке не определено — его всегда вычисляют относительно произвольно выбранной <strong>базисной (нулевой) точки</strong>, где <span class="font-mono">φ₀ = 0</span> (обычно её заземляют).</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li>При прохождении <strong>резистора R</strong> <em>по направлению тока</em> потенциал <strong>падает</strong>: <span class="font-mono">Δφ = −I·R</span> (против тока — растёт на <span class="font-mono">+I·R</span>).</li>
            <li>При прохождении <strong>источника ЭДС E</strong> <em>по стрелке (от − к +)</em> потенциал <strong>растёт</strong>: <span class="font-mono">Δφ = +E</span> (против стрелки — падает на <span class="font-mono">−E</span>).</li>
          </ul>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm space-y-1">
            <div><strong>Пример расчёта:</strong> последовательный участок <em>a — R — c — E — b</em>. Дано: φ_a = 10 В, R = 2 Ом, I = 3 А (направлен от <em>a</em> к <em>b</em>), E = 6 В (направлена от <em>c</em> к <em>b</em>).</div>
            <div>1) φ_c = φ_a − I·R = 10 − 3·2 = <strong>4 В</strong></div>
            <div>2) φ_b = φ_c + E = 4 + 6 = <strong>10 В</strong></div>
            <div>Итоговая формула: <span class="font-mono">φ_b = φ_a − I·R + E</span>.</div>
          </div>
          <p class="text-sm mt-2"><strong>Потенциальная диаграмма</strong> — график зависимости потенциала <em>φ</em> от суммарного сопротивления вдоль ветви. По ней наглядно видно падение напряжения на каждом резисторе и скачки потенциала на источниках ЭДС.</p>
        `
      },
      {
        id: 9,
        cat: 'cat1',
        num: 9,
        title: 'Укажите формулировку и уравнение баланса мощности, включая формулы для определения мощности элементов цепи.',
        body: `
          <p class="mb-2"><strong>Формулировка:</strong> на основании закона сохранения энергии суммарная мощность всех источников энергии (генерируемая) равна суммарной мощности всех приёмников (потребляемой).</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 space-y-1 mb-3">
            <div>ΣP_ист = ΣP_потр  ⇔  Σ(E_k·I_k) + Σ(U_j·J_j) = Σ(I_m²·R_m)</div>
            <div>Мощность резистора: P_R = U·I = I²·R = U²/R ≥ 0 (Вт)</div>
            <div>Мощность ист. ЭДС: P_E = ±E·I  |  ист. тока: P_J = ±U_J·J</div>
          </div>
          <p class="text-sm mb-2"><strong>Правило знаков в левой части:</strong> «+», если направления ЭДС и тока совпадают (источник отдаёт энергию); «−», если противоположны (источник поглощает энергию).</p>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm">
            <strong>Пример:</strong> E = 12 В, R₁ = 2 Ом, R₂ = 4 Ом, ток I = 2 А.<br/>
            ΣP_ист = E·I = 12·2 = <strong>24 Вт</strong>.<br/>
            ΣP_потр = I²·R₁ + I²·R₂ = 4·2 + 4·4 = 8 + 16 = <strong>24 Вт</strong>. Баланс сошёлся!
          </div>
        `
      },
      {
        id: 10,
        cat: 'cat1',
        num: 10,
        title: 'Метод законов Кирхгофа. Изложите суть и приведите пример применения данного метода для расчета токов в сложной цепи постоянного тока.',
        body: `
          <p class="mb-2">Универсальный метод расчёта токов в любых (линейных и нелинейных) цепях. Пусть в схеме <em>n_в</em> ветвей, <em>n_у</em> узлов и <em>n_и</em> ветвей с источниками тока (их токи уже известны).</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 space-y-1 mb-3">
            <div>Всего неизвестных токов: N = n_в − n_и</div>
            <div>Уравнений по 1-му закону (узлы): n_1 = n_у − 1</div>
            <div>Уравнений по 2-му закону (контуры): n_2 = n_в − n_и − (n_у − 1)</div>
          </div>
          <ol class="list-decimal pl-5 space-y-1 text-sm mb-3">
            <li>Произвольно задать положительные направления токов в ветвях и обхода независимых контуров.</li>
            <li>Составить систему из <em>n_1</em> уравнений по 1-му закону и <em>n_2</em> уравнений по 2-му закону Кирхгофа.</li>
            <li>Решить систему. Знак «−» у ответа означает, что реальный ток течёт противоположно выбранному направлению.</li>
            <li>Проверить решение с помощью баланса мощности.</li>
          </ol>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm space-y-1">
            <div><strong>Пример (схема с 2 узлами, 3 ветвями):</strong> E₁ = 12 В, R₁ = 2 Ом; R₂ = 4 Ом; E₃ = 6 В, R₃ = 2 Ом.</div>
            <div>Узел A: I₁ − I₂ + I₃ = 0. Контур I: 2I₁ + 4I₂ = 12. Контур II: 2I₃ + 4I₂ = 6.</div>
            <div>Решение: I₁ = <strong>3 А</strong>, I₂ = <strong>1,5 А</strong>, I₃ = <strong>−1,5 А</strong> (реально ток I₃ течёт против E₃).</div>
          </div>
        `
      },
      {
        id: 11,
        cat: 'cat1',
        num: 11,
        title: 'Метод наложения. Изложите суть и приведите пример применения данного метода для расчета токов в сложной цепи постоянного тока.',
        body: `
          <p class="mb-2"><strong>Принцип суперпозиции</strong> применим <strong>только к линейным цепям</strong>. Ток в любой ветви сложной цепи равен алгебраической сумме частичных токов, вызываемых каждым источником по отдельности (при выключении остальных).</p>
          <ul class="list-disc pl-5 space-y-1 text-sm mb-3">
            <li>Идеальный <strong>источник ЭДС (E)</strong> выключается заменой на <strong>короткое замыкание (перемычку)</strong>, сохраняя R_вн если оно есть.</li>
            <li>Идеальный <strong>источник тока (J)</strong> выключается заменой на <strong>разрыв цепи (холостой ход)</strong>.</li>
          </ul>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm space-y-1">
            <div><strong>Пример (E₁ = 12 В, E₃ = 6 В, R₁ = 2, R₂ = 4, R₃ = 2 Ом):</strong></div>
            <div>1) Оставляем только E₁ (E₃ — перемычка): R₂ ∥ R₃ = 4·2/6 = 4/3 Ом; R_экв = 2 + 4/3 = 10/3 Ом. I₁' = 12/(10/3) = <strong>3,6 А</strong>; I₂' = 1,2 А; I₃' = −2,4 А.</div>
            <div>2) Оставляем только E₃ (E₁ — перемычка): I₃'' = 6/(10/3) = <strong>1,8 А</strong>; I₂'' = 0,6 А; I₁'' = −1,2 А.</div>
            <div>3) Суммируем: I₁ = 3,6 − 1,2 = <strong>2,4 А</strong>; I₂ = 1,2 + 0,6 = <strong>1,8 А</strong> (проверяется подстановкой в узле A).</div>
          </div>
          <div class="exam-tip mt-3 p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Частая ошибка:</strong> Метод наложения <strong>НЕЛЬЗЯ применять напрямую к мощности</strong> (P = I²R — квадратичная, нелинейная зависимость). Сначала находят суммарные токи, затем считают мощность!
          </div>
        `
      },
      {
        id: 12,
        cat: 'cat1',
        num: 12,
        title: 'Метод контурных токов. Изложите суть и приведите пример применения данного метода для расчета токов в сложной цепи постоянного тока.',
        body: `
          <p class="mb-2">В каждом независимом контуре вводят расчётные <strong>контурные токи</strong> (I₁₁, I₂₂, …), замыкающиеся только внутри своего контура. 1-й закон Кирхгофа выполняется автоматически, поэтому уравнения составляются <strong>только по 2-му закону Кирхгофа</strong> (меньше уравнений).</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 mb-3">
            R₁₁·I₁₁ + R₁₂·I₂₂ = E₁₁<br />
            R₂₁·I₁₁ + R₂₂·I₂₂ = E₂₂
          </div>
          <ul class="list-disc pl-5 space-y-1 text-sm mb-3">
            <li><strong>R₁₁, R₂₂</strong> — собственные сопротивления контуров (сумма всех R в контуре, всегда «+»).</li>
            <li><strong>R₁₂ = R₂₁</strong> — общее (взаимное) сопротивление ветви между контурами: «+» если контурные токи в ней сонаправлены, «−» если встречны.</li>
            <li><strong>E₁₁, E₂₂</strong> — алгебраическая сумма ЭДС в контуре с учётом направления обхода.</li>
          </ul>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm space-y-1">
            <div><strong>Пример (R₁ = 2, R₂ = 4, R₃ = 2 Ом; E₁ = 12 В, E₃ = 6 В; I₁₁ по часовой, I₂₂ против часовой):</strong></div>
            <div>6·I₁₁ + 4·I₂₂ = 12  |  4·I₁₁ + 6·I₂₂ = 6</div>
            <div>Решая систему: <strong>I₁₁ = 2,4 А</strong>; <strong>I₂₂ = −0,6 А</strong>. Токи ветвей: I₁ = 2,4 А; I₃ = −0,6 А; I₂ = I₁₁ + I₂₂ = 1,8 А.</div>
          </div>
        `
      },
      {
        id: 13,
        cat: 'cat1',
        num: 13,
        title: 'Метод узловых потенциалов. Изложите суть и приведите пример применения данного метода для расчета токов в сложной цепи постоянного тока.',
        body: `
          <p class="mb-2">За неизвестные принимаются <strong>потенциалы узлов</strong>. Один узел (базисный) заземляют: <span class="font-mono">φ₀ = 0</span>. Число уравнений равно <span class="font-mono">n_у − 1</span>. Метод идеален для схем с малым числом узлов и большим числом ветвей.</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800/70 text-blue-900 dark:text-blue-200 space-y-1 mb-3">
            <div>Общая система: G₁₁·φ₁ − G₁₂·φ₂ = Σ(E·G) + ΣJ</div>
            <div>Формула двух узлов: φ_A = [Σ(E_k/R_k) + ΣJ_k] / Σ(1/R_k)</div>
          </div>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm space-y-1">
            <div><strong>Пример (E₁ = 12 В, R₁ = 2 Ом; R₂ = 4 Ом; E₃ = 6 В, R₃ = 2 Ом; φ_B = 0):</strong></div>
            <div>φ_A = (12/2 + 6/2) / (1/2 + 1/4 + 1/2) = (6 + 3) / 1,25 = <strong>7,2 В</strong>.</div>
            <div>Токи ветвей: I₁ = (12 − 7,2)/2 = <strong>2,4 А</strong>; I₂ = 7,2/4 = <strong>1,8 А</strong>; I₃ = (6 − 7,2)/2 = <strong>−0,6 А</strong>.</div>
          </div>
        `
      },
      {
        id: 14,
        cat: 'cat1',
        num: 14,
        title: 'Баланс мощности в сложных цепях. Бывает ли отрицательна мощность на источниках или приемниках электроэнергии? Если да, то в каком случае?',
        body: `
          <p class="mb-2">В любой сложной цепи суммарная мощность всех источников равна суммарной мощности всех приёмников (<span class="font-mono">ΣP_ист = ΣP_потр</span>).</p>
          <ul class="list-disc pl-5 space-y-2 mb-3">
            <li><strong>На пассивном приёмнике (резисторе):</strong> мощность <span class="font-mono">P_R = I²·R = U²/R</span> <strong>всегда неотрицательна</strong>, так как энергия необратимо рассеивается в виде тепла.</li>
            <li><strong>На источнике энергии (ЭДС или тока):</strong> мощность <strong>БЫВАЕТ отрицательной</strong>, если фактический ток протекает <em>противоположно направлению ЭДС</em> (от «+» к «−» внутри источника).</li>
          </ul>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm">
            <strong>Физический пример:</strong> в примере выше источник E₃ = 6 В имеет ток I₃ = −0,6 А. Его мощность <span class="font-mono">P_E₃ = 6·(−0,6) = −3,6 Вт</span>. Знак «−» означает, что E₃ работает в <strong>режиме потребителя</strong> (например, аккумулятор на зарядке).
          </div>
        `
      },

      // КАТЕГОРИЯ 2. Цепи переменного тока и электроника (17 вопросов)
      {
        id: 15,
        cat: 'cat2',
        num: 1,
        title: 'Дайте определение мгновенного, амплитудного и действующего значения напряжения и тока. Укажите их на временной диаграмме и формулы связи.',
        body: `
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Мгновенное значение u(t), i(t)</strong> — значение величины в произвольный момент времени <em>t</em>: <span class="font-mono">u(t) = U_m·sin(ωt + ψ_u)</span>.</li>
            <li><strong>Амплитудное значение U_m, I_m</strong> — максимальное мгновенное значение за период.</li>
            <li><strong>Действующее (среднеквадратичное) значение U, I</strong> — значение постоянного тока/напряжения, выделяющего за период на том же резисторе то же количество тепла, что и переменный ток.</li>
            <li><strong>Среднее по модулю значение:</strong> <span class="font-mono">U_ср = (2/π)·U_m ≈ 0,637·U_m</span>.</li>
          </ul>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div>U = U_m / √2 ≈ 0,707·U_m  |  I = I_m / √2 ≈ 0,707·I_m</div>
            <div>ω = 2πf = 2π/T (рад/с);  f = 1/T (Гц);  в РФ f = 50 Гц, ω ≈ 314 рад/с</div>
          </div>
          <div class="my-3 flex justify-center">
            <svg viewBox="0 0 360 150" class="w-full max-w-md rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-1">
              <line x1="25" y1="75" x2="345" y2="75" stroke="currentColor" stroke-width="1.2" class="text-slate-400"/>
              <line x1="25" y1="15" x2="25" y2="135" stroke="currentColor" stroke-width="1.2" class="text-slate-400"/>
              <!-- Синусоида -->
              <path d="M 25 75 Q 65 -5 105 75 T 185 75 T 265 75 T 345 75" fill="none" stroke="#2563eb" stroke-width="2.5"/>
              <!-- Линия действующего значения -->
              <line x1="25" y1="47" x2="340" y2="47" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="5,3"/>
              <!-- Линия амплитуды -->
              <line x1="25" y1="35" x2="340" y2="35" stroke="#10b981" stroke-width="1.5" stroke-dasharray="2,3"/>
              <text x="245" y="30" font-size="10" fill="#10b981" font-weight="bold">U_m (амплитуда)</text>
              <text x="220" y="59" font-size="10" fill="#ef4444" font-weight="bold">U = 0,707·U_m</text>
              <text x="100" y="92" font-size="10" fill="currentColor" class="text-slate-500">π</text>
              <text x="180" y="92" font-size="10" fill="currentColor" class="text-slate-500">2π (T)</text>
            </svg>
          </div>
          <div class="exam-tip p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Запомни:</strong> В бытовой розетке <strong>220 В — это действующее значение U</strong>, а амплитудное значение составляет <span class="font-mono">220·√2 ≈ 311 В</span>.
          </div>
        `
      },
      {
        id: 16,
        cat: 'cat2',
        num: 2,
        title: 'Виды сопротивлений в цепи синусоидального тока: обозначения, размерности, какими соотношениями связаны.',
        body: `
          <div class="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 mb-3">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-100 dark:bg-slate-800">
                <tr>
                  <th class="px-3 py-2 font-semibold">Вид</th>
                  <th class="px-3 py-2 font-semibold">Обозн. / Ед.</th>
                  <th class="px-3 py-2 font-semibold">Формула</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 dark:divide-slate-700">
                <tr><td class="px-3 py-2">Активное</td><td class="px-3 py-2">R (Ом)</td><td class="px-3 py-2 font-mono text-xs">R = const (не зависит от f)</td></tr>
                <tr><td class="px-3 py-2">Индуктивное</td><td class="px-3 py-2">X_L (Ом)</td><td class="px-3 py-2 font-mono text-xs">X_L = ωL = 2πfL</td></tr>
                <tr><td class="px-3 py-2">Ёмкостное</td><td class="px-3 py-2">X_C (Ом)</td><td class="px-3 py-2 font-mono text-xs">X_C = 1/(ωC) = 1/(2πfC)</td></tr>
                <tr><td class="px-3 py-2">Реактивное</td><td class="px-3 py-2">X (Ом)</td><td class="px-3 py-2 font-mono text-xs">X = X_L − X_C</td></tr>
                <tr><td class="px-3 py-2">Полное (импеданс)</td><td class="px-3 py-2">Z (Ом)</td><td class="px-3 py-2 font-mono text-xs">Z = √(R² + (X_L − X_C)²)</td></tr>
              </tbody>
            </table>
          </div>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1">
            <div>Треугольник сопротивлений: R = Z·cosφ,  X = Z·sinφ,  tgφ = (X_L − X_C)/R</div>
            <div>Проводимости (См, сименс): Y = 1/Z = √(G² + B²),  G = R/Z²,  B = X/Z²</div>
          </div>
        `
      },
      {
        id: 17,
        cat: 'cat2',
        num: 3,
        title: 'Частотные характеристики пассивных элементов: указать формулы и графики зависимости сопротивлений от частоты.',
        body: `
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Резистор R(f) = const:</strong> горизонтальная прямая, не зависит от частоты.</li>
            <li><strong>Катушка X_L(f) = 2πfL:</strong> прямая из нуля (при f = 0 равна 0 — короткое замыкание; при f → ∞ стремится к ∞ — разрыв).</li>
            <li><strong>Конденсатор X_C(f) = 1/(2πfC):</strong> гипербола (при f = 0 равна ∞ — разрыв; при f → ∞ стремится к 0 — короткое замыкание).</li>
          </ul>
          <div class="my-3 flex justify-center">
            <svg viewBox="0 0 340 150" class="w-full max-w-md rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-1">
              <line x1="30" y1="125" x2="320" y2="125" stroke="currentColor" stroke-width="1.5" class="text-slate-400"/>
              <line x1="30" y1="125" x2="30" y2="15" stroke="currentColor" stroke-width="1.5" class="text-slate-400"/>
              <line x1="30" y1="75" x2="310" y2="75" stroke="#1e293b" stroke-width="2.2" class="dark:stroke-slate-200"/>
              <line x1="30" y1="125" x2="305" y2="20" stroke="#2563eb" stroke-width="2.2"/>
              <path d="M 48 18 Q 80 100 305 118" fill="none" stroke="#ef4444" stroke-width="2.2"/>
              <text x="305" y="140" font-size="11" fill="currentColor" class="text-slate-500">f</text>
              <text x="5" y="25" font-size="10" fill="currentColor" class="text-slate-500">Ом</text>
              <text x="235" y="68" font-size="10" fill="currentColor" class="dark:fill-slate-200">R = const</text>
              <text x="220" y="34" font-size="10" fill="#2563eb" font-weight="bold">X_L = 2πfL</text>
              <text x="65" y="42" font-size="10" fill="#ef4444" font-weight="bold">X_C = 1/(2πfC)</text>
            </svg>
          </div>
          <p class="text-sm">Точка пересечения кривых X_L и X_C соответствует <strong>резонансной частоте f₀ = 1/(2π√LC)</strong>.</p>
        `
      },
      {
        id: 18,
        cat: 'cat2',
        num: 4,
        title: 'Виды мощности в цепи синусоидального тока: обозначения, размерности, какими соотношениями связаны.',
        body: `
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div><strong>Активная (Вт):</strong>    P = U·I·cosφ = I²·R = S·cosφ  (необратимо в тепло/работу)</div>
            <div><strong>Реактивная (вар):</strong> Q = U·I·sinφ = I²·(X_L − X_C) = S·sinφ  (обмен с L и C)</div>
            <div><strong>Полная (В·А):</strong>     S = U·I = I²·Z = √(P² + Q²)</div>
          </div>
          <p class="text-sm mb-2"><strong>Коэффициент мощности:</strong> <span class="font-mono">cosφ = P / S</span>. Показывает, какая доля полной мощности идёт на полезную работу.</p>
          <p class="text-sm"><strong>Способы повышения cosφ:</strong> параллельное подключение компенсирующих конденсаторных батарей к индуктивной нагрузке (двигателям), замена недогруженных двигателей и трансформаторов.</p>
        `
      },
      {
        id: 19,
        cat: 'cat2',
        num: 5,
        title: 'Определение характера нагрузки по углу сдвига фаз на временной и векторной диаграмме. Разность фаз для идеальных R, L, C-элементов. В каком диапазоне может меняться значение угла сдвига фаз, а в каком диапазоне начальные фазы напряжения и тока?',
        body: `
          <p class="mb-2">Угол сдвига фаз определяется как разность начальных фаз напряжения и тока: <span class="font-mono">φ = ψ_u − ψ_i</span>.</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Идеальный R:</strong> φ = 0° (ток и напряжение совпадают по фазе).</li>
            <li><strong>Идеальный L:</strong> φ = +90° (ток отстаёт от напряжения на 90°).</li>
            <li><strong>Идеальный C:</strong> φ = −90° (ток опережает напряжение на 90°).</li>
            <li><strong>Активно-индуктивная (X_L &gt; X_C):</strong> <span class="font-mono">0° &lt; φ &lt; +90°</span> (ток отстаёт).</li>
            <li><strong>Активно-ёмкостная (X_C &gt; X_L):</strong> <span class="font-mono">−90° &lt; φ &lt; 0°</span> (ток опережает).</li>
          </ul>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200">
            Пассивная цепь: φ ∈ [−90°, +90°]  |  Начальные фазы: ψ_u, ψ_i ∈ [−180°, +180°]
          </div>
        `
      },
      {
        id: 20,
        cat: 'cat2',
        num: 6,
        title: 'Графический метод расчёта цепей синусоидального тока. Подход к расчёту и основные трудности.',
        body: `
          <p class="mb-2"><strong>Подход:</strong> в выбранном масштабе (по току и по напряжению) строят векторную диаграмму или треугольники сопротивлений/мощностей, складывая векторы по правилу параллелограмма или многоугольника. Искомые величины измеряют линейкой и транспортиром или вычисляют по теоремам косинусов/синусов.</p>
          <ul class="list-disc pl-5 space-y-1 text-sm">
            <li><strong>Достоинства:</strong> наглядность фазовых соотношений, быстрое понимание характера нагрузки.</li>
            <li><strong>Основные трудности:</strong> низкая точность из-за графических погрешностей, громоздкость для разветвлённых цепей, необходимость перестраивать весь чертёж при изменении хотя бы одного параметра.</li>
          </ul>
        `
      },
      {
        id: 21,
        cat: 'cat2',
        num: 7,
        title: 'Символический метод расчета цепей синусоидального тока. Суть метода (на примере записи токов, напряжений и сопротивлений и мощности).',
        body: `
          <p class="mb-2">Позволяет заменить сложные дифференциальные уравнения алгебраическими уравнениями с <strong>комплексными числами</strong> (мнимая единица <span class="font-mono">j = √−1</span>, поворот вектора на +90°).</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1">
            <div>Напряжение/ток: U̇ = U·e^(jψ_u) = U·cosψ_u + j·U·sinψ_u;  İ = I·e^(jψ_i)</div>
            <div>Сопротивления: Z_R = R;  Z_L = j·ωL = j·X_L;  Z_C = −j/(ωC) = −j·X_C</div>
            <div>Полное сопротивление: Z̲ = R + j(X_L − X_C) = Z·e^(jφ)</div>
            <div>Комплексная мощность: S̃ = U̇ · İ* = P + jQ</div>
          </div>
        `
      },
      {
        id: 22,
        cat: 'cat2',
        num: 8,
        title: 'Символический метод расчета цепей синусоидального тока. Основные законы электрических цепей в комплексной форме с примерами.',
        body: `
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div>Закон Ома: İ = U̇ / Z̲  |  U̇ = İ · Z̲</div>
            <div>1-й закон Кирхгофа: Σİ_k = 0  |  2-й закон Кирхгофа: ΣĖ_k = Σ(İ_k · Z̲_k)</div>
          </div>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm">
            <strong>Числовой пример:</strong> U̇ = 100·e^(j30°) В, Z̲ = 3 + j4 Ом.<br/>
            Переводим Z̲ в показательную форму: Z = √(3² + 4²) = 5 Ом; φ = arctg(4/3) ≈ 53,1° ⇒ Z̲ = 5·e^(j53,1°).<br/>
            Ток: İ = (100/5)·e^(j(30° − 53,1°)) = <strong>20·e^(−j23,1°) А</strong>.
          </div>
        `
      },
      {
        id: 23,
        cat: 'cat2',
        num: 9,
        title: 'Символический метод расчета цепей синусоидального тока. Особенности определения мощности (формулы).',
        body: `
          <p class="mb-2">Для расчёта комплексной мощности обязательно используют <strong>комплексно-сопряжённый ток İ*</strong> (меняется знак мнимой части и угла ψ_i), чтобы в ответе получить разность фаз <span class="font-mono">φ = ψ_u − ψ_i</span>, а не их сумму!</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div>S̃ = U̇ · İ* = U·I·e^(j(ψ_u − ψ_i)) = U·I·cosφ + j·U·I·sinφ = P + jQ</div>
            <div>Также: S̃ = I² · Z̲ = I²·R + j·I²·(X_L − X_C)</div>
            <div>P = Re(S̃) (Вт),  Q = Im(S̃) (вар),  S = |S̃| (В·А)</div>
          </div>
          <div class="example-box p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800/70 text-emerald-900 dark:text-emerald-200 text-xs sm:text-sm">
            <strong>Пример:</strong> I = 20 А, Z̲ = 3 + j4 Ом ⇒ S̃ = 20²·(3 + j4) = <strong>1200 + j1600 В·А</strong>. Значит P = 1200 Вт, Q = 1600 вар, S = 2000 В·А.
          </div>
        `
      },
      {
        id: 24,
        cat: 'cat2',
        num: 10,
        title: 'Резонанс напряжений: условие возникновения, свойства, применение.',
        body: `
          <p class="mb-2">Возникает в <strong>последовательной RLC-цепи</strong> при равенстве индуктивного и ёмкостного сопротивлений: <span class="font-mono">X_L = X_C (ω₀L = 1/(ω₀C))</span>.</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div>Формула Томсона: ω₀ = 1/√(LC)  |  f₀ = 1 / (2π√(LC))</div>
            <div>Характеристическое сопротивление: ρ = √(L/C)  |  Добротность: Q = ρ/R</div>
          </div>
          <ul class="list-disc pl-5 space-y-1 text-sm">
            <li><strong>Свойства:</strong> Z минимально и равно R; ток максимален (I₀ = U/R); φ = 0; напряжения U_L и U_C равны, противоположны по фазе и равны <span class="font-mono">Q·U</span> (могут во много раз превышать напряжение сети).</li>
            <li><strong>Применение:</strong> входные колебательные контуры радиоприёмников, частотные фильтры. В силовых сетях опасен пробоем изоляции!</li>
          </ul>
        `
      },
      {
        id: 25,
        cat: 'cat2',
        num: 11,
        title: 'Резонанс токов: условие возникновения, свойства, применение.',
        body: `
          <p class="mb-2">Возникает в <strong>параллельном колебательном LC-контуре</strong> при равенстве реактивных проводимостей: <span class="font-mono">B_L = B_C</span> (для идеальных элементов условие совпадает с <span class="font-mono">ω₀L = 1/(ω₀C)</span>).</p>
          <ul class="list-disc pl-5 space-y-1.5 text-sm">
            <li><strong>Свойства:</strong> полная проводимость минимальна (эквивалентное сопротивление контура максимально); общий ток из сети минимален (I₀ = U·G) и совпадает по фазе с напряжением (φ = 0); токи в ветвях с L и C равны по величине, противоположны по фазе и могут значительно превышать общий ток.</li>
            <li><strong>Применение:</strong> компенсация реактивной мощности (повышение cosφ промышленных установок), генераторы и избирательные фильтры.</li>
          </ul>
        `
      },
      {
        id: 26,
        cat: 'cat2',
        num: 12,
        title: 'Что называется трехфазной системой ЭДС? Какими свойствами обладает симметричная трехфазная система? В чём основные преимущества трехфазного тока перед однофазным при передаче и распределении электроэнергии?',
        body: `
          <p class="mb-2"><strong>Трёхфазная система ЭДС</strong> — совокупность трёх синусоидальных ЭДС одной частоты, сдвинутых относительно друг друга по фазе на <strong>120° (2π/3)</strong>.</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div>e_A = E_m·sin(ωt);  e_B = E_m·sin(ωt − 120°);  e_C = E_m·sin(ωt + 120°)</div>
            <div>Свойство симметричной системы: e_A + e_B + e_C = 0 (в любой момент)</div>
          </div>
          <p class="text-sm"><strong>Преимущества перед однофазной:</strong> значительная экономия провода на линиях передач; получение двух рабочих напряжений (фазного и линейного, например 220/380 В); простое создание вращающегося магнитного поля для дешёвых и надёжных асинхронных электродвигателей; равномерная передача мощности.</p>
        `
      },
      {
        id: 27,
        cat: 'cat2',
        num: 13,
        title: 'Каковы основные особенности соединения потребителей «звездой»? Как соотносятся линейные и фазные напряжения и токи при симметричной нагрузке? В чём назначение нулевого провода?',
        body: `
          <p class="mb-2">Концы всех трёх фаз (X, Y, Z) соединяют в общую точку — <strong>нейтраль (N)</strong>, а начала подключают к линейным проводам A, B, C.</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 mb-3">
            Симметричная нагрузка: I_л = I_ф  |  U_л = √3 · U_ф ≈ 1,732 · U_ф
          </div>
          <p class="text-sm"><strong>Назначение нулевого (нейтрального) провода:</strong> при <em>несимметричной нагрузке</em> он выравнивает фазные напряжения на потребителях, предотвращая <strong>смещение нейтрали и перекос фаз</strong>. Ток в нулевом проводе равен <span class="font-mono">İ_N = İ_A + İ_B + İ_C</span> (при симметричной нагрузке <span class="font-mono">I_N = 0</span>).</p>
          <div class="exam-tip mt-3 p-3 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 text-amber-900 dark:text-amber-200 text-xs sm:text-sm">
            <strong>Важно:</strong> При <em>обрыве нулевого провода</em> в несимметричной сети на слабо нагруженной фазе напряжение может возрасти почти до линейного (380 В), что выведет приборы из строя.
          </div>
        `
      },
      {
        id: 28,
        cat: 'cat2',
        num: 14,
        title: 'Каковы основные особенности соединения потребителей «треугольником»? Как соотносятся линейные и фазные напряжения и токи? Можно ли подключить нулевой провод?',
        body: `
          <p class="mb-2">Конец первой фазы соединяют с началом второй, конец второй — с началом третьей, конец третьей — с началом первой, образуя замкнутый контур.</p>
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 mb-3">
            U_л = U_ф  |  При симметричной нагрузке: I_л = √3 · I_ф
          </div>
          <p class="text-sm"><strong>Можно ли подключить нулевой провод?</strong> <strong>НЕТ</strong>, так как при соединении «треугольником» отсутствует общая нейтральная точка N.</p>
        `
      },
      {
        id: 29,
        cat: 'cat2',
        num: 15,
        title: 'Трёхфазные цепи. Формулы мощности для симметричных и несимметричных цепей. Варианты подключения ваттметров.',
        body: `
          <div class="formula-block text-xs sm:text-sm p-3 rounded-xl bg-purple-50 dark:bg-purple-950/50 border border-purple-200 dark:border-purple-800/70 text-purple-900 dark:text-purple-200 space-y-1 mb-3">
            <div><strong>Несимметричная:</strong> P = P_A + P_B + P_C = Σ(U_ф·I_ф·cosφ_ф);  Q = ΣQ_ф;  S = √(P² + Q²)</div>
            <div><strong>Симметричная:</strong> P = 3·U_ф·I_ф·cosφ = √3·U_л·I_л·cosφ;  Q = √3·U_л·I_л·sinφ;  S = √3·U_л·I_л</div>
          </div>
          <ul class="list-disc pl-5 space-y-1 text-sm">
            <li><strong>1 ваттметр:</strong> только для симметричной нагрузки (P = 3·P_W).</li>
            <li><strong>2 ваттметра (схема Арона):</strong> для трёхпроводной сети (без нулевого провода) при любой нагрузке (<span class="font-mono">P = P₁ + P₂</span>).</li>
            <li><strong>3 ваттметра:</strong> универсальный метод для четырёхпроводной сети при любой нагрузке (<span class="font-mono">P = P₁ + P₂ + P₃</span>).</li>
          </ul>
        `
      },
      {
        id: 30,
        cat: 'cat2',
        num: 16,
        title: 'Чем отличаются собственные и примесные полупроводники? Объясните физические процессы в р-п переходе при прямом и обратном включении. Приведите примеры УГО основных элементов электроники и их ВАХ.',
        body: `
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Собственные полупроводники</strong> (чистые Si, Ge): концентрации электронов и дырок равны (<span class="font-mono">n = p</span>).</li>
            <li><strong>Примесные полупроводники:</strong> добавляют донорные примеси (P, As) → избыток электронов (<strong>n-тип</strong>); акцепторные примеси (B, In) → избыток дырок (<strong>p-тип</strong>).</li>
            <li><strong>p-n переход:</strong> из-за диффузии основных носителей на границе образуется обеднённый (запирающий) слой с внутренним полем.</li>
            <li><strong>Прямое включение (+ к p, − к n):</strong> внешнее поле ослабляет внутреннее, потенциальный барьер снижается, слой сужается — идёт большой прямой ток.</li>
            <li><strong>Обратное включение (− к p, + к n):</strong> внешнее поле усиливает внутреннее, слой расширяется — течёт лишь очень малый обратный ток утечки неосновных носителей.</li>
            <li><strong>Основные элементы и УГО:</strong> диод (треугольник + черта), стабилитрон (на катоде изогнутая черта), светодиод (две стрелки наружу), биполярный транзистор (Б, К, Э со стрелкой), полевой транзистор (З, С, И).</li>
          </ul>
        `
      },
      {
        id: 31,
        cat: 'cat2',
        num: 17,
        title: 'Что такое полупроводниковый диод? Объясните его вольт-амперную характеристику, основные параметры и области применения. Чем отличается стабилитрон от обычного выпрямительного диода?',
        body: `
          <p class="mb-2"><strong>Полупроводниковый диод</strong> — электронный прибор с одним p-n переходом и двумя выводами (анод и катод), обладающий односторонней проводимостью.</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>ВАХ:</strong> на прямой ветви после превышения порогового напряжения <span class="font-mono">U_пор ≈ 0,6–0,7 В</span> (Si) или <span class="font-mono">0,2–0,3 В</span> (Ge) ток резко растёт. На обратной ветви ток мал (I_обр) до наступления пробоя при U_проб.</li>
            <li><strong>Основные параметры:</strong> I_пр.макс, U_обр.макс, U_пр, I_обр.</li>
            <li><strong>Области применения:</strong> выпрямители AC→DC, защита от переполюсовки, ограничители и детекторы.</li>
            <li><strong>Отличие стабилитрона от обычного диода:</strong> обычный диод работает на прямой ветви (пробой его разрушает). Стабилитрон специально рассчитан на работу на обратной ветви в режиме <strong>обратимого электрического пробоя</strong>, где напряжение практически не меняется (<span class="font-mono">U_ст ≈ const</span>) при сильном изменении тока — это используется для стабилизации напряжения.</li>
          </ul>
          <div class="my-3 flex justify-center">
            <svg viewBox="0 0 320 150" class="w-full max-w-md rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 p-1">
              <line x1="20" y1="85" x2="300" y2="85" stroke="currentColor" stroke-width="1.2" class="text-slate-400"/>
              <line x1="200" y1="15" x2="200" y2="140" stroke="currentColor" stroke-width="1.2" class="text-slate-400"/>
              <!-- Прямая ветвь -->
              <path d="M 200 85 L 235 84 Q 250 82 260 20" fill="none" stroke="#2563eb" stroke-width="2.5"/>
              <!-- Обратная ветвь (стабилитрон) -->
              <path d="M 200 85 L 85 87 Q 65 89 58 135" fill="none" stroke="#ef4444" stroke-width="2.5"/>
              <text x="232" y="102" font-size="10" fill="#2563eb" font-weight="bold">U_пор (0,7 В)</text>
              <text x="38" y="75" font-size="10" fill="#ef4444" font-weight="bold">U_ст / U_проб</text>
              <text x="292" y="98" font-size="10" fill="currentColor" class="text-slate-500">U</text>
              <text x="206" y="22" font-size="10" fill="currentColor" class="text-slate-500">I</text>
            </svg>
          </div>
        `
      }
    ];

    const STORAGE_KEY_PROGRESS = 'oeiel_learned_ids_v1';
    const STORAGE_KEY_THEME = 'oeiel_theme_v1';
    const STORAGE_KEY_WATCH_MODE = 'oeiel_watch_mode_v1';
    const STORAGE_KEY_WATCH_INDEX = 'oeiel_watch_index_v1';

    let currentFilter = 'all';
    let learnedIds = new Set(JSON.parse(localStorage.getItem(STORAGE_KEY_PROGRESS) || '[]'));
    let isWatchMode = false;
    let watchIndex = Math.max(0, Number(localStorage.getItem(STORAGE_KEY_WATCH_INDEX) || '0'));

    const container = document.getElementById('questions-container');
    const emptyState = document.getElementById('empty-state');
    const searchInput = document.getElementById('search-input');
    const progressText = document.getElementById('progress-text');
    const progressBar = document.getElementById('progress-bar');

    // Элементы режима часов
    const watchCounter = document.getElementById('watch-counter');
    const watchBadge = document.getElementById('watch-badge');
    const watchTitle = document.getElementById('watch-title');
    const watchBody = document.getElementById('watch-body');
    const watchLearnedBtn = document.getElementById('watch-learned-btn');
    const watchScrollArea = document.getElementById('watch-scroll-area');
    const watchPrevBtn = document.getElementById('watch-prev-btn');
    const watchNextBtn = document.getElementById('watch-next-btn');
    const watchExitBtn = document.getElementById('watch-exit-btn');
    const watchModeToggle = document.getElementById('watch-mode-toggle');
    function saveProgress() {
      localStorage.setItem(STORAGE_KEY_PROGRESS, JSON.stringify([...learnedIds]));
      const count = learnedIds.size;
      const total = QUESTIONS.length;
      progressText.textContent = `Выучено: ${count} / ${total}`;
      progressBar.style.width = `${Math.round((count / total) * 100)}%`;
    }

    function stripHtml(html) {
      const div = document.createElement('div');
      div.innerHTML = html;
      return div.textContent || div.innerText || '';
    }

    function renderQuestions() {
      const query = searchInput.value.trim().toLowerCase();
      container.innerHTML = '';

      const filtered = QUESTIONS.filter((q) => {
        if (currentFilter !== 'all' && q.cat !== currentFilter) return false;
        if (!query) return true;
        const haystack = `${q.num} ${q.title} ${stripHtml(q.body)}`.toLowerCase();
        return haystack.includes(query);
      });

      if (filtered.length === 0) {
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');

      filtered.forEach((q) => {
        const isLearned = learnedIds.has(q.id);
        const badgeClass = q.cat === 'cat1'
          ? 'bg-blue-100 text-blue-700 dark:bg-blue-900/50 dark:text-blue-300'
          : 'bg-purple-100 text-purple-700 dark:bg-purple-900/50 dark:text-purple-300';
        const badgeText = q.cat === 'cat1' ? 'Кат. 1 · DC' : 'Кат. 2 · AC / Эл.';

        const card = document.createElement('article');
        card.className = `accordion-item rounded-2xl bg-white dark:bg-slate-900 border ${isLearned ? 'border-emerald-300 dark:border-emerald-800/80' : 'border-slate-200 dark:border-slate-800'} shadow-sm transition-colors`;
        if (query) card.classList.add('open');

        card.innerHTML = `
          <div class="flex items-start gap-3 p-4 cursor-pointer select-none card-header">
            <div class="flex flex-col items-center shrink-0 pt-0.5">
              <span class="w-8 h-8 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 font-bold text-sm flex items-center justify-center">
                ${q.num}
              </span>
            </div>
            <div class="flex-1 min-w-0">
              <div class="flex flex-wrap items-center gap-2 mb-1.5">
                <span class="px-2 py-0.5 rounded-lg text-[11px] font-semibold ${badgeClass}">${badgeText}</span>
                ${isLearned ? '<span class="px-2 py-0.5 rounded-lg text-[11px] font-semibold bg-emerald-100 text-emerald-700 dark:bg-emerald-900/50 dark:text-emerald-300">Выучено</span>' : ''}
              </div>
              <h2 class="text-sm sm:text-base font-semibold text-slate-900 dark:text-slate-100 leading-snug">
                ${q.title}
              </h2>
            </div>
            <svg class="chevron w-5 h-5 text-slate-400 shrink-0 mt-1 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </div>
          <div class="accordion-content">
            <div class="accordion-inner">
              <div class="px-4 pb-4 pt-1 border-t border-slate-100 dark:border-slate-800 text-sm text-slate-700 dark:text-slate-300 leading-relaxed space-y-3">
                <div class="pt-3">${q.body}</div>
                <div class="pt-2 flex items-center justify-end border-t border-slate-100 dark:border-slate-800/80">
                  <label class="inline-flex items-center gap-2 cursor-pointer text-xs sm:text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-emerald-600 dark:hover:text-emerald-400 transition">
                    <input type="checkbox" class="learned-checkbox w-4 h-4 rounded accent-emerald-600" data-id="${q.id}" ${isLearned ? 'checked' : ''} />
                    <span>Выучено</span>
                  </label>
                </div>
              </div>
            </div>
          </div>
        `;

        card.querySelector('.card-header').addEventListener('click', () => {
          card.classList.toggle('open');
        });

        card.querySelector('.learned-checkbox').addEventListener('change', (e) => {
          const id = Number(e.target.dataset.id);
          if (e.target.checked) {
            learnedIds.add(id);
          } else {
            learnedIds.delete(id);
          }
          saveProgress();
          const wasOpen = card.classList.contains('open');
          renderQuestions();
          if (wasOpen) {
            // Сохраняем открытым элемент с тем же data-id
            const cb = container.querySelector(`.learned-checkbox[data-id="${id}"]`);
            if (cb) cb.closest('.accordion-item').classList.add('open');
          }
        });

        container.appendChild(card);
      });
    }

    // Фильтрация по вкладкам
    document.querySelectorAll('.filter-tab').forEach((btn) => {
      btn.addEventListener('click', () => {
        currentFilter = btn.dataset.filter;
        document.querySelectorAll('.filter-tab').forEach((b) => {
          b.className = 'filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-slate-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700';
        });
        btn.className = 'filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-blue-600 text-white';
        renderQuestions();
      });
    });

    // Живой поиск
    searchInput.addEventListener('input', renderQuestions);

    // Развернуть / Свернуть все
    document.getElementById('expand-all').addEventListener('click', () => {
      document.querySelectorAll('.accordion-item').forEach((el) => el.classList.add('open'));
    });
    document.getElementById('collapse-all').addEventListener('click', () => {
      document.querySelectorAll('.accordion-item').forEach((el) => el.classList.remove('open'));
    });

    // =====================================================================
    // ЛОГИКА РЕЖИМА ДЛЯ ЧАСОВ
    // =====================================================================
    function getWatchFilteredQuestions() {
      if (currentFilter === 'all') return QUESTIONS;
      return QUESTIONS.filter((q) => q.cat === currentFilter);
    }

    function updateFilterButtonsUI() {
      // Синхронизация кнопок в основном режиме
      document.querySelectorAll('.filter-tab').forEach((b) => {
        if (b.dataset.filter === currentFilter) {
          b.className = 'filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-blue-600 text-white';
        } else {
          b.className = 'filter-tab px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition bg-slate-100 text-slate-700 hover:bg-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:hover:bg-slate-700';
        }
      });
      // Синхронизация кнопок в режиме часов
      document.querySelectorAll('.watch-filter-btn').forEach((b) => {
        if (b.dataset.watchFilter === currentFilter) {
          b.className = 'watch-filter-btn flex-1 py-1 rounded-full text-[11px] font-semibold bg-blue-600 text-white transition';
        } else {
          b.className = 'watch-filter-btn flex-1 py-1 rounded-full text-[11px] font-semibold bg-neutral-900 text-neutral-300 border border-neutral-800 transition';
        }
      });
    }

    function renderWatchQuestion() {
      const list = getWatchFilteredQuestions();
      if (list.length === 0) return;

      if (watchIndex >= list.length) watchIndex = 0;
      if (watchIndex < 0) watchIndex = list.length - 1;

      const q = list[watchIndex];
      const isLearned = learnedIds.has(q.id);

      localStorage.setItem(STORAGE_KEY_WATCH_INDEX, String(watchIndex));

      watchCounter.textContent = `${watchIndex + 1} / ${list.length}`;
      watchBadge.textContent = q.cat === 'cat1' ? `Кат. 1 · №${q.num}` : `Кат. 2 · №${q.num}`;
      watchTitle.textContent = `${q.num}. ${q.title}`;
      watchBody.innerHTML = q.body;

      if (isLearned) {
        watchLearnedBtn.textContent = '✓ Выучено';
        watchLearnedBtn.className = 'w-full py-3 rounded-2xl text-sm font-bold border transition flex items-center justify-center gap-2 bg-emerald-600 text-white border-emerald-500';
      } else {
        watchLearnedBtn.textContent = 'Отметить «Выучено»';
        watchLearnedBtn.className = 'w-full py-3 rounded-2xl text-sm font-bold border transition flex items-center justify-center gap-2 bg-neutral-900 text-neutral-100 border-neutral-700 hover:bg-neutral-800';
      }

      watchScrollArea.scrollTop = 0;
      updateFilterButtonsUI();
    }

    function setWatchMode(enabled) {
      isWatchMode = Boolean(enabled);
      document.body.classList.toggle('watch-mode', isWatchMode);
      localStorage.setItem(STORAGE_KEY_WATCH_MODE, isWatchMode ? '1' : '0');
      if (isWatchMode) {
        renderWatchQuestion();
      } else {
        updateFilterButtonsUI();
        renderQuestions();
      }
    }

    // Автоопределение маленького экрана / круглых часов при первом запуске
    function initWatchMode() {
      const savedMode = localStorage.getItem(STORAGE_KEY_WATCH_MODE);
      if (savedMode !== null) {
        setWatchMode(savedMode === '1');
      } else {
        const isSmallScreen = window.innerWidth <= 420 && window.innerHeight <= 520;
        setWatchMode(isSmallScreen);
      }
    }

    watchModeToggle.addEventListener('click', () => setWatchMode(true));
    watchExitBtn.addEventListener('click', () => setWatchMode(false));

    watchPrevBtn.addEventListener('click', () => {
      watchIndex -= 1;
      renderWatchQuestion();
    });

    watchNextBtn.addEventListener('click', () => {
      watchIndex += 1;
      renderWatchQuestion();
    });

    watchLearnedBtn.addEventListener('click', () => {
      const list = getWatchFilteredQuestions();
      const q = list[watchIndex];
      if (!q) return;
      if (learnedIds.has(q.id)) {
        learnedIds.delete(q.id);
      } else {
        learnedIds.add(q.id);
      }
      saveProgress();
      renderWatchQuestion();
    });

    document.querySelectorAll('.watch-filter-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        currentFilter = btn.dataset.watchFilter;
        watchIndex = 0;
        renderWatchQuestion();
      });
    });

    // Инициализация
    initTheme();
    saveProgress();
    renderQuestions();
    initWatchMode();
  </script>
</body>
</html>
