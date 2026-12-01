# vakanev.github.io
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>График отсутствий сотрудников — 2027</title>
<style>
  :root {
    --bg: #eef1f5;
    --card: #ffffff;
    --card-2: #f9fafb;
    --text: #1f2937;
    --muted: #6b7280;
    --border: #e5e7eb;
    --accent: #2563eb;
    --accent-soft: #dbeafe;
    --shadow: 0 3px 14px rgba(15,23,42,.06);
    --c1: #2563eb; --c2: #16a34a; --c3: #ea580c;
    --c4: #9333ea; --c5: #dc2626;
  }
  body.dark {
    --bg: #0f172a;
    --card: #1e293b;
    --card-2: #172033;
    --text: #e2e8f0;
    --muted: #94a3b8;
    --border: #334155;
    --accent: #60a5fa;
    --accent-soft: #1e3a5f;
    --shadow: 0 3px 18px rgba(0,0,0,.35);
  }

  * { box-sizing: border-box; }

  html, body { height: 100%; }
  body {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
    font-size: 16px;
    color: var(--text);
    background-color: var(--bg);
    background-image:
      radial-gradient(circle at 20% 20%, rgba(37,99,235,.08), transparent 40%),
      radial-gradient(circle at 80% 0%, rgba(147,51,234,.07), transparent 35%),
      radial-gradient(circle at 50% 100%, rgba(22,163,74,.06), transparent 45%),
      url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='180' height='120' viewBox='0 0 180 120'><g fill='%2394a3b8' fill-opacity='0.055' font-family='Arial, sans-serif' font-weight='700' font-size='20'><text x='10' y='30' transform='rotate(-12 10 30)'>хуй</text><text x='100' y='30' transform='rotate(-12 100 30)'>хуй</text><text x='55' y='70' transform='rotate(-12 55 70)'>хуй</text><text x='145' y='70' transform='rotate(-12 145 70)'>хуй</text><text x='10' y='110' transform='rotate(-12 10 110)'>хуй</text><text x='100' y='110' transform='rotate(-12 100 110)'>хуй</text></g></svg>");
    background-attachment: fixed;
    background-size: cover, cover, cover, 180px 120px;
    transition: background-color .3s, color .3s;
    padding: 14px 18px 110px;
  }
  body.dark {
    background-image:
      radial-gradient(circle at 20% 20%, rgba(96,165,250,.10), transparent 40%),
      radial-gradient(circle at 80% 0%, rgba(168,85,247,.08), transparent 35%),
      radial-gradient(circle at 50% 100%, rgba(34,197,94,.07), transparent 45%),
      url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='180' height='120' viewBox='0 0 180 120'><g fill='%23cbd5e1' fill-opacity='0.04' font-family='Arial, sans-serif' font-weight='700' font-size='20'><text x='10' y='30' transform='rotate(-12 10 30)'>хуй</text><text x='100' y='30' transform='rotate(-12 100 30)'>хуй</text><text x='55' y='70' transform='rotate(-12 55 70)'>хуй</text><text x='145' y='70' transform='rotate(-12 145 70)'>хуй</text><text x='10' y='110' transform='rotate(-12 10 110)'>хуй</text><text x='100' y='110' transform='rotate(-12 100 110)'>хуй</text></g></svg>");
  }

  .wrap { max-width: 1480px; margin: 0 auto; }

  header.top {
    display: flex; flex-wrap: wrap; gap: 12px;
    align-items: center; justify-content: space-between;
    margin-bottom: 10px;
  }
  .title-block h1 { font-size: 24px; margin: 0 0 2px; letter-spacing: -.3px; }
  .title-block .sub { color: var(--muted); font-size: 13.5px; margin: 0; max-width: 640px; line-height: 1.35; }

  .toolbar { display: flex; flex-wrap: wrap; gap: 8px; }

  .btn {
    display: inline-flex; align-items: center; gap: 6px;
    padding: 8px 13px;
    font-size: 14px; font-weight: 600;
    color: var(--text);
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 9px;
    cursor: pointer;
    box-shadow: var(--shadow);
    transition: transform .12s, background .2s, border-color .2s, color .2s;
    user-select: none;
  }
  .btn:hover { transform: translateY(-1px); border-color: var(--accent); color: var(--accent); }
  .btn:active { transform: translateY(0); }
  .btn.primary { background: var(--accent); border-color: var(--accent); color: #fff; }
  .btn.primary:hover { color: #fff; filter: brightness(1.06); }
  .btn .ico { font-size: 15px; line-height: 1; }

  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 16px 18px;
    margin-bottom: 10px;
    box-shadow: var(--shadow);
    transition: background .3s, border-color .3s;
  }
  .card:last-child { margin-bottom: 0; }

  h2 { font-size: 17px; margin: 0 0 10px; display: flex; align-items: center; gap: 8px; }
  h2 .badge {
    font-size: 12px; font-weight: 600; letter-spacing: .3px;
    background: var(--accent-soft); color: var(--accent);
    padding: 2px 9px; border-radius: 999px;
  }

  table { width: 100%; border-collapse: collapse; font-size: 14.5px; }
  th, td { padding: 8px 11px; border-bottom: 1px solid var(--border); text-align: left; vertical-align: top; }
  th {
    background: var(--card-2); font-weight: 700; color: var(--muted);
    font-size: 12px; text-transform: uppercase; letter-spacing: .5px;
    padding: 7px 11px;
  }
  tbody tr { transition: background .18s, opacity .18s; cursor: pointer; }
  tbody tr:hover { background: var(--card-2); }
  tbody tr:last-child td { border-bottom: none; }

  tbody tr.active { background: var(--accent-soft); }
  tbody tr.active td:first-child { box-shadow: inset 3px 0 0 var(--accent); }
  tbody tr.active .name { color: var(--accent); }

  table.has-selection tbody tr:not(.active) { opacity: .38; }

  .name { font-weight: 700; white-space: nowrap; display: flex; align-items: center; gap: 8px; font-size: 15px; }
  .dot { display: inline-block; width: 11px; height: 11px; border-radius: 50%; flex: 0 0 auto; }
  .periods { color: var(--text); line-height: 1.45; font-size: 14px; }
  .periods span { white-space: nowrap; }
  .periods .dur { color: var(--muted); font-size: 13px; }
  .total { font-weight: 700; color: var(--accent); white-space: nowrap; font-variant-numeric: tabular-nums; font-size: 15px; }

  .gantt { overflow-x: auto; padding-bottom: 2px; }
  .gantt-inner { min-width: 900px; }

  .months, .row {
    display: grid;
    grid-template-columns: 155px repeat(12, 1fr);
  }
  .months {
    font-size: 11.5px; color: var(--muted); margin-bottom: 2px; text-align: center;
    text-transform: uppercase; letter-spacing: .5px; font-weight: 600;
  }
  .months > div:first-child { text-align: left; text-transform: none; letter-spacing: 0; }

  .row {
    align-items: center; height: 30px;
    border-top: 1px solid var(--border);
    transition: background .18s, opacity .18s;
    cursor: pointer;
  }
  .row:last-child { border-bottom: 1px solid var(--border); }
  .row:hover { background: var(--card-2); }
  .row.active { background: var(--accent-soft); }
  .row.active .label { color: var(--accent); }
  .gantt.has-selection .row:not(.active) { opacity: .35; }

  .row .label {
    font-size: 14px; font-weight: 700; padding-right: 10px;
    display: flex; align-items: center; gap: 8px;
  }
  .track {
    position: relative; height: 100%;
    grid-column: 2 / span 12;
    background-image: repeating-linear-gradient(
      to right,
      transparent, transparent calc(100%/12 - 1px),
      var(--border) calc(100%/12 - 1px), var(--border) calc(100%/12)
    );
  }
  .bar {
    position: absolute; top: 6px; height: 18px;
    border-radius: 5px; opacity: .9;
    box-shadow: 0 1px 3px rgba(0,0,0,.18);
    transition: transform .15s, opacity .15s, filter .15s;
  }
  .row.active .bar { opacity: 1; filter: saturate(1.15) brightness(1.05); }
  .row:not(.active) .bar { opacity: .55; }

  .legend { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
  .chip {
    display: inline-flex; align-items: center; gap: 7px;
    font-size: 13.5px; font-weight: 600;
    padding: 6px 11px; border-radius: 999px;
    border: 1px solid var(--border);
    background: var(--card-2);
    color: var(--text);
    cursor: pointer;
    transition: all .16s;
  }
  .chip:hover { border-color: var(--accent); }
  .chip.active { background: var(--accent); border-color: var(--accent); color: #fff; }
  .chip.active .dot { box-shadow: 0 0 0 2px rgba(255,255,255,.6); }

  .note { font-size: 12.5px; color: var(--muted); margin: 8px 0 0; }

  /* Тост: кликабелен, закрывается кликом по нему или по фону */
  .toast {
    position: fixed; left: 50%; bottom: 22px; transform: translate(-50%, 24px);
    background: var(--card); color: var(--text);
    border: 1px solid var(--border);
    border-left: 6px solid var(--accent);
    border-radius: 14px;
    padding: 18px 22px;
    box-shadow: 0 14px 50px rgba(0,0,0,.22);
    max-width: min(760px, calc(100vw - 40px));
    font-size: 17px;
    line-height: 1.55;
    opacity: 0; pointer-events: none;
    transition: opacity .3s, transform .3s;
    z-index: 999;
  }
  .toast.show { opacity: 1; pointer-events: auto; cursor: pointer; }
  .toast b { color: var(--accent); }

  .error-overlay {
    position: fixed; inset: 0;
    background: rgba(10, 15, 30, .82);
    backdrop-filter: blur(3px);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    text-align: center;
    padding: 24px;
    z-index: 2000;
    opacity: 0; pointer-events: none;
    transition: opacity .25s;
    cursor: pointer;
    user-select: none;
  }
  .error-overlay.show { opacity: 1; pointer-events: auto; }
  .error-overlay h2 {
    color: #fff;
    font-size: clamp(34px, 7vw, 84px);
    font-weight: 900;
    letter-spacing: 1px;
    text-transform: uppercase;
    margin: 0 0 18px;
    line-height: 1.05;
    text-shadow: 0 6px 30px rgba(0,0,0,.5);
  }
  .error-overlay .sub {
    color: rgba(255,255,255,.85);
    font-size: clamp(14px, 1.6vw, 20px);
    font-weight: 500;
    margin: 0;
    letter-spacing: .5px;
  }
  .error-overlay .clicks {
    position: absolute; bottom: 18px; left: 50%; transform: translateX(-50%);
    color: rgba(255,255,255,.5); font-size: 12px;
  }
  .error-overlay .clicks span { color: #f87171; font-weight: 700; }

  @media print {
    body {
      background: #fff !important; color: #000 !important; padding: 0;
      -webkit-print-color-adjust: exact; print-color-adjust: exact;
    }
    body.dark { background: #fff !important; }
    .toolbar, .legend, .toast, .note, .chip, .error-overlay { display: none !important; }
    .card { box-shadow: none; border: 1px solid #ccc; break-inside: avoid; }
    table.has-selection tbody tr:not(.active) { opacity: 1; }
    .gantt.has-selection .row:not(.active) { opacity: 1; }
    .row:not(.active) .bar { opacity: .9; }
    .title-block .sub { color: #444; }
  }

  @media (max-width: 640px) {
    body { font-size: 15px; padding: 12px 12px 90px; }
    .title-block h1 { font-size: 20px; }
    .card { padding: 12px; }
    .btn { padding: 7px 10px; font-size: 13px; }
    .toast { font-size: 15.5px; padding: 16px 18px; bottom: 14px; }
    table { font-size: 13.5px; }
    .name, .total { font-size: 14px; }
    .periods { font-size: 13px; }
  }
</style>
</head>
<body>
<div class="wrap">

  <header class="top">
    <div class="title-block">
      <h1>График отсутствий — 2027</h1>
      <p class="sub">Клик по сотруднику подсвечивает его периоды; повторный клик — сброс.</p>
    </div>
    <div class="toolbar">
      <button class="btn" id="btnPrint"><span class="ico">🖨</span> Печать</button>
      <button class="btn" id="btnTheme"><span class="ico">🌙</span> <span id="themeLabel">Тёмная тема</span></button>
      <button class="btn primary" id="btnFact"><span class="ico">🎲</span> Рандомный факт</button>
    </div>
  </header>

  <div class="card">
    <h2>Таблица периодов <span class="badge" id="selBadge" style="display:none"></span></h2>
    <table id="tbl">
      <thead>
        <tr>
          <th>Сотрудник</th>
          <th>Периоды</th>
          <th>Всего дней</th>
        </tr>
      </thead>
      <tbody id="tbody"></tbody>
    </table>
  </div>

  <div class="card">
    <h2>Диаграмма по месяцам</h2>
    <div class="gantt" id="gantt">
      <div class="gantt-inner">
        <div class="months">
          <div>Сотрудник</div>
          <div>Янв</div><div>Фев</div><div>Мар</div><div>Апр</div>
          <div>Май</div><div>Июн</div><div>Июл</div><div>Авг</div>
          <div>Сен</div><div>Окт</div><div>Ноя</div><div>Дек</div>
        </div>
        <div id="rows"></div>
      </div>
    </div>
    <div class="legend" id="legend"></div>
    <p class="note">Ширина полосы пропорциональна длительности периода внутри года (365 дней). Периоды указаны включительно.</p>
  </div>

</div>

<div class="toast" id="toast"></div>

<div class="error-overlay" id="errorOverlay" role="dialog" aria-modal="true" aria-labelledby="errTitle">
  <h2 id="errTitle">Ой, что-то пошло не так!</h2>
  <p class="sub">Займись работой!</p>
  <p class="clicks">Кликов для закрытия: <span id="errCounter">5</span></p>
</div>

<script>
const YEAR = 2027;
const DAYS_IN_YEAR = 365;

const data = [
  { id: "kurm", name: "Курманов", color: "var(--c1)", periods: [
    { start: "2027-04-12", days: 19 },
    { start: "2027-08-01", days: 35 },
  ]},
  { id: "kanev", name: "Канев", color: "var(--c2)", periods: [
    { start: "2027-07-01", days: 30 },
  ]},
  { id: "vazh", name: "Важенин", color: "var(--c3)", periods: [
    { start: "2027-03-22", days: 12 },
    { start: "2027-05-24", days: 19 },
    { start: "2027-10-18", days: 17 },
  ]},
  { id: "siny", name: "Синяков", color: "var(--c4)", periods: [
    { start: "2027-03-22", days: 21 },
    { start: "2027-07-26", days: 21 },
  ]},
  { id: "kary", name: "Карягин", color: "var(--c5)", periods: [
    { start: "2027-04-05", end: "2027-04-09" },
    { start: "2027-05-31", end: "2027-07-04" },
    { start: "2027-11-15", end: "2027-11-26" },
    { start: "2027-12-27", end: "2027-12-30" },
  ]},
];

const FACTS = [
  "Курманов считает 54 дня отпуска «прожиточным минимумом отдыха» и уже требует надбавку за переработку на шезлонге.",
  "Канев берёт ровно 30 дней в июле, потому что в прошлом году его отпуск урезали за перерасход канцелярских скрепок и неуважение к степлеру.",
  "Важенин дробит отпуск на три части — не чтобы отдохнуть, а чтобы трижды войти в одну и ту же реку и трижды из неё выйти с чувством выполненного долга.",
  "Синяков планирует два отпуска по 21 дню: по одному на каждое из двух своих рабочих настроений — «хмурое» и «ещё более хмурое».",
  "Карягин отдыхает четыре раза в год, потому что считает: лучше четыре коротких отсутствия, чем одно длинное, которое заметят.",
  "Курманов уверен, что 1 августа — идеальная дата, чтобы тихо исчезнуть на 35 дней и вернуться только когда все забудут, что он вообще работал.",
  "Канев уходит 1 июля так внезапно, что его офисное кресло до сих пор проходит курс адаптации у психолога.",
  "Важенин 22 марта берёт 12 дней — ровно столько, чтобы забыть пароль от рабочей почты и не суметь его восстановить без коллег.",
  "Синяков с 26 июля на 21 день — коллеги уже скидываются на открытку «вернись, мы всё простили, кроме того доклада».",
  "Карягин в апреле отдыхает 5 дней, потому что больше недели без отпуска его нервная система считает нарушением прав человека.",
  "Курманов искренне верит, что 35 дней в августе — это «чуть-чуть отдохнуть перед сентябрём», который он тоже, скорее всего, проведёт в отпуске.",
  "Канев называет 30 дней на шезлонге «стратегическим планированием» и требует, чтобы это внесли в KPI.",
  "Важенин 18 октября уходит на 17 дней — ровно чтобы не участвовать в квартальном отчёте, который он «и так хорошо знает».",
  "Синяков берёт отпуск в марте и июле, чтобы дважды в год напоминать о своём существовании хотя бы заявлением.",
  "Карягин в декабре отдыхает 4 дня — ровно чтобы успеть забыть, что скоро новый год, новые отчёты и тот же он.",
  "Курманов считает свой отпуск святым, а чужой — «формальностью для слабаков, которым нечего делать».",
  "Канев уверен, что его отсутствие в июле никто не заметит. Спойлер: заметят, но позже, и припомнят дважды.",
  "Важенин полагает, что три отпуска в год — это не каприз, а «оптимизация собственного исчезновения с радаров».",
  "Синяков говорит, что 21 день — это минимум для восстановления после одного созвона с отделом согласований.",
  "Карягин утверждает, что четыре отпуска — не лень, а «гибкий график самоустранения».",
  "Курманов требует, чтобы его периоды в графике выделили жирнее: «а то как будто я тут работаю больше всех».",
  "Канев считает, что если отпуск не длится 30 дней, то это «командировка на диван».",
  "Важенин говорит, что без трёх отпусков он бы «выгорел», хотя коллеги подозревают, что он горит только от мысли о работе.",
  "Синяков уверен, что 21 день — идеальная длина отпуска: достаточно, чтобы забыть всех, но не настолько, чтобы стать ненужным.",
  "Карягин убеждён: если отпуск не разделить на четыре части, начальство решит, что он действительно отдыхал.",
  "Курманов однажды сказал: «Я не устаю — я накапливаю право на отпуск», и с тех пор копит его круглогодично.",
  "Канев уверяет, что в отпуске он «думает о работе», но подозрительно совпадает с тем, что он в это время просто думает.",
  "Важенин называет свои три отпуска «трёхфазной системой восстановления» и требует для неё отдельного бюджета.",
  "Синяков берёт отпуск ровно два раза по 21 дню — по числу пачек кофе, которые он оставляет коллегам на память.",
  "Карягин с гордостью сообщает, что за год отсутствовал 46 дней, и не понимает, почему это никого не восхищает.",
  "Курманов думает, что «отпуск» — это глагол в его личном спряжении: я отпускаю, ты работаешь.",
  "Канев считает, что июль без него — это лучший подарок, который он когда-либо делал коллективу.",
  "Важенин уверен, что его отсутствие в конце мая мотивирует остальных работать быстрее. Остальные не уверены.",
  "Синяков объясняет две поездки по 21 дню тем, что «за один заход до полного расслабления не доходит».",
  "Карягин искренне не понимает, зачем люди работают в декабре, если можно почти всё его пропустить.",
  "Курманов требует в отпускной форме графу «плановая деградация», потому что без неё он не уверен, что отдыхает.",
  "Канев утверждает, что 30 дней — это «ровно столько, сколько нужно, чтобы коллеги начали ценить его молчание».",
  "Важенин рассказывает, что 17 дней в октябре — это «медитация», и просит не путать её с побегом от отчётности.",
  "Синяков говорит, что 42 дня в году он «перезагружается», а остальные дни — «перезагружает других».",
  "Карягин уверен: если бы отпуск можно было брать по частям каждую пятницу, он бы уже давно работал в другом месте.",
  "Курманов требует, чтобы в графике у него было не меньше отпуска, чем у остальных, даже если у остальных его нет.",
  "Канев считает, что его отпуск — это инвестиция в будущее, которое наступит только после 30 дней отдыха.",
  "Важенин говорит, что март, май и октябрь — это не месяцы, а три опоры его личной системы выживания.",
  "Синяков утверждает, что два отпуска по 21 дню — это «симметрия», а симметрия, по его мнению, лечит.",
  "Карягин уверяет, что его декабрьский отпуск — это не побег, а «стратегическое завершение года».",
  "Курманов считает, что 19 дней в апреле — это «разминка перед настоящим отдыхом».",
  "Канев планирует отпуск так тщательно, что коллеги подозревают, что он готовит не отдых, а спецоперацию.",
  "Важенин уверен, что его отсутствие в мае улучшает микроклимат в коллективе сильнее, чем кондиционер.",
  "Синяков называет свой отпуск «перезагрузкой», а работу — «фоновым шумом между перезагрузками».",
  "Карягин говорит, что 46 дней отсутствия — это не цифра, а «стиль жизни».",
  "Курманов требует, чтобы отпускные считали по дням, а не по часам, потому что часы в отпуске идут медленнее.",
  "Канев уверен, что если бы отпуск был короче 30 дней, он бы не успел забыть, как выглядит его рабочий стол.",
  "Важенин считает, что три отпуска — это не роскошь, а «базовая комплектация» нормальной жизни.",
  "Синяков говорит, что его отпуск — это святое, а рабочая почта в отпуске — это «непрочитанное прошлое».",
  "Карягин уверен, что декабрь без отпуска — это как новый год без ёлки: формально есть, а радости нет.",
  "Курманов утверждает, что его отпускные периоды — это «архитектура отдыха», а не случайные даты.",
  "Канев считает, что его отсутствие в июле должно быть внесено в календарь как государственный праздник.",
  "Важенин уверяет, что октябрьский отпуск нужен, чтобы не сойти с ума от квартальных отчётов. Или сойти, но позже.",
  "Синяков говорит, что его отпуск — это «личный проект», и он относится к нему серьёзнее, чем к работе.",
  "Карягин уверен: если отпуск не согласован заранее, это не отпуск, а «внезапная командировка на диван».",
  "Курманов считает, что 54 дня — это не много, а «ровно столько, сколько нужно, чтобы начать скучать по работе».",
  "Канев уверяет, что 30 дней — это минимальный срок, чтобы перестать вздрагивать от звука уведомлений.",
  "Важенин говорит, что его три отпуска — это «три акта одной пьесы», и он не готов сокращать сценарий.",
  "Синяков считает, что 21 день — это «золотая середина» между забыть всех и остаться нужным.",
  "Карягин уверен, что четыре отпуска в год — это не каприз, а «режим энергосбережения».",
  "Курманов однажды подсчитал, что в отпуске он продуктивнее, чем на работе, но так и не смог это доказать.",
  "Канев утверждает, что его отпуск — это «территория без совещаний», и охраняет её строже, чем пароль.",
  "Важенин уверен, что если бы отпуск можно было брать по частям каждую неделю, он бы уже жил в другом часовом поясе.",
  "Синяков говорит, что его отпуск — это «время, когда телефон молчит по уважительной причине».",
  "Карягин считает, что декабрьский отпуск — это «финальный аккорд» года, без которого год звучит фальшиво.",
  "Курманов уверяет, что его отпускные даты выбраны не случайно, а «по звёздам и производственному календарю».",
  "Канев говорит, что 30 дней — это «ровно столько, чтобы успеть соскучиться по коллегам, но не по отчётам».",
  "Важенин утверждает, что его отсутствие в марте — это «весенняя перезагрузка», без которой март не весна.",
  "Синяков уверен, что два отпуска по 21 дню — это «симметричная стратегия», и он не собирается её менять.",
  "Карягин говорит, что его отпуск — это «личное время», а личное время, по его мнению, священно.",
  "Курманов считает, что 35 дней в августе — это «достаточно, чтобы забыть, как выглядит офис, и вспомнить, как выглядит жизнь».",
  "Канев уверяет, что его отпуск в июле — это «подарок себе», и он не готов его отменять даже ради премии.",
  "Важенин говорит, что три отпуска в год — это «три вдоха» между рабочими выдохами.",
  "Синяков утверждает, что его отпуск — это «пространство тишины», и в нём нет места рабочим чатам.",
  "Карягин уверен, что без декабрьского отпуска год не заканчивается, а просто обрывается.",
  "Курманов говорит, что его отпускные периоды — это «острова отдыха» в океане рабочих задач.",
  "Канев считает, что 30 дней в июле — это «ровно столько, чтобы коллеги успели забыть, как он выглядит, и начать ценить его вклад».",
  "Важенин уверяет, что его октябрьский отпуск — это «медитация», и он не готов её сокращать ради отчёта.",
  "Синяков говорит, что его отпуск — это «время, когда он не обязан быть удобным».",
  "Карягин считает, что четыре отпуска в год — это «минимум для нормальной жизни», и не понимает, как люди живут иначе.",
  "Курманов утверждает, что его отпуск — это «инвестиция в здоровье», а здоровье, по его мнению, дороже KPI.",
  "Канев уверяет, что его отпуск в июле — это «святое», и он не готов обсуждать его перенос.",
  "Важенин говорит, что три отпуска — это «три способа не сойти с ума», и он пользуется всеми.",
  "Синяков считает, что 21 день — это «ровно столько, чтобы восстановиться и не забыть, где работа».",
  "Карягин уверен, что декабрьский отпуск — это «финальная точка», без которой год не заканчивается.",
  "Курманов говорит, что его отпускные даты — это «календарь выживания», и он его не меняет.",
  "Канев считает, что 30 дней в июле — это «базовая норма», и не понимает, как можно отдыхать меньше.",
  "Важенин утверждает, что его отсутствие в мае — это «профилактика выгорания», и он рекомендует её всем.",
  "Синяков уверяет, что его отпуск — это «время, когда он не обязан отвечать на письма», и он этим пользуется.",
  "Карягин говорит, что четыре отпуска — это «не роскошь, а необходимость», и он не собирается отказываться от привычки.",
  "Курманов считает, что 54 дня — это «ровно столько, чтобы начать скучать по работе, но не настолько, чтобы вернуться раньше».",
  "Канев уверяет, что его отпуск — это «личное пространство», и он охраняет его строже, чем рабочий пароль.",
  "Важенин говорит, что три отпуска — это «три источника энергии», и он черпает из каждого.",
  "Синяков утверждает, что 21 день — это «идеальная доза отдыха», и он не собирается её менять.",
  "Карягин уверен, что его отпуск — это «время, когда он не обязан быть продуктивным», и он этим гордится.",
];

function dayOfYear(dateStr) {
  const d = new Date(dateStr + "T00:00:00");
  const start = new Date(YEAR, 0, 1);
  return Math.floor((d - start) / 86400000) + 1;
}
function addDays(dateStr, n) {
  const d = new Date(dateStr + "T00:00:00");
  d.setDate(d.getDate() + n);
  return d;
}
function fmt(d) {
  const dd = String(d.getDate()).padStart(2, "0");
  const mm = String(d.getMonth() + 1).padStart(2, "0");
  return `${dd}.${mm}`;
}
function periodRange(p) {
  const startDay = dayOfYear(p.start);
  const endDay = p.days ? startDay + p.days - 1 : dayOfYear(p.end);
  return { startDay, endDay, len: endDay - startDay + 1 };
}
function periodLabel(p) {
  const { len } = periodRange(p);
  const start = new Date(p.start + "T00:00:00");
  const end = p.days ? addDays(p.start, p.days - 1) : new Date(p.end + "T00:00:00");
  return `${fmt(start)}–${fmt(end)} <span class="dur">(${len} дн.)</span>`;
}
function totalDays(person) {
  return person.periods.reduce((s, p) => s + periodRange(p).len, 0);
}

let selectedId = null;

const tbody = document.getElementById("tbody");
function renderTable() {
  tbody.innerHTML = "";
  data.forEach(person => {
    const tr = document.createElement("tr");
    tr.dataset.id = person.id;
    tr.innerHTML = `
      <td><div class="name"><span class="dot" style="background:${person.color}"></span>${person.name}</div></td>
      <td class="periods">${person.periods.map(p => `<div>${periodLabel(p)}</div>`).join("")}</td>
      <td class="total">${totalDays(person)}</td>
    `;
    tr.addEventListener("click", () => selectPerson(person.id));
    tbody.appendChild(tr);
  });
}

const rowsEl = document.getElementById("rows");
function renderGantt() {
  rowsEl.innerHTML = "";
  data.forEach(person => {
    const row = document.createElement("div");
    row.className = "row";
    row.dataset.id = person.id;

    const label = document.createElement("div");
    label.className = "label";
    label.innerHTML = `<span class="dot" style="background:${person.color}"></span>${person.name}`;
    row.appendChild(label);

    const track = document.createElement("div");
    track.className = "track";

    person.periods.forEach(p => {
      const { startDay, endDay, len } = periodRange(p);
      const left = ((startDay - 1) / DAYS_IN_YEAR) * 100;
      const width = (len / DAYS_IN_YEAR) * 100;
      const bar = document.createElement("div");
      bar.className = "bar";
      bar.style.left = left + "%";
      bar.style.width = Math.max(width, 0.7) + "%";
      bar.style.background = person.color;
      bar.title = `${person.name}: ${fmt(new Date(p.start+"T00:00:00"))}–${fmt(p.days?addDays(p.start,p.days-1):new Date(p.end+"T00:00:00"))} (${len} дн.)`;
      track.appendChild(bar);
    });

    row.appendChild(track);
    row.addEventListener("click", () => selectPerson(person.id));
    rowsEl.appendChild(row);
  });
}

const legendEl = document.getElementById("legend");
function renderLegend() {
  legendEl.innerHTML = "";
  data.forEach(person => {
    const chip = document.createElement("button");
    chip.className = "chip";
    chip.dataset.id = person.id;
    chip.innerHTML = `<span class="dot" style="background:${person.color}"></span>${person.name}`;
    chip.addEventListener("click", () => selectPerson(person.id));
    legendEl.appendChild(chip);
  });
}

const tbl = document.getElementById("tbl");
const gantt = document.getElementById("gantt");
const selBadge = document.getElementById("selBadge");

function selectPerson(id) {
  selectedId = (selectedId === id) ? null : id;
  applySelection();
}

function applySelection() {
  const hasSel = selectedId !== null;
  tbl.classList.toggle("has-selection", hasSel);
  gantt.classList.toggle("has-selection", hasSel);
  document.querySelectorAll("#tbody tr").forEach(tr => {
    tr.classList.toggle("active", tr.dataset.id === selectedId);
  });
  document.querySelectorAll("#rows .row").forEach(row => {
    row.classList.toggle("active", row.dataset.id === selectedId);
  });
  document.querySelectorAll("#legend .chip").forEach(chip => {
    chip.classList.toggle("active", chip.dataset.id === selectedId);
  });
  if (hasSel) {
    const p = data.find(x => x.id === selectedId);
    selBadge.style.display = "";
    selBadge.textContent = `${p.name} · ${totalDays(p)} дн.`;
  } else {
    selBadge.style.display = "none";
    selBadge.textContent = "";
  }
}

document.getElementById("btnPrint").addEventListener("click", () => {
  window.print();
});

const btnTheme = document.getElementById("btnTheme");
const themeLabel = document.getElementById("themeLabel");

function setTheme(dark) {
  document.body.classList.toggle("dark", dark);
  themeLabel.textContent = dark ? "Светлая тема" : "Тёмная тема";
  btnTheme.querySelector(".ico").textContent = dark ? "☀️" : "🌙";
  try { localStorage.setItem("theme", dark ? "dark" : "light"); } catch(e) {}
}

btnTheme.addEventListener("click", () => {
  setTheme(!document.body.classList.contains("dark"));
});

try {
  const saved = localStorage.getItem("theme");
  if (saved === "dark") setTheme(true);
} catch(e) {}

let lastFactIdx = -1;
let factClicks = 0;

const errorOverlay = document.getElementById("errorOverlay");
const errCounter = document.getElementById("errCounter");
let errorClicksLeft = 0;
let errorActive = false;

function openError() {
  errorActive = true;
  errorClicksLeft = 5;
  errCounter.textContent = errorClicksLeft;
  errorOverlay.classList.add("show");
}
function closeError() {
  errorActive = false;
  errorOverlay.classList.remove("show");
}
errorOverlay.addEventListener("click", (e) => {
  if (!errorActive) return;
  if (e.button !== 0) return;
  errorClicksLeft -= 1;
  errCounter.textContent = Math.max(errorClicksLeft, 0);
  if (errorClicksLeft <= 0) closeError();
});
errorOverlay.addEventListener("contextmenu", (e) => {
  if (errorActive) e.preventDefault();
});

document.getElementById("btnFact").addEventListener("click", () => {
  if (errorActive) return;
  factClicks += 1;
  if (factClicks % 10 === 0) { openError(); return; }

  let idx;
  do { idx = Math.floor(Math.random() * FACTS.length); } while (FACTS.length > 1 && idx === lastFactIdx);
  lastFactIdx = idx;
  const fact = FACTS[idx];
  const person = data.find(p => fact.startsWith(p.name));
  if (person) {
    selectedId = person.id;
    applySelection();
  }
  showToast(`🎲 <b>Факт:</b> ${fact}`);
});

/* ---- Тост: показывается 15 секунд, закрывается кликом в любой области экрана ---- */
let toastTimer = null;
const toastEl = document.getElementById("toast");

function hideToast() {
  toastEl.classList.remove("show");
  clearTimeout(toastTimer);
}

function showToast(html, ms = 15000) {
  toastEl.innerHTML = html;
  toastEl.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(hideToast, ms);
}

/* Клик по документу закрывает тост, если он открыт.
   Останавливаем всплытие от кнопок, чтобы клик по ним не закрывал тост
   до его показа (кнопка факта сама вызывает showToast). */
document.addEventListener("click", (e) => {
  if (!toastEl.classList.contains("show")) return;
  // если клик был по кнопке «Рандомный факт» — не закрываем, чтобы показать новый
  if (e.target.closest && e.target.closest("#btnFact")) return;
  // клик по оверлею ошибки обрабатывается отдельно
  if (errorActive) return;
  hideToast();
});

// Клик по самому тосту тоже закрывает его (на всякий случай)
toastEl.addEventListener("click", hideToast);

renderTable();
renderGantt();
renderLegend();
applySelection();
</script>
</body>
</html>
