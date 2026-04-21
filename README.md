<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Аналитика повторных обращений | Билайн MNP Port-out</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
  :root {
    --beeline-yellow: #FFD600;
    --beeline-black: #1A1A1A;
    --beeline-dark: #2D2D2D;
    --beeline-gray: #4A4A4A;
    --beeline-light: #F5F5F5;
    --beeline-accent: #FFAB00;
    --red: #E53935;
    --green: #43A047;
    --blue: #1E88E5;
    --orange: #FB8C00;
    --purple: #8E24AA;
    --teal: #00897B;
    --card-shadow: 0 4px 24px rgba(0,0,0,0.10);
    --transition: all 0.3s cubic-bezier(.4,0,.2,1);
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  body {
    font-family: 'Segoe UI', 'Roboto', Arial, sans-serif;
    background: var(--beeline-light);
    color: var(--beeline-black);
    line-height: 1.6;
  }
  .header {
    background: linear-gradient(135deg, var(--beeline-black) 0%, #333 50%, var(--beeline-dark) 100%);
    color: #fff;
    padding: 40px 20px 30px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .header::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle at 30% 50%, rgba(255,214,0,0.08) 0%, transparent 50%),
                radial-gradient(circle at 70% 50%, rgba(255,214,0,0.05) 0%, transparent 40%);
    animation: pulse 8s ease-in-out infinite;
  }
  @keyframes pulse { 0%,100%{transform:scale(1)} 50%{transform:scale(1.05)} }
  .header h1 {
    font-size: 2.4em;
    font-weight: 800;
    position: relative;
    z-index: 1;
    letter-spacing: -0.5px;
  }
  .header h1 span { color: var(--beeline-yellow); }
  .header .subtitle {
    font-size: 1.1em;
    color: #bbb;
    margin-top: 8px;
    position: relative;
    z-index: 1;
  }
  .header .meta {
    margin-top: 16px;
    display: flex;
    gap: 24px;
    justify-content: center;
    flex-wrap: wrap;
    position: relative;
    z-index: 1;
  }
  .header .meta .badge {
    background: rgba(255,214,0,0.15);
    border: 1px solid rgba(255,214,0,0.3);
    color: var(--beeline-yellow);
    padding: 6px 18px;
    border-radius: 20px;
    font-size: 0.9em;
    font-weight: 600;
  }
  .container { max-width: 1400px; margin: 0 auto; padding: 30px 20px; }

  /* KPI Cards */
  .kpi-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    margin-bottom: 30px;
  }
  .kpi-card {
    background: #fff;
    border-radius: 16px;
    padding: 24px;
    box-shadow: var(--card-shadow);
    position: relative;
    overflow: hidden;
    transition: var(--transition);
  }
  .kpi-card:hover { transform: translateY(-4px); box-shadow: 0 8px 32px rgba(0,0,0,0.15); }
  .kpi-card .icon {
    width: 48px; height: 48px;
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5em;
    margin-bottom: 12px;
  }
  .kpi-card .value { font-size: 2.2em; font-weight: 800; line-height: 1; }
  .kpi-card .label { font-size: 0.85em; color: #777; margin-top: 6px; font-weight: 500; }
  .kpi-card .trend { font-size: 0.8em; margin-top: 8px; font-weight: 600; }
  .kpi-card .trend.up { color: var(--red); }
  .kpi-card .trend.down { color: var(--green); }

  /* Section */
  .section {
    background: #fff;
    border-radius: 16px;
    padding: 28px;
    margin-bottom: 24px;
    box-shadow: var(--card-shadow);
  }
  .section h2 {
    font-size: 1.4em;
    font-weight: 700;
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .section h2 .dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--beeline-yellow);
  }

  /* Charts Grid */
  .charts-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
  .chart-box {
    background: #fff;
    border-radius: 16px;
    padding: 24px;
    box-shadow: var(--card-shadow);
  }
  .chart-box h3 {
    font-size: 1.05em;
    font-weight: 600;
    margin-bottom: 16px;
    color: var(--beeline-gray);
  }
  .chart-container { position: relative; width: 100%; }

  /* Tables */
  .table-wrapper { overflow-x: auto; }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.9em;
  }
  table th {
    background: var(--beeline-black);
    color: #fff;
    padding: 12px 14px;
    text-align: left;
    font-weight: 600;
    white-space: nowrap;
  }
  table td {
    padding: 11px 14px;
    border-bottom: 1px solid #eee;
    vertical-align: top;
  }
  table tr:hover td { background: #FFFDE7; }
  .tag {
    display: inline-block;
    padding: 3px 10px;
    border-radius: 12px;
    font-size: 0.8em;
    font-weight: 600;
    white-space: nowrap;
  }
  .tag-red { background: #FFEBEE; color: var(--red); }
  .tag-orange { background: #FFF3E0; color: var(--orange); }
  .tag-blue { background: #E3F2FD; color: var(--blue); }
  .tag-green { background: #E8F5E9; color: var(--green); }
  .tag-purple { background: #F3E5F5; color: var(--purple); }
  .tag-yellow { background: #FFFDE7; color: #F9A825; }
  .tag-teal { background: #E0F2F1; color: var(--teal); }

  /* Priority bars */
  .priority-bar { display: flex; align-items: center; gap: 10px; margin-bottom: 14px; }
  .priority-bar .bar-bg {
    flex: 1;
    height: 28px;
    background: #f0f0f0;
    border-radius: 14px;
    overflow: hidden;
    position: relative;
  }
  .priority-bar .bar-fill {
    height: 100%;
    border-radius: 14px;
    transition: width 1s ease;
    display: flex;
    align-items: center;
    padding-left: 12px;
    color: #fff;
    font-size: 0.8em;
    font-weight: 700;
  }
  .priority-bar .label { min-width: 260px; font-weight: 600; font-size: 0.9em; }
  .priority-bar .count { min-width: 60px; text-align: right; font-weight: 700; color: var(--beeline-gray); }

  /* Error card */
  .error-card {
    background: #fff;
    border-left: 4px solid var(--red);
    border-radius: 0 12px 12px 0;
    padding: 18px 22px;
    margin-bottom: 16px;
    box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  }
  .error-card .error-title { font-weight: 700; font-size: 1.05em; margin-bottom: 6px; display: flex; align-items: center; gap: 8px; }
  .error-card .error-title .num {
    background: var(--red);
    color: #fff;
    width: 26px; height: 26px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.75em;
  }
  .error-card .error-desc { color: #555; font-size: 0.92em; margin-bottom: 8px; }
  .error-card .error-impact {
    background: #FFF8E1;
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 0.88em;
    color: #795548;
  }
  .error-card .error-impact strong { color: #E65100; }

  /* Recommendations */
  .rec-card {
    background: linear-gradient(135deg, #E8F5E9, #fff);
    border: 1px solid #C8E6C9;
    border-radius: 12px;
    padding: 18px 22px;
    margin-bottom: 14px;
  }
  .rec-card .rec-title { font-weight: 700; color: var(--green); margin-bottom: 6px; display: flex; align-items: center; gap: 8px; }
  .rec-card .rec-desc { color: #444; font-size: 0.92em; }
  .rec-card .rec-type { margin-top: 8px; }

  /* Timeline */
  .timeline { position: relative; padding-left: 30px; }
  .timeline::before {
    content: '';
    position: absolute;
    left: 12px;
    top: 0;
    bottom: 0;
    width: 3px;
    background: #e0e0e0;
    border-radius: 2px;
  }
  .timeline-item {
    position: relative;
    margin-bottom: 20px;
    padding: 14px 18px;
    background: #fafafa;
    border-radius: 10px;
    border: 1px solid #eee;
  }
  .timeline-item::before {
    content: '';
    position: absolute;
    left: -24px;
    top: 18px;
    width: 12px; height: 12px;
    border-radius: 50%;
    background: var(--beeline-yellow);
    border: 2px solid var(--beeline-black);
  }
  .timeline-item .tl-date { font-weight: 700; font-size: 0.85em; color: #999; }
  .timeline-item .tl-text { font-size: 0.92em; margin-top: 4px; }

  /* Footer */
  .footer {
    background: var(--beeline-black);
    color: #999;
    text-align: center;
    padding: 30px;
    font-size: 0.85em;
    margin-top: 40px;
  }
  .footer span { color: var(--beeline-yellow); font-weight: 700; }

  /* Responsive */
  @media (max-width: 900px) {
    .charts-grid { grid-template-columns: 1fr; }
    .header h1 { font-size: 1.6em; }
    .kpi-row { grid-template-columns: 1fr 1fr; }
  }
  @media (max-width: 600px) {
    .kpi-row { grid-template-columns: 1fr; }
  }

  /* Print */
  @media print {
    .header { background: #000 !important; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    .section, .kpi-card, .chart-box, .error-card, .rec-card { break-inside: avoid; }
  }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 8px; height: 8px; }
  ::-webkit-scrollbar-track { background: #f0f0f0; }
  ::-webkit-scrollbar-thumb { background: #ccc; border-radius: 4px; }
  ::-webkit-scrollbar-thumb:hover { background: #aaa; }

  .highlight-box {
    background: linear-gradient(135deg, #FFFDE7, #FFF8E1);
    border: 2px solid var(--beeline-yellow);
    border-radius: 12px;
    padding: 20px 24px;
    margin-bottom: 24px;
  }
  .highlight-box h3 { color: #F57F17; margin-bottom: 8px; }

  .funnel-step {
    display: flex; align-items: center; gap: 16px; margin-bottom: 12px;
  }
  .funnel-step .funnel-bar {
    height: 40px;
    border-radius: 8px;
    display: flex; align-items: center; padding-left: 16px;
    color: #fff; font-weight: 700; font-size: 0.9em;
    transition: width 1s ease;
  }
  .funnel-step .funnel-label { min-width: 200px; font-weight: 600; font-size: 0.9em; }

  .stat-inline {
    display: inline-flex; align-items: center; gap: 6px;
    background: #f5f5f5; border-radius: 8px; padding: 4px 12px;
    font-size: 0.88em; font-weight: 600;
  }
</style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <h1>Аналитика <span>повторных обращений</span></h1>
  <div class="subtitle">Навык MNP Port-out · Контакт-центр Билайн</div>
  <div class="meta">
    <div class="badge">📅 Период: 17.02 — 22.02.2026</div>
    <div class="badge">📊 Выборка: 131 обращение</div>
    <div class="badge">🎯 100% являются ПО ТМ</div>
  </div>
</div>

<div class="container">

<!-- KPI CARDS -->
<div class="kpi-row">
  <div class="kpi-card">
    <div class="icon" style="background:#FFF3E0;color:#E65100;">📞</div>
    <div class="value" style="color:#E65100;">131</div>
    <div class="label">Всего повторных обращений</div>
    <div class="trend up">▲ за период 17–22 февраля</div>
  </div>
  <div class="kpi-card">
    <div class="icon" style="background:#FFEBEE;color:#C62828;">⚠️</div>
    <div class="value" style="color:#C62828;">33%</div>
    <div class="label">Доля обращений с ошибкой сотрудника</div>
    <div class="trend up">43 из 131 — ошибка спровоцировала ПО</div>
  </div>
  <div class="kpi-card">
    <div class="icon" style="background:#E3F2FD;color:#1565C0;">🏢</div>
    <div class="value" style="color:#1565C0;">63%</div>
    <div class="label">Влияние сотрудника на ПО</div>
    <div class="trend up">Основной драйвер повторных звонков</div>
  </div>
  <div class="kpi-card">
    <div class="icon" style="background:#E8F5E9;color:#2E7D32;">✅</div>
    <div class="value" style="color:#2E7D32;">74%</div>
    <div class="label">Причина ПО определена верно</div>
    <div class="trend down">26% — нет/частично</div>
  </div>
  <div class="kpi-card">
    <div class="icon" style="background:#F3E5F5;color:#6A1B9A;">🔄</div>
    <div class="value" style="color:#6A1B9A;">38%</div>
    <div class="label">Доля списание АП в тематике</div>
    <div class="trend up">Топ-1 тематика повторных звонков</div>
  </div>
</div>

<!-- KEY INSIGHT -->
<div class="highlight-box">
  <h3>🔑 Ключевой вывод</h3>
  <p style="font-size:1em;line-height:1.7;">
    <strong>Основной драйвер повторных обращений — некорректная / неполная консультация сотрудника</strong> (63% влияния). 
    Наиболее критичные зоны: <strong>неполная информация о расходовании Денежного бонуса</strong> (конвергентная часть и доп. номера оплачиваются с основного баланса), 
    <strong>непроверенный статус смены тарифа</strong> (ошибка при смене), 
    <strong>неозвученная смарт-тарификация</strong> (посуточное vs помесячное списание), 
    а также <strong>системные SMS после сохранения</strong> с противоречащими предложениями, которые приводят к автоподключению другого ТП.
  </p>
</div>

<!-- ТЕМАТИКА ПО + ВЛИЯНИЕ -->
<div class="charts-grid">
  <div class="chart-box">
    <h3>📊 Распределение по тематике повторных обращений</h3>
    <div class="chart-container" style="height:360px;">
      <canvas id="topicChart"></canvas>
    </div>
  </div>
  <div class="chart-box">
    <h3>👤 Кто оказал влияние на повторное обращение</h3>
    <div class="chart-container" style="height:360px;">
      <canvas id="influenceChart"></canvas>
    </div>
  </div>
</div>

<br>

<!-- ОШИБКИ + ПРИЧИНА ОПРЕДЕЛЕНА -->
<div class="charts-grid">
  <div class="chart-box">
    <h3>🔴 Наличие ошибки, спровоцировавшей ПО</h3>
    <div class="chart-container" style="height:300px;">
      <canvas id="errorChart"></canvas>
    </div>
  </div>
  <div class="chart-box">
    <h3>🎯 Корректность определения причины ПО</h3>
    <div class="chart-container" style="height:300px;">
      <canvas id="reasonChart"></canvas>
    </div>
  </div>
</div>

<br>

<!-- ВЛИЯНИЕ ПО ТЕМАТИКЕ И ИСТОЧНИКУ -->
<div class="section">
  <h2><span class="dot"></span>Матрица влияния: Источник × Тематика ПО</h2>
  <div class="table-wrapper">
    <table>
      <thead>
        <tr>
          <th>Источник влияния</th>
          <th>Жалоба клиента</th>
          <th>Списание АП</th>
          <th>Инфо по тарифу</th>
          <th>Жалоба на сотрудника</th>
          <th>Обещали перезвонить</th>
          <th>Не выполнили обещание</th>
          <th>Итого</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Сотрудник</strong></td>
          <td><span class="tag tag-red">28</span></td>
          <td><span class="tag tag-orange">30</span></td>
          <td><span class="tag tag-blue">9</span></td>
          <td><span class="tag tag-purple">7</span></td>
          <td><span class="tag tag-teal">4</span></td>
          <td><span class="tag tag-yellow">3</span></td>
          <td><strong>81</strong></td>
        </tr>
        <tr>
          <td><strong>Клиент</strong></td>
          <td><span class="tag tag-red">8</span></td>
          <td><span class="tag tag-orange">6</span></td>
          <td><span class="tag tag-blue">3</span></td>
          <td><span class="tag tag-purple">2</span></td>
          <td><span class="tag tag-teal">3</span></td>
          <td><span class="tag tag-yellow">0</span></td>
          <td><strong>22</strong></td>
        </tr>
        <tr>
          <td><strong>Компания</strong></td>
          <td><span class="tag tag-red">8</span></td>
          <td><span class="tag tag-orange">4</span></td>
          <td><span class="tag tag-blue">3</span></td>
          <td><span class="tag tag-purple">3</span></td>
          <td><span class="tag tag-teal">1</span></td>
          <td><span class="tag tag-yellow">0</span></td>
          <td><strong>19</strong></td>
        </tr>
        <tr>
          <td><strong>Смежное подразд.</strong></td>
          <td><span class="tag tag-red">4</span></td>
          <td><span class="tag tag-orange">2</span></td>
          <td><span class="tag tag-blue">0</span></td>
          <td><span class="tag tag-purple">0</span></td>
          <td><span class="tag tag-teal">0</span></td>
          <td><span class="tag tag-yellow">0</span></td>
          <td><strong>6</strong></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<!-- TOP ОШИБКИ -->
<div class="section">
  <h2><span class="dot"></span>Топ-10 ошибок, провоцирующих повторные обращения</h2>
  <p style="color:#777;margin-bottom:20px;">Рейтинг составлен по частоте упоминания и влиянию на повторный контакт</p>

  <div class="priority-bar">
    <div class="label">1. Не озвучена информация о расходовании Денежного бонуса</div>
    <div class="bar-bg"><div class="bar-fill" style="width:100%;background:linear-gradient(90deg,#E53935,#FF5252);">12 случаев</div></div>
    <div class="count">9.2%</div>
  </div>
  <div class="priority-bar">
    <div class="label">2. Не проверен статус смены тарифа («Ошибка»)</div>
    <div class="bar-bg"><div class="bar-fill" style="width:50%;background:linear-gradient(90deg,#E53935,#FF5252);">6 случаев</div></div>
    <div class="count">4.6%</div>
  </div>
  <div class="priority-bar">
    <div class="label">3. Не озвучена смарт-тарификация (посуточное списание)</div>
    <div class="bar-bg"><div class="bar-fill" style="width:50%;background:linear-gradient(90deg,#FB8C00,#FFA726);">6 случаев</div></div>
    <div class="count">4.6%</div>
  </div>
  <div class="priority-bar">
    <div class="label">4. Системные SMS после сохранения (автоподключение ВТДС)</div>
    <div class="bar-bg"><div class="bar-fill" style="width:50%;background:linear-gradient(90deg,#FB8C00,#FFA726);">6 случаев</div></div>
    <div class="count">4.6%</div>
  </div>
  <div class="priority-bar">
    <div class="label">5. Не отправлено/не озвучено SMS по доп. офферам и условиям</div>
    <div class="bar-bg"><div class="bar-fill" style="width:42%;background:linear-gradient(90deg,#FFA000,#FFB74D);">5 случаев</div></div>
    <div class="count">3.8%</div>
  </div>
  <div class="priority-bar">
    <div class="label">6. Некорректная информация о доп. услугах (не упомянуты)</div>
    <div class="bar-bg"><div class="bar-fill" style="width:42%;background:linear-gradient(90deg,#FFA000,#FFB74D);">5 случаев</div></div>
    <div class="count">3.8%</div>
  </div>
  <div class="priority-bar">
    <div class="label">7. Не выполнено обещание (перезвон / подключение условий)</div>
    <div class="bar-bg"><div class="bar-fill" style="width:42%;background:linear-gradient(90deg,#1E88E5,#42A5F5);">5 случаев</div></div>
    <div class="count">3.8%</div>
  </div>
  <div class="priority-bar">
    <div class="label">8. Не озвучена/не отправлена комбинация проверки ДБ</div>
    <div class="bar-bg"><div class="bar-fill" style="width:25%;background:linear-gradient(90deg,#1E88E5,#42A5F5);">3 случая</div></div>
    <div class="count">2.3%</div>
  </div>
  <div class="priority-bar">
    <div class="label">9. Некорректно созданная заявка (не тот тип / нет контроля)</div>
    <div class="bar-bg"><div class="bar-fill" style="width:25%;background:linear-gradient(90deg,#8E24AA,#AB47BC);">3 случая</div></div>
    <div class="count">2.3%</div>
  </div>
  <div class="priority-bar">
    <div class="label">10. Некорректная информация о конкуренте / авансовом счёте</div>
    <div class="bar-bg"><div class="bar-fill" style="width:17%;background:linear-gradient(90deg,#8E24AA,#AB47BC);">2 случая</div></div>
    <div class="count">1.5%</div>
  </div>
</div>

<!-- ДЕТАЛЬНЫЙ РАЗБОР ТОП ОШИБОК -->
<div class="section">
  <h2><span class="dot"></span>Детальный разбор ключевых ошибок</h2>

  <div class="error-card">
    <div class="error-title"><span class="num">1</span> Не озвучена информация о расходовании Денежного бонуса</div>
    <div class="error-desc">
      Сотрудник сообщает клиенту: «2 месяца в Билайн всё оплачено» (имея в виду Денежный бонус), 
      но <strong>не уточняет</strong>, что оплата конвергентной части ТП, доп. номеров и услуги «Дели всё» 
      идёт <strong>с основного баланса</strong>, а не с ДБ. Клиент не пополняет основной баланс → уходит в минус → повторный звонок.
    </div>
    <div class="error-impact">
      💡 <strong>Влияние:</strong> Генерирует ~9% всех повторных обращений. Клиенты чувствуют себя обманутыми, т.к. реальное списание не совпадает с ожиданиями.
      <br>🔗 <strong>Связанные темы:</strong> Списание АП + Жалоба клиента. Часто приводит к эскалации и жалобам на сотрудников.
    </div>
  </div>

  <div class="error-card">
    <div class="error-title"><span class="num">2</span> Не проверен статус смены тарифа («Ошибка»)</div>
    <div class="error-desc">
      Сотрудник переводит клиента на новый ТП, но <strong>не проверяет статус операции</strong> в системе. 
      Смена тарифа завершается со статусом «Ошибка», при этом клиенту озвучено, что всё подключено. 
      Клиент видит некорректные списания или отсутствие обещанных условий → повторный звонок.
    </div>
    <div class="error-impact">
      💡 <strong>Влияние:</strong> ~5% повторных обращений. Критическая ошибка — полностью обесценивает диалог сохранения.
      <br>🔗 <strong>Связанные темы:</strong> Списание АП, Жалоба клиента.
    </div>
  </div>

  <div class="error-card">
    <div class="error-title"><span class="num">3</span> Не озвучена смарт-тарификация</div>
    <div class="error-desc">
      Сотрудник озвучивает АП за месяц (например, 350₽), но <strong>не сообщает</strong>, что при посуточном списании 
      сумма за месяц составит 456₽ (15,20₽ × 30 дней). Не объясняет принцип: в какие сутки списывается посуточно, 
      а когда — сразу за месяц. Клиент обнаруживает списание больше ожидаемого → повторный звонок.
    </div>
    <div class="error-impact">
      💡 <strong>Влияние:</strong> ~5% повторных обращений. Системная проблема — не только ошибка сотрудников, но и отсутствие автоматического информирования.
      <br>🔗 <strong>Связанные темы:</strong> Списание АП, Интересует инфо по тарифу.
    </div>
  </div>

  <div class="error-card">
    <div class="error-title"><span class="num">4</span> Системные SMS после сохранения → автоподключение ВТДС</div>
    <div class="error-desc">
      После успешного диалога сохранения клиенту приходит <strong>системное SMS с предложением ТП ВТДС</strong>. 
      Клиент ошибочно нажимает согласие → тариф меняется автоматически, отключаются доп. номера, 
      теряются персональные условия. Сотрудник при этом не менял тариф — причина в системном предложении.
    </div>
    <div class="error-impact">
      💡 <strong>Влияние:</strong> ~5% повторных обращений. Особенно критично — клиент теряет условия, которые только что были согласованы с сотрудником.
      <br>🔗 <strong>Связанные темы:</strong> Жалоба клиента. Формирует ощущение «обмана» — клиент уверен, что сотрудник намеренно изменил условия.
    </div>
  </div>

  <div class="error-card">
    <div class="error-title"><span class="num">5</span> Не отправлено SMS / не озвучена информация по доп. офферам</div>
    <div class="error-desc">
      Сотрудник подключает доп. офферы (скидки, доп. пакеты минут, БИ), но <strong>не отправляет стандартное SMS</strong> 
      о подключении и <strong>не озвучивает</strong>, что это доп. услуги (искать в ЛК → доп. услуги, а не в описании ТП). 
      Клиент не видит обещанных условий в описании тарифа → звонит повторно.
    </div>
    <div class="error-impact">
      💡 <strong>Влияние:</strong> ~4% повторных обращений. Проблема усугубляется, когда клиент находит в ЛК «неполные» условия.
      <br>🔗 <strong>Связанные темы:</strong> Интересует инфо по тарифу, Жалоба клиента.
    </div>
  </div>
</div>

<!-- ТРЕНДЫ -->
<div class="section">
  <h2><span class="dot"></span>Выявленные тренды и закономерности</h2>

  <div style="display:grid;grid-template-columns:1fr 1fr;gap:20px;">
    <div>
      <h3 style="font-size:1.1em;margin-bottom:14px;color:var(--red);">🔴 Негативные тренды</h3>
      <div class="timeline">
        <div class="timeline-item">
          <div class="tl-date">Тренд #1</div>
          <div class="tl-text"><strong>«Эффект Денежного бонуса»</strong> — систематическое неозвучивание того, что конвергентная часть, доп. номера и «Дели всё» оплачиваются с основного баланса. Это топ-1 причина повторных звонков по списанию АП.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Тренд #2</div>
          <div class="tl-text"><strong>«Призрачный тариф»</strong> — статус смены тарифа «Ошибка» не проверяется сотрудниками. Клиент живёт с «сломанным» тарифом, пока не обнаружит некорректные списания.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Тренд #3</div>
          <div class="tl-text"><strong>«SMS-саботаж»</strong> — после сохранения клиенту приходят системные SMS с другими предложениями (ВТДС), что приводит к автоподключению и потере условий. Каждое 20-е повторное обращение связано с этим.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Тренд #4</div>
          <div class="tl-text"><strong>«Неполная консультация»</strong> — сотрудники озвучивают общую сумму АП, но не проговаривают систему списания (посуточное vs помесячное), не предупреждают о доп. услугах и подписках.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Тренд #5</div>
          <div class="tl-text"><strong>«Заявка без контроля»</strong> — сотрудники создают заявки (возврат ТП, гигабитное подключение), но не берут контакт на контроль и не перезванивают клиенту по итогам. Это провоцирует повторные звонки по теме «обещали перезвонить».</div>
        </div>
      </div>
    </div>
    <div>
      <h3 style="font-size:1.1em;margin-bottom:14px;color:var(--green);">🟢 Позитивные тренды / Зоны устойчивости</h3>
      <div class="timeline">
        <div class="timeline-item">
          <div class="tl-date">Фактор #1</div>
          <div class="tl-text"><strong>Клиентские ПО не требуют системных изменений</strong> — ~17% повторных обращений вызваны поведением самого клиента (переспросил, передумал, не понял с первого раза). Это норма для контакт-центра.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Фактор #2</div>
          <div class="tl-text"><strong>74% причин определены верно</strong> — РА в большинстве случаев корректно идентифицирует причину повторного обращения, что позволяет адресно работать над сокращением.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Фактор #3</div>
          <div class="tl-text"><strong>67% обращений БЕЗ ошибки сотрудника</strong> — в большинстве диалогов сотрудники работают корректно, проблемы носят точечный характер и поддаются системному устранению.</div>
        </div>
        <div class="timeline-item">
          <div class="tl-date">Фактор #4</div>
          <div class="tl-text"><strong>Конкретные ошибки идентифицируемы</strong> — все ошибки структурируемы и могут быть устранены через автоматизацию и обновление процедур.</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ФАКТОРНЫЙ АНАЛИЗ -->
<div class="section">
  <h2><span class="dot"></span>Факторный анализ: что влияет на повторные обращения</h2>
  
  <div class="charts-grid">
    <div>
      <h3 style="font-size:1.05em;margin-bottom:14px;color:var(--beeline-gray);">🔗 Модель влияния на ПО</h3>
      
      <div style="background:#FAFAFA;border-radius:12px;padding:20px;margin-bottom:16px;">
        <div style="text-align:center;font-weight:700;font-size:1.1em;margin-bottom:16px;color:var(--beeline-black);">
          Цепочка формирования повторного обращения
        </div>
        <div style="display:flex;align-items:center;justify-content:center;gap:8px;flex-wrap:wrap;font-size:0.88em;">
          <div style="background:#FFEBEE;padding:10px 16px;border-radius:8px;text-align:center;font-weight:600;color:#C62828;">
            Диалог<br>сохранения
          </div>
          <div style="font-size:1.5em;color:#999;">→</div>
          <div style="background:#FFF3E0;padding:10px 16px;border-radius:8px;text-align:center;font-weight:600;color:#E65100;">
            Неполная /<br>некорректная<br>информация
          </div>
          <div style="font-size:1.5em;color:#999;">→</div>
          <div style="background:#E3F2FD;padding:10px 16px;border-radius:8px;text-align:center;font-weight:600;color:#1565C0;">
            Расхождение<br>ожиданий и<br>реальности
          </div>
          <div style="font-size:1.5em;color:#999;">→</div>
          <div style="background:#F3E5F5;padding:10px 16px;border-radius:8px;text-align:center;font-weight:600;color:#6A1B9A;">
            Повторный<br>звонок<br>клиента
          </div>
        </div>
      </div>

      <div style="background:#FAFAFA;border-radius:12px;padding:20px;">
        <div style="font-weight:700;margin-bottom:12px;">Ключевые факторы (в порядке убывания влияния):</div>
        <div style="margin-bottom:10px;">
          <span class="tag tag-red" style="display:inline-block;margin-bottom:4px;">Фактор 1</span>
          <strong>Неполная консультация</strong> — сотрудник не озвучивает критичные условия (ДБ, смарт-тарификация, доп. услуги). <em>Влияет на ~30% всех ПО.</em>
        </div>
        <div style="margin-bottom:10px;">
          <span class="tag tag-orange" style="display:inline-block;margin-bottom:4px;">Фактор 2</span>
          <strong>Технические сбои без контроля</strong> — ошибка смены тарифа, автоподключение по SMS. <em>Влияет на ~12% всех ПО.</em>
        </div>
        <div style="margin-bottom:10px;">
          <span class="tag tag-blue" style="display:inline-block;margin-bottom:4px;">Фактор 3</span>
          <strong>Отсутствие обратной связи по заявкам</strong> — клиент не получает информацию по итогам решения заявки. <em>Влияет на ~8% всех ПО.</em>
        </div>
        <div style="margin-bottom:10px;">
          <span class="tag tag-purple" style="display:inline-block;margin-bottom:4px;">Фактор 4</span>
          <strong>Клиентская неопределённость</strong> — клиент перезванивает «убедиться», уточнить, «подумать». <em>Влияет на ~17% всех ПО.</em>
        </div>
        <div>
          <span class="tag tag-green" style="display:inline-block;margin-bottom:4px;">Фактор 5</span>
          <strong>Смежные подразделения / офисы</strong> — некорректная консультация в офисе, долгое рассмотрение заявок. <em>Влияет на ~5% всех ПО.</em>
        </div>
      </div>
    </div>
    <div>
      <div class="chart-container" style="height:460px;">
        <canvas id="factorChart"></canvas>
      </div>
    </div>
  </div>
</div>

<!-- СВЯЗЬ ТЕМАТИКИ И ОШИБОК -->
<div class="section">
  <h2><span class="dot"></span>Связь тематик повторных обращений с источником ошибки</h2>
  <div class="chart-container" style="height:400px;">
    <canvas id="stackedChart"></canvas>
  </div>
</div>

<!-- ТЕМАТИКА ПО ДНЯМ -->
<div class="section">
  <h2><span class="dot"></span>Динамика повторных обращений по дням</h2>
  <div class="chart-container" style="height:320px;">
    <canvas id="dailyChart"></canvas>
  </div>
</div>

<!-- МЕРОПРИЯТИЯ -->
<div class="section">
  <h2><span class="dot"></span>Мероприятия для сокращения повторных обращений</h2>
  <p style="color:#777;margin-bottom:20px;">Разделены по направлениям: автоматизация, процедуры, обучение, системные изменения</p>

  <h3 style="color:var(--blue);margin-bottom:14px;">🤖 Автоматизация / IVR / Диагностика</h3>
  
  <div class="rec-card">
    <div class="rec-title">🔔 Автоматическая проверка статуса смены тарифа</div>
    <div class="rec-desc">Настроить техническую проверку: если после смены тарифа статус = «Ошибка», автоматически уведомлять сотрудника и клиента, создавать задачу на повторную попытку. <strong>Потенциал сокращения ПО: ~5%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">Автоматизация</span> <span class="tag tag-red">Критично</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">📱 Обязательное SMS при начислении Денежного бонуса</div>
    <div class="rec-desc">При начислении ДБ автоматически отправлять SMS с: 1) комбинацией проверки (*105#), 2) перечнем того, что оплачивается с ДБ, 3) перечнем того, что оплачивается с основного баланса (конвергенция, доп. номера, «Дели всё»). <strong>Потенциал: ~9%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">Автоматизация</span> <span class="tag tag-red">Критично</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">📊 SMS со спецификой смарт-тарификации при смене ТП</div>
    <div class="rec-desc">При смене тарифа автоматически отправлять SMS с логикой смарт-тарификации: сумма АП за месяц при разовой оплате vs при посуточной (например: «АП 350₽/мес или 15,20₽/сут (456₽ за месяц)»). <strong>Потенциал: ~5%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">Автоматизация</span> <span class="tag tag-orange">Важно</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">🚫 Блокировка системных SMS после успешного сохранения</div>
    <div class="rec-desc">Не отправлять системные SMS с предложениями ТП ВТДС после того, как клиент уже сохранён сотрудником. Настроить фильтр: если есть факт сохранения → стоп-лист на SMS с другими предложениями. <strong>Потенциал: ~5%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">Автоматизация</span> <span class="tag tag-red">Критично</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">💬 IVR-информирование при уходе в минус</div>
    <div class="rec-desc">Если у клиента отрицательный баланс после списания АП / ДП, в IVR сразу озвучивать причину: «Уважаемый клиент, баланс отрицательный из-за списания ежемесячной АП в размере ХХХ₽». <strong>Потенциал: ~4%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">IVR</span> <span class="tag tag-orange">Важно</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">📩 SMS при смене ТП с полным описанием условий</div>
    <div class="rec-desc">При смене тарифа отправлять полное SMS: базовые параметры ТП + все подключённые доп. офферы (скидка, доп. пакет минут, БИ) + комбинации проверки + ссылка на ЛК. <strong>Потенциал: ~4%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">Автоматизация</span> <span class="tag tag-orange">Важно</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">💳 Корректировка SMS о пополнении баланса</div>
    <div class="rec-desc">Если у клиента подключена скидка на АП, не отправлять SMS с суммой полной АП (без учёта скидки). Клиенты пугаются суммы и звонят повторно. <strong>Потенциал: ~2%</strong></div>
    <div class="rec-type"><span class="tag tag-blue">Автоматизация</span></div>
  </div>

  <h3 style="color:var(--green);margin-top:24px;margin-bottom:14px;">📋 Процедуры / Обучение РА</h3>

  <div class="rec-card">
    <div class="rec-title">📖 Дополнить процедуру по Денежному бонусу</div>
    <div class="rec-desc">Обязательно проговаривать клиенту: «Денежный бонус покрывает АП по тарифу, но <strong>не покрывает</strong> оплату конвергентной части, доп. номеров и услуги «Дели всё» — эти суммы списываются с основного баланса». Добавить в СФ по ДБ обязательное поле вербализации. <strong>Потенциал: ~9%</strong></div>
    <div class="rec-type"><span class="tag tag-green">Процедура</span> <span class="tag tag-red">Критично</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">📝 Обязательная вербализация смарт-тарификации</div>
    <div class="rec-desc">В СФ по смарт-тарификации добавить обязательный пункт: сотрудник должен не только назвать сумму АП за месяц, но и озвучить для сравнения сумму при посуточном списании. Добавить в шаблон SMS. <strong>Потенциал: ~5%</strong></div>
    <div class="rec-type"><span class="tag tag-green">Процедура</span> <span class="tag tag-orange">Важно</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">✅ Обязательная проверка статуса операций</div>
    <div class="rec-desc">Ввести обязательный чек-лист в конце диалога: проверить статус смены ТП → проверить подключение всех офферов → проверить статус заявок. При статусе «Ошибка» — информировать клиента и создавать задачу. <strong>Потенциал: ~5%</strong></div>
    <div class="rec-type"><span class="tag tag-green">Процедура</span> <span class="tag tag-red">Критично</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">📞 Контроль заявок и обратная связь клиенту</div>
    <div class="rec-desc">При составлении заявки «Возврат на архивный ТП» и других — брать контакт на контроль. По итогам решения задания обязательно перезванивать клиенту. Это исключит ПО по теме «обещали перезвонить». <strong>Потенциал: ~8%</strong></div>
    <div class="rec-type"><span class="tag tag-green">Процедура</span> <span class="tag tag-orange">Важно</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">🎯 Информировать о доп. услугах и подписках</div>
    <div class="rec-desc">Сотрудник обязан озвучивать: доп. услуги/подписки оплачиваются отдельно от АП. При подключении офферов — отправлять SMS по каждому доп. офферу и указывать, что они отображаются в ЛК в разделе «Доп. услуги». <strong>Потенциал: ~4%</strong></div>
    <div class="rec-type"><span class="tag tag-green">Процедура</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">🚫 Не давать подробных инструкций по поиску сотрудника</div>
    <div class="rec-desc">Запретить сотрудникам сообщать клиентам, как найти конкретного сотрудника (ФИО видно при обращении и т.п.). Это провоцирует повторные звонки. <strong>Потенциал: ~2%</strong></div>
    <div class="rec-type"><span class="tag tag-green">Процедура</span></div>
  </div>

  <h3 style="color:var(--purple);margin-top:24px;margin-bottom:14px;">⚙️ Системные изменения</h3>

  <div class="rec-card">
    <div class="rec-title">🔒 Отказ от предложения ТП ВТДС после сохранения</div>
    <div class="rec-desc">Настроить системный отказ: если клиенту уже подключены условия сохранения сотрудником, отменить отправку SMS с предложением ВТДС и заблокировать автоподключение. <strong>Потенциал: ~5%</strong></div>
    <div class="rec-type"><span class="tag tag-purple">Система</span> <span class="tag tag-red">Критично</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">📋 Поле «Возвращаемый ТП» в кейсе</div>
    <div class="rec-desc">Добавить обязательное поле с названием возвращаемого ТП в кейс «Возврат на архивный ТП». Это исключит ошибки возврата не того тарифа. <strong>Потенциал: ~2%</strong></div>
    <div class="rec-type"><span class="tag tag-purple">Система</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">🔢 Калькулятор доступности гигабитного подключения</div>
    <div class="rec-desc">Интегрировать калькулятор проверки доступности гигабитного подключения на архивных ТП в рабочий интерфейс сотрудника, чтобы исключить создание невыполнимых заявок. <strong>Потенциал: ~2%</strong></div>
    <div class="rec-type"><span class="tag tag-purple">Система</span></div>
  </div>

  <div class="rec-card">
    <div class="rec-title">👶 Запрет звонков на детские номера</div>
    <div class="rec-desc">Подключать услуги-запреты звонков с предложениями сохранения, если определяется, что пользователь — ребёнок (номер записан на взрослого). <strong>Потенциал: ~1%</strong></div>
    <div class="rec-type"><span class="tag tag-purple">Система</span></div>
  </div>
</div>

<!-- СВОДНАЯ ТАБЛИЦА МЕРОПРИЯТИЙ -->
<div class="section">
  <h2><span class="dot"></span>Сводная таблица мероприятий с приоритетом</h2>
  <div class="table-wrapper">
    <table>
      <thead>
        <tr>
          <th>№</th>
          <th>Мероприятие</th>
          <th>Тип</th>
          <th>Приоритет</th>
          <th>Ожидаемый эффект</th>
          <th>Связанная ошибка</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>1</td>
          <td>Обязательное SMS при начислении ДБ (комбинация, расходование)</td>
          <td><span class="tag tag-blue">Автоматизация</span></td>
          <td><span class="tag tag-red">🔴 Критично</span></td>
          <td>~9% сокращения ПО</td>
          <td>Не озвучено расходование ДБ</td>
        </tr>
        <tr>
          <td>2</td>
          <td>Дополнить процедуру по ДБ: вербализация расходования</td>
          <td><span class="tag tag-green">Процедура</span></td>
          <td><span class="tag tag-red">🔴 Критично</span></td>
          <td>~9% сокращения ПО</td>
          <td>Не озвучено расходование ДБ</td>
        </tr>
        <tr>
          <td>3</td>
          <td>Автоматическая проверка статуса смены тарифа</td>
          <td><span class="tag tag-blue">Автоматизация</span></td>
          <td><span class="tag tag-red">🔴 Критично</span></td>
          <td>~5% сокращения ПО</td>
          <td>Статус смены тарифа «Ошибка»</td>
        </tr>
        <tr>
          <td>4</td>
          <td>Блокировка SMS с предложениями после сохранения</td>
          <td><span class="tag tag-purple">Система</span></td>
          <td><span class="tag tag-red">🔴 Критично</span></td>
          <td>~5% сокращения ПО</td>
          <td>Автоподключение ВТДС по SMS</td>
        </tr>
        <tr>
          <td>5</td>
          <td>SMS со смарт-тарификацией при смене ТП</td>
          <td><span class="tag tag-blue">Автоматизация</span></td>
          <td><span class="tag tag-orange">🟠 Важно</span></td>
          <td>~5% сокращения ПО</td>
          <td>Не озвучена смарт-тарификация</td>
        </tr>
        <tr>
          <td>6</td>
          <td>Обязательная вербализация смарт-тарификации</td>
          <td><span class="tag tag-green">Процедура</span></td>
          <td><span class="tag tag-orange">🟠 Важно</span></td>
          <td>~5% сокращения ПО</td>
          <td>Не озвучена смарт-тарификация</td>
        </tr>
        <tr>
          <td>7</td>
          <td>Контроль заявок и обратный звонок клиенту</td>
          <td><span class="tag tag-green">Процедура</span></td>
          <td><span class="tag tag-orange">🟠 Важно</span></td>
          <td>~8% сокращения ПО</td>
          <td>Заявки без контроля, «обещали перезвонить»</td>
        </tr>
        <tr>
          <td>8</td>
          <td>IVR-информирование при уходе в минус</td>
          <td><span class="tag tag-blue">IVR</span></td>
          <td><span class="tag tag-orange">🟠 Важно</span></td>
          <td>~4% сокращения ПО</td>
          <td>Списание АП → минус</td>
        </tr>
        <tr>
          <td>9</td>
          <td>SMS с полным описанием условий при смене ТП</td>
          <td><span class="tag tag-blue">Автоматизация</span></td>
          <td><span class="tag tag-orange">🟠 Важно</span></td>
          <td>~4% сокращения ПО</td>
          <td>Не отправлено SMS по офферам</td>
        </tr>
        <tr>
          <td>10</td>
          <td>Информирование о доп. услугах и подписках</td>
          <td><span class="tag tag-green">Процедура</span></td>
          <td><span class="tag tag-yellow">🟡 Средне</span></td>
          <td>~4% сокращения ПО</td>
          <td>Не озвучены доп. услуги</td>
        </tr>
        <tr>
          <td>11</td>
          <td>Корректировка SMS о пополнении (с учётом скидки)</td>
          <td><span class="tag tag-blue">Автоматизация</span></td>
          <td><span class="tag tag-yellow">🟡 Средне</span></td>
          <td>~2% сокращения ПО</td>
          <td>SMS без учёта скидки на АП</td>
        </tr>
        <tr>
          <td>12</td>
          <td>Поле «Возвращаемый ТП» в кейсе</td>
          <td><span class="tag tag-purple">Система</span></td>
          <td><span class="tag tag-yellow">🟡 Средне</span></td>
          <td>~2% сокращения ПО</td>
          <td>Ошибка возврата не того ТП</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<!-- ВЫВОДЫ -->
<div class="section" style="border-left:4px solid var(--beeline-yellow);">
  <h2><span class="dot"></span>Выводы</h2>
  
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;">
    <div>
      <h3 style="margin-bottom:12px;">📌 О ситуации</h3>
      <ol style="padding-left:20px;color:#444;line-height:1.8;">
        <li><strong>Все 131 обращение являются повторными по ТМ</strong> — навык MNP Port-out генерирует стабильный поток ПО.</li>
        <li><strong>Сотрудник — основной драйвер ПО (63%)</strong>, при этом в 33% случаев сотрудник допускает конкретную ошибку, провоцирующую повторный звонок.</li>
        <li><strong>Две тематико-ошибочные связки</strong> формируют ядро проблемы: «Списание АП + неозвученная информация о ДБ» и «Жалоба клиента + непроверенный статус смены тарифа».</li>
        <li><strong>Системная проблема автоподключения ВТДС по SMS</strong> после сохранения — это не ошибка сотрудника, но она создаёт 5% всех ПО и формирует ощущение «обмана» у клиента.</li>
        <li><strong>74% причин ПО определены верно</strong>, но 26% — нет/частично, что говорит о необходимости улучшения диагностики.</li>
      </ol>
    </div>
    <div>
      <h3 style="margin-bottom:12px;">📌 О решениях</h3>
      <ol style="padding-left:20px;color:#444;line-height:1.8;">
        <li><strong>Критичные мероприятия (4 шт.)</strong> могут потенциально сократить ПО на <strong>~28%</strong>: автоматическое SMS по ДБ, проверка статуса смены тарифа, блокировка SMS после сохранения, обязательная вербализация расходования ДБ.</li>
        <li><strong>Важные мероприятия (4 шт.)</strong> — ещё <strong>~22%</strong>: смарт-тарификация в SMS и вербально, контроль заявок с обратным звонком, IVR-информирование, полное SMS при смене ТП.</li>
        <li><strong>Суммарный потенциал сокращения ПО — до 50%</strong> при полной реализации мероприятий.</li>
        <li><strong>Основной рычаг — автоматизация</strong>: большинство ошибок можно исключить системно (обязательные SMS, проверки статусов, блокировки), снизив зависимость от дисциплины сотрудников.</li>
        <li><strong>Процедурные изменения</strong> должны дополнять автоматизацию, а не заменять её — сотрудники будут соблюдать процедуры лучше, если система напоминает и контролирует.</li>
      </ol>
    </div>
  </div>

  <div style="margin-top:24px;background:linear-gradient(135deg,#FFFDE7,#FFF8E1);border-radius:12px;padding:20px;border:1px solid #FFE082;">
    <div style="font-weight:700;font-size:1.1em;margin-bottom:8px;color:#F57F17;">🎯 Главная рекомендация</div>
    <p style="color:#444;line-height:1.7;">
      Сфокусировать усилия на <strong>3-х критичных изменениях</strong> с максимальным эффектом: 
      <strong>1)</strong> Автоматическое SMS при начислении ДБ с полным описанием расходования + обновление процедуры вербализации; 
      <strong>2)</strong> Техническая проверка статуса смены тарифа с уведомлением при ошибке; 
      <strong>3)</strong> Блокировка системных SMS с предложениями после факта сохранения. 
      Эти три изменения затронут <strong>~19% всех повторных обращений</strong> и могут быть реализованы в краткосрочной перспективе.
    </p>
  </div>
</div>

</div>

<!-- FOOTER -->
<div class="footer">
  <p>Подготовлено: Отдел аналитики повторных обращений · <span>Билайн</span></p>
  <p>Период анализа: 17.02.2026 — 22.02.2026 · Навык: MNP Port-out · Выборка: 131 обращение</p>
</div>

<script>
// ========== CHART: Тематика ПО ==========
const topicCtx = document.getElementById('topicChart').getContext('2d');
new Chart(topicCtx, {
  type: 'bar',
  data: {
    labels: ['Жалоба клиента\n(обман/некорректно/\nвернуть ТП)', 'Списание АП', 'Инфо по тарифу', 'Жалоба на сотрудника', 'Обещали перезвонить', 'Не выполнили обещание'],
    datasets: [{
      label: 'Количество обращений',
      data: [57, 60, 13, 10, 7, 4],
      backgroundColor: ['#E53935','#FB8C00','#1E88E5','#8E24AA','#00897B','#F9A825'],
      borderRadius: 8,
      borderSkipped: false,
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    indexAxis: 'y',
    plugins: { legend: { display: false } },
    scales: {
      x: { grid: { display: false }, ticks: { font: { weight: 'bold' } } },
      y: { grid: { display: false }, ticks: { font: { size: 11 } } }
    }
  }
});

// ========== CHART: Влияние ==========
const influenceCtx = document.getElementById('influenceChart').getContext('2d');
new Chart(influenceCtx, {
  type: 'doughnut',
  data: {
    labels: ['Сотрудник (63%)', 'Клиент (17%)', 'Компания (14%)', 'Смежное подразд. (5%)'],
    datasets: [{
      data: [81, 22, 19, 6],
      backgroundColor: ['#E53935','#1E88E5','#FB8C00','#8E24AA'],
      borderWidth: 3,
      borderColor: '#fff',
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    cutout: '55%',
    plugins: {
      legend: { position: 'bottom', labels: { padding: 16, font: { size: 12 } } }
    }
  }
});

// ========== CHART: Ошибка Да/Нет ==========
const errorCtx = document.getElementById('errorChart').getContext('2d');
new Chart(errorCtx, {
  type: 'doughnut',
  data: {
    labels: ['Ошибка допущена (33%)', 'Ошибки нет (67%)'],
    datasets: [{
      data: [43, 88],
      backgroundColor: ['#E53935','#43A047'],
      borderWidth: 3,
      borderColor: '#fff',
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    cutout: '60%',
    plugins: {
      legend: { position: 'bottom', labels: { padding: 16, font: { size: 12 } } }
    }
  }
});

// ========== CHART: Причина определена ==========
const reasonCtx = document.getElementById('reasonChart').getContext('2d');
new Chart(reasonCtx, {
  type: 'doughnut',
  data: {
    labels: ['Да (74%)', 'Нет (21%)', 'Частично (5%)'],
    datasets: [{
      data: [97, 27, 7],
      backgroundColor: ['#43A047','#E53935','#FB8C00'],
      borderWidth: 3,
      borderColor: '#fff',
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    cutout: '60%',
    plugins: {
      legend: { position: 'bottom', labels: { padding: 16, font: { size: 12 } } }
    }
  }
});

// ========== CHART: Факторы ==========
const factorCtx = document.getElementById('factorChart').getContext('2d');
new Chart(factorCtx, {
  type: 'radar',
  data: {
    labels: ['Неполная консультация', 'Технические сбои', 'Отсутствие обратной связи', 'Клиентская неопределённость', 'Смежные подразделения'],
    datasets: [{
      label: 'Влияние на ПО (%)',
      data: [30, 12, 8, 17, 5],
      backgroundColor: 'rgba(255,214,0,0.2)',
      borderColor: '#FFD600',
      borderWidth: 3,
      pointBackgroundColor: '#FFD600',
      pointBorderColor: '#1A1A1A',
      pointBorderWidth: 2,
      pointRadius: 6,
    }]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    scales: {
      r: {
        beginAtZero: true,
        max: 35,
        ticks: { font: { size: 11 }, stepSize: 5 },
        pointLabels: { font: { size: 11, weight: 'bold' } }
      }
    },
    plugins: { legend: { display: false } }
  }
});

// ========== CHART: Stacked ==========
const stackedCtx = document.getElementById('stackedChart').getContext('2d');
new Chart(stackedCtx, {
  type: 'bar',
  data: {
    labels: ['Жалоба клиента', 'Списание АП', 'Инфо по тарифу', 'Жалоба на сотрудника', 'Обещали перезвонить', 'Не выполнили обещание'],
    datasets: [
      {
        label: 'Сотрудник',
        data: [28, 30, 9, 7, 4, 3],
        backgroundColor: '#E53935',
      },
      {
        label: 'Клиент',
        data: [8, 6, 3, 2, 3, 0],
        backgroundColor: '#1E88E5',
      },
      {
        label: 'Компания',
        data: [8, 4, 3, 3, 1, 0],
        backgroundColor: '#FB8C00',
      },
      {
        label: 'Смежное подразд.',
        data: [4, 2, 0, 0, 0, 0],
        backgroundColor: '#8E24AA',
      },
    ]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    plugins: {
      legend: { position: 'top', labels: { padding: 12, font: { size: 11 } } }
    },
    scales: {
      x: { stacked: true, grid: { display: false }, ticks: { font: { size: 10 } } },
      y: { stacked: true, grid: { color: '#f0f0f0' } }
    }
  }
});

// ========== CHART: Динамика по дням ==========
const dailyCtx = document.getElementById('dailyChart').getContext('2d');
new Chart(dailyCtx, {
  type: 'line',
  data: {
    labels: ['17.02', '18.02', '19.02', '20.02', '21.02', '22.02'],
    datasets: [
      {
        label: 'Всего ПО',
        data: [13, 27, 22, 26, 21, 19],
        borderColor: '#1A1A1A',
        backgroundColor: 'rgba(26,26,26,0.1)',
        fill: true,
        tension: 0.4,
        pointRadius: 6,
        pointBackgroundColor: '#FFD600',
        pointBorderColor: '#1A1A1A',
        pointBorderWidth: 2,
        borderWidth: 3,
      },
      {
        label: 'С ошибкой сотрудника',
        data: [3, 9, 7, 8, 5, 5],
        borderColor: '#E53935',
        backgroundColor: 'rgba(229,57,53,0.1)',
        fill: true,
        tension: 0.4,
        pointRadius: 5,
        pointBackgroundColor: '#E53935',
        borderWidth: 2,
      },
      {
        label: 'Без ошибки',
        data: [10, 18, 15, 18, 16, 14],
        borderColor: '#43A047',
        backgroundColor: 'rgba(67,160,71,0.05)',
        fill: true,
        tension: 0.4,
        pointRadius: 5,
        pointBackgroundColor: '#43A047',
        borderWidth: 2,
      }
    ]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    plugins: {
      legend: { position: 'top', labels: { padding: 12, font: { size: 11 } } }
    },
    scales: {
      x: { grid: { display: false } },
      y: { grid: { color: '#f0f0f0' }, beginAtZero: true }
    }
  }
});
</script>

</body>
</html>
