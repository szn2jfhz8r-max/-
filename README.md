[deepseek_html_20261218_c9a3a3 (2).html](https://github.com/user-attachments/files/36557584/deepseek_html_20261218_c9a3a3.2.html)
<!DOCTYPE html>
<html lang="ru" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Трекер здоровья 🌿</title>
<style>
  /* ============================================================
     ТЕМЫ
     Светлая — бежево-молочная
     Тёмная — полностью чёрная (OLED)
     ============================================================ */
  :root,
  html[data-theme="light"] {
    --bg: #f5efe6;
    --bg-gradient: linear-gradient(135deg, #faf6ef 0%, #f0e9dc 50%, #e8dfd0 100%);
    --card-bg: #fffdf9;
    --card-border: #e6dccb;
    --text-main: #3d3428;
    --text-muted: #8a7b66;
    --input-bg: #fbf7f0;
    --input-border: #e0d5c1;
    --record-bg: #f9f4ea;
    --stat-bg: #f7f1e6;
    --accent: #c9a67c;
    --accent-2: #a88561;
    --accent-text: #ffffff;
    --shadow: 0 8px 32px rgba(180, 150, 110, 0.15);
    --danger: #c77b5c;
    --danger-bg: rgba(199, 123, 92, 0.12);
    --danger-border: rgba(199, 123, 92, 0.35);
    --water: #7fb5c9;
    --water-bg: rgba(127, 181, 201, 0.12);
    --food: #d4a574;
    --food-bg: rgba(212, 165, 116, 0.12);
    --stress: #c48b9f;
    --stress-bg: rgba(196, 139, 159, 0.12);
    --sleep: #a88561;
    --sleep-bg: rgba(168, 133, 97, 0.12);
  }

  html[data-theme="dark"] {
    --bg: #000000;
    --bg-gradient: #000000;
    --card-bg: #0a0a0a;
    --card-border: #1f1f1f;
    --text-main: #e6e6e6;
    --text-muted: #7a7a7a;
    --input-bg: #111111;
    --input-border: #2a2a2a;
    --record-bg: #0f0f0f;
    --stat-bg: #0d0d0d;
    --accent: #d4b48c;
    --accent-2: #b89364;
    --accent-text: #000000;
    --shadow: 0 8px 32px rgba(0, 0, 0, 0.9);
    --danger: #e07a5f;
    --danger-bg: rgba(224, 122, 95, 0.12);
    --danger-border: rgba(224, 122, 95, 0.35);
    --water: #6ba3b8;
    --water-bg: rgba(107, 163, 184, 0.12);
    --food: #b89364;
    --food-bg: rgba(184, 147, 100, 0.12);
    --stress: #b07a8f;
    --stress-bg: rgba(176, 122, 143, 0.12);
    --sleep: #d4b48c;
    --sleep-bg: rgba(212, 180, 140, 0.12);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: var(--bg-gradient);
    min-height: 100vh;
    color: var(--text-main);
    padding: 20px;
    transition: background 0.4s ease, color 0.4s ease;
  }

  .container { max-width: 900px; margin: 0 auto; }

  /* ===== ШАПКА ===== */
  header {
    text-align: center;
    margin-bottom: 20px;
    padding: 20px 0 10px;
    position: relative;
  }

  header h1 {
    font-size: 2.3rem;
    color: var(--accent-2);
    margin-bottom: 8px;
    letter-spacing: 0.5px;
  }

  header p { color: var(--text-muted); font-size: 0.95rem; }

  .theme-toggle {
    position: absolute;
    top: 10px;
    right: 0;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    color: var(--text-main);
    font-size: 1.3rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.3s, background 0.3s;
    box-shadow: var(--shadow);
  }

  .theme-toggle:hover { transform: rotate(20deg) scale(1.1); }

  /* ===== КАРТОЧКИ ===== */
  .card {
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 16px;
    padding: 24px;
    margin-bottom: 20px;
    box-shadow: var(--shadow);
    transition: background 0.4s, border-color 0.4s;
  }

  .card h2 {
    font-size: 1.2rem;
    margin-bottom: 18px;
    color: var(--accent-2);
    display: flex;
    align-items: center;
    gap: 8px;
  }

  /* ===== ФОРМЫ ===== */
  .form-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 15px;
    margin-bottom: 18px;
  }

  .field label {
    display: block;
    font-size: 0.85rem;
    color: var(--text-muted);
    margin-bottom: 6px;
    font-weight: 500;
  }

  .field input, .field select {
    width: 100%;
    padding: 11px 14px;
    background: var(--input-bg);
    border: 1px solid var(--input-border);
    border-radius: 10px;
    color: var(--text-main);
    font-size: 1rem;
    transition: border-color 0.2s, background 0.3s;
    font-family: inherit;
  }

  .field input:focus, .field select:focus {
    outline: none;
    border-color: var(--accent);
  }

  .field input::placeholder { color: var(--text-muted); opacity: 0.7; }

  html[data-theme="light"] .field input[type="date"]::-webkit-calendar-picker-indicator,
  html[data-theme="light"] .field input[type="time"]::-webkit-calendar-picker-indicator {
    filter: none;
    cursor: pointer;
  }
  html[data-theme="dark"] .field input[type="date"]::-webkit-calendar-picker-indicator,
  html[data-theme="dark"] .field input[type="time"]::-webkit-calendar-picker-indicator {
    filter: invert(1);
    cursor: pointer;
  }

  .btn {
    background: var(--accent-2);
    border: none;
    padding: 12px 28px;
    border-radius: 10px;
    color: var(--accent-text);
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.15s, box-shadow 0.15s, background 0.2s;
    width: 100%;
    font-family: inherit;
  }

  html[data-theme="light"] .btn { color: #fff; }

  .btn:hover {
    background: var(--accent);
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(168, 133, 97, 0.35);
  }

  .btn:active { transform: translateY(0); }

  .btn-small { width: auto; padding: 10px 18px; font-size: 0.9rem; }

  .btn-ghost {
    background: transparent;
    border: 1px solid var(--input-border);
    color: var(--text-main);
    padding: 9px 16px;
    border-radius: 10px;
    cursor: pointer;
    font-size: 0.85rem;
    transition: background 0.2s, border-color 0.2s;
    font-family: inherit;
  }

  .btn-ghost:hover {
    background: var(--stat-bg);
    border-color: var(--accent);
  }

  .btn-danger {
    background: transparent;
    border: 1px solid var(--danger-border);
    color: var(--danger);
    padding: 9px 16px;
    border-radius: 10px;
    cursor: pointer;
    font-size: 0.85rem;
    transition: background 0.2s;
    font-family: inherit;
  }

  .btn-danger:hover { background: var(--danger-bg); }

  /* ===== АВТОРИЗАЦИЯ ===== */
  .auth-screen { max-width: 440px; margin: 40px auto 0; }

  .auth-screen h1 {
    text-align: center;
    font-size: 2.2rem;
    color: var(--accent-2);
    margin-bottom: 8px;
  }

  .auth-screen .subtitle {
    text-align: center;
    color: var(--text-muted);
    margin-bottom: 28px;
    font-size: 0.95rem;
  }

  .auth-tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 22px;
    background: var(--input-bg);
    padding: 6px;
    border-radius: 12px;
    border: 1px solid var(--card-border);
  }

  .auth-tab {
    flex: 1;
    padding: 10px;
    border: none;
    background: transparent;
    color: var(--text-muted);
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.95rem;
    transition: all 0.2s;
    font-family: inherit;
  }

  .auth-tab.active { background: var(--accent-2); color: #fff; }
  html[data-theme="dark"] .auth-tab.active { color: #000; }

  .auth-form { display: none; }
  .auth-form.active { display: block; }
  .auth-form .field { margin-bottom: 16px; }

  .auth-error {
    color: var(--danger);
    font-size: 0.85rem;
    margin-bottom: 14px;
    min-height: 20px;
    padding: 0 4px;
  }

  .auth-hint {
    font-size: 0.8rem;
    color: var(--text-muted);
    margin-top: 12px;
    text-align: center;
  }

  /* ===== ПРОФИЛЬ ===== */
  .user-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 18px;
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 14px;
    margin-bottom: 20px;
    box-shadow: var(--shadow);
    gap: 12px;
    flex-wrap: wrap;
  }

  .user-info {
    display: flex;
    align-items: center;
    gap: 12px;
    flex: 1;
    min-width: 150px;
  }

  .avatar {
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: var(--accent-2);
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 1.1rem;
    flex-shrink: 0;
  }

  html[data-theme="dark"] .avatar { color: #000; }

  .user-info .name { font-weight: 600; font-size: 1rem; }
  .user-info .sub { font-size: 0.8rem; color: var(--text-muted); }

  /* ===== ВКЛАДКИ ТРЕКЕРОВ ===== */
  .tracker-tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 20px;
    background: var(--card-bg);
    padding: 6px;
    border-radius: 14px;
    border: 1px solid var(--card-border);
    box-shadow: var(--shadow);
    overflow-x: auto;
  }

  .tracker-tab {
    flex: 1;
    min-width: 100px;
    padding: 12px 10px;
    border: none;
    background: transparent;
    color: var(--text-muted);
    border-radius: 10px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.9rem;
    transition: all 0.2s;
    font-family: inherit;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
  }

  .tracker-tab .icon { font-size: 1.3rem; }

  .tracker-tab:hover { background: var(--stat-bg); }

  .tracker-tab.active {
    background: var(--accent-2);
    color: #fff;
  }

  html[data-theme="dark"] .tracker-tab.active { color: #000; }

  .tracker-panel { display: none; }
  .tracker-panel.active { display: block; }

  /* ===== СТАТИСТИКА ===== */
  .stats-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 15px;
  }

  .stat {
    background: var(--stat-bg);
    border-radius: 12px;
    padding: 16px;
    text-align: center;
    border-left: 3px solid var(--accent-2);
    transition: background 0.4s;
  }

  .stat.water { border-left-color: var(--water); }
  .stat.food { border-left-color: var(--food); }
  .stat.stress { border-left-color: var(--stress); }
  .stat.sleep { border-left-color: var(--sleep); }

  .stat .value { font-size: 1.8rem; font-weight: 700; color: var(--text-main); }
  .stat .value small { font-size: 0.9rem; color: var(--text-muted); }
  .stat .label {
    font-size: 0.8rem;
    color: var(--text-muted);
    margin-top: 4px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  /* ===== ГРАФИК ===== */
  .chart {
    display: flex;
    align-items: flex-end;
    gap: 8px;
    height: 180px;
    padding-top: 10px;
  }

  .bar-wrap {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    height: 100%;
    justify-content: flex-end;
  }

  .bar {
    width: 100%;
    max-width: 50px;
    background: linear-gradient(180deg, var(--accent), var(--accent-2));
    border-radius: 6px 6px 0 0;
    min-height: 4px;
    position: relative;
    transition: height 0.5s ease;
  }

  .bar.water { background: linear-gradient(180deg, var(--water), #5a8fa3); }
  .bar.food { background: linear-gradient(180deg, var(--food), #a87d4f); }
  .bar.stress { background: linear-gradient(180deg, var(--stress), #9d6a7e); }

  .bar:hover { filter: brightness(1.15); }

  .bar .bar-value {
    position: absolute;
    top: -22px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 0.75rem;
    color: var(--accent-2);
    font-weight: 600;
    white-space: nowrap;
  }

  .bar-label { font-size: 0.7rem; color: var(--text-muted); margin-top: 6px; }

  /* ===== ЗАПИСИ ===== */
  .records { max-height: 350px; overflow-y: auto; }

  .records::-webkit-scrollbar { width: 6px; }
  .records::-webkit-scrollbar-thumb {
    background: var(--input-border);
    border-radius: 3px;
  }

  .record {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    background: var(--record-bg);
    border-radius: 10px;
    margin-bottom: 10px;
    border-left: 3px solid var(--accent-2);
    gap: 10px;
    transition: background 0.4s;
  }

  .record.water { border-left-color: var(--water); }
  .record.food { border-left-color: var(--food); }
  .record.stress { border-left-color: var(--stress); }
  .record.sleep { border-left-color: var(--sleep); }

  .record-info { display: flex; flex-direction: column; gap: 4px; flex: 1; }
  .record-date { font-weight: 600; font-size: 0.95rem; }
  .record-details { font-size: 0.8rem; color: var(--text-muted); }

  .record-value {
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--accent-2);
    white-space: nowrap;
  }

  .record.water .record-value { color: var(--water); }
  .record.food .record-value { color: var(--food); }
  .record.stress .record-value { color: var(--stress); }

  .delete-btn {
    background: var(--danger-bg);
    border: 1px solid var(--danger-border);
    color: var(--danger);
    width: 32px;
    height: 32px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.2s;
    font-family: inherit;
  }

  .delete-btn:hover { background: var(--danger-border); }

  .empty {
    text-align: center;
    color: var(--text-muted);
    padding: 30px;
    font-size: 0.95rem;
  }

  /* ===== УВЕДОМЛЕНИЕ ===== */
  .toast {
    position: fixed;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%) translateY(100px);
    background: var(--accent-2);
    color: #fff;
    padding: 12px 24px;
    border-radius: 10px;
    font-weight: 600;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
    transition: transform 0.3s ease;
    z-index: 1000;
  }

  html[data-theme="dark"] .toast { color: #000; }
  .toast.show { transform: translateX(-50%) translateY(0); }

  .tools-row {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-top: 15px;
  }

  .hidden { display: none !important; }

  /* ===== ВОДА: БЫСТРЫЕ КНОПКИ ===== */
  .water-quick {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-top: 10px;
  }

  .water-btn {
    flex: 1;
    min-width: 80px;
    padding: 14px 10px;
    background: var(--water-bg);
    border: 1px solid var(--water);
    color: var(--water);
    border-radius: 10px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.9rem;
    transition: all 0.2s;
    font-family: inherit;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
  }

  .water-btn:hover {
    background: var(--water);
    color: #fff;
  }

  .water-btn .big { font-size: 1.1rem; }
  .water-btn .small { font-size: 0.7rem; opacity: 0.8; }

  /* ===== ПРОГРЕСС ВОДЫ ЗА СЕГОДНЯ ===== */
  .water-progress {
    margin-top: 16px;
    padding: 16px;
    background: var(--water-bg);
    border-radius: 12px;
    border: 1px solid var(--water);
  }

  .water-progress .top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
    font-size: 0.9rem;
  }

  .water-progress .top strong { color: var(--water); font-size: 1.1rem; }

  .progress-bar {
    width: 100%;
    height: 10px;
    background: var(--input-bg);
    border-radius: 5px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: var(--water);
    border-radius: 5px;
    transition: width 0.4s ease;
  }

  @media (max-width: 500px) {
    header h1 { font-size: 1.7rem; }
    .card { padding: 18px; }
    .record { flex-wrap: wrap; }
    .theme-toggle { top: 5px; width: 40px; height: 40px; font-size: 1.1rem; }
    .auth-screen h1 { font-size: 1.7rem; }
    .tracker-tab { font-size: 0.8rem; padding: 10px 6px; }
    .tracker-tab .icon { font-size: 1.1rem; }
  }
</style>
</head>
<body>

<!-- ============================================================
     ЭКРАН АВТОРИЗАЦИИ
     ============================================================ -->
<div class="auth-screen" id="authScreen">
  <h1>🌿 Трекер здоровья</h1>
  <p class="subtitle">Войдите или зарегистрируйтесь, чтобы отслеживать сон, еду, воду и стресс</p>

  <div class="card">
    <div class="auth-tabs">
      <button class="auth-tab active" id="tabLogin" onclick="switchTab('login')">Вход</button>
      <button class="auth-tab" id="tabRegister" onclick="switchTab('register')">Регистрация</button>
    </div>

    <div class="auth-form active" id="loginForm">
      <div class="auth-error" id="loginError"></div>
      <div class="field">
        <label>Имя пользователя</label>
        <input type="text" id="loginUsername" placeholder="username" autocomplete="username">
      </div>
      <div class="field">
        <label>Пароль</label>
        <input type="password" id="loginPassword" placeholder="••••••••" autocomplete="current-password">
      </div>
      <button class="btn" onclick="login()">Войти</button>
    </div>

    <div class="auth-form" id="registerForm">
      <div class="auth-error" id="registerError"></div>
      <div class="field">
        <label>Имя пользователя</label>
        <input type="text" id="regUsername" placeholder="username" maxlength="20" autocomplete="username">
      </div>
      <div class="field">
        <label>Пароль (минимум 4 символа)</label>
        <input type="password" id="regPassword" placeholder="••••••••" autocomplete="new-password">
      </div>
      <div class="field">
        <label>Повторите пароль</label>
        <input type="password" id="regPassword2" placeholder="••••••••" autocomplete="new-password">
      </div>
      <button class="btn" onclick="register()">Создать аккаунт</button>
    </div>

    <p class="auth-hint">🔒 Пароли хранятся в виде SHA-256 хеша в вашем браузере</p>
  </div>
</div>

<!-- ============================================================
     ОСНОВНОЙ ИНТЕРФЕЙС
     ============================================================ -->
<div class="container hidden" id="app">
  <header>
    <button class="theme-toggle" id="themeToggle" onclick="toggleTheme()" title="Сменить тему">☀️</button>
    <h1>🌿 Трекер здоровья</h1>
    <p>Сон · Питание · Вода · Стресс — всё в одном месте</p>
  </header>

  <div class="user-bar">
    <div class="user-info">
      <div class="avatar" id="userAvatar">?</div>
      <div>
        <div class="name" id="userName">—</div>
        <div class="sub" id="userSub">—</div>
      </div>
    </div>
    <button class="btn-ghost" onclick="logout()">🚪 Выйти</button>
  </div>

  <!-- Вкладки трекеров -->
  <div class="tracker-tabs">
    <button class="tracker-tab active" data-tracker="sleep" onclick="switchTracker('sleep')">
      <span class="icon">😴</span>
      <span>Сон</span>
    </button>
    <button class="tracker-tab" data-tracker="food" onclick="switchTracker('food')">
      <span class="icon">🍽️</span>
      <span>Еда</span>
    </button>
    <button class="tracker-tab" data-tracker="water" onclick="switchTracker('water')">
      <span class="icon">💧</span>
      <span>Вода</span>
    </button>
    <button class="tracker-tab" data-tracker="stress" onclick="switchTracker('stress')">
      <span class="icon">🧘</span>
      <span>Стресс</span>
    </button>
  </div>

  <!-- ============ ПАНЕЛЬ: СОН ============ -->
  <div class="tracker-panel active" id="panel-sleep">
    <div class="card">
      <h2>➕ Добавить запись сна</h2>
      <div class="form-grid">
        <div class="field">
          <label>Дата</label>
          <input type="date" id="sleepDate">
        </div>
        <div class="field">
          <label>Время засыпания</label>
          <input type="time" id="sleepBedtime" value="23:00">
        </div>
        <div class="field">
          <label>Время пробуждения</label>
          <input type="time" id="sleepWakeTime" value="07:00">
        </div>
        <div class="field">
          <label>Качество сна</label>
          <select id="sleepQuality">
            <option value="5">⭐⭐⭐⭐⭐ Отличное</option>
            <option value="4" selected>⭐⭐⭐⭐ Хорошее</option>
            <option value="3">⭐⭐⭐ Нормальное</option>
            <option value="2">⭐⭐ Плохое</option>
            <option value="1">⭐ Ужасное</option>
          </select>
        </div>
      </div>
      <button class="btn" onclick="addSleep()">Сохранить</button>
    </div>

    <div class="card">
      <h2>📊 Статистика сна</h2>
      <div class="stats-grid" id="sleepStats">
        <div class="empty" style="grid-column:1/-1">Нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📈 Последние 7 ночей</h2>
      <div class="chart" id="sleepChart">
        <div class="empty">Пока нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📋 История сна</h2>
      <div class="records" id="sleepRecords">
        <div class="empty">Пока нет записей</div>
      </div>
    </div>
  </div>

  <!-- ============ ПАНЕЛЬ: ЕДА ============ -->
  <div class="tracker-panel" id="panel-food">
    <div class="card">
      <h2>➕ Добавить приём пищи</h2>
      <div class="form-grid">
        <div class="field">
          <label>Дата</label>
          <input type="date" id="foodDate">
        </div>
        <div class="field">
          <label>Приём пищи</label>
          <select id="foodMeal">
            <option value="Завтрак">🌅 Завтрак</option>
            <option value="Обед">🍲 Обед</option>
            <option value="Ужин">🌙 Ужин</option>
            <option value="Перекус">🍎 Перекус</option>
          </select>
        </div>
        <div class="field">
          <label>Описание / блюдо</label>
          <input type="text" id="foodDesc" placeholder="Например: овсянка с ягодами" maxlength="80">
        </div>
        <div class="field">
          <label>Калории (ккал)</label>
          <input type="number" id="foodCalories" placeholder="350" min="0" max="5000" value="350">
        </div>
      </div>
      <button class="btn" onclick="addFood()">Сохранить приём</button>
    </div>

    <div class="card">
      <h2>📊 Статистика питания</h2>
      <div class="stats-grid" id="foodStats">
        <div class="empty" style="grid-column:1/-1">Нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📈 Калории за 7 дней</h2>
      <div class="chart" id="foodChart">
        <div class="empty">Пока нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📋 История приёмов пищи</h2>
      <div class="records" id="foodRecords">
        <div class="empty">Пока нет записей</div>
      </div>
    </div>
  </div>

  <!-- ============ ПАНЕЛЬ: ВОДА ============ -->
  <div class="tracker-panel" id="panel-water">
    <div class="card">
      <h2>💧 Сегодня</h2>
      <div class="water-quick">
        <button class="water-btn" onclick="quickWater(200)">
          <span class="big">🥃</span>
          <span>+200 мл</span>
          <span class="small">стакан</span>
        </button>
        <button class="water-btn" onclick="quickWater(300)">
          <span class="big">☕</span>
          <span>+300 мл</span>
          <span class="small">чашка</span>
        </button>
        <button class="water-btn" onclick="quickWater(500)">
          <span class="big">🍶</span>
          <span>+500 мл</span>
          <span class="small">бутылка</span>
        </button>
        <button class="water-btn" onclick="quickWater(1000)">
          <span class="big">🧴</span>
          <span>+1000 мл</span>
          <span class="small">литр</span>
        </button>
      </div>
      <div class="water-progress">
        <div class="top">
          <span>Выпито сегодня:</span>
          <strong id="waterToday">0 / 2000 мл</strong>
        </div>
        <div class="progress-bar">
          <div class="progress-fill" id="waterProgressFill" style="width: 0%"></div>
        </div>
      </div>
    </div>

    <div class="card">
      <h2>➕ Добавить вручную</h2>
      <div class="form-grid">
        <div class="field">
          <label>Дата</label>
          <input type="date" id="waterDate">
        </div>
        <div class="field">
          <label>Объём (мл)</label>
          <input type="number" id="waterAmount" placeholder="250" min="1" max="5000" value="250">
        </div>
      </div>
      <button class="btn" onclick="addWaterManual()">Добавить</button>
    </div>

    <div class="card">
      <h2>📊 Статистика воды</h2>
      <div class="stats-grid" id="waterStats">
        <div class="empty" style="grid-column:1/-1">Нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📈 Вода за 7 дней (мл)</h2>
      <div class="chart" id="waterChart">
        <div class="empty">Пока нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📋 История воды</h2>
      <div class="records" id="waterRecords">
        <div class="empty">Пока нет записей</div>
      </div>
    </div>
  </div>

  <!-- ============ ПАНЕЛЬ: СТРЕСС ============ -->
  <div class="tracker-panel" id="panel-stress">
    <div class="card">
      <h2>➕ Отметить уровень стресса</h2>
      <div class="form-grid">
        <div class="field">
          <label>Дата</label>
          <input type="date" id="stressDate">
        </div>
        <div class="field">
          <label>Уровень стресса</label>
          <select id="stressLevel">
            <option value="1">😌 1 — Совсем спокойно</option>
            <option value="2">🙂 2 — Легко</option>
            <option value="3" selected>😐 3 — Средне</option>
            <option value="4">😟 4 — Высоко</option>
            <option value="5">😫 5 — Очень высоко</option>
          </select>
        </div>
        <div class="field">
          <label>Причина / заметка</label>
          <input type="text" id="stressNote" placeholder="Например: дедлайн на работе" maxlength="80">
        </div>
      </div>
      <button class="btn" onclick="addStress()">Сохранить</button>
    </div>

    <div class="card">
      <h2>📊 Статистика стресса</h2>
      <div class="stats-grid" id="stressStats">
        <div class="empty" style="grid-column:1/-1">Нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📈 Уровень стресса за 7 дней</h2>
      <div class="chart" id="stressChart">
        <div class="empty">Пока нет данных</div>
      </div>
    </div>

    <div class="card">
      <h2>📋 История стресса</h2>
      <div class="records" id="stressRecords">
        <div class="empty">Пока нет записей</div>
      </div>
    </div>
  </div>

  <!-- Общие инструменты -->
  <div class="card">
    <h2>⚙️ Инструменты</h2>
    <div class="tools-row">
      <button class="btn-ghost" onclick="exportData()">📤 Экспорт всех данных</button>
      <button class="btn-ghost" onclick="document.getElementById('importFile').click()">📥 Импорт данных</button>
      <button class="btn-danger" onclick="clearAll()">🗑️ Очистить всё</button>
      <input type="file" id="importFile" accept=".json" style="display:none" onchange="importData(event)">
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
/* ============================================================
   ХРАНИЛИЩЕ
   Ключи:
   - sleepTrackerUsers               : { [username]: { passwordHash, createdAt } }
   - sleepTrackerSession             : username
   - sleepTrackerTheme               : 'light' | 'dark'
   - sleepTrackerData_<username>     : { sleep: [], food: [], water: [], stress: [] }
   ============================================================ */
const KEYS = {
  users:      'sleepTrackerUsers',
  session:    'sleepTrackerSession',
  theme:      'sleepTrackerTheme',
  dataPrefix: 'sleepTrackerData_'
};

function readJSON(key, fallback) {
  try {
    const raw = localStorage.getItem(key);
    if (raw === null) return fallback;
    const parsed = JSON.parse(raw);
    return parsed === null ? fallback : parsed;
  } catch (e) {
    console.warn('Ошибка чтения', key, e);
    return fallback;
  }
}

function writeJSON(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value));
    return true;
  } catch (e) {
    console.error('Ошибка записи', key, e);
    showToast('⚠️ Не удалось сохранить данные');
    return false;
  }
}

/* ============================================================
   АВТОРИЗАЦИЯ
   ============================================================ */
async function hashPassword(password) {
  const enc = new TextEncoder().encode(password);
  const buf = await crypto.subtle.digest('SHA-256', enc);
  return Array.from(new Uint8Array(buf))
    .map(b => b.toString(16).padStart(2, '0'))
    .join('');
}

function loadUsers() { return readJSON(KEYS.users, {}); }
function saveUsers(users) { return writeJSON(KEYS.users, users); }
function currentUser() { return localStorage.getItem(KEYS.session) || null; }

function setSession(username) {
  try { localStorage.setItem(KEYS.session, username); } catch (e) {}
}
function clearSession() {
  try { localStorage.removeItem(KEYS.session); } catch (e) {}
}

function switchTab(tab) {
  document.getElementById('tabLogin').classList.toggle('active', tab === 'login');
  document.getElementById('tabRegister').classList.toggle('active', tab === 'register');
  document.getElementById('loginForm').classList.toggle('active', tab === 'login');
  document.getElementById('registerForm').classList.toggle('active', tab === 'register');
  document.getElementById('loginError').textContent = '';
  document.getElementById('registerError').textContent = '';
}

function showAuthError(id, msg) {
  document.getElementById(id).textContent = msg;
}

async function register() {
  const username = document.getElementById('regUsername').value.trim();
  const pass1 = document.getElementById('regPassword').value;
  const pass2 = document.getElementById('regPassword2').value;

  showAuthError('registerError', '');

  if (!username) return showAuthError('registerError', 'Введите имя пользователя');
  if (username.length < 3) return showAuthError('registerError', 'Имя минимум 3 символа');
  if (!/^[a-zA-Z0-9_а-яА-ЯёЁ]+$/.test(username))
    return showAuthError('registerError', 'Только буквы, цифры и _');
  if (pass1.length < 4) return showAuthError('registerError', 'Пароль минимум 4 символа');
  if (pass1 !== pass2) return showAuthError('registerError', 'Пароли не совпадают');

  const users = loadUsers();
  if (users[username]) return showAuthError('registerError', 'Такое имя уже занято');

  try {
    const hash = await hashPassword(pass1);
    users[username] = {
      passwordHash: hash,
      createdAt: new Date().toISOString()
    };
    if (!saveUsers(users)) return;

    setSession(username);
    showToast('✅ Аккаунт создан');
    enterApp();
  } catch (e) {
    console.error(e);
    showAuthError('registerError', 'Ошибка регистрации');
  }
}

async function login() {
  const username = document.getElementById('loginUsername').value.trim();
  const password = document.getElementById('loginPassword').value;

  showAuthError('loginError', '');

  if (!username || !password) return showAuthError('loginError', 'Заполните все поля');

  const users = loadUsers();
  const user = users[username];
  if (!user) return showAuthError('loginError', 'Пользователь не найден');

  try {
    const hash = await hashPassword(password);
    if (hash !== user.passwordHash) {
      return showAuthError('loginError', 'Неверный пароль');
    }

    setSession(username);
    showToast('✅ Добро пожаловать!');
    enterApp();
  } catch (e) {
    console.error(e);
    showAuthError('loginError', 'Ошибка входа');
  }
}

function logout() {
  if (!confirm('Выйти из аккаунта?')) return;
  clearSession();
  document.getElementById('app').classList.add('hidden');
  document.getElementById('authScreen').classList.remove('hidden');
  document.getElementById('loginPassword').value = '';
  document.getElementById('regPassword').value = '';
  document.getElementById('regPassword2').value = '';
  switchTab('login');
}

/* ============================================================
   ДАННЫЕ ПОЛЬЗОВАТЕЛЯ — единый объект со 4 массивами
   ============================================================ */
function getUserDataKey() {
  const user = currentUser();
  return user ? KEYS.dataPrefix + user : null;
}

function loadData() {
  const key = getUserDataKey();
  if (!key) return { sleep: [], food: [], water: [], stress: [] };
  const data = readJSON(key, {});
  return {
    sleep:  Array.isArray(data.sleep)  ? data.sleep  : [],
    food:   Array.isArray(data.food)   ? data.food   : [],
    water:  Array.isArray(data.water)  ? data.water  : [],
    stress: Array.isArray(data.stress) ? data.stress : []
  };
}

function saveData(data) {
  const key = getUserDataKey();
  if (!key) return false;
  return writeJSON(key, data);
}

/* ============================================================
   ТЕМА
   ============================================================ */
function loadTheme() {
  return localStorage.getItem(KEYS.theme) || 'light';
}

function applyTheme(theme) {
  document.documentElement.setAttribute('data-theme', theme);
  const btn = document.getElementById('themeToggle');
  if (btn) {
    btn.textContent = theme === 'dark' ? '🌙' : '☀️';
    btn.title = theme === 'dark' ? 'Переключить на светлую' : 'Переключить на тёмную';
  }
}

function toggleTheme() {
  const current = document.documentElement.getAttribute('data-theme') || 'light';
  const next = current === 'dark' ? 'light' : 'dark';
  applyTheme(next);
  try { localStorage.setItem(KEYS.theme, next); } catch (e) {}
}

/* ============================================================
   ВКЛАДКИ ТРЕКЕРОВ
   ============================================================ */
function switchTracker(name) {
  document.querySelectorAll('.tracker-tab').forEach(t => {
    t.classList.toggle('active', t.dataset.tracker === name);
  });
  document.querySelectorAll('.tracker-panel').forEach(p => {
    p.classList.toggle('active', p.id === 'panel-' + name);
  });
  try { localStorage.setItem('sleepTrackerActiveTab', name); } catch (e) {}
}

/* ============================================================
   ОБЩИЕ УТИЛИТЫ
   ============================================================ */
function todayStr() {
  const t = new Date();
  return `${t.getFullYear()}-${String(t.getMonth() + 1).padStart(2, '0')}-${String(t.getDate()).padStart(2, '0')}`;
}

function formatDate(dateStr) {
  const [y, m, d] = dateStr.split('-');
  const date = new Date(y, m - 1, d);
  return date.toLocaleDateString('ru-RU', { day: 'numeric', month: 'short', year: 'numeric' });
}

function formatDuration(hours) {
  const h = Math.floor(hours);
  const m = Math.round((hours - h) * 60);
  return `${h}ч ${m}м`;
}

/* ============================================================
   СОН
   ============================================================ */
function calcSleepDuration(bedtime, wakeTime) {
  const [bh, bm] = bedtime.split(':').map(Number);
  const [wh, wm] = wakeTime.split(':').map(Number);
  let bedMin = bh * 60 + bm;
  let wakeMin = wh * 60 + wm;
  if (wakeMin <= bedMin) wakeMin += 24 * 60;
  return (wakeMin - bedMin) / 60;
}

function addSleep() {
  const date = document.getElementById('sleepDate').value;
  const bedtime = document.getElementById('sleepBedtime').value;
  const wakeTime = document.getElementById('sleepWakeTime').value;
  const quality = parseInt(document.getElementById('sleepQuality').value);

  if (!date || !bedtime || !wakeTime) return showToast('⚠️ Заполните все поля');

  const duration = calcSleepDuration(bedtime, wakeTime);
  if (duration <= 0 || duration > 24) return showToast('⚠️ Некорректное время сна');

  const data = loadData();
  const existing = data.sleep.findIndex(r => r.date === date);

  const entry = {
    date, bedtime, wakeTime, quality,
    duration: parseFloat(duration.toFixed(2))
  };

  if (existing !== -1) data.sleep[existing] = entry;
  else data.sleep.push(entry);

  data.sleep.sort((a, b) => b.date.localeCompare(a.date));

  if (saveData(data)) {
    renderSleep();
    showToast(existing !== -1 ? '✅ Запись сна обновлена' : '✅ Сон сохранён');
  }
}

function deleteSleep(idx) {
  if (!confirm('Удалить запись сна?')) return;
  const data = loadData();
  data.sleep.splice(idx, 1);
  if (saveData(data)) { renderSleep(); showToast('🗑️ Удалено'); }
}

function renderSleep() {
  const records = loadData().sleep;

  // Статистика
  const statsEl = document.getElementById('sleepStats');
  if (records.length === 0) {
    statsEl.innerHTML = '<div class="empty" style="grid-column:1/-1">Нет данных</div>';
  } else {
    const avg = records.reduce((s, r) => s + r.duration, 0) / records.length;
    const best = Math.max(...records.map(r => r.duration));
    const avgQ = records.reduce((s, r) => s + r.quality, 0) / records.length;
    statsEl.innerHTML = `
      <div class="stat sleep"><div class="value">${avg.toFixed(1)}<small> ч</small></div><div class="label">Средний сон</div></div>
      <div class="stat sleep"><div class="value">${records.length}</div><div class="label">Записей</div></div>
      <div class="stat sleep"><div class="value">${best.toFixed(1)}<small> ч</small></div><div class="label">Лучший сон</div></div>
      <div class="stat sleep"><div class="value">${avgQ.toFixed(1)}<small>/5</small></div><div class="label">Качество</div></div>
    `;
  }

  // График
  const chartEl = document.getElementById('sleepChart');
  if (records.length === 0) {
    chartEl.innerHTML = '<div class="empty">Пока нет данных</div>';
  } else {
    const last7 = records.slice(0, 7).reverse();
    const maxDur = Math.max(...last7.map(r => r.duration), 8);
    chartEl.innerHTML = last7.map(r => {
      const h = (r.duration / maxDur) * 100;
      const [, m, d] = r.date.split('-');
      return `<div class="bar-wrap">
        <div class="bar" style="height:${h}%"><span class="bar-value">${r.duration.toFixed(1)}ч</span></div>
        <span class="bar-label">${d}.${m}</span>
      </div>`;
    }).join('');
  }

  // Записи
  const recEl = document.getElementById('sleepRecords');
  if (records.length === 0) {
    recEl.innerHTML = '<div class="empty">Пока нет записей</div>';
  } else {
    const stars = ['', '⭐', '⭐⭐', '⭐⭐⭐', '⭐⭐⭐⭐', '⭐⭐⭐⭐⭐'];
    recEl.innerHTML = records.map((r, i) => `
      <div class="record sleep">
        <div class="record-info">
          <span class="record-date">${formatDate(r.date)}</span>
          <span class="record-details">🌙 ${r.bedtime} → ☀️ ${r.wakeTime} · ${stars[r.quality]}</span>
        </div>
        <span class="record-value">${formatDuration(r.duration)}</span>
        <button class="delete-btn" onclick="deleteSleep(${i})">✕</button>
      </div>
    `).join('');
  }
}

/* ============================================================
   ЕДА
   ============================================================ */
function addFood() {
  const date = document.getElementById('foodDate').value;
  const meal = document.getElementById('foodMeal').value;
  const desc = document.getElementById('foodDesc').value.trim();
  const calories = parseInt(document.getElementById('foodCalories').value);

  if (!date) return showToast('⚠️ Укажите дату');
  if (!desc) return showToast('⚠️ Введите описание блюда');
  if (!calories || calories < 0) return showToast('⚠️ Укажите калории');

  const data = loadData();
  data.food.push({
    id: Date.now() + Math.random(),
    date, meal, desc, calories
  });
  data.food.sort((a, b) => b.date.localeCompare(a.date) || (b.id - a.id));

  if (saveData(data)) {
    document.getElementById('foodDesc').value = '';
    renderFood();
    showToast('✅ Приём пищи сохранён');
  }
}

function deleteFood(idx) {
  if (!confirm('Удалить приём пищи?')) return;
  const data = loadData();
  data.food.splice(idx, 1);
  if (saveData(data)) { renderFood(); showToast('🗑️ Удалено'); }
}

function renderFood() {
  const records = loadData().food;

  // Статистика
  const statsEl = document.getElementById('foodStats');
  if (records.length === 0) {
    statsEl.innerHTML = '<div class="empty" style="grid-column:1/-1">Нет данных</div>';
  } else {
    // Сумма за сегодня
    const today = todayStr();
    const todayCal = records.filter(r => r.date === today).reduce((s, r) => s + r.calories, 0);
    // Сумма за 7 дней
    const dates = new Set(records.slice(0, 20).map(r => r.date));
    const last7 = [...dates].slice(0, 7);
    const avgDay = last7.length
      ? last7.reduce((sum, d) => sum + records.filter(r => r.date === d).reduce((s, r) => s + r.calories, 0), 0) / last7.length
      : 0;
    const totalMeals = records.length;
    const totalCal = records.reduce((s, r) => s + r.calories, 0);

    statsEl.innerHTML = `
      <div class="stat food"><div class="value">${todayCal}<small> ккал</small></div><div class="label">Сегодня</div></div>
      <div class="stat food"><div class="value">${Math.round(avgDay)}<small> ккал</small></div><div class="label">Среднее/день</div></div>
      <div class="stat food"><div class="value">${totalMeals}</div><div class="label">Приёмов</div></div>
      <div class="stat food"><div class="value">${totalCal}<small> ккал</small></div><div class="label">Всего</div></div>
    `;
  }

  // График — калории по дням за последние 7 дней
  const chartEl = document.getElementById('foodChart');
  if (records.length === 0) {
    chartEl.innerHTML = '<div class="empty">Пока нет данных</div>';
  } else {
    const byDate = {};
    records.forEach(r => {
      byDate[r.date] = (byDate[r.date] || 0) + r.calories;
    });
    const sorted = Object.keys(byDate).sort().reverse().slice(0, 7).reverse();
    const maxCal = Math.max(...sorted.map(d => byDate[d]), 1);
    chartEl.innerHTML = sorted.map(date => {
      const cal = byDate[date];
      const h = (cal / maxCal) * 100;
      const [, m, d] = date.split('-');
      return `<div class="bar-wrap">
        <div class="bar food" style="height:${h}%"><span class="bar-value">${cal}</span></div>
        <span class="bar-label">${d}.${m}</span>
      </div>`;
    }).join('');
  }

  // Записи
  const recEl = document.getElementById('foodRecords');
  if (records.length === 0) {
    recEl.innerHTML = '<div class="empty">Пока нет записей</div>';
  } else {
    recEl.innerHTML = records.map((r, i) => `
      <div class="record food">
        <div class="record-info">
          <span class="record-date">${formatDate(r.date)} · ${r.meal}</span>
          <span class="record-details">🍽️ ${escapeHtml(r.desc)}</span>
        </div>
        <span class="record-value">${r.calories} ккал</span>
        <button class="delete-btn" onclick="deleteFood(${i})">✕</button>
      </div>
    `).join('');
  }
}

/* ============================================================
   ВОДА
   ============================================================ */
const WATER_GOAL = 2000; // мл в день

function quickWater(amount) {
  const data = loadData();
  data.water.push({
    id: Date.now() + Math.random(),
    date: todayStr(),
    amount
  });
  data.water.sort((a, b) => b.date.localeCompare(a.date) || (b.id - a.id));
  if (saveData(data)) {
    renderWater();
    showToast(`💧 +${amount} мл`);
  }
}

function addWaterManual() {
  const date = document.getElementById('waterDate').value;
  const amount = parseInt(document.getElementById('waterAmount').value);
  if (!date) return showToast('⚠️ Укажите дату');
  if (!amount || amount < 1) return showToast('⚠️ Укажите объём');

  const data = loadData();
  data.water.push({
    id: Date.now() + Math.random(),
    date, amount
  });
  data.water.sort((a, b) => b.date.localeCompare(a.date) || (b.id - a.id));
  if (saveData(data)) {
    renderWater();
    showToast(`💧 +${amount} мл`);
  }
}

function deleteWater(idx) {
  if (!confirm('Удалить запись воды?')) return;
  const data = loadData();
  data.water.splice(idx, 1);
  if (saveData(data)) { renderWater(); showToast('🗑️ Удалено'); }
}

function renderWater() {
  const records = loadData().water;

  // Сегодня
  const today = todayStr();
  const todayTotal = records.filter(r => r.date === today).reduce((s, r) => s + r.amount, 0);
  document.getElementById('waterToday').textContent = `${todayTotal} / ${WATER_GOAL} мл`;
  const pct = Math.min(100, Math.round((todayTotal / WATER_GOAL) * 100));
  document.getElementById('waterProgressFill').style.width = pct + '%';

  // Статистика
  const statsEl = document.getElementById('waterStats');
  if (records.length === 0) {
    statsEl.innerHTML = '<div class="empty" style="grid-column:1/-1">Нет данных</div>';
  } else {
    const byDate = {};
    records.forEach(r => { byDate[r.date] = (byDate[r.date] || 0) + r.amount; });
    const days = Object.keys(byDate);
    const avgDay = days.reduce((s, d) => s + byDate[d], 0) / days.length;
    const maxDay = Math.max(...days.map(d => byDate[d]));
    const total = records.reduce((s, r) => s + r.amount, 0);
    statsEl.innerHTML = `
      <div class="stat water"><div class="value">${avgDay.toFixed(0)}<small> мл</small></div><div class="label">Среднее/день</div></div>
      <div class="stat water"><div class="value">${maxDay}<small> мл</small></div><div class="label">Максимум</div></div>
      <div class="stat water"><div class="value">${days.length}</div><div class="label">Дней</div></div>
      <div class="stat water"><div class="value">${total}<small> мл</small></div><div class="label">Всего</div></div>
    `;
  }

  // График
  const chartEl = document.getElementById('waterChart');
  if (records.length === 0) {
    chartEl.innerHTML = '<div class="empty">Пока нет данных</div>';
  } else {
    const byDate = {};
    records.forEach(r => { byDate[r.date] = (byDate[r.date] || 0) + r.amount; });
    const sorted = Object.keys(byDate).sort().reverse().slice(0, 7).reverse();
    const maxVal = Math.max(...sorted.map(d => byDate[d]), WATER_GOAL);
    chartEl.innerHTML = sorted.map(date => {
      const val = byDate[date];
      const h = (val / maxVal) * 100;
      const [, m, d] = date.split('-');
      return `<div class="bar-wrap">
        <div class="bar water" style="height:${h}%"><span class="bar-value">${val}</span></div>
        <span class="bar-label">${d}.${m}</span>
      </div>`;
    }).join('');
  }

  // Записи
  const recEl = document.getElementById('waterRecords');
  if (records.length === 0) {
    recEl.innerHTML = '<div class="empty">Пока нет записей</div>';
  } else {
    recEl.innerHTML = records.map((r, i) => `
      <div class="record water">
        <div class="record-info">
          <span class="record-date">${formatDate(r.date)}</span>
          <span class="record-details">💧 Выпито</span>
        </div>
        <span class="record-value">${r.amount} мл</span>
        <button class="delete-btn" onclick="deleteWater(${i})">✕</button>
      </div>
    `).join('');
  }
}

/* ============================================================
   СТРЕСС
   ============================================================ */
const STRESS_LABELS = ['', '😌 Спокойно', '🙂 Легко', '😐 Средне', '😟 Высоко', '😫 Очень высоко'];

function addStress() {
  const date = document.getElementById('stressDate').value;
  const level = parseInt(document.getElementById('stressLevel').value);
  const note = document.getElementById('stressNote').value.trim();

  if (!date) return showToast('⚠️ Укажите дату');

  const data = loadData();
  data.stress.push({
    id: Date.now() + Math.random(),
    date, level, note
  });
  data.stress.sort((a, b) => b.date.localeCompare(a.date) || (b.id - a.id));

  if (saveData(data)) {
    document.getElementById('stressNote').value = '';
    renderStress();
    showToast('✅ Запись стресса сохранена');
  }
}

function deleteStress(idx) {
  if (!confirm('Удалить запись стресса?')) return;
  const data = loadData();
  data.stress.splice(idx, 1);
  if (saveData(data)) { renderStress(); showToast('🗑️ Удалено'); }
}

function renderStress() {
  const records = loadData().stress;

  // Статистика
  const statsEl = document.getElementById('stressStats');
  if (records.length === 0) {
    statsEl.innerHTML = '<div class="empty" style="grid-column:1/-1">Нет данных</div>';
  } else {
    const avg = records.reduce((s, r) => s + r.level, 0) / records.length;
    const maxL = Math.max(...records.map(r => r.level));
    const minL = Math.min(...records.map(r => r.level));
    const highCount = records.filter(r => r.level >= 4).length;
    statsEl.innerHTML = `
      <div class="stat stress"><div class="value">${avg.toFixed(1)}<small>/5</small></div><div class="label">Средний стресс</div></div>
      <div class="stat stress"><div class="value">${records.length}</div><div class="label">Записей</div></div>
      <div class="stat stress"><div class="value">${minL}–${maxL}</div><div class="label">Диапазон</div></div>
      <div class="stat stress"><div class="value">${highCount}</div><div class="label">Высоких</div></div>
    `;
  }

  // График — последние 7 записей
  const chartEl = document.getElementById('stressChart');
  if (records.length === 0) {
    chartEl.innerHTML = '<div class="empty">Пока нет данных</div>';
  } else {
    const last7 = records.slice(0, 7).reverse();
    chartEl.innerHTML = last7.map(r => {
      const h = (r.level / 5) * 100;
      const [, m, d] = r.date.split('-');
      return `<div class="bar-wrap">
        <div class="bar stress" style="height:${h}%"><span class="bar-value">${r.level}</span></div>
        <span class="bar-label">${d}.${m}</span>
      </div>`;
    }).join('');
  }

  // Записи
  const recEl = document.getElementById('stressRecords');
  if (records.length === 0) {
    recEl.innerHTML = '<div class="empty">Пока нет записей</div>';
  } else {
    recEl.innerHTML = records.map((r, i) => `
      <div class="record stress">
        <div class="record-info">
          <span class="record-date">${formatDate(r.date)}</span>
          <span class="record-details">${STRESS_LABELS[r.level]}${r.note ? ' · ' + escapeHtml(r.note) : ''}</span>
        </div>
        <span class="record-value">${r.level}/5</span>
        <button class="delete-btn" onclick="deleteStress(${i})">✕</button>
      </div>
    `).join('');
  }
}

/* ============================================================
   ЭКСПОРТ / ИМПОРТ / ОЧИСТКА
   ============================================================ */
function exportData() {
  const payload = {
    username: currentUser(),
    data: loadData(),
    exportedAt: new Date().toISOString()
  };
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `health-${currentUser()}-${todayStr()}.json`;
  a.click();
  URL.revokeObjectURL(url);
  showToast('📤 Данные экспортированы');
}

function importData(event) {
  const file = event.target.files[0];
  if (!file) return;

  const reader = new FileReader();
  reader.onload = e => {
    try {
      const parsed = JSON.parse(e.target.result);
      // Поддержка двух форматов: { data: {...} } и старый { records: [...] }
      let newData;
      if (parsed && parsed.data && typeof parsed.data === 'object') {
        newData = parsed.data;
      } else if (parsed && Array.isArray(parsed.records)) {
        newData = { sleep: parsed.records, food: [], water: [], stress: [] };
      } else {
        throw new Error('Неверный формат');
      }
      if (!saveData(newData)) return;
      renderAll();
      showToast('📥 Данные импортированы');
    } catch (err) {
      console.error(err);
      showToast('⚠️ Ошибка импорта');
    }
  };
  reader.readAsText(file);
  event.target.value = '';
}

function clearAll() {
  if (!confirm('Удалить ВСЕ данные (сон, еду, воду, стресс)?')) return;
  saveData({ sleep: [], food: [], water: [], stress: [] });
  renderAll();
  showToast('🧹 Все данные удалены');
}

/* ============================================================
   ОБЩИЕ ВЕЩИ
   ============================================================ */
function escapeHtml(str) {
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
}

let toastTimer;
function showToast(msg) {
  const toast = document.getElementById('toast');
  toast.textContent = msg;
  toast.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove('show'), 2200);
}

function renderAll() {
  renderSleep();
  renderFood();
  renderWater();
  renderStress();
}

/* ============================================================
   ВХОД В ПРИЛОЖЕНИЕ
   ============================================================ */
function enterApp() {
  const user = currentUser();
  if (!user) return;

  document.getElementById('authScreen').classList.add('hidden');
  document.getElementById('app').classList.remove('hidden');

  document.getElementById('userAvatar').textContent = user.charAt(0).toUpperCase();
  document.getElementById('userName').textContent = user;

  const users = loadUsers();
  const createdAt = users[user]?.createdAt;
  if (createdAt) {
    const d = new Date(createdAt).toLocaleDateString('ru-RU');
    document.getElementById('userSub').textContent = `С нами с ${d}`;
  } else {
    document.getElementById('userSub').textContent = 'Аккаунт активен';
  }

  // Даты по умолчанию
  const today = todayStr();
  ['sleepDate', 'foodDate', 'waterDate', 'stressDate'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.value = today;
  });

  // Восстановить последнюю открытую вкладку
  const savedTab = localStorage.getItem('sleepTrackerActiveTab') || 'sleep';
  switchTracker(savedTab);

  renderAll();
}

/* ============================================================
   ИНИЦИАЛИЗАЦИЯ
   ============================================================ */
function init() {
  applyTheme(loadTheme());

  const user = currentUser();
  if (user && loadUsers()[user]) {
    enterApp();
  } else {
    if (user) clearSession();
    document.getElementById('authScreen').classList.remove('hidden');
    document.getElementById('app').classList.add('hidden');
  }
}

document.getElementById('loginPassword').addEventListener('keydown', e => {
  if (e.key === 'Enter') login();
});
document.getElementById('regPassword2').addEventListener('keydown', e => {
  if (e.key === 'Enter') register();
});

init();
</script>
</body>
</html>
