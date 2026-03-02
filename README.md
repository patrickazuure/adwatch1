<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>AdWatch — Watch & Earn</title>

    <!-- Google AdSense Script -->
    <!-- REPLACE ca-pub-XXXXXXXXXXXXXXXX with your actual AdSense Publisher ID -->
    <script
      async
      src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
      crossorigin="anonymous"
    ></script>

    <style>
      @import url("https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;700&display=swap");

      :root {
        --bg: #0a0a0f;
        --surface: #12121a;
        --border: #1e1e2e;
        --accent: #f5c542;
        --accent2: #ff6b35;
        --text: #e8e8f0;
        --muted: #5a5a7a;
        --glow: rgba(245, 197, 66, 0.15);
      }

      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        background: var(--bg);
        color: var(--text);
        font-family: "DM Sans", sans-serif;
        min-height: 100vh;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        overflow-x: hidden;
      }

      /* Noise texture overlay */
      body::before {
        content: "";
        position: fixed;
        inset: 0;
        background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
        pointer-events: none;
        z-index: 100;
        opacity: 0.4;
      }

      .container {
        width: 100%;
        max-width: 780px;
        padding: 40px 24px;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 40px;
      }

      /* Header */
      header {
        text-align: center;
      }

      .logo {
        font-family: "Bebas Neue", sans-serif;
        font-size: clamp(52px, 10vw, 88px);
        letter-spacing: 4px;
        line-height: 1;
        background: linear-gradient(
          135deg,
          var(--accent) 0%,
          var(--accent2) 100%
        );
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        filter: drop-shadow(0 0 30px rgba(245, 197, 66, 0.3));
      }

      .tagline {
        font-size: 13px;
        font-weight: 500;
        letter-spacing: 3px;
        text-transform: uppercase;
        color: var(--muted);
        margin-top: 6px;
      }

      /* Counter Card */
      .stats-row {
        display: flex;
        gap: 16px;
        width: 100%;
        justify-content: center;
      }

      .stat-card {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: 16px;
        padding: 24px 32px;
        text-align: center;
        flex: 1;
        max-width: 200px;
        position: relative;
        overflow: hidden;
      }

      .stat-card.primary {
        border-color: var(--accent);
        box-shadow: 0 0 40px var(--glow),
          inset 0 0 30px rgba(245, 197, 66, 0.03);
      }

      .stat-card::after {
        content: "";
        position: absolute;
        top: -1px;
        left: -1px;
        right: -1px;
        height: 2px;
        background: linear-gradient(
          90deg,
          transparent,
          var(--accent),
          transparent
        );
        opacity: 0;
        transition: opacity 0.3s;
      }

      .stat-card.primary::after {
        opacity: 1;
      }

      .stat-number {
        font-family: "Bebas Neue", sans-serif;
        font-size: 56px;
        line-height: 1;
        background: linear-gradient(135deg, var(--accent), var(--accent2));
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
      }

      .stat-number.bump {
        transform: scale(1.2);
      }

      .stat-label {
        font-size: 11px;
        font-weight: 500;
        letter-spacing: 2px;
        text-transform: uppercase;
        color: var(--muted);
        margin-top: 4px;
      }

      /* Ad Zone */
      .ad-zone {
        width: 100%;
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: 20px;
        overflow: hidden;
        position: relative;
        min-height: 280px;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
      }

      .ad-zone-label {
        position: absolute;
        top: 12px;
        left: 16px;
        font-size: 10px;
        font-weight: 700;
        letter-spacing: 2px;
        text-transform: uppercase;
        color: var(--muted);
        background: var(--bg);
        padding: 3px 8px;
        border-radius: 4px;
      }

      /* The actual AdSense unit */
      .adsense-container {
        width: 100%;
        padding: 40px 20px 20px;
        display: none;
      }

      /* Placeholder shown before watching */
      .ad-placeholder {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 12px;
        padding: 40px;
      }

      .ad-placeholder-icon {
        font-size: 48px;
        opacity: 0.3;
      }

      .ad-placeholder-text {
        font-size: 14px;
        color: var(--muted);
        text-align: center;
        line-height: 1.6;
      }

      /* Countdown overlay */
      .countdown-overlay {
        display: none;
        position: absolute;
        inset: 0;
        background: rgba(10, 10, 15, 0.92);
        align-items: center;
        justify-content: center;
        flex-direction: column;
        gap: 12px;
        z-index: 10;
      }

      .countdown-overlay.active {
        display: flex;
      }

      .countdown-ring {
        width: 80px;
        height: 80px;
        position: relative;
      }

      .countdown-ring svg {
        transform: rotate(-90deg);
      }

      .countdown-ring circle {
        fill: none;
        stroke-width: 4;
      }

      .countdown-ring .track {
        stroke: var(--border);
      }

      .countdown-ring .progress {
        stroke: var(--accent);
        stroke-linecap: round;
        stroke-dasharray: 220;
        stroke-dashoffset: 0;
        transition: stroke-dashoffset 1s linear;
        filter: drop-shadow(0 0 6px var(--accent));
      }

      .countdown-number {
        position: absolute;
        inset: 0;
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: "Bebas Neue", sans-serif;
        font-size: 28px;
        color: var(--accent);
      }

      .countdown-label {
        font-size: 12px;
        font-weight: 500;
        letter-spacing: 2px;
        text-transform: uppercase;
        color: var(--muted);
      }

      /* CTA Button */
      .watch-btn {
        position: relative;
        background: linear-gradient(
          135deg,
          var(--accent) 0%,
          var(--accent2) 100%
        );
        border: none;
        border-radius: 14px;
        padding: 20px 48px;
        font-family: "Bebas Neue", sans-serif;
        font-size: 22px;
        letter-spacing: 3px;
        color: #0a0a0f;
        cursor: pointer;
        transition: transform 0.2s, box-shadow 0.2s, opacity 0.2s;
        box-shadow: 0 8px 32px rgba(245, 197, 66, 0.25);
        overflow: hidden;
      }

      .watch-btn::before {
        content: "";
        position: absolute;
        inset: 0;
        background: linear-gradient(
          135deg,
          rgba(255, 255, 255, 0.2) 0%,
          transparent 60%
        );
        opacity: 0;
        transition: opacity 0.2s;
      }

      .watch-btn:hover::before {
        opacity: 1;
      }
      .watch-btn:hover {
        transform: translateY(-2px);
        box-shadow: 0 12px 40px rgba(245, 197, 66, 0.4);
      }
      .watch-btn:active {
        transform: translateY(0);
      }
      .watch-btn:disabled {
        opacity: 0.4;
        cursor: not-allowed;
        transform: none;
      }

      /* Session info */
      .session-bar {
        display: flex;
        gap: 24px;
        align-items: center;
        width: 100%;
        padding: 16px 24px;
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: 14px;
      }

      .session-item {
        display: flex;
        align-items: center;
        gap: 8px;
        font-size: 13px;
        color: var(--muted);
      }

      .session-dot {
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: #3a3a5a;
      }

      .session-dot.live {
        background: #4caf50;
        box-shadow: 0 0 8px rgba(76, 175, 80, 0.6);
        animation: pulse 2s infinite;
      }

      @keyframes pulse {
        0%,
        100% {
          opacity: 1;
        }
        50% {
          opacity: 0.4;
        }
      }

      .session-val {
        color: var(--text);
        font-weight: 500;
      }

      /* Config notice */
      .config-notice {
        background: rgba(245, 197, 66, 0.07);
        border: 1px solid rgba(245, 197, 66, 0.25);
        border-radius: 12px;
        padding: 14px 20px;
        font-size: 12px;
        color: rgba(245, 197, 66, 0.8);
        line-height: 1.7;
        width: 100%;
      }

      .config-notice strong {
        color: var(--accent);
      }
      .config-notice code {
        background: rgba(245, 197, 66, 0.1);
        padding: 1px 5px;
        border-radius: 4px;
        font-family: monospace;
        font-size: 11px;
      }

      /* Ripple */
      @keyframes ripple {
        to {
          transform: scale(4);
          opacity: 0;
        }
      }
    </style>
  </head>
  <body>
    <div class="container">
      <header>
        <div class="logo">AdWatch</div>
        <div class="tagline">Click. Watch. Count.</div>
      </header>

      <!-- Stats -->
      <div class="stats-row">
        <div class="stat-card primary">
          <div class="stat-number" id="totalCount">0</div>
          <div class="stat-label">Total Watched</div>
        </div>
        <div class="stat-card">
          <div class="stat-number" id="sessionCount">0</div>
          <div class="stat-label">This Session</div>
        </div>
        <div class="stat-card">
          <div class="stat-number" id="todayCount">0</div>
          <div class="stat-label">Today</div>
        </div>
      </div>

      <!-- Ad Zone -->
      <div class="ad-zone" id="adZone">
        <div class="ad-zone-label">Advertisement</div>

        <!-- Placeholder (shown before first ad) -->
        <div class="ad-placeholder" id="adPlaceholder">
          <div class="ad-placeholder-icon">📺</div>
          <div class="ad-placeholder-text">
            Press the button below to load an ad.<br />Your count updates after
            each view.
          </div>
        </div>

        <!-- Google AdSense Unit (shown after button click) -->
        <!-- CONFIGURE: Replace data-ad-client and data-ad-slot with your values -->
        <div class="adsense-container" id="adsenseContainer">
          <ins
            class="adsbygoogle"
            style="display: block; width: 100%; min-height: 250px"
            data-ad-client="pub-7723476383903327"
            data-ad-slot="6198231625"
            data-ad-format="auto"
            data-full-width-responsive="true"
          ></ins>
        </div>

        <!-- Countdown overlay -->
        <div class="countdown-overlay" id="countdownOverlay">
          <div class="countdown-ring">
            <svg width="80" height="80" viewBox="0 0 80 80">
              <circle class="track" cx="40" cy="40" r="34" />
              <circle
                class="progress"
                id="progressRing"
                cx="40"
                cy="40"
                r="34"
              />
            </svg>
            <div class="countdown-number" id="countdownNum">5</div>
          </div>
          <div class="countdown-label">Loading Ad…</div>
        </div>
      </div>

      <!-- Session bar -->
      <div class="session-bar">
        <div class="session-item">
          <div class="session-dot live"></div>
          <span
            >AdSense Status:
            <span class="session-val" id="adsenseStatus"
              >Not Configured</span
            ></span
          >
        </div>
        <div class="session-item" style="margin-left: auto">
          <span
            >Last watched:
            <span class="session-val" id="lastWatched">—</span></span
          >
        </div>
      </div>

      <!-- Button -->
      <button class="watch-btn" id="watchBtn" onclick="startAdWatch()">
        ▶ WATCH AN AD
      </button>

      <!-- Setup Instructions -->
      <div class="config-notice">
        <strong>⚙️ Google AdSense Setup:</strong><br />
        1. Replace <code>ca-pub-XXXXXXXXXXXXXXXX</code> in the
        <code>&lt;script&gt;</code> tag and <code>data-ad-client</code> with
        your Publisher ID.<br />
        2. Replace <code>data-ad-slot="XXXXXXXXXX"</code> with your Ad Unit Slot
        ID from your AdSense dashboard.<br />
        3. Host this page on a verified domain approved by AdSense. Ads will not
        display on localhost.<br />
        4. Ad counts are saved to <code>localStorage</code> and persist across
        sessions.
      </div>
    </div>

    <script>
      // ─── State ───────────────────────────────────────────────────────────────────
      const STORAGE_KEY = "adwatch_data";
      let isWatching = false;
      let countdownTimer = null;
      let sessionCount = 0;

      function loadData() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          return raw ? JSON.parse(raw) : { total: 0, today: 0, lastDate: null };
        } catch {
          return { total: 0, today: 0, lastDate: null };
        }
      }

      function saveData(data) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      }

      function getTodayStr() {
        return new Date().toISOString().split("T")[0];
      }

      function updateUI() {
        const data = loadData();
        const today = getTodayStr();
        if (data.lastDate !== today) {
          data.today = 0;
          data.lastDate = today;
          saveData(data);
        }

        animateNumber(
          "totalCount",
          parseInt(document.getElementById("totalCount").textContent) || 0,
          data.total
        );
        animateNumber(
          "sessionCount",
          parseInt(document.getElementById("sessionCount").textContent) || 0,
          sessionCount
        );
        animateNumber(
          "todayCount",
          parseInt(document.getElementById("todayCount").textContent) || 0,
          data.today
        );
      }

      function animateNumber(id, from, to) {
        const el = document.getElementById(id);
        if (from === to) return;
        const step = to > from ? 1 : -1;
        let current = from;
        const interval = setInterval(() => {
          current += step;
          el.textContent = current;
          if (current === to) clearInterval(interval);
        }, 40);
        el.classList.add("bump");
        setTimeout(() => el.classList.remove("bump"), 300);
      }

      // ─── Ad Watcher ──────────────────────────────────────────────────────────────
      function startAdWatch() {
        if (isWatching) return;
        isWatching = true;

        const btn = document.getElementById("watchBtn");
        const overlay = document.getElementById("countdownOverlay");
        const placeholder = document.getElementById("adPlaceholder");
        const adsenseContainer = document.getElementById("adsenseContainer");
        const progressRing = document.getElementById("progressRing");
        const countdownNum = document.getElementById("countdownNum");

        btn.disabled = true;
        btn.textContent = "⏳ LOADING…";

        // Show ad (if AdSense is configured, it loads the real ad)
        placeholder.style.display = "none";
        adsenseContainer.style.display = "block";

        // Push AdSense ad
        try {
          (adsbygoogle = window.adsbygoogle || []).push({});
          document.getElementById("adsenseStatus").textContent = "Connected";
        } catch (e) {
          document.getElementById("adsenseStatus").textContent =
            "Not Configured";
        }

        // Countdown (5 seconds minimum view time — standard for ad verification)
        const totalSeconds = 5;
        let remaining = totalSeconds;
        const circumference = 220;

        overlay.classList.add("active");
        countdownNum.textContent = remaining;
        progressRing.style.strokeDashoffset = 0;

        countdownTimer = setInterval(() => {
          remaining--;
          countdownNum.textContent = remaining;
          const offset = circumference * (1 - remaining / totalSeconds);
          progressRing.style.strokeDashoffset = offset;

          if (remaining <= 0) {
            clearInterval(countdownTimer);
            overlay.classList.remove("active");
            completeAdWatch();
          }
        }, 1000);
      }

      function completeAdWatch() {
        const data = loadData();
        const today = getTodayStr();

        if (data.lastDate !== today) {
          data.today = 0;
          data.lastDate = today;
        }

        data.total++;
        data.today++;
        sessionCount++;
        saveData(data);

        // Update last watched time
        const now = new Date();
        document.getElementById("lastWatched").textContent =
          now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });

        updateUI();

        const btn = document.getElementById("watchBtn");
        btn.textContent = "✓ WATCHED!";
        btn.style.background = "linear-gradient(135deg, #4caf50, #2e7d32)";

        setTimeout(() => {
          btn.disabled = false;
          btn.textContent = "▶ WATCH ANOTHER";
          btn.style.background = "";
          isWatching = false;
        }, 1500);
      }

      // ─── Init ────────────────────────────────────────────────────────────────────
      updateUI();
    </script>
  </body>
</html>
