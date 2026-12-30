[code_artifact(17).html](https://github.com/user-attachments/files/37002857/code_artifact.17.html)
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#0D0D0D" />
  <title>اطلس علم | موشن‌گرافیک سینمایی ۴۲ ثانیه‌ای</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700;800&family=Vazirmatn:wght@400;600;700;800;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      color-scheme: dark;
      --bg: #0D0D0D;
      --paper: #F5F3EF;
      --accent: #EA6444;
      --accent-deep: #C84323;
      --muted: #8A8680;
      --line: rgba(245, 243, 239, 0.14);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      background: #060606;
      color: var(--paper);
      font-family: 'Vazirmatn', system-ui, -apple-system, sans-serif;
      overflow: hidden;
      -webkit-font-smoothing: antialiased;
    }

    .app-shell {
      width: 100%;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 12px 12px 84px;
      gap: 12px;
      position: relative;
    }

    .stage-wrap {
      position: relative;
      width: min(100%, calc((100vh - 110px) * 16 / 9));
      aspect-ratio: 16 / 9;
      background: var(--bg);
      border-radius: 18px;
      overflow: hidden;
      border: 1px solid rgba(245, 243, 239, 0.12);
      box-shadow: 0 32px 100px rgba(0, 0, 0, 0.85), 0 0 0 1px rgba(234, 100, 68, 0.08);
    }

    canvas#stage {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* Optional 9:16 Safe Crop Overlay */
    .safe-guide {
      position: absolute;
      inset: 0;
      pointer-events: none;
      display: none;
      align-items: center;
      justify-content: center;
    }
    .safe-guide.on { display: flex; }
    .safe-box {
      height: 100%;
      aspect-ratio: 9 / 16;
      border-left: 1.5px dashed rgba(234, 100, 68, 0.65);
      border-right: 1.5px dashed rgba(234, 100, 68, 0.65);
      box-shadow: inset 0 0 0 9999px rgba(0, 0, 0, 0.25);
      position: relative;
    }
    .safe-box::after {
      content: "9:16 SAFE";
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      letter-spacing: 0.14em;
      color: var(--accent);
      background: rgba(13, 13, 13, 0.78);
      padding: 2px 8px;
      border-radius: 999px;
      border: 1px solid rgba(234, 100, 68, 0.45);
    }

    /* Center Start Overlay */
    .start-overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      background: radial-gradient(circle at center, rgba(234, 100, 68, 0.16), rgba(13, 13, 13, 0.86) 62%);
      transition: opacity 0.35s ease, visibility 0.35s ease;
      z-index: 10;
      cursor: pointer;
    }
    .start-overlay.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }
    .play-orb {
      width: 84px;
      height: 84px;
      border-radius: 999px;
      background: var(--accent);
      color: var(--bg);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 0 12px rgba(234, 100, 68, 0.18), 0 18px 46px rgba(234, 100, 68, 0.45);
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .start-overlay:hover .play-orb { transform: scale(1.08); }
    .start-title {
      font-size: clamp(18px, 2.4vw, 28px);
      font-weight: 900;
      letter-spacing: -0.02em;
    }
    .start-sub {
      font-size: clamp(12px, 1.3vw, 14px);
      color: rgba(245, 243, 239, 0.72);
      font-family: 'JetBrains Mono', 'Vazirmatn', monospace;
    }

    /* Bottom Transport Controls */
    .controls {
      position: fixed;
      bottom: max(12px, env(safe-area-inset-bottom));
      left: 50%;
      transform: translateX(-50%);
      width: min(96vw, 980px);
      background: rgba(18, 18, 18, 0.92);
      border: 1px solid var(--line);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-radius: 18px;
      padding: 10px 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      z-index: 20;
    }

    .scrubber-row {
      display: flex;
      align-items: center;
      gap: 10px;
      direction: ltr;
    }

    .scrubber {
      flex: 1;
      height: 6px;
      border-radius: 999px;
      background: rgba(245, 243, 239, 0.14);
      position: relative;
      cursor: pointer;
    }
    .scrubber-fill {
      position: absolute;
      left: 0;
      top: 0;
      bottom: 0;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--accent-deep), var(--accent));
    }
    .scrubber-tick {
      position: absolute;
      top: -2px;
      width: 2px;
      height: 10px;
      background: rgba(245, 243, 239, 0.35);
      border-radius: 2px;
    }

    .btn-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }
    .btn-group {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    button.ctrl {
      height: 34px;
      padding: 0 12px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background: rgba(245, 243, 239, 0.06);
      color: var(--paper);
      font-family: 'Vazirmatn', system-ui, sans-serif;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background-color 0.15s ease, border-color 0.15s ease, transform 0.15s ease;
    }
    button.ctrl:hover { background: rgba(245, 243, 239, 0.14); }
    button.ctrl.primary {
      background: var(--accent);
      color: #0D0D0D;
      border-color: var(--accent);
    }
    button.ctrl.primary:hover { background: #F27556; }
    button.ctrl.active {
      border-color: var(--accent);
      color: var(--accent);
    }

    .timecode {
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      font-weight: 700;
      color: var(--paper);
      min-width: 112px;
      text-align: center;
      direction: ltr;
    }

    .scene-pills {
      display: flex;
      gap: 4px;
      flex-wrap: wrap;
    }
    .scene-pill {
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 10px;
      font-weight: 700;
      border: 1px solid transparent;
      background: transparent;
      color: var(--muted);
      cursor: pointer;
      font-family: 'Vazirmatn', sans-serif;
      transition: color 0.15s ease, background-color 0.15s ease;
    }
    .scene-pill:hover { color: var(--paper); }
    .scene-pill.active {
      color: #0D0D0D;
      background: var(--accent);
    }

    @media (max-width: 640px) {
      .scene-pills { display: none; }
      .app-shell { padding: 8px 8px 92px; }
      .timecode { min-width: 96px; font-size: 11px; }
    }
  </style>
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%230D0D0D'/%3E%3Ccircle cx='32' cy='32' r='10' fill='%23EA6444'/%3E%3Cellipse cx='32' cy='32' rx='24' ry='10' fill='none' stroke='%23F5F3EF' stroke-width='2.5' transform='rotate(-28 32 32)'/%3E%3C/svg%3E">
</head>
<body>
  <div class="app-shell">
    <div class="stage-wrap">
      <canvas id="stage"></canvas>
      <div class="safe-guide" id="safeGuide"><div class="safe-box"></div></div>

      <div class="start-overlay" id="startOverlay" role="button" tabindex="0" aria-label="پخش موشن‌گرافیک ۴۲ ثانیه‌ای اطلس علم">
        <div class="play-orb" aria-hidden="true">
          <svg width="32" height="32" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
        </div>
        <div class="start-title">اطلس علم — تیزر سینمایی ۴۲ ثانیه‌ای</div>
        <div class="start-sub" dir="ltr">16:9 · 60 FPS · 126 BPM · WEB AUDIO</div>
      </div>
    </div>

    <div class="controls" aria-label="کنترل‌های پخش موشن‌گرافیک">
      <div class="scrubber-row">
        <span class="timecode" id="timecode" dir="ltr">00:00.0 / 00:42.0</span>
        <div class="scrubber" id="scrubber" role="slider" aria-label="خط زمان ۴۲ ثانیه‌ای" aria-valuemin="0" aria-valuemax="42" aria-valuenow="0">
          <div class="scrubber-fill" id="scrubberFill"></div>
          <span class="scrubber-tick" style="left: 9.52%" title="جدول مندلیف (00:04)"></span>
          <span class="scrubber-tick" style="left: 23.81%" title="آناتومی (00:10)"></span>
          <span class="scrubber-tick" style="left: 40.48%" title="ترکیب بدن (00:17)"></span>
          <span class="scrubber-tick" style="left: 57.14%" title="کارگاه واکنش (00:24)"></span>
          <span class="scrubber-tick" style="left: 76.19%" title="نمایش یکپارچه (00:32)"></span>
          <span class="scrubber-tick" style="left: 88.10%" title="پایان‌بندی (00:37)"></span>
        </div>
        <span class="timecode" style="min-width:52px; color:#8A8680;" id="fpsBadge" dir="ltr">60 FPS</span>
      </div>

      <div class="btn-row">
        <div class="btn-group">
          <button type="button" class="ctrl primary" id="playBtn">▶ پخش</button>
          <button type="button" class="ctrl" id="replayBtn">↺ از ابتدا</button>
          <button type="button" class="ctrl" id="muteBtn">🔊 صدا روشن</button>
          <button type="button" class="ctrl" id="guideBtn" title="نمایش کادر برش 9:16 برای ریلز و استوری">▢ کادر 9:16</button>
        </div>
        <div class="scene-pills" id="scenePills">
          <button type="button" class="scene-pill active" data-t="0">هوک</button>
          <button type="button" class="scene-pill" data-t="4">مندلیف</button>
          <button type="button" class="scene-pill" data-t="10">آناتومی</button>
          <button type="button" class="scene-pill" data-t="17">ترکیب بدن</button>
          <button type="button" class="scene-pill" data-t="24">واکنش‌ها</button>
          <button type="button" class="scene-pill" data-t="32">یکپارچه</button>
          <button type="button" class="scene-pill" data-t="37">پایان</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // SCIENCE ATLAS — 42-SECOND CINEMATIC 60FPS MOTION GRAPHIC
    // Exact palette: #0D0D0D, #F5F3EF, Accent #EA6444 / #C84323
    // =========================================================================
    const DURATION = 42.0;
    const BPM = 126;
    const BEAT = 60 / BPM; // ~0.476s per beat
    const LW = 1920, LH = 1080;

    const C_BG = '#0D0D0D';
    const C_BG_SOFT = '#161616';
    const C_PAPER = '#F5F3EF';
    const C_ACCENT = '#EA6444';
    const C_ACCENT_DEEP = '#C84323';
    const C_MUTED = '#8A8680';
    const C_XRAY = '#DCEBFF';
    const C_HOLO = '#99F6E4';

    const canvas = document.getElementById('stage');
    const ctx = canvas.getContext('2d');
    const startOverlay = document.getElementById('startOverlay');
    const playBtn = document.getElementById('playBtn');
    const replayBtn = document.getElementById('replayBtn');
    const muteBtn = document.getElementById('muteBtn');
    const guideBtn = document.getElementById('guideBtn');
    const safeGuide = document.getElementById('safeGuide');
    const scrubber = document.getElementById('scrubber');
    const scrubberFill = document.getElementById('scrubberFill');
    const timecode = document.getElementById('timecode');
    const fpsBadge = document.getElementById('fpsBadge');

    // Original GitHub PNG Logo (preloaded)
    const logoImg = new Image();
    logoImg.src = 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAANwAAADcCAYAAAAbWs+BAABdIElEQVR42u2ddZxUdffH3zemZ7YX2GXpLguVFrELULG7E/OxH33Ux+7uFlGwwMTEQgQDDBTphu2YmZ28935/f9zYXRof4wfcz+uF6+7Ozty58/18zzmfc77nSEIIgQsXLv4WyO4tcOHCJZwLFy7hXLhw4RLOhQuXcC5cuHAJ58KFSzgXLlzCuXDhwiWcCxcu4Vy4cOESzoULl3AuXLiEc+HChUs4Fy5cwrlw4cIlnAsXLuFcuHDhEs6FC5dwLly4hHPhwoVLOBcuXMK5cOHCJZwLFy7hXLhwCefChQuXcC5cuIRz4cKFSzgXLlzCuXDhwiWcCxcu4Vy4cAnnwoULl3AuXGxtUN1bsHVh7YG1kiS5N8UlnIv/hVBN/5pIJcsSkiStl2CGEAjDaPZ4nMe6hPz/Bcmd8f3PE8ywyCLLMrK8cYLouoEQhhkPyDKyvPGowDAMDEMgSebjXQK6hNtuSWZarpaEicbiLFu2goWLlrJk6QpWrFxNRUUl1TV1ROONZNIZdMNAAhRVxe/3kxMJUVSYT0nrVrRrV0qHDu3o2rkD7duXEQ4F1yEsCJd8LuG2fZiLHRSliWQ1tXX8MOsXps/4ge9n/cy8+YuoqKggHk8gdM18kCKjyAqyIje5ioAQ5j9dGBi6jjAMEAJJkQlHQrRp3YpePbqx6y47MGTQbuyycz/ycnOaXY8OkoQiu9qZS7htzJopiuL8bE15JR998gXvT5nKjO9ms2p1OXo2i+zx4Pd58aqqRS77SQCp2f80/8QkK2hzfmbGf7phkMlmSKczGFkd1euhfbu2DB60OwcfuDf7jBhKUWF+i2uUFQXX5rmE24otmt6CaJ9M/YqXJkzi40+/ZPWqNSBJBIN+fF4vkiTbrEK2+GMTQdcNdEPH0A1THLHYJSEhKzKyIqPI5ldZki3+NVFHkiQMXSeTyZJIpQGJDu3LOGDf4Rx/zGEMHbzbBq/ZhUu4rcJ1tN3GdDrDq2+8w5NPv8TM72aT1XXCoSBer8ekjRBISAghyGoa6XSGbCYLQiCrKgG/n1AoQCgUJBQK4vf5UFUFBGiaRjKVpjGRIB6PE48nSKVTYBggy/h8Xnw+P6rqMUlovRZAJp0mFo/j9XnZY8junHPmSRw66gAURUEIMISxQVfT3AiEk6Joroo2f4yttNq/l13X1SXcnwnDCqpkWUbXDV56+Q0eeORZZv80B49HIRwOIUmyufAlCQODVDJNqjEJEhQU5NO1S0f69ulJ3z496dqlI2Vt21BUWEBOJEwg4Mfj8TgLWwhhWq1kkoaGGJVV1axYsYr5C5fw2+8LmPv7fJYsXUltfRQJQSAQwO/zIUlg6BqyJGEYgmg8jmEIdt+tPxePPY1jjhxlbhyGgSxJDgEl+J+sn+O6bseCjUu4v8B9nPLRZ9x824NMn/E9fr+PcChgyfkCRVFIZzLE440oHpVuXTqxx5Dd2WvPIezefyc6dWzPnxVI6brOoiXLmfndbD797Gu+/uZ7lixZhq5niYSDeD1ei1QyyArxRIJsRmPPPQZy3VUXMmL44PU+b3l5JYuXLmfhoqUsXbaSNWsqqK6pJRZvJKtpyJJMIOCnVXEB7cva0rtXd3beqS9dOnfY7l1Xl3B/gigiLKu2bPlKrrn+Dia+9g6yLJGTE8YwDEBCliQaG5OkkklKy0o4cP+9OOrwgxkyaDdC60j3egtXDKQmAUWSHD6an5xoug7rh/bfrr2gGxqifDntW96Y9A4ffPQ5FeUVBMIhgoEguoGVq5OIxuJIksSJxxzGf/59CYZhMG36t8z4dhazf5zDkiUrqK1vIJ1OgyFAliyRx4wfJVs51XTTvVUUCvLz2Hnnfhw9ZiTHHjWacDjkpEa2J2vnEu5PitWefWEC195wF2sqKsjPyzNJYKmTjY1JUuk0O/TtxcknHsExR46mtKR1C4LZ4safGec0r1oBqUU6YtnylYyfMJkXxr/O/LkLCEZC+HxeU1GVFQxhUF9fT9u2bchmNCrLK0GW8Hg9+Lw+PB7VUjUlRy2VmujvqKb262uaTjKVJpvV6NWrG9deeSHHHX2o85jthXQu4f4gNF1HVRRq6+q58NL/MP6VNwhFQvh8PjRNx6OqpJIpGuNxdtypHxeedxrHHjWaQMDfgmR/Zzxjx1A0i8UymSyvvfkeN91+PytXrsajepxKFkVVyKQzSJJJNMmOUzEtoWEINF1H03R0TccQulnVYiXWVVXB4/GiqqoTC0qyRCKRJNGY4OwzT+Th+252rmV7IJ1bS/lHyKbpqKrCD7N+5uQzL+HX3+ZRWFyIruuWhZCpqamhrG1bbvnvlZx12vEO0TRdR5HlfzR+af7aq9aUU1dfb1k/gcBosryajqqqzv8jgSTJpLMZkrFGvAE/ubk5FOTnkp+XSzgcwuNR0TWdeDxBXV09FVU11NVHkSTIiYRRJBmf30sg4OOJR58h2hDlpecfdtzybZ10roX7g+LIq2+8w1nnX0kylSYnEiarZVFVD4nGBFkty6knHs0N115CaUkb5+/+qQW1vuT7p599zfMvvcqUDz+jpqKSQCSEz+vFsKyTIsmONTOsChlZkUils/Tp1Z0LzzuNdmWldOrYnuKiAoLBwDqvm0ymWLW6nO9++JnJ73zIhx9/TjweJzc3jKZreD0eqldX8J8br+LGa//VwkV3CeeKIxiGQFFk7nngCa645hZCoSAejwfdMPCoCtU1dXTv2ol77rieQw7c27GGivL/g2ipVJo3Jr3L48+8xMzvfkTTdHJsq6QbZrpAGCQSSTKpNKrXTCFEIuGm3xsCf8DHQ/fcxFFjRq4nZmwu9rTEjz/9yjXX386UD6eSn5+LYehIskIymWHaJ2+ya/8dtnnSuYTbQrJde+Nd3HLLveRZZVG2hl9f18CxRx/Kg/f8l6Kigv9XFi0Wb2T8K2/y+FMv8tPPv6J6VCKRMJIsgwAJmVQ6RWNjI16vh769e3LA/iPYc9ggnnruFV57dTL5xYWm+CJA07LEG6LccvM1XHPFhRvcVDYk2pw99gqefGY8BQV5SJJMfX2U0SP3541XnnTydNvyYnKxERiGITRNE0IIcdnVNws8JaKgbV+R06anyC/tI0JF3YQ3p5O4+/4nnL+xH/9PoPlrx2Jx8dCjz4reO48Q+NsKX14nUVDSW+SX9BIFpeZXb05HQaCd6NRzkBh7yb/FF199I7LZbIvnvPGW+4Sa01HktO4h8kv7iLw2vUR+m14CtVhcd+OdQgghspomDMPY5LXZ93PQnqOFN7eTKGjbV+SV9BY5rXqL3+ctEkIIoev6NrueXMJtAtmsuYCvvv4OgbdUFLbtJ3Ja9xYFpX2FP6+zKGzbV7z7/ifWgtI3uej+Kuh602un02nxxNPjRJ9dRggCbUWwoIsoLOsr8kv7iILSPiK3VU+Bv1So4XZi6F6HiaefnyCqq2vXIYemaULXzed87c13RW7rniJY0FkUlPYWua26i4KSXgKlWNxw8z0t7tXm3M+33/tYKKEOorBtP1HYdgeBt1Q88PDTm/08LuG2SbKZO/3tdz8i8JaIwrJ+Iq9NL1FY1k94czuJjj0Gih9m/9zisf+kBRZCiDfefFf0H7S/wNta+PM7i6KyvqKgtI+1UfQSBNqKUGE3MeaYM8RHn3yxHpKtu2nY723a9G9Fm447CW9OB1FQ0lvkFvcQBSW9Bd6SzSaLYRjCMISIxuKia989RKiwuyhq209I/rbi2JPOdzYul3DbqWV7cfzrAn9bUWC5UkVl/YQ3t7PoscMeYsHCJf8o2ZoT7evp34kDDjlOSP5SkxClvUV+m16ioG0fkdu6lyBQJvJL+4ozz7vS2STWdvU2Z/P5ec5c0b7bbsIb6Wjek9a9RX5JHyEH24mJr7+9WaSzrebBh50ilFAHUVTWT3giHcTgPQ/d5teVm4fbQAWJqip8/c13nH3+FeTkRKxgXiEWS9ChXRnvTx5H507trZzc33sbbWFBURRWrSrnljse5PmXXiOTTpOXn4cQhnU41aCupoG8vDzOP/tkzj/nZHr16OY8hxDmYdjNyQmqqoqmafTr05MP3h7PASOPp6qmlkAggDAMwuEQZ5xzOV06d6D/zhtXG83EukJpSSt0TQMBiqwQjcXJZLN4PZ5ttvrEPS+x3sUsUV5RyQmnXojAOqEtSSSTSQoLcnnnjWdNsulmAvzvVB9t9dMwDB5+7DkGDR/FY0+9iN/vJS8v19RNZZmGhgZS6Qwnn3Ak0z59k4fvu5lePbo5yXmTsFv28Zuk0+nVsxtvvfEc4XCYTCYDkoSqKGQyaY47+Xyqa2qdSpT1vg/rq8/rBauqRZLNvJ+d89tW4RJuPTI2wJnnXcmyFasIhYIYQphVF4rM6688SY/uXUzL9jdWi+i6jiRJKIrC9G++Y899DueCi66hvr6eogIzRSFJEslkimhDjIP234upH7zG80/dT5/ePZqqYBTlf5LdVVVB03R22qEPr7zwCLqmIwwdXdcJh0PMn7eAcy64EkmSnBKxdXJR1tdUKt1io/OqKh6P6hJue7JuiqJw74NP8e67H1JYkI+m6ciSTDwe58lH72LQgP5omva3WTbbqimKQizWyOXX3MTeBx7F9JmzKCwqQFFVhJVgr66ppU+vnrz+8pO88+aLDBrQH103/hSirUs6jb1HDOGBe/5LfX0DiiqTzWoUFhfxxhvv8PjT41AUxakZbUE4y1WsrK5Gtu6jYRjk5uY4B2C32RIvVx6xhAMr9/PjT7+KcHEPkVfSR+S16S2KyvoJvKXiqmtv+9sFkuaiyIcffyH67bavwFcq8lr1FPmte4n81j1FXuteAm+JKOm4s7j7/idEMply0gR/dT7Lvhdnj71K4G1jphza9BQ5rXqIgtK+jqjU/DpsbSab1cROA/cXvtzOoqisn5ACZeLYk8du8yqla+Fo6masaToXXnYd6VTaKTBuiMbZc8RQbrr+ss06NCkwy58MQ6BbX421GrturgtpWrU4F192AyPHnMaCBYspKioESUZRZRLJJLFYlJNPPJLpn7/Fvy46C7/f58R5m2PRzNPc5jXa121f86agKAq6YXDfndez2267EIvHUWQZj0elvqGeS6+80XmNte/1mvJKVq+uNFtNCBC6TrcuHVs8xnUpt2VXUpZ5+vmX+fLz6eTmhjF0HU3TCIdDPPHQbaiqulmHJSXMoyuyLKFYX2WnC7JJSN0w0A3DJOIGNgBFUfjq65kMGTGaBx56inA4QDDoN+MiCaqr6+jRoxtvv/ECzz/9AB07tEPTdedvN7YZmK/f1I9ElsxrtK/bvuZNQbLeUCDg58lH78Ln9ZlNjwyD/Lxc3nn3Qya89haKIjuupR3X/TJnLjW1dXi8XgQCSVHYacc+zjVtq1BdspnV8ZWVVdx82/2EciJWbaBCXXUtD9xzE927dXaO5GzMsklAIp3l9zVVaLpAIPAoMkGvh5yAn7ygn6DPs05zHr3ZyWezZbngxlvv46Yb7iCYm0tRq0Ln9RuicbxeL1dfeSHXXDGWcChkCiqyvEERxzDMa1FkGUmWaN7DIZ7KUJ9IEU+lSWayaFYfE6+q0r1NIb5NiBiKIlsiSm+uuWIs11x3G0VFRei6RiAQ4Pqb7ubgA/YmFAo1nUoHpn4xHV3LIksS6WyWgoJ8+u/cr0WM5xJum3QnzfzaXfc/yaqVaygsLkQYBrFojEEDd+W8s0+y3LuNOwO6YaDKMm9+9ytjn3+HvKAfTTMr7FVZxu9RyQv5aZOfQ9fWhezUsYSdO5bQs7TYIaAQAkOY7e+GDNyV4XvvwRdfzTAPc3pUqqtrGTJ4d+6+7VoG7r5LC9dzQ9bMtrIgkcpkmbOygtlL1zBnZSWLq+qpaIgTbUySSmfQdA2BhEeWiWeyPH32GA7dtRe6YWy0WayiyOiGwaUXnsUbk6cw59ffCQX8hIJB5s9dwONPjePyS8+1xCaVTCbDJ1O/wB/wmWplMk3/Qf1o167UORe3rWK7Pi1g99RYtmIVuw05hGw2g4SEJEM8HueT9yeyx9CBmxW76dbiPu/Zt3h9xhwKI0E0wwBhxXSYsVFGN9B0AyEJwl6Vrq0L2bN3J0b2782OHUoc4pmyuuDRJ1/gplvvo6EhxtVXXMjVl4+1jtNs+DSCfS02vlmwnLe+/ZVpvy9hWU0DyaxunchW8SgyirkQLFdOQlVk6hJJThren7uOO2CThGtO/I8+/ZKDRp1ATm4YDEFW18nPy2f655NpW2qeDfz8y+nsd8ixRCJhFEWluqqG/95wBdddddEmPQnXwm3lYoksyzz82PNU19RQVFiAEAa1NfUce8yhFtmMzRJKFFlC03XmrqzEpyromoHATDB7VMUJTALCdO+EMNA1g7krK5i9ZBVPTv2Owd07csqe/TlgB6saRAjOP/sU9hkxjJraOgYP3NWxpuu1apbLpsgSumHw5ne/8dLXP/PDopWk0ykCXg8+j0rQ57UPrTk9SewcpC2YeGSZn5estsi7aYtjpwD223sPRh2yH2+9/QH5BXl4FYXqmlrWlFdS1tbcUMZPnIyW1ZBkGU3TCIVDjDxoH1NUkN0T39tw7Caxek0F/YccRDKRQFEUU63TdGZ8+Q49e3TdLBfHEAJZklhaVce+tzxnHqzEdA0bs1myukBIoEgSqizjVWRUGcuKmV91YdCY0UCSGNy9Pf86aChDurdHGIZ5bg0226p9/PMC7n1/GrOWluNRFIJe1eS7JZQYmJYnnTXQDJOkkiThVRWCXg8YZpLc61H45LozaJuf67zHjVs5s5xr1uxfGLrXYQTDQerqYoweuR9vvvIEQggqKqvYacD+ztm7aDTO0MG7M/WDV7f5+G27tnCGMJBReH7cq5SvLqe4uAgB1NXUcepJR9OrZ7fNPn1sna9kSWUd8VSaHL8XIQTJTJZz9x1Ax1YFrKqLsao2yqKKGpZW1lITbUQ3DPweDwGviiJJ5PhNy/PNvGUcvXAlJw7bmatH7UFOwEdG0/BuoGbTdvkqo43c+PonvDHjF1RFoSDoN+V9S01MahqJdBpVguJIiD5t8+ncpoh2RfmU5EdYVF7Ls5/9QMAjI0sSDYk0iyvqaJuf67zHTQkoum6wy879OPzQg3n19bfx+71cdtGZDpmef/FVKtaUU1hUCAi0bIYTjj0cSZK2eXdyuyWcEAJVUUgmU7w8cTKBQMAZ4xQKBrnwvFO3KBdk2QiWVtej6WYtpqYLZEXmhKE706lVfovHr6mP8fPycr74bTGf/baEReW1KJJE2O8FSRAJ+EAInvr0W6b9vpQHTjqYXTqVrjeWsn82bd4yLn7hHZZW1VEQDoKQ0K33EE+mQZLoVlLEiF4dGNajA33bt6F1bqTFcy0or+H5z38AYaYFMprO0qo6hvXs6LzHzb2/l150JuNfeo3Row5g8MBdEULQ0BDlqecmEAxHMIRBJp2lU8cOjDnsYIew2zq2S8LZpU4fffIFc3+bR35+HkjQ0BDnkIP2ZccdeluP2bwFYC/DVbVRp3GrLgT54SBhvxfNkvplSUaRJUryIpTkRdh/h240pjN8OmcRL037kWlzlyFJEA540YWgKBxkcUUNY+4bz70nHcxhu/ZGs9TQ5mR75ZufuWL8B0hCUBgJmZZZloim0siSxN79unDisJ3Zo2dH/GvJ/LohTGsvSUT8PnICPuKpDD7L0qyoqd+ie6soZiv3XXbqy8jRB1qbl2ndnn3xNRYvWUZhYT4IQWOslhMvPoe83Byn7aBLuG0xcLXihJcnvomQnI6lCGFw2slHObv0FjwjANWxRmc0sK4L8oIB8kJ+VFluYR+EaKrkCPm8jOrfi1H9e/Hpr4u4+91pfLdwBblBH7qhE/J50HSDc56aRCyZ5qRhO6PZAxllmSenfs+1r35ETsCHjGTl3MxrGdS9PZeP3IPhvTq1sIiAk4xXZAkZc0xVfshPbtBPQyIFmNNYq+OJFpvKlngRzz95D7m5EUBQXx/lkSdeIBwOgRBkM1nalJRwzhknOJvR9oDtjnC2CLJ6TQVffDWTcChsxlupFN27dWafvYZZapm8BQQ2v0aTaTOxLJkWLhLw4rGbnK5FeMUeyGFZXFmS2LtPF/bo2ZFHPprBve9NA8Mg4PWgyBI5AT+XvfQ+XlXhmEE7APDiV7O5duLH5AcDpssnSaSyZjL5hiP34bx9B6BYx17MkcbrH75oX5vPoxIJeNCF1Z5dlokm0lssZtiPLSjIc0453H3/EyxetITiogKQJKLRGBddcAYlJa23qzkD2x3h7MOln342jYrKGgrz8wBBsjHByIP3JRDwb7F7Yy/FZCaLbH1nCEHA43FIvqEFa1sq273zKAoXHziE3bu0Y+yzb1PeECMSMMWP3ICfS158n/aFeeiGweXjPyA36MdAoEgSsVSG1nkhHjl1FIO6tbfKyCz1Utr0RiRJEgGPxzycKptWJ5HJ/iEL11xVnTd/EQ89+iy5eTnohkE2q9GhQzsusGLl7WmM1XZXS2kv/E+mTjM/aEuS9/r9HDbqgD+8uGx3TVjyggGoVgy4uc6pIkvmURvdYHD39ky67AS6tCkins6Yrp8k4VMVzn32LcY+9w4BjwpCoEgQS6bp0rqASZeewKBu7dF02+3csnejyFaqAhmsPpT/6/2++tpbicXMwmZZlonF4lx60VkUFxU6xQcu4bZRd1JRZBobE8z8bjYBq7Qonc7Qs2dXdrFq+f7ojqtY8rsd/9lxmrRBdXP9Fk9VZDTDoENRHq9ccDRlBbkk06al8aoysUSaaDKNRzWn1TSms5QV5fHyBUfRoSjPFFY22N5g43ZaN2vLnCmrTtnZH7BuiqIw4dW3mPTWFPLz8zCEIBaLs/NOfTjr9OO2/R6U2zvh7N36p19+Y+my5XitzsKpVJqhg3fH6/U6MccWEdn6GvB5zQVrCGQgmdVaBnnrWeLNBZQWvr5skq6sIIenzzrMLOcyDIQleChW0jyrG/i9Ks+dczhlBbktVMwW771ZV+SNxaHJjGZZRbPqJOTz/KH7LMsyVdU1XHntLWbhsm4gA9lMhltuuBK/379dTc3ZTi2cqdB9+91s0omk48IhywwfNvAP7eTNFc2coK9pOo0kEU2kHUVRrOdvqmIJc0SVJDnq4Tqk0w36tWvNLUfvSzSVQZZMxdMknkw8neGO4w6gd9tWGySbPclUkqAy2riOAmt/l85qxFJpFElGMsAwdHKD/i1WbW038errbmfFyjX4Az4URaa2to5jjz6UAw/YC03TtsuBjNsV4SRLev5+9s9IioxAoOka+Xm57LKT5U7+gR3XXoqtIiFLLTRd1/rGpCWxt/Tl7P+tiSe49e2vWFJV30xNbLmwbffy6IH9GDOgL3WNSVRFRlVl6hoTnDB0Jw7frc96yWZbT0WWWVJVz01vfk5VtHFdAln/X59IUZ9MOUQwBBTnhLZoI9KtxkqvT3qP58e9SmFBPkJAOpulpKQ1t9/ybwzD+Ns7nbmE+7utGzgHIX+ftwiPzyy/SiVTdGhfSocOZS1IuSW7uY2ywlwr/gFVkahLJCmvj6+zYO2DqD1LihjSvT1jHpjAi9N+cnJja7uYsnVy4MYj9qYkP4Jm6GQ0jY6tC7h+zF4mqdbaKAzLXZMliRem/cTh909kaM8O9Clr5dROrr0BrKqL0pBIt8gbti/M22whyS4oWLFyNRdfdgPBYMApIIjFG7n9lmusAmaJisoqksmUS7ht2J8EoLKqhtVryvF6PCAJ0pk03bt2wqOq1kHQLSObLMtO0rZL60J8Hg+GMMWGRCbLgvLq9bpkths5vGcH7jhmXy584T3Oe+4dGpJp63eixWMNIWiVE+Lfh44gkdFJazrXHbYnecF1YyHbhayNJznzmXe48MUp3HHsPozo3cn5XYv3YW0Hv6+uIpnOosgmYX1eD51bF1iEkzbpVttDRM4493LKKyrxeb3mrLy6Bo4+cjQnHX+kdfJbcO6F11BZVb3F7qpLuK1FMLE+1BUrV1NfH0O1cmToGj27dzU/eGPzeyLqukm2md/PJpUyd+ourfLJDwbQDd05CTB76ZoNq5pWjLZv3y48ePJBPPP5LI64/xUWVNQ4R2yaP1Y3BEcN7MsunduyS6cyRu3Sa53jM3a519zV1Rz+wETGTfuJx049mP36dkHTjY0mvn9cVm4ejxESWV2jKBykq004adP3Q1EUbr7tAT764FPy83IwDJ1kOk27slLuv+sGxwI+/tQ4Jr32FvHGhEu4bd3CLV+xilQ6Ze3yEkgyXTp3WGvpbRxmwC8zfsIkDjz0ZOrq6s0YLidMx1b5ZLIChIxPVZm5cMVGD3DaMdpJQ3fi/P0G8M38FRz94Kv8tKzcIpmxjpJ4/eEjuO6wPdchgv063y5exdEPTeSHxau4+ICBHDeo30ZTBYosk9V1vl+8ykrWC9JZna4lhRSEg5tsW2fHbe9/OJWbbruP/KJCNM1UaJPJFA/fdzNtWhcjSRILFi7m+lvuRfZ5WbJ0hUu4bZxvrFy1BqEbVv8Qgcfro0P7ss3axW2yqarKyxPf5PRzLqWhvoFf5vxu3kxZYkDXMjK62egn4FGZu6qKuaurWljZdRa85TLeOGYEu3YpY2V1Pcc/8hq/rqx0LFtzQWf3zm0Z0KWsxc9ssv2wZDUnPvoGa+qiDOpWxn8OG77eGK+JpGbG7cdl5SxcU2MWN0symi4Y1K29+RhhbDJuW7R4GaeffRl+nx+EQFVVaqtquPj80znkwL2tRrSCcy76N/FYAiErrFq9Zm09ySXctobyiipHRTEMQSAQNFvPsel6QZtsr096l1POvMTMLxk6X06b4TxmRO/OeDxmM1NFlmhMZXjnh983upPb7mfE7+P2Y/bB7/XQkEhw0mNvsKI2iiK3FFLEWmqmrUQuqqzllMffJJnOEPL7uOPY/Qhabeg2/N4EEjD5u99IpbNImK8V8KqM6N3ZWiTSBuM2gEQiyYmnXURtXT3+gB9Fkamra2Dw0IHc8t+rnBTArXc+yNSp08jLy0HoOuXlVa5osq3CXm+1dfVWewFz5w4E/OTmRDZJOHtox5QPP+OkMy4hEAwiSWZ//E8/m0Y2a1aC9O9USudW+aSyWYSAoM/L5B/m0pjOWGrjhuI5M2Yb2LUdZ+61KxnNYE19lLOenkwyo7VY4M3b9dk/i6XSnPX0W9QnkqSzGufutRs7dyixLN+GCSNLMjXxBO/N+p2w34sQBslMlp5ti9mhfRun6Hl9f2vHsedccDXfzJxFbm4OQggymSxFhfm8+PT9+HxeFEWhqrqWR554kUgkbLqbkkxVTd2WePIu4bYyypkLM9YIluwtdINgwL/egfDrkk3hq6+/5diTzSY+Zh7JPOFcV1dPvDFhWkyvh/36dSWR1pBkiYDXw6KKWl6bOceS/Dfsntlq5KUHDaZLmyJ8qsK3C1dy/RtTnd+tTwySJYlrX/uUOSsq8MgyPUqLuPCAgdbv5I0KSZIE46f9yKraBryqgiRBMp1mdP9eqIq8weu147b/3nIv48a9SnFRPppVWZNMZ3jmiXvp0qUjmqaZGwTg9apm8YH1urF4fHvj2/Zn4RKJpG3gEIaBz+czp7hsQhCY8+vvHHnc2ei6hkdVkSWJZCJJq+IiXnv5CfLzcp3FefSgfkRCPnRhdusK+jw8+sm35vEdK6e2YddSEPJ5uXr0HsRSGq1ywjz3xSze/3F+i3jOjr8UWeatH35nwvRfKI6ESGQ0rh49nIDXHvm0YbLJkkR5Q4ynp35PxO83T2FrGq1ywxy+e58NWn3btR43/nVuuOkeCgoLyGayqIpCTXUdt9x4JQcfuLfT3xNA9ahmzxhrOo6ERNIqCnCLl7dhaJpm5ZRM905VlQ2e7G6eyD30yNNoaGjA7/WBMHsp5ubm8s6bz7PjDn3M6gmrCVH3NoUctFM3GhJmTi3o8bC4opb7P5i+QUvVXDE0hOCQnXswvHcnGlJpQn4v170xlbpGc7OwK0hkCapijdz4xlRy/D7qE2n27N2JA3fs5sR1G7duEre/9SWVDY14PSqKpBBNpjliQF/a5EXWm7OzXetPpn7F2WOvNN1Iq3KkqrKK0049hssvOWed/iR2UyUzajRf23bD3RhuG5crJaca0ayv3FC7cUmSiMbijDn2TJYsW0koFEQ3dDKZLF6vl0mvPsXOO/U1J+w0W9wCGLvfQII+82yZLgzyQwGemvo93y5auY6lWp+iKgEX7T8QQ0DAaxL2wQ9nOIS1hZD7p3zD8up6fKqCEIKx+w/YpPJnl4G9N3seE7/5hbxwAEMIMoZGq7ww5+w7YL2FxfY8vFmz53DMiWNRZHMij6Iq1NbVseeeg3n0gVvW255C2P91CksF22PDuO2OcKqqmrqcACSBpmnrjFSyKyaEEJx8+gV89+0s8vPNvhvmzIEME158mAG77bzO6CpZMtsc9Cwp4pThO1PbmESVZdumcsm496lPpMyBhRtKE1i/G9azA4O7lVEfT1IU9PPiV7NZXFlnLnJZYt6aasZ//SMF4QA1jQkG92jH0O4dLOu2oTSASbaF5TVcPv4Dgl7V6tAsU59IMXa/gZTkRdZpi6dbh3IXLlrKYcecSSKVxOf3IUkSsViM7l07MWHcY/h8vvW6ic4gyGZiz7Y+C267Jpy9tgMBP8Iwz6nIkkQqlSKTzqy1OExX8rKrb2LyWx9QVFxENmu6orFYnGeeuJd99xnuxDLrih+my3bpgUPoUVpE3DrLFvR6WFBew4UvvOdc0IZ2eSFMuf6UYTuj6zoej0q0Mc2jH890RIaHPpxBPJlBlU3x5pQ9dtnoc9q5uupYgtOeeJNoIokqm0JJNJlkSPf2nDFiN+d4TXOyKIrCqtXljD7ydMorKgkGzFME6XSG/II83nz1GVq3LnZOea+NTCZLNqs5wbRAEPD7Nnq9LuG2bsoBkJsbsQpzzUawiUSSxkRiHUXyyWfGc9+DT1HYqpis9bP62hruuv1ajj3q0A2SzdndBeQEfNx13IGW+yjQdEFBKMD7s+ZxxSsfmmmCDSw4e9Hu268r3UqKaExnyQ35mfz9XCqjjaysjfLurHnkBQPE0xl6ti1mnz6dzWM761nwWrPelcc/NJEFq6sJ+czjRFndIOjzcNcJB1ldopuUQ3vzqa6uZfQRpzJvwSJyIiHz7zQNSVV57eWnrD6e6/Ymsd9bMpkknck61yYMc2Kqa+G2cQtXUFAA9kFOWSGVShONxpupbwpfTJvBxZffQF5+rmNdaqtrueCCM7n0onM2SrYmwph5tSHd23PdYcOpjiWc821FkSDPfv6DQ7r1nRCQLIsU8KocsnMPGtNZvKpCVTTOpO9+4+0f5lLXmMCryjSms4zcpSc+j2qeRVtrwdtu5LzVVRxx33h+XlbudAWTZIinUtxzwkH0KClqIZToVixWV1fPyDEnM+unOeTlRswxw0KQSqV56dkHGDp4txaK5PoQjcZJpzNWWwvAEBQV5m8y3nQJt5WjTesiR5aWZZVUOk1tXZ0T361eU87Jp19ozU0zR0DV1tYzatSB3H/nf7eow5RdC3nuPgM4ZXh/KqNxPFbtZFE4wDOffcs5z75NWtPWewjVVvUO2aUHQa9KRtPIDfp5/otZjJv2I7lBPxldI+TzcPDO3VvETvYcOrMVnsxb38/l8HvGs7i8ltygD81qLlQdTXD9mL0Z1b/llBzdKnSur29g1BGnMuPbWeTn56FpOkJANBrj6cfuYtTB+250BLNt4aqqa0il003WV5Jo06bYtXDbKuwYvm1piXn4VJgupabprFy5BsMwZ2Gfds6lLF++yup3IojFG+nTpycvPHUfkiwjSfIW5Y1kyZT57zxufw7drTeV0UY8ioRmmE1bX5s5hyMfnMjq+ph5eqAZ6WTrRHqfslb0LmtFYzqLT1VZ3RBnTX0cv9dDIq3Rp6wVPUuLHXVTb9a3srIhziUvvsvZT00imckS8plNZpGgKpbg34eN4Pz9Bq5LNkWmrr6BkWNO5evp31FYWICu6UgS1NfX8/B9N3PicWM2ae1t67V8xSq0bMaaTweSotC2tKTFZ+MSbtuiHADtykrMM2u6bh4WFQYLFi9FlmVuuPkePnz/UwoK89E0nWw2Q9Dv4+XnHiIvL9c6/yZtMdHtxf/46aMZtWsvKqKNqIpMVje7K89YsJyRd4/j6/nLUWXZbOZqrVTbxdujV0cymnnsR5VlVNm0fylNY4+eHU0LKZosWiKT5emp33Hgbc8z/ssfyfH7nHZ5mq4TS6a47dj9+dchQ9cimzkLr7qmlkMOP5XpM76nsKjAEkMk6mvruO/uGzn3rJM2y7W2sWDREjDMlIxu6AQCAdqXtV2voukSblt4o3IT4XJzw2i65hy9rqmt45uZP3DrnQ87R0tkWSIWjfHog7fRt08PK0b5Y7fLFFEEXlXhqTMP5bihO1ERTTiNgnKDfirq4xz94AQe//Q7p3uzIYTjVg7r0QGvRzFbOFiENISBT1UZ1rOj44LWxBM8PfV7Drr9Ba555SNq4knyw0FrAqpEtDGJT1V55uwxnL337ushm8LqNRUcOOpEZn77A4UF+eiajizJ1NXWc/cd13Px2DM2m2z2fZ83fxGSapbUaZpOQX4uZWUl2x3htptEiP2htm5VTGlpG379bR4en5dAKMhnX3zDRx9/ic/nRUgSqqJSU1HFJZeeyzFHjt6inXxjry+s6o+HTz6ENnkR7nv/ayJ+LxLmhFRDwDUTP+Kn5eXcddz+hH1ey8WU6FvWmpK8CHXxBDIyCMhkddrkhulT1sqR2k955DW+nLuYvFCAgnAA3eyngK4LauMJhvXqxF0nHEi3NkUtyGars4sWL2X0Eacxf8FiCvLznM2nxiLbvy46y6k22bRQZaYX0uk08xcsxuv1ghCkM1nKykopKixwLdy2DFvi7tWzG9mMmXvz+XwsWriU5StW4ff7UGSZaDTG4CEDuP2mazZrIOOWWTozR3ft6OE8ePLBCCSSGc2a+wbF4RATp//M6HvGs7CixnI9DfJDfjq3KiCd1ZBlkGSJdFajS+sC8kNm8XVFfZwF5TW0ygnjV1SEYc5LqIsn8HlUbjxqX9781wnrIZspevz486/sc9AxzF+4hNzcHKfwuLa+gfvuuqEZ2Tbvfthu8eKly1m5ag0+r5l3y2bS9O3V3ZrBoLuiybabGjAXwK677GAOOsQsYPZ4VDyqBwysiZwRnnrsHrxerzUo9M/bgU3101Qkjx+8I5MuOY52hXnUxZN4JDNtUBwJMmd5OaPuGc+0+cvxKKbw0rOkiKx1JMY8pW3Qq7RJ6VtUWUtjRsOjKGi6QW08QSab5ZghO/D+Vacwdv9BTmlYS8um8unn09j/kOMoL68082y6bo2YivHIfbdYbuSWzW+z+4DOmj2HaDRuVfkAhsGu/Xfc7lIC2x3hbOIM3H0XvH6/s7saQmAIHVmRaWiIcft/r6J3r27r1Ej+mbAVyV06lvDO5cdzwE7dqYomkCXQDEFu0E88meG4h19l0ve/IUsSXVoXILDOwln5u56lRc5z/rqyirp4krpEGp/Xw7FDd+TtK07mwVNG0qlVfovJOeZ5NpNAL73yJqPGnEpjY4JQMIAQgqymkUwmefbJeyyBZMuHJdr71Fdfz8TuaKHrOoFgiN3679QixnNjuG1YOOnXtzfty9qyak0FPp8ZVyiKQm1tLSMP2pezzzjBWYx/6c23ipiLIyHGnTuG297+kvve+5qw3wdI+DwquqZz1lOTCXg99O/U1jxNYLVF8HpUOrYqsOI3WLimhoFd23HU4L4csFMP2hfmOhuKTXLTwFhqpqJwxz2PcvV1txOJhFEVk8hpqzflxJceZ/TI/f9QDCuse5pOZ5g+8wd8frP1QjqdpUun9vTu2XW7i9+2O8KZMYNBOBRk2NABPPfiRAJ+H7okyGaztCou4t47b/hbF0Lz9glXj9qDzq3yueLlj9A1Ha8qIcsQ8no4/9l3uPCAQRRFgiSt0+Mhj4c2uWFngV916DCKI03lUrohHBe2KY41lUhN17nw0v/w2BPPk5+fZx2ZkYnH4+Tn5fLq+CcYNnTAHxaM7KNN38/6mfkLlpi1lxaZBw/oj9/yMLa37svbVwxnuTm6rrNi5Wo8qmqeiZMVYg0xjjpiJF27dPxLXcn1fgiWe2h3WH557JEEvSqptIYk4Zyzu3/KdLN+0do4Aj6V3KBVnQ8O2XTrpIM9cceGXX5VWVXDqDGn8tgTL1BUVIghBKqiUlffQIcO7fj4/Qn/E9nsew0w6e0PSKdSVvs980r3329Ei8e4hNtGYViV7BNefYtPPvqCnEgEwzo24vP7+WbmLNLptDM292+1vjTNEhjSvT3jxx5JyO8joxlIsowiSWZ8pxtI1kjjoM9L0Dmt3nSSXJHldTor2zHYD7N+Zvg+Y/jgo88pKipA0zQ8HpXq6loG7LYzUz94lb59em629L8hd1JVFBoTSd77YCrBQABhCNLpDGVlpey5x6AWLq5LuG1UoZRlc1TVrXc9QiAcMlU06/xaKBRi9uxf+PzLbwCpRQvzv9XHV0zS7dKxlBfOPRzZitkk6wyfqZeYie+AR8XrURzGrs8Nts/1qarCxNfeZp+DjmHJsuUUFOSg6RqKqlBdWcNRR47i4/deoW1pm/85frXFmY8+/pz58xcSCAaQJJlEIsHeI4aYyXTd2O7it+2KcLZQ8MwLE/jt13lW33vdUc8kCYQk8cyLE//0VMAfJd2Aru24+/gDiKfSSM4scpxcnqoozgCP9V2tfTZNliX+ff0dHHfKWHTDIBQMYOgGhiGoqa7l8svOY+K4RwmFgk7s9b+6yADPvDDBvC4hEJJAlhWOPmLkWk6nS7ht1ro1NER56NHnCIaDZkrAKl6WrLxYTiTEBx9O5be5883Sqn/IyjUn3Zjd+3DSsJ2oTaTM0jLrDB1i40W/dry2prySQw4/mVtvu4/c3AiKophJ80yGbDbD44/cwZ3WRJs/Y/yvbbm+/+EnPvn0SyKRMIYQJBIp+vXpyYjhQ6zWe7JLuG0V9iJ4cfzrLJy/kIDfj7AawRYVFTgumaIqxKIxHnjkmY121/q7YCuY1xw6nHaFeaSzOk1NQQSaYTgKp2hmyQ3Lhfzsi+nssc8Y3v9gKoWtijB0s915fX2UgoJ83n3zRc4+/QRnCOWfZdUlSeKBR58lnclYw04kUo0JTjj2MHy+Pzb00iXcVmTdFMWs53v6+VfwBQMIYZhz4fLzeOm5hwhHwmiajq4Z5OTm8Mqrk5k7b6EVP/1zVs4mfX4owFl77UpjJosqW/2vZIl0NktWayqN0mwXUpK49Y4HOfiwk1i9poKCgnx0XVjxWjWDB+7Klx+/yV57DnEs4Z9BAPtYz8+/zGXS2x+Sl2u2Dkyl05S2bcOJx48xF52yfVq37YJw9iHMDz76nF9+mUswGECSobGxkcMPPZAhg3Zj5MH7Eo83IisSqiITi8a47c4H/19YObsNw5ED+lCSFyaj60iyZM4qT2dJZLNm1YhmNvlZvGQZB446jn9fdys+n9csyLaaItXW1XP+eafx8XsT6NSx3V+W3L/p9gdJWclzRVZojMY48bgxtCouMuPK7dS6bReEsz/cF156DUk2x+5msxq5uTmcc/rxCCG49IIzycvPI5vV0A1BXn4uE19/m+kzf0BRFHT9n7dyRZEQA7qWmS3TZRlFUWjMZKmNNppn5FSFV16dzLC9D+ejT7+isLjIOWQbj8VRFIVnH7+Xh++/BZ/P+6eII2sLNIoi8/HUaUx+50PycnMwDEEmm6VVm9ZccO6p2+VM7+2KcPbAxMVLlvP5tBlO05pYLM5++wynR/euaJpG1y4dOeOUY4jVNaCoMpLVJPaqa2916i3/SUtnCLOUa2C39qbkLgQKErFkmgQqDfUNnHrWpRx/ygVEY3Hy8/OsfiQKNVXV7LBDLz7/8FVOPekodKso+c8ULcx7I5FOp7nmP7ehWuOcFcUsKDj7jBNo27bE+Txcwm2zhDNJ8u6UT6irqXMqSwBOPG6MQyIhBJdfcg5l7ctIpTIYCHJyInw1bSaPPjnOGlX8D1o56xhqz5IivIqMns2CBF5/gMeee4UR+43h+edeJj83B1VRQJjxXH1dA+eefTKff/Q6O/Tr/afGa+uL3e5+4Am+/+5HwuEgQhik0ik6de7AxRec8aeT3CXc/8c3Z33AH378OapHBUkilUrTtWtn9ho+xHLFzE5XrYqLuPbqi0k0xPEoKrquk5sb4fqb72HuvIWoqvKPCSg2P1rnhgl6PaB60GNRMl99yFO33sHchctMFdI641ZbW0ckFOKl5x/i0QdvJxQMWoPs//x4TdfN5/3xpzncdufD5ObnomsaqiITj8X5zzUXU5Cf5+RBXcJtw+qkLEuUV1Qy+6c5BAJ+JMz+iPuMGGK2LbfkadmyYGeceizDRwylviGGoiioqko8HufM864gk8muM5ft73wvuq6TEwkTiOSQmD+H2vcmEl/wK+FIiIDPC8Is96qpquGgA/bi66mTOfaoQ/8SF7KFKymZU07PPO9yMlkrDSAr1NZH2W/fPTnp+CP+1EO8LuH+H8dvALN/nENFRRUej8fsRanI7LPXHs2mC1gumwSKovDgPf8l4Pej6Qa6bpCbk8PX02Zw1bW3WgLK33tC2a4WURSFpUuWUv7+G8S//hSRzaL4AghdR1YUGqIxFFnhvnv+y7uTXqRTp/ZONf5fZVl0XUeRZS698ga+/362U5ua1TSCgQD33vkf5yS7i23ewplfZ/34C0Y2iyzJZLMaBfn57LJTXyRaHluRZRld19mhXy9uuO5fNNTVo6oK2WyWgsIC7nvgCZ59cQKqqjrzq//qDcNWErOZLHff/wSHHnwMqSULUf0hJMVjniIwBDUVVQwZvBtffPw6F194pnmg1vhrrUrWOknw+FPjePzJcRQUme3gVVUhWlvHTddfRp9ePTbY+ny7hdhGoWmaEEKIE04ZKyR/qShqt4Pw53cROw86QGSzWSGEEIZhtPgbwzCEpmlCNwxxyJhThRxqLwpLe4u81j1ETqsewpfbUXz86ZdCCOE8x58N+xpsTPlwqth96CECX1sRKe4h8tr0Fvmte4vC0n5CDrYTua17idvvetj5m2xW+8vvrf3ep3z0mfDmdhH5bXqLvNa9RGFpX4GvVIw+8jTnM1jrFm/32Ga3HntXXVVegeLxIGEOlOjYvswRStZ2tezyJgl46pE7aFdWYg1wlJFlGVVROebE85j14xzL0ul/5saHZsWUimIOgDz2pPMZOeZUZv/0C4WF+SiygiJLZLIZampq2H+f4Uz7dBJXXnY+sqz8ZcJIc9hn5L7/4SdOOOVCfF6PFQcrNCYSdO3SkScfucPKubnu5HbhUtqz0wzDIBqNoyjmuS5D12nTurgp4N8AUQ3DoE3rYsY98wBC4OS+fD4fiWSS0Ueezpzf5qGqyv/sXtqCiCRJqFZPyMuu/C9D9jqUia+/TU44RDgUxBAGkgQ1NXUU5Ofx5KN38v5b45yemZL01xcE22T7Zc7vjD7yNJLJJF6PalW6aKiKwrjnHqJVcZE1gcdl23YSw5lkymY1MplsU6wmBAFrzNLGxEZFUdA0nWFDBvDYw3cQrY+aRBQGwWCA6poaDjr0ZH78+bc/HNM1J5qiKNTVN3DrnQ8xYOgh3HPfYyAE+Xm5ztCRWDROIpHgrDNOYMZX73Dmacc7JVt/tVVrTrbZP/7CQaNPoLa2Hn/Ah2aYHaxj8ThPP343A3ff5X9qmusSbmt+c4psCQeWnC8Mpx/lpmBaL51TTjiSW2++htqaehRVRdPN82RVVdXsP/I4vpw2Y4tIt7br2NAQ5YFHnmXgHqP493/uoL4hSkFRodl9GUil0tTU1jFs6AA+eu8Vnnj4DkpL2jSlNP5iqyaake2raTM5YNTxVNfUEgwG0DUdRZaoq6nl3juu5+gjRm10sIeLbZRwdmzmUVVC4ZAp5QuBJMtUVFZZrqO0eaTTda6+fCxXXXkhNVW1eFQVXTMIBv3EYjEOPvREXn3jnU22IzAMo4XrWFNTx933Pc7uww7h4n/9h5Wr1lBUVGD2wrQGLNZU19CuXSnPPnEPUz94lT2GDnTyan9HXsswDGd+98TX3+KQw08m3pggGDRHLyuqQm1VDTf853IucvpWqi6rtkuVUteFEEIcefzZQgq0FYWlfYQvp6Pot+veIp3JmIrgFqqGl119i8BbKgpL+4qCkj6iqKyfiBR3F8hF4l9X3SgaojGh64ajftp/21wNXbJ0ubj+v3eJTj0GCLwlIpDfVRS07SPySnqLwrb9RE7rXoJAW1HSaRdx0233i/r6hqbnst7T34Hmauf1N90t1HB7ESnuKfJLeovc1r1EQUlvgaeNuPbGO83Hu4rkZmGb3Y6EIUCGHfv15rVXJwNm/DZv/iJmzfqZAbvvslm5Kttt03WDu269Bo9H4bbb7kNSPQhNIxgJ0W+XHamsrKG6upawZVFtl9F+/pnfzebZFyYw+a0pVFZUEQyHKCgqtFxdCV3TqI/WU1hcyCUXnMXFY0+nfTtzuoydwFb+BsnPLhhQVYUVK1dz3oVX8+57H5NfUGAOEsEsNautq+eWm67mmisvdBLgriK5Gd6X2EYHLNsFtTO/ncWwfQ4jFAohyRINDTGOOOwQJo571EnUbk4lhilQmIdZ77r3UaZPn8mIvYYzeOCu9OvT02wouxaqqmt4b8pnvPzqZL6e/h2JxkbCkSBer9cpt8pkssSiMfLy8zju6EO5eOwZdOvaySGaLMt/Sw2iKeI0CTAvT5jEVdfeyqrV5eQX5KJlTRcync6QzWZ58N6bnNPif9c1uoT7/+8uoxsGw/Y+jB9m/UQ4EgHM8bf33nk9F557qin7W2e5NrVo7FrKjQkV0WiMr6Z/y6TJU/jks2ksX7kaVVEJh4PIsowwDJAglU6TiMUpalXM0UeM4vxzTqFXj67/DNEMwzxlAMxfsJhrb7iD1ye9RzAQwO/zma30vB5T0MnP47kn7+WgA/b+Q+3PXcJtw4SzXbE3Jk/hiGPOoLC40ExWS9AYb+TKf53LdVddjM/na2bFjLVSBuZZLzvPtT4SrF5TzjczZ/PBR1P5/MvpLF6yHEPXCYWC+P1+kGRzrDWCxniCdDpN+/ZtOe6o0Zx52vF07tTBud6/Q3l0BJFm4ktdfQMPPfosDz36LDW1deTn52Ho5uYgSxK11TXsNqA/Lzx1P716dnPJ5hJuwwtLlmWOOvE8Xnv9bYqKC8lmsiBDQ20d/fvvyPlnn8oB+42gpE2rTT5fMplixarVzP19Id/P+plvv/+ROb/Oo7y8EkPXCAYD+PxeZ2AGkkQ2q9HYmERRPey8U19OPn4MRx5+MMVFhX8r0ewNpflr1dU3MG78GzzyxHPMn7eQSG4OHo/Har+gkkgkyWQynHPGidx567VmOmA7bFHuEm6zCWf216+prWPvg4/j559/pagwj0w2i6IoxOONZNNpStuW0q9vH3p060zbtm0Ih4IgBMlUivr6BtaUV7J8xUpWrFxNeUU10Vgjhq6jejwEAj68Ho+9qgEzd9WYSKKl0xS3bsV++wznxOOOYO8RQ9exDLpuIBBOy/M/y5W0XWBDmM/dnNALFi1h/IRJjJ8wmYULFhMI+h0y2dU29XUNdOvWmTtv/TeHjjygxQbmwiXcJq3cipWrOezoM/jh2+/JLSpyrJAsSWQyWZKpDLqm06zpHAjD/FaWUBQVj9eDx+vFoypIsuI0YBVCkM1qJBJJtEyGcE6YXXfegcMPPYhRh+xHh/Zl61zXr7/Np21pG/LyctYloBDNGtJKTQqgJDW9ZjOCC6sNA0I4pW1rV3tU19Ty+Zff8Nqk95j62ddUV9dYbq/Pch/N12loiOL1eDj91OO44dpLrU7JrjjiEu4PkC4Wi3P5NTfx7AsTyGo6kUgYr+pxipbNhdyy1yMI63dWi2ZMRU/XddLpDOm0OS+8qLCAnXboxb57D+PA/fakX99e61xHfUOUt9/9iJcmTGbGzNm0alXI4AE7s9eeQxi4+y507dLxT0seZ7JZFixcwjczvueTqV/xzcwfWLFqDUgSkVAIj6epiFtCIhZrRDcM9t17KNddfTGDB+7aIhZ24RLuD5EOYNr0b3noseeZ+sU3VFfXAOBRFVRVdoZhSFaLOkMIDN3sZZnVdNB1JFkmN5JDx47t2LX/jgzfYzBDBvanU8d2LRVAi5Q//fIb77z/CZPfnsK8+UtQFIVwOEg2q9OYSIAwyM2N0LlTR/r07sEOfXvSo3tnytqas7BzcyMEA4EWaQzTqmZpTCRpaIhRVVXDshUrmTd/Mb/OncdvcxewZOkyovUNSLJMIBjA5/dZk1+bzgDG4o0IYOig3fjXxWcz6uB9/3a11CXcNoq1pf2ly1by5bSZTJ85i7m/z6eiooJorJGMVXOpqCoBv59IJEJxUSEd2pfSrUsn+vTuTu+e3ejUsX2LmMzOZ8lykyu4dPlKLrz0et6d9B5gECkswO/zmt24RFMpWlbTSGcyZNIZhGEgqwp+n49QKEgkHDLdP58XRVXNRkGaTiqdIh5PEI8naEwkSaVS5jhlRTb7Uno9pmvZ4rUEqVSGRGOSUDjEnnsM4szTj2f0Ifut9x65cAn3p1g7WPdISyKZJBZrJJVKIxB4LMKFwkF8Xu96n8tuu2Cem9uwNZj94xxefPl13nn3IxYvXY4wMFVNnxfZcdnEOqqiruvoumGO1hKi6aiDJCFbsaWiyCiyYhY92xZwrbgwlU6RSiSRZJkunToy8uB9Oe6Yw9h1lx1avBfXfXQJ95eqmIYwzJYLm3CfmufpbEFjc1RF+xbbj2toiDL1i+m8/8FUpk3/jmXLV5JMpJAVGa/Xg9drtk9ABmk9c3EEIJnpwWY/aKKYYZjJ7GwmSzqjYWga/mCAjh3KGDZ4Nw4+YG9GDB9MTk6kxftyieYS7h9xOZvEP9FCFfxfY5m1k80AjY0JfvplLjO+ncXMb2fx69z5rFpdTiweR89qlkIqIyuyJe1LSMiWsGOWm5n9T3TroiVUj4dIJEzb0hJ69+zGbrvuyOAB/dlpx94Eg8EW1uzvSrS7cAn3j5LadmnXtiqpdJoVK1azeOlylixdwYoVq1hTXkVNbR2xeJxMOoOmaeaoZI+K3+8jEglTWJBHSZtWtCsrpVPH9nTq2I72ZaVOFc3a7q8rhriE247JJ5w+mn+2tTGtn7AsmeSSzCWci7UJ2PTP0UY2GC9u6eNduIRz4WK7gRstu3DhEs6FC5dwLly4cAnnwoVLOBcuXLiEc+HCJZwLFy7hXLhw8efD7UvdDM17gChureEm79WG6kGbwy4t+zPL1uzn3Bq7hrmVJuCcMXOr5jcN3TCcZkcbI6PdiPfPbIjUvFGt61JuzTfBOqKSTKb4de58xk+YRHlFlfNBu2iCbflraur44qsZvDH5/XXukSRJTiuIpctW8OQzL/H5l9841ukPWQbrOQFmzf6FW+96ZKv8jLZrl9LucfL1N99z6+0PsHTFSlauriBaW8+330yhTetiq3uW61ra9+H+h57mjbemsHp1OYsXLaXfDr0Zc+hBLRZ+RUUVjz/9El9M+4bf5y2kfOli/n3Dtey5xyDLvdyy1wVYtHgZL0+YxJSPPueXOb/R2BDjwH2Hb3Wf0XZOOPPDn/v7fN5/+21CRW1QVYVQbqTpA3eNmnOvFEXio6lfMe3Tz8kraUMgFCAQ8CGEgSTJzqnxpctXceMNd+AJh4iEgijhfKLRqGWpttCFtdzIye98yPXX/odAfhsCAR+ablBRVb3VWbjt2qW0P/z8/DyUSD5+q6NVNmsOrHAZ18LWANCurBQlFEJVTIIlkyln1rltZcratqG0Y3vCoSCyJGPoOpWV1fwRxtkP796tE56cVoTCISRJIp1OU1FhE86N4bYq+HxeDGGY8YUEuiFIpzOujWvh2plf/T4velYzO4MB2WwWzTpFbiMnJ0IgECCTzpodpWWZuvqoEy9v4bYIQHFRIbKM2ahXkkAIamprXdFkayWcLMmAFQsYxh+a2709IBT0AwbIEpIioVtdxZpbuFAwQE44iK6bXoKsyMTjjS0es6UWrqAgz+wQLXSzsZJkzkVwCbcVwusxh2/Yxsxu/rq5Qb39b3twKf1+n2PuJEzCCaNlaz9FUciNhJv6p0gyjYmEs4ltyb2yCZqbk0MwELRUTrO5U11d/R+KC13C/XNRHAAej4pkSWfS2j7UBoN5valNuN2lWQg0Tf/D0vfW4Q34rE5mZtv3tTcb+/9zc3PRdfP/ZVmiMZkglU63eJzZb1O3EtkGmmZ+v747HwoFCYUCGLo5+8FszR53Ldw/H2sINF1H05r+bXBHtdjl9TYbL2V1gtwQ3QxrN1cUxcndVVbV0BCNObkiu4X4tmX1zJvl83pBklsYvvURLi8v1/ESFFkilUiRTqUdojUfySzLMrIso6rm9xLr5uuCAT+RSMixmiARb0z8ITf1n8Q2lRaw82rqekqN1jdmyf6YPB51nUkzG3t+gDcmvcvLr07mt7nziceTeP1+OrQrY8Qegzju6NF06dxh27Rwfp9JONvKrdfxhEgkZH0jgSyj6TqpdMbalFRqamr54OMv+GbmLFavqUAIgw7t2rL/vsM5cP+9nJFZ9v1WFIVwMIjudMyGVCq91d2/bYZwdilRQzTGW+9+zM+//IauafTt04Mxhx5k7rgbmG2mKNaADGenXncp2X+7ZOlyzh57FR9/8jmSLOP3+aw25VFWrljFZ599xf0PPcnYc0/likvPJRgMbHW78Mbg1E0KaWOhHiFrvp4kmXdT03TCoSDpdJo773mMZ16YyLIVqyzyyAhhIDSNBx95huF7DOaJh2+ne7fOLdz2QCCAodttpiUylpLsWri/nWxmP/z3P5zKRf+6gYWLlplKmmGAoXPrHQ/y1GN3s9eeQ9ZLOtnZraVmtk9ah2wLFy1hv5EnsHTZCgqLiswRNE53Zhm/zwvhEJqu89//3MaixcsY99wDCOOvr4TQdcMZi7yh3wuEPVSuaZNpdg+FYJNFxva8unX9hLVjrhB2D3YhBH6/j2nTv+XWOx9m+lczCOXnUViQ57ihzZ/l869msP+oE5k6ZQIdO5Q501hDoQCGMJy4MJPVNnoNLuH+ioVmVTe88/4njDnmLFRFoagoz5wWYwXXq9ZUcuhRZzL1gwnsussO65Cu+Wgq58OTmrQTSZJIpVKccNqFLFu+gqLCAnRdR9MMYvE4QtMACZ/fSzAYxOPx4snJZeTB+yIhbbbiub5W6JvzN6blkTdhmTb1e2WTLnjTjRFIkljLiWSdmMsmm6LIpJJpjjv1QhKJJIWtW5kWTRhkNQ0tqyFJEj6vFwloXVzI0qXL+deV/+XNiU+1EGyEMC2mhNQsHeG6lH9fzCZJLFu+kjPOvRyv12smZq2xT6qqoigKkUiE+miUsZdcx5cfv47Ho65n17btmtRs8ijW7qrw4vjXmTn9W4ratEbTNJLJFOFQmKMOH0nHjmXU1zfw3fc/Mue3+WRiVYweM5KjjxhplTttnjZlL/C1h39szt98MvUr3nz7Ax669yaUtYgihODrb75j5ao1xGKNrF5TwbFHjaZ7t86OKz7htbf56utvqatv4Le587numosZM/rAdabpODNDbLFErN/CeL2e5jeYTDYLSOSEQwghSCSSpJIp8gvyKS1rg6brrFy1BlWREZJEQX4uH37yGT//8hs79OttPqfH02Jy0NaoSW21hBPCJJyqqlz/33uorKymuKiQbFYn3pigXVkJ9Q0xkqk0Ab9Ebk6EmTO+Y9LbUzj6iFFomt5itNRag3yd7+zFNuHVt/D4AwhDkEwk6Na1My+/8DB9+/R0niOb1Xjvg0+5+ZZ7ue6ai5zr3CwrLct89sV05s1fyDlnntTkam2AdLYcv3DREm654yFeffM9UtEYRxx2ECP2GGxZKMXZ/c+54Gp+nfUTSiiE3ljHDn17WoTTURSZca+8yfuTJhMoLCZZU8OaNRUbvn57vPG63neTxWxBemsTk00voq62nn59e3DGqcey3z57Uta2DbpuMH3G94y95DrKKysJBvwk4o18Nf1bh3D2uDDJUZK3PsbJW6tlE0KgqioLFi7hjclTyMvLRTfMaaLXX3sps2d8wKdTJtCpY3tS6RSSEMiqwriXX3digPW5lMJaZPZCU1WFmpo6Fi5ehtcqAdN1gwfuuZG+fXo6pU26ruPxqBw6cn++nT6F/jvvsFmunL2ADMPghpvv4dyzLuT4U8ayek2Fk9tbH9kkSaKispq9DjiGF8dNJBIOovq9PP7kC81yg03vLz8vl0B+HsVFBaihPMviNC3aktbFqDl55OVEkH1+6urq1usymtdj3iAJscEdJdt8Vro1N8HQDBrjCa65cizTv3ibC88/nZ49uhAOh8jNjXDg/iO45oqxJBqTSJIMApYvX9VMIfWaL70V60/y1kc2YUnGOosWL+PJZ8aTaGzE61FpaIgyeuS+XHvlBeTkRNh5xz48ePf1aNkshqETDAT5YfYcKiurLWWs+UB60WwxtyRkNBYnlTJdVC2rU1CQR5/ePdA0M5hXrXySnWOyJe3NSYCbj5eY8uFnTJv+LUVl7Xl5wpsM328MFRVVsJ4YUJJMgrZpXcywoQPweH0YukYwFGDKR58x9/cFSJLULGdlumB2YlnLaE6Vho1MJoumaeiajgGsXF3eYjprkwjpbEvm5PMNWODq6hqLjMK6FrMoYNyzD3DLjVcSDgWdIgEhBOlMBsMwyM3NsSyiDEgtXFNFVrCqurZa5Vfe2iybLEt8OW0mA4cfym5DDuaJp18ikhshk82gehRuvO5SZwFlMln23GMQvXt3J96YwOvzUlVVw0+//NZsuKI5vNCZBwcYwkBrlrjOyQkTCPjRDQOvz0t1dS0zv52FqipkslmnYkLXDYe0djJ3k9bNSiI/9tQ4ZMV0Ab0+L31796CwMB8hjPUW/NpW7vyzT7YKrg1U1UM8nuChx56zSCmc+5bNZpsURglWrFxjTtWxlm9DNIpiH7HxeFmwaGmLWNaZxqppzayaQFi1lPa9sjeqr7/5DtXntUfWkUgkeO6pezjqiJFks1ln47RPcvu8pvV6/OlxeH0ek6iqQp9ePVoKNqKp9E6WXAv3l5JNkmQWL17GmGPP5qeffzVnFaqmN28Igdfr5dEnXmTOr/Pw+bzmJFFVpU+v7mQyWVRFRs9kmLdgkbXrmjmeurp6EokksqwgS2BksqxYsQpJkshkshQW5NO7V3cSiSSSJOH1ebns6pv4fd5CfF6vUzHhVEpIEsuXr+LnOXNbiCAb2kDm/DaPL7+eScSuP5Qkrrj0PFRV3eDf2hZ18MD+DNh9ZxrjCQSCvPxcXnrlTX759Xc8HvPvU6kUFRVVeDweBKB4vfz8y1xkWUK1HrNk2Uo8Hg+GYRAKBvjp57msXLXGqZqx0wVLlq0wBQtAVVXqG6LE441IkkQ2qyHLMt9+N5vpM2YRDoWQJKivruOaK8Zy1JiRZDJZPB6P9XySc9/mL1jMoUedxhdffkMkHCaVTlPcqpg9hg1saV0lEBjWGTxps+Nkl3B/wJWUJHjkieeprqyioCDP2v2b+mbIksQjT7zA0H0O57BjzuSlCW9SXlGJ1+tFspoDeQN+Jr/zMdFoDL/fR01tHXff/4SVoDXHD3sDfp59YSKVVdWOonn2GcehyjKGruH3+1i2YhUjDjiSK/59CxNff5uJr7/N3fc/zunn/ouh+xxO39325byLrt3kewKY9NYUYrE4Xq+XeDzJ4AG7MnD3XTaZItB1U7o/aswospmsZVUV0pkMZ513BWusOHD8K2+ycuVqfD4vmqYTCYX46uuZfDltBrIk8eZbU5g3fyGBQADdMGPjhvooV//nNmKxuLOh/PTzr7z2xruEIxHrYKhKLBbnwUefJZlK4fV6SKcz3HDLvei6hqoqxOONDB6yOzdc+68W6mU6nWbZ8pVMevsDTjvnMgbvdSjvfTiVSCSELEtE66Ice+RoSktak8lknffrKKQYyIq00dTE/0dsNU2EbBdq34OP4/MvvyYSDmMIQSqdRlEUAgEfhm66KZqmEY3FEIZOSYmpgCUTKRSrz0YqnaFjh3YUFxeyenU5y1esJhj0m4WxkkncZCpNaUkb2pa0QiDQNYN5CxZbdYCmHJ/NZonH400ynWEmwb0+H7Is0659W2Z9/T5hSwpf32w3SZLY64Cj+XrGd+Tn5VJRUc0Dd9/AheefbsWIyiZcbJl58xcxYI+RjtclS+ZxmHZlJZS1LeHHn0xvwCSvZFnuNMGgn+5dO/PbvAVk0llUj8d6JwJJkok3JujcsR0lbVqRSmdYsGgJqaRJLCc+lSCVTNO1S0datSqivr6B3+ctwuczXcSslqV9WVvatGllvl9ZJpvJ0tAQZU1FFTW1tQghiETCZiwsK9TX19OlSye+/mwy+Xl5jiB19tirePKZcRQVFVBXX8/woYP4dMqrbouFvxKalnUSr9lMht69utEQjbN44VJCkRB+vw9ZkcjPi4CQiEVjSJKM6vEiWbGO3+9l2fIVLFy0BI9XJRTyY+iGSUgroRoM+KmorGLFilVm2CNJBAN+RyMwUxIKhYUFzfJmcrPUMFRVVbN85Wp69+y2zqKwv6+trWPhkqV4vR6ymk4wHGTokN3XUVLXu1taMWKXzh3o3KkDc39fiD/gRTd0QqEgayoqWb5iNaFgwDzvJ+HMAfd6vaTSWWZ+/yMBvx9FVZFlCS1rCkHC0AkFAyxfvpKFi5YgyzKBgB+v12NaXlUBIdB0g2DQz8IlS5k3fxGKqhDw+zGEgYSEx+Nh2YpVVkwoIax7qcoKHo9KXl5uizxodXUNHdq35bXxj1NYkO+43YCprJquCAKB6tn6OnhtdYRTVcVytVQSsVpOOeFIjj3qMB5+/HlemjCJxQsXono8BEMBVEXFH/CDJBGPJ9F0jdyciFlq5PMS8HvNyEBYhyRjjeiGYbYGUFQCfpmA34etRQthmAummfKHVSsoBFb1iUYqnUbLapBKMn/BYodw67NulVU1NDREURSFTCZDUWE+HdqVbZYKJ9GUi2xbWsLPv/xOIOCzK6oIBoJIQcl5rWQyaZ7S1k1CehUPXq/XKa2KxuK0KiqkprYOn8+LKksEg0FCkq3kmrk0TdOpq4siyxI5OWFkCcLBoHMfDGGgSjJ2wZbf7yMY9Dd5As3OHhqAls3S2JhA1zQOOmAvHn3wNjq0L3MsuK22alaJl13Q4PF4N5mvdAn3P7qUfr8PA4EkS6Ao1NVHKS4q4MZrL+Wi809j4mtvMX7Cm/z0y1xqo1Hzg81m2W3QbpSUtOLtye+BoqCoqrnj2sqbbnDMsWMYNmR3rrnhTmoqa1A85mOQRHNdHIHdMNZyI80iRPx+L4UF+ezSqQO79t+RYYN3Z89hAy3Vcv27cSqdRtN0vD4PetYgGDAb82wpTEHEmuUtmceG0uksXp9pkbKJJB06d+CZx+/i/oef5t0330UJR5AVBUPX0dNZhg0fxDOP3cXjT43j3gefBCEcyycE6IaO0HVCkQiXX3IONbW1PPPMeJBlFEU1PxPRzMRLoul75/6ZaQ7DrFwAWaEgP499996D008+miMOO7iFu+wQFGhoiKLFGqiSJPRotGXaw7VwfzbhzK92Fbr9ISYSSSuPk6UgP49zzzqZc886mV/nzuenn+dSXlFJYUE+o0fuR15uDi+98gZTPpzKmooqNM10mzp3as9BB+zFwQfsA8CI4YN55bW3+fmXucTicQxdb7GYPR4Vn99HJBymuKiQ0tLWdGhXRscO5r9WxUVbRBRFkcEwqzNi8UYaE0mCweDmBeFWcryistI5i9cYb+TgA/emqKiI3+bOJxgMsPNOfTjnjBPo2KEdQwbtztPPvcxHn35JNBqnsLCA/fcdziknHIHX6+WeO/7DqEP2Y9LbHzBvwSIaG5MoikRBfh4779SPQw/Zn759TLn+8FEH8d4Hn7Js+UoSidQ6aTk7bycMrNhXwe/3k5eXQ4d2ZfTp04Pd++9I1y4dm3KiomURtp0W6dWzG5GTT2DHHfrQrqyEnXbovfXl48RWAk3ThBBCnHb2pYJAqWjVYQeBv1Scdf4Vzu8NwxBZ63Hrg7EFr/O/wBBCZDXNuab1Psb6eXlFpSjp3F+EW/UUBW37CSXcUXz86Zfme8lqm7xWwzDEvPmLRG6rniKvTR9RVLajwNdWTHjtrQ38jb7R59R1fYPXvPbzbM7jNvueGcafcu//v2OrSQs0HWwMW9KwqbbVN0SdiEaSJOfwqWEYLU5+23GKnaS2YyrDEE5plp3fso/724nx9f0zDLPEy34NXdetBLr5Onb1yYZ2X9sytSouolOH9mQsWV/C4P6HnzGtqSy1SMA3T0BrmuY8//U33WXJ96ZCm5ufy479eqPrhnNN9vtRFNk5FW8YhplENpoS/bLVWVnX7Xsg1nrdpuexq1nM5xIbvFcbvHea7lyHfQJ8U2GFbn+m+tbZymLrqTSx1lw4HHJ+IMsyDRbhpLUUPfvkt6oqTtttm1DNiSDLkkOOFn9ruWfNe5Y0/yfLMorS9BqKomzxABA78T5i+CAyyRRCCHIiEaZ89BlX/+cO5z00f077tVVVJZlMccGl1/Hq6++Ql5eDEAaN8UYG7d6fnj26mi6clae034/9HKrV2kBqdq+av46i2PdAWut1lRbunqIo1nNJG7xXG7x3quJcx+a6z3aifEv+ziXc/4C8nBy7dhZZlolajWTkrbGuzlrMJx03hpzcXHRNRwiJvNwId977GAcddhJTPvqMmto6x8ql0mkWLFzCk8+8xNC9D+ORx54jLzcXw0oKa7rGZRef1UxowoUrmvxx2C0LwBQZ4rFGslnNKWPamgJoU/I26N6tMxeedwo333QvrdqWkM6kyMsJ8eHHn/HhJ5/RrqwtrVsVoypmZcfqNRXU1Nbj93kpKChA07J4vB6qV67mgkvOYe8RQ61zboq7wl3C/W/wB3xOezZJlkkkEqRSKTye8Fb5AciyGS9de9VF/DB7DlPe/5ii1kVmLJYTAQFVldWsWVNpbTIKHo+HwoI8sx+kJCErKtWryhlz7GHcffv1VsmXa9pcl/J/gbV+goGAWWkgBIoskUylSCSTW+0HYIsjPp+XiS89ypgjRlJdXkkymQQkZEUhEAiQEw6TE4kQCgXxWPWIuqFTX99AMpnisisvYOK4x/F6PU485cK1cP8r36wBEWZm1ePxoGkGjY3JZjGLtFWSTghBJBzi9Zef4LkD9uKhx57n17nzyKTSphWTnSpHhDVRtLCwgMNHD+fiC05n8MBdt+p74BLu/ykikTASZsFsJqORTdVRV18PtN+qP4jmp7tPPeloTjr+CKbP+IHpM75n7u/zqa6pAyEIhoJ0bN+OHfv1ZvCgXenUsZ1l7VqenHDhEu5PsXF+nw+f30/79mW0L2tLp47tKCostFftVk86aGr7N2zI7gyzCpk3BKdrlzsueev4jLe2Gd+NiQTl5ZWUlrQmEAhssx+MmSAWjrTvHLYESyxpGpXswiXc37goDSdB7cKFS7g/nWQ4x+tdkrlwCefChYsNwg0AXLhwCefChUs4Fy5cuIRz4cIlnAsXLlzCuXDhEs6FC5dwLly4cAnnwoVLOBcuXLiEc+HCJZwLFy7hXLhw4RLOhQuXcC5cuHAJ58KFSzgXLly4hHPhwiWcCxcu4Vy4cOESzoULl3AuXLhwCefChUs4Fy5cwrlw4cIlnAsXLuFcuHDhEs6FC5dwLly4sPB/Y2QxGdUA/wEAAAAASUVORK5CYII=';

    // Math & Easing Helpers
    const clamp = (v, a = 0, b = 1) => Math.max(a, Math.min(b, v));
    const lerp = (a, b, t) => a + (b - a) * t;
    const inv = (t, a, b) => clamp((t - a) / (b - a));
    const easeOutExpo = (x) => x === 1 ? 1 : 1 - Math.pow(2, -10 * x);
    const easeInOutCubic = (x) => x < 0.5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2;
    const easeOutCubic = (x) => 1 - Math.pow(1 - x, 3);
    const springOut = (x) => {
      if (x <= 0) return 0;
      if (x >= 1) return 1;
      const c4 = (2 * Math.PI) / 3.4;
      return Math.pow(2, -8.5 * x) * Math.sin((x * 10 - 0.75) * c4) + 1;
    };

    function beatPulse(t, strength = 1) {
      const ph = (t % BEAT) / BEAT;
      return Math.exp(-ph * 7.5) * strength;
    }

    function fmtTime(s) {
      const m = Math.floor(s / 60);
      const sec = Math.floor(s % 60);
      const d = Math.floor((s % 1) * 10);
      return `${String(m).padStart(2, '0')}:${String(sec).padStart(2, '0')}.${d}`;
    }

    function fitCanvas() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.round(LW * dpr * 0.85);
      canvas.height = Math.round(LH * dpr * 0.85);
      ctx.setTransform(canvas.width / LW, 0, 0, canvas.height / LH, 0, 0);
    }
    fitCanvas();
    window.addEventListener('resize', fitCanvas);

    // Precomputed Deterministic Data
    const AMBIENT_PTS = Array.from({ length: 70 }, (_, i) => ({
      x: ((i * 271.3) % LW),
      y: ((i * 197.7) % LH),
      r: 1.1 + (i % 4) * 0.85,
      sp: 0.25 + (i % 5) * 0.12,
      ph: i * 1.1
    }));

    const PERIODIC_MINI = [
      { z:1, sym:'H', fa:'هیدروژن', row:0, col:0, m:14, b:20 },
      { z:2, sym:'He', fa:'هلیم', row:0, col:11, m:1, b:4 },
      { z:3, sym:'Li', fa:'لیتیم', row:1, col:0, m:454, b:1615 },
      { z:4, sym:'Be', fa:'بریلیم', row:1, col:1, m:1560, b:2742 },
      { z:5, sym:'B', fa:'بور', row:1, col:6, m:2349, b:4200 },
      { z:6, sym:'C', fa:'کربن', row:1, col:7, m:3823, b:4300 },
      { z:7, sym:'N', fa:'نیتروژن', row:1, col:8, m:63, b:77 },
      { z:8, sym:'O', fa:'اکسیژن', row:1, col:9, m:54, b:90 },
      { z:9, sym:'F', fa:'فلوئور', row:1, col:10, m:53, b:85 },
      { z:10, sym:'Ne', fa:'نئون', row:1, col:11, m:24, b:27 },
      { z:11, sym:'Na', fa:'سدیم', row:2, col:0, m:371, b:1156 },
      { z:12, sym:'Mg', fa:'منیزیم', row:2, col:1, m:923, b:1363 },
      { z:13, sym:'Al', fa:'آلومینیم', row:2, col:6, m:933, b:2743 },
      { z:14, sym:'Si', fa:'سیلیسیم', row:2, col:7, m:1687, b:3538 },
      { z:15, sym:'P', fa:'فسفر', row:2, col:8, m:317, b:553 },
      { z:16, sym:'S', fa:'گوگرد', row:2, col:9, m:388, b:717 },
      { z:17, sym:'Cl', fa:'کلر', row:2, col:10, m:172, b:239 },
      { z:18, sym:'Ar', fa:'آرگون', row:2, col:11, m:84, b:87 },
      { z:19, sym:'K', fa:'پتاسیم', row:3, col:0, m:336, b:1032 },
      { z:20, sym:'Ca', fa:'کلسیم', row:3, col:1, m:1115, b:1757 },
      { z:22, sym:'Ti', fa:'تیتانیم', row:3, col:2, m:1941, b:3560 },
      { z:24, sym:'Cr', fa:'کروم', row:3, col:3, m:2180, b:2944 },
      { z:26, sym:'Fe', fa:'آهن', row:3, col:4, m:1811, b:3134, hero:true },
      { z:27, sym:'Co', fa:'کبالت', row:3, col:5, m:1768, b:3200 },
      { z:28, sym:'Ni', fa:'نیکل', row:3, col:6, m:1728, b:3186 },
      { z:29, sym:'Cu', fa:'مس', row:3, col:7, m:1357, b:2835 },
      { z:30, sym:'Zn', fa:'روی', row:3, col:8, m:692, b:1180 },
      { z:35, sym:'Br', fa:'برم', row:3, col:9, m:266, b:332 },
      { z:47, sym:'Ag', fa:'نقره', row:3, col:10, m:1235, b:2435 },
      { z:79, sym:'Au', fa:'طلا', row:3, col:11, m:1337, b:3129 },
      { z:80, sym:'Hg', fa:'جیوه', row:4, col:0, m:234, b:630 },
      { z:82, sym:'Pb', fa:'سرب', row:4, col:1, m:600, b:2022 },
      { z:53, sym:'I', fa:'ید', row:4, col:2, m:387, b:457 },
      { z:54, sym:'Xe', fa:'زنون', row:4, col:3, m:161, b:165 },
      { z:34, sym:'Se', fa:'سلنیم', row:4, col:4, m:494, b:958 },
      { z:78, sym:'Pt', fa:'پلاتین', row:4, col:5, m:2041, b:4098 },
      { z:92, sym:'U', fa:'اورانیم', row:4, col:6, m:1405, b:4404 },
      { z:88, sym:'Ra', fa:'رادیم', row:4, col:7, m:973, b:2010 },
      { z:86, sym:'Rn', fa:'رادون', row:4, col:8, m:202, b:211 },
      { z:118, sym:'Og', fa:'اوگانسون', row:4, col:11, m:325, b:450 }
    ];

    // 24 Organ Nodes relative to body center (x, y in normalized -1..1)
    const ORGAN_NODES = [
      [0, -0.78, 'مغز'], [-0.1, -0.72, 'چشم'], [0.1, -0.72, 'گوش'], [0, -0.66, 'جمجمه'],
      [0, -0.56, 'تیروئید'], [0, -0.50, 'نای'], [0, -0.44, 'تیموس'],
      [-0.17, -0.34, 'ریه'], [0.15, -0.34, 'ریه'], [0.06, -0.31, 'قلب'],
      [-0.25, -0.26, 'دنده'], [0.27, -0.38, 'رگ'],
      [-0.12, -0.15, 'کبد'], [0.18, -0.14, 'طحال'], [0.09, -0.09, 'معده'],
      [-0.15, -0.07, 'صفرا'], [0, -0.03, 'پانکراس'],
      [-0.16, 0.04, 'کلیه'], [0.16, 0.04, 'کلیه'],
      [0, 0.11, 'روده کوچک'], [-0.14, 0.16, 'روده بزرگ'],
      [0, 0.24, 'ستون فقرات'], [0, 0.31, 'مثانه'], [-0.22, 0.36, 'لگن']
    ];

    const BODY_DATA = [
      { sym:'O',  fa:'اکسیژن',  pct:65.0, color:'#EA6444' },
      { sym:'C',  fa:'کربن',    pct:18.5, color:'#F5F3EF' },
      { sym:'H',  fa:'هیدروژن', pct:9.5,  color:'#B5B0A6' },
      { sym:'N',  fa:'نیتروژن', pct:3.0,  color:'#C84323' },
      { sym:'Ca', fa:'کلسیم',   pct:1.5,  color:'#8A8680' },
      { sym:'P',  fa:'فسفر',    pct:1.0,  color:'#F29C7E' }
    ];

    // Particles for Body → Donut Morph (180 deterministic particles)
    const MORPH_PTS = Array.from({ length: 180 }, (_, i) => {
      const a = (i / 180) * Math.PI * 2;
      const bodyX = (Math.sin(i * 3.1) * (i % 3 === 0 ? 52 : 120)) * (i > 120 ? 0.45 : 1);
      const bodyY = -280 + ((i * 7.9) % 560);
      // Bucket into BODY_DATA slices
      const rPct = (i / 180) * 100;
      let acc = 0, bucket = 0;
      for (let b = 0; b < BODY_DATA.length; b++) {
        acc += BODY_DATA[b].pct;
        if (rPct <= acc) { bucket = b; break; }
      }
      const donutR = 168 + ((i % 7) - 3) * 8;
      return {
        bx: bodyX, by: bodyY,
        tx: Math.cos(a - Math.PI / 2) * donutR,
        ty: Math.sin(a - Math.PI / 2) * donutR,
        color: BODY_DATA[bucket].color,
        sz: 3 + (i % 4) * 1.15,
        delay: (i % 30) * 0.015
      };
    });

    const COLLISIONS = [
      { a:'H',  b:'O',  res:'H₂O',   fa:'آب حیات',        n:1  },
      { a:'Na', b:'Cl', res:'NaCl',  fa:'نمک طعام',       n:3  },
      { a:'C',  b:'O',  res:'CO₂',   fa:'دی‌اکسید کربن',  n:5  },
      { a:'H',  b:'Cl', res:'HCl',   fa:'اسید معده',      n:8  },
      { a:'Fe', b:'O',  res:'Fe₂O₃', fa:'زنگ آهن (مریخ)', n:11 },
      { a:'Zn', b:'O',  res:'ZnO',   fa:'زینک اکسید',     n:14 },
      { a:'Ca', b:'O',  res:'CaO',   fa:'آهک زنده',       n:16 }
    ];

    // =========================================================================
    // WEB AUDIO API — 126 BPM MINIMAL SYNTHWAVE + SYNCED SFX ENGINE
    // =========================================================================
    let audioCtx = null, masterGain = null, muted = false;
    let lastBeatIdx = -1, lastEventSet = new Set();

    function ensureAudio() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (!AC) return;
        audioCtx = new AC();
        masterGain = audioCtx.createGain();
        masterGain.gain.value = muted ? 0 : 0.72;
        masterGain.connect(audioCtx.destination);
      }
      if (audioCtx.state === 'suspended') audioCtx.resume();
    }

    function playKick(vol = 0.55) {
      if (!audioCtx || muted) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(145, now);
      osc.frequency.exponentialRampToValueAtTime(38, now + 0.14);
      g.gain.setValueAtTime(vol, now);
      g.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
      osc.connect(g); g.connect(masterGain);
      osc.start(now); osc.stop(now + 0.24);
    }

    function playHat(vol = 0.08) {
      if (!audioCtx || muted) return;
      const now = audioCtx.currentTime;
      const len = Math.floor(audioCtx.sampleRate * 0.045);
      const buf = audioCtx.createBuffer(1, len, audioCtx.sampleRate);
      const data = buf.getChannelData(0);
      for (let i = 0; i < len; i++) data[i] = (Math.random() * 2 - 1) * (1 - i / len);
      const src = audioCtx.createBufferSource(); src.buffer = buf;
      const hp = audioCtx.createBiquadFilter(); hp.type = 'highpass'; hp.frequency.value = 6500;
      const g = audioCtx.createGain(); g.gain.setValueAtTime(vol, now);
      src.connect(hp); hp.connect(g); g.connect(masterGain);
      src.start(now);
    }

    function playBassNote(freq, dur = 0.2, vol = 0.16) {
      if (!audioCtx || muted) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const lp = audioCtx.createBiquadFilter();
      const g = audioCtx.createGain();
      osc.type = 'sawtooth'; osc.frequency.setValueAtTime(freq, now);
      lp.type = 'lowpass'; lp.frequency.setValueAtTime(520, now);
      lp.frequency.exponentialRampToValueAtTime(160, now + dur);
      g.gain.setValueAtTime(vol, now);
      g.gain.exponentialRampToValueAtTime(0.001, now + dur);
      osc.connect(lp); lp.connect(g); g.connect(masterGain);
      osc.start(now); osc.stop(now + dur + 0.02);
    }

    function playTick(freq = 1200, vol = 0.07) {
      if (!audioCtx || muted) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator(), g = audioCtx.createGain();
      osc.type = 'triangle'; osc.frequency.setValueAtTime(freq, now);
      g.gain.setValueAtTime(vol, now);
      g.gain.exponentialRampToValueAtTime(0.001, now + 0.035);
      osc.connect(g); g.connect(masterGain);
      osc.start(now); osc.stop(now + 0.04);
    }

    function playWhoosh(dur = 0.45, startF = 240, endF = 1800, vol = 0.14) {
      if (!audioCtx || muted) return;
      const now = audioCtx.currentTime;
      const len = Math.floor(audioCtx.sampleRate * dur);
      const buf = audioCtx.createBuffer(1, len, audioCtx.sampleRate);
      const data = buf.getChannelData(0);
      for (let i = 0; i < len; i++) data[i] = Math.random() * 2 - 1;
      const src = audioCtx.createBufferSource(); src.buffer = buf;
      const bp = audioCtx.createBiquadFilter(); bp.type = 'bandpass'; bp.Q.value = 1.6;
      bp.frequency.setValueAtTime(startF, now);
      bp.frequency.exponentialRampToValueAtTime(endF, now + dur);
      const g = audioCtx.createGain();
      g.gain.setValueAtTime(0.001, now);
      g.gain.linearRampToValueAtTime(vol, now + dur * 0.45);
      g.gain.exponentialRampToValueAtTime(0.001, now + dur);
      src.connect(bp); bp.connect(g); g.connect(masterGain);
      src.start(now);
    }

    function playImpact(vol = 0.36) {
      playKick(vol * 1.3);
      playWhoosh(0.32, 900, 120, vol * 0.5);
    }

    function playWarmChord() {
      if (!audioCtx || muted) return;
      const now = audioCtx.currentTime;
      [110, 164.81, 220, 329.63].forEach((f, i) => {
        const osc = audioCtx.createOscillator(), g = audioCtx.createGain();
        osc.type = i === 0 ? 'sine' : 'triangle';
        osc.frequency.setValueAtTime(f, now);
        g.gain.setValueAtTime(0.001, now);
        g.gain.linearRampToValueAtTime(0.09 / (i * 0.4 + 1), now + 0.12);
        g.gain.exponentialRampToValueAtTime(0.0008, now + 3.4);
        osc.connect(g); g.connect(masterGain);
        osc.start(now); osc.stop(now + 3.6);
      });
    }

    function triggerAudio(t) {
      if (!audioCtx || muted) return;
      const bIdx = Math.floor(t / BEAT);
      if (bIdx !== lastBeatIdx) {
        lastBeatIdx = bIdx;
        const energy = (t >= 24 && t < 32) ? 1.0 : (t >= 32 && t < 37) ? 0.92 : (t >= 37) ? 0.0 : (t >= 10) ? 0.72 : 0.45;
        if (energy > 0) {
          playKick(0.38 * energy);
          const bassSeq = [55, 55, 65.41, 73.42, 55, 55, 82.41, 65.41];
          playBassNote(bassSeq[bIdx % bassSeq.length], BEAT * 0.75, 0.11 * energy);
          if (t >= 4 && t < 37) playHat(0.055 * energy);
        }
        // Subtle radar pulse in anatomy scene
        if (t >= 10 && t < 17) playTick(880 + (bIdx % 3) * 180, 0.06);
        // Mechanical counter ticks in periodic scene
        if (t >= 4 && t < 8.5) playTick(1400, 0.05);
      }

      const once = (id, when, fn) => {
        if (t >= when && !lastEventSet.has(id)) { lastEventSet.add(id); fn(); }
      };
      once('hook_drop', 0.08, () => playImpact(0.45));
      once('hook_cut', 2.2, () => playWhoosh(0.28, 300, 2200, 0.16));
      once('s2_whip', 4.0, () => playWhoosh(0.4, 220, 1900, 0.18));
      once('s2_hot', 6.8, () => playWhoosh(0.55, 400, 2600, 0.16));
      once('s3_scan', 10.0, () => playWhoosh(0.6, 1500, 320, 0.14));
      once('s4_shatter', 17.0, () => playWhoosh(0.55, 2400, 600, 0.15));
      once('s4_lock1', 20.0, () => playTick(1600, 0.09));
      once('s4_lock2', 20.8, () => playTick(1800, 0.09));
      once('s4_lock3', 21.6, () => playTick(2000, 0.09));
      once('s5_drop', 24.0, () => playImpact(0.5));
      COLLISIONS.forEach((c, i) => once('col_' + i, 24.2 + i * 1.1, () => playImpact(0.28)));
      once('s6_riser', 32.0, () => playWhoosh(1.2, 200, 2800, 0.18));
      once('s7_end', 37.0, () => playWarmChord());
    }

    // =========================================================================
    // DRAWING HELPERS (Crisp RTL Persian + LTR Units + Orbital Art)
    // =========================================================================
    function drawAmbient(t, alpha = 1) {
      ctx.save();
      ctx.globalAlpha = alpha;
      AMBIENT_PTS.forEach(p => {
        const y = (p.y - t * 28 * p.sp + LH * 4) % LH;
        const x = p.x + Math.sin(t * 0.8 + p.ph) * 14;
        ctx.fillStyle = p.ph % 3 < 1 ? C_ACCENT : C_PAPER;
        ctx.globalAlpha = alpha * (0.12 + 0.14 * Math.sin(t * 2 + p.ph));
        ctx.beginPath(); ctx.arc(x, y, p.r, 0, Math.PI * 2); ctx.fill();
      });
      ctx.restore();
    }

    function drawAtom3D(cx, cy, radius, t, glowColor = C_ACCENT, rings = 3, alpha = 1) {
      ctx.save();
      ctx.translate(cx, cy);
      ctx.globalAlpha = alpha;

      // Specular radial glow
      const g = ctx.createRadialGradient(0, 0, radius * 0.06, 0, 0, radius * 1.3);
      g.addColorStop(0, glowColor + '55');
      g.addColorStop(0.45, glowColor + '16');
      g.addColorStop(1, 'transparent');
      ctx.fillStyle = g;
      ctx.beginPath(); ctx.arc(0, 0, radius * 1.3, 0, Math.PI * 2); ctx.fill();

      // Tilted glass orbital rings
      for (let i = 0; i < rings; i++) {
        ctx.save();
        ctx.rotate((i * Math.PI) / rings + t * (0.28 + i * 0.08));
        ctx.strokeStyle = i === 0 ? glowColor : 'rgba(245, 243, 239, 0.45)';
        ctx.lineWidth = i === 0 ? 3.2 : 1.8;
        ctx.beginPath();
        ctx.ellipse(0, 0, radius, radius * 0.36, 0, 0, Math.PI * 2);
        ctx.stroke();

        // Orbiting electron
        const ea = t * (2.6 + i * 0.9) + i * 2.1;
        const ex = Math.cos(ea) * radius;
        const ey = Math.sin(ea) * radius * 0.36;
        ctx.fillStyle = i === 0 ? C_PAPER : glowColor;
        ctx.shadowColor = glowColor; ctx.shadowBlur = 16;
        ctx.beginPath(); ctx.arc(ex, ey, i === 0 ? 8 : 6, 0, Math.PI * 2); ctx.fill();
        ctx.shadowBlur = 0;
        ctx.restore();
      }

      // Glass nucleus core
      const ng = ctx.createRadialGradient(-radius * 0.05, -radius * 0.05, 2, 0, 0, radius * 0.16);
      ng.addColorStop(0, C_PAPER);
      ng.addColorStop(0.65, glowColor);
      ng.addColorStop(1, C_ACCENT_DEEP);
      ctx.fillStyle = ng;
      ctx.beginPath(); ctx.arc(0, 0, radius * 0.14, 0, Math.PI * 2); ctx.fill();
      ctx.restore();
    }

    function drawBodySilhouette(cx, cy, scale, modeColor, t, scanY, activeIdx) {
      ctx.save();
      ctx.translate(cx, cy);
      ctx.scale(scale, scale);

      // Subtle contour silhouette (head + neck + torso + arms + legs)
      ctx.strokeStyle = modeColor;
      ctx.lineWidth = 3.2;
      ctx.fillStyle = modeColor + '16';
      ctx.shadowColor = modeColor;
      ctx.shadowBlur = 24;

      // Head
      ctx.beginPath();
      ctx.ellipse(0, -245, 42, 52, 0, 0, Math.PI * 2);
      ctx.fill(); ctx.stroke();

      // Torso + Limbs simplified clean editorial vector
      ctx.beginPath();
      ctx.moveTo(-22, -193);
      ctx.lineTo(-28, -165);
      ctx.quadraticCurveTo(-96, -152, -108, -105);
      ctx.lineTo(-142, 65);
      ctx.quadraticCurveTo(-146, 90, -124, 92);
      ctx.quadraticCurveTo(-108, 92, -102, 72);
      ctx.lineTo(-76, -65);
      ctx.lineTo(-68, 96);
      ctx.quadraticCurveTo(-78, 128, -68, 165);
      ctx.lineTo(-58, 305);
      ctx.quadraticCurveTo(-56, 326, -34, 324);
      ctx.quadraticCurveTo(-18, 322, -18, 302);
      ctx.lineTo(-14, 152);
      ctx.lineTo(14, 152);
      ctx.lineTo(18, 302);
      ctx.quadraticCurveTo(18, 322, 34, 324);
      ctx.quadraticCurveTo(56, 326, 58, 305);
      ctx.lineTo(68, 165);
      ctx.quadraticCurveTo(78, 128, 68, 96);
      ctx.lineTo(76, -65);
      ctx.lineTo(102, 72);
      ctx.quadraticCurveTo(108, 92, 124, 92);
      ctx.quadraticCurveTo(146, 90, 142, 65);
      ctx.lineTo(108, -105);
      ctx.quadraticCurveTo(96, -152, 28, -165);
      ctx.lineTo(22, -193);
      ctx.closePath();
      ctx.fill(); ctx.stroke();

      ctx.shadowBlur = 0;

      // Internal skeletal spine line in X-Ray & Holo
      ctx.strokeStyle = modeColor + '55';
      ctx.lineWidth = 2;
      ctx.setLineDash([6, 6]);
      ctx.beginPath(); ctx.moveTo(0, -190); ctx.lineTo(0, 120); ctx.stroke();
      ctx.setLineDash([]);

      // 24 Organ Nodes
      ORGAN_NODES.forEach(([nx, ny, name], idx) => {
        const px = nx * 240;
        const py = ny * 320;
        const hit = idx <= activeIdx;
        const pulse = idx === activeIdx ? 1 + Math.sin(t * 16) * 0.45 : 1;
        ctx.fillStyle = hit ? C_ACCENT : modeColor;
        ctx.beginPath(); ctx.arc(px, py, (hit ? 6.5 : 4.2) * pulse, 0, Math.PI * 2); ctx.fill();
        if (idx === activeIdx) {
          ctx.strokeStyle = C_ACCENT; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.arc(px, py, 16 + Math.sin(t * 14) * 4, 0, Math.PI * 2); ctx.stroke();
        }
      });

      // Laser Scan Bar
      const sy = lerp(-300, 325, scanY);
      const lg = ctx.createLinearGradient(-170, sy, 170, sy);
      lg.addColorStop(0, 'transparent');
      lg.addColorStop(0.5, C_ACCENT);
      lg.addColorStop(1, 'transparent');
      ctx.fillStyle = lg;
      ctx.fillRect(-175, sy - 3, 350, 6);

      ctx.restore();
    }

    function rtlText(text, x, y, size, weight, color, align = 'center') {
      ctx.save();
      ctx.direction = 'rtl';
      ctx.textAlign = align;
      ctx.textBaseline = 'middle';
      ctx.fillStyle = color;
      ctx.font = `${weight} ${size}px Vazirmatn, sans-serif`;
      ctx.fillText(text, x, y);
      ctx.restore();
    }

    function ltrMono(text, x, y, size, weight, color, align = 'center') {
      ctx.save();
      ctx.direction = 'ltr';
      ctx.textAlign = align;
      ctx.textBaseline = 'middle';
      ctx.fillStyle = color;
      ctx.font = `${weight} ${size}px "JetBrains Mono", Vazirmatn, monospace`;
      ctx.fillText(text, x, y);
      ctx.restore();
    }

    function roundRect(x, y, w, h, r) {
      ctx.beginPath();
      ctx.moveTo(x + r, y);
      ctx.arcTo(x + w, y, x + w, y + h, r);
      ctx.arcTo(x + w, y + h, x, y + h, r);
      ctx.arcTo(x, y + h, x, y, r);
      ctx.arcTo(x, y, x + w, y, r);
      ctx.closePath();
    }

    // =========================================================================
    // 7 SCENES — EXACT 42.0-SECOND STORYBOARD
    // =========================================================================

    // [00:00 → 00:04] — The Hook
    function renderScene1(t) {
      const p = inv(t, 0, 4);
      const pulse = beatPulse(t, 1);

      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);
      drawAmbient(t, 0.85);

      // Explosion flash at 0.1s
      const flash = Math.max(0, 1 - Math.abs(t - 0.15) * 4.2);
      if (flash > 0) {
        const fg = ctx.createRadialGradient(LW / 2, LH / 2, 10, LW / 2, LH / 2, 760 * (1.2 - flash * 0.3));
        fg.addColorStop(0, `rgba(234, 100, 68, ${flash * 0.55})`);
        fg.addColorStop(1, 'transparent');
        ctx.fillStyle = fg; ctx.fillRect(0, 0, LW, LH);
      }

      // Dot → 3D Glass Atom
      const atomScale = springOut(inv(t, 0.08, 1.3));
      drawAtom3D(LW / 2, LH / 2, 230 * atomScale + pulse * 14, t, C_ACCENT, 3, clamp(atomScale));

      // Kinetic Headline 1: «علم، دیگر خشک نیست.» (0.3s → 2.2s)
      if (t < 2.25) {
        const zIn = easeOutExpo(inv(t, 0.25, 0.8));
        const zOut = inv(t, 1.9, 2.25);
        ctx.save();
        ctx.translate(LW / 2, LH / 2);
        ctx.scale(lerp(1.4, 1.0, zIn) + zOut * 0.25, lerp(1.4, 1.0, zIn) + zOut * 0.25);
        ctx.globalAlpha = zIn * (1 - zOut);
        rtlText('علم، دیگر خشک نیست.', 0, -4, 96, 900, C_PAPER);
        ctx.restore();
      } else {
        // Snap cut to «اطلس علم» (2.2s → 4.0s)
        const sIn = springOut(inv(t, 2.2, 2.75));
        const out = inv(t, 3.65, 4.0);
        ctx.save();
        ctx.translate(LW / 2, LH / 2);
        ctx.scale(lerp(0.65, 1.05, sIn), lerp(0.65, 1.05, sIn));
        ctx.globalAlpha = clamp(sIn) * (1 - out);
        rtlText('اطلس علم', 0, -24, 148, 900, C_PAPER);
        ctx.fillStyle = C_ACCENT;
        roundRect(-120, 68, 240 * sIn, 6, 3); ctx.fill();
        ltrMono('SCIENCE ATLAS · 01 — 118', 0, 108, 24, 700, C_ACCENT);
        ctx.restore();
      }
    }

    // [00:04 → 00:10] — Periodic Table & Temperature Simulator
    function renderScene2(t) {
      const p = inv(t, 4, 10);
      // Temp jumps: 0 K → 298 K → 6000 K
      let tempK = 0;
      if (t < 6.0) tempK = Math.round(lerp(0, 298, easeOutCubic(inv(t, 4.2, 5.8))));
      else if (t < 6.7) tempK = 298;
      else tempK = Math.round(lerp(298, 6000, easeInOutCubic(inv(t, 6.7, 8.6))));
      const heat = clamp(tempK / 6000);

      // Subtle dynamic thermal background shift
      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);
      const tg = ctx.createRadialGradient(LW * 0.5, LH * 0.45, 80, LW * 0.5, LH * 0.5, 980);
      tg.addColorStop(0, `rgba(234, 100, 68, ${0.06 + heat * 0.24})`);
      tg.addColorStop(1, 'transparent');
      ctx.fillStyle = tg; ctx.fillRect(0, 0, LW, LH);
      drawAmbient(t, 0.5);

      // Whip-pan Mini Periodic Grid
      const pan = lerp(420, 0, easeOutExpo(inv(t, 4.0, 4.8)));
      const gridAlpha = t > 8.4 ? 1 - inv(t, 8.4, 8.85) * 0.72 : 1;
      const cellW = 104, cellH = 88, gap = 10;
      const startX = (LW - (12 * cellW + 11 * gap)) / 2 + pan;
      const startY = 235;

      ctx.save();
      ctx.globalAlpha = gridAlpha;
      PERIODIC_MINI.forEach(el => {
        const x = startX + el.col * (cellW + gap);
        const y = startY + el.row * (cellH + gap);
        const isGas = tempK >= el.b;
        const isLiq = !isGas && tempK >= el.m;
        const border = el.hero ? C_ACCENT : isGas ? '#EA6444' : isLiq ? '#F5F3EF' : 'rgba(245,243,239,0.2)';
        const fill = el.hero ? 'rgba(234,100,68,0.22)' : isGas ? 'rgba(234,100,68,0.14)' : isLiq ? 'rgba(245,243,239,0.12)' : 'rgba(255,255,255,0.04)';
        ctx.fillStyle = fill;
        ctx.strokeStyle = border;
        ctx.lineWidth = el.hero ? 2.8 : 1.3;
        roundRect(x, y, cellW, cellH, 12); ctx.fill(); ctx.stroke();

        ltrMono(String(el.z), x + 12, y + 18, 13, 600, C_MUTED, 'left');
        ltrMono(el.sym, x + cellW / 2, y + 44, 28, 800, el.hero ? C_ACCENT : C_PAPER);
        rtlText(el.fa, x + cellW / 2, y + 70, 12, 700, 'rgba(245,243,239,0.75)');
      });
      ctx.restore();

      // Top Headline + Counter «118»
      const countVal = Math.round(lerp(1, 118, easeOutExpo(inv(t, 4.0, 5.1))));
      rtlText(`${countVal.toLocaleString('fa-IR')} عنصر زنده`, LW / 2, 108, 66, 900, C_PAPER);
      rtlText('از ۰ تا ۶۰۰۰ کلوین', LW / 2, 168, 28, 600, C_ACCENT);

      // Temperature Slider Bar
      const bx = 340, by = 820, bw = LW - 680;
      ctx.fillStyle = 'rgba(245,243,239,0.14)';
      roundRect(bx, by, bw, 12, 6); ctx.fill();
      ctx.fillStyle = C_ACCENT;
      roundRect(bx, by, bw * heat, 12, 6); ctx.fill();
      ctx.fillStyle = C_PAPER;
      ctx.beginPath(); ctx.arc(bx + bw * heat, by + 6, 15, 0, Math.PI * 2); ctx.fill();

      ltrMono('0 K', bx, by + 40, 20, 700, C_MUTED, 'left');
      ltrMono(`${tempK} K`, bx + bw * heat, by - 32, 34, 800, C_ACCENT);
      ltrMono('6000 K', bx + bw, by + 40, 20, 700, C_MUTED, 'right');

      // Iron (Fe / 55.845 u) Close-up Hero Card (8.2s → 10.0s)
      if (t >= 8.2) {
        const ci = springOut(inv(t, 8.2, 8.8));
        ctx.save();
        ctx.translate(LW / 2, LH / 2 - 20);
        ctx.scale(lerp(0.55, 1.0, ci), lerp(0.55, 1.0, ci));
        ctx.globalAlpha = clamp(ci);
        ctx.fillStyle = 'rgba(13, 13, 13, 0.94)';
        ctx.strokeStyle = C_ACCENT;
        ctx.lineWidth = 3;
        roundRect(-340, -195, 680, 390, 28); ctx.fill(); ctx.stroke();

        drawAtom3D(-155, 0, 118, t * 1.4, C_ACCENT, 3, 1);
        ltrMono('26 · TRANSITION METAL', 135, -108, 17, 700, C_ACCENT);
        ltrMono('Fe', 135, -36, 98, 800, C_PAPER);
        rtlText('آهن', 135, 42, 42, 900, C_PAPER);
        ltrMono('55.845 u', 135, 102, 28, 700, C_ACCENT);
        ctx.restore();
      }
    }

    // [00:10 → 00:17] — Interactive Body Anatomy (3 Modes)
    function renderScene3(t) {
      const p = inv(t, 10, 17);
      const phase = t < 12.4 ? 0 : t < 14.7 ? 1 : 2;
      const modeName = phase === 0 ? 'واقعی' : phase === 1 ? 'X-Ray' : 'هولوگرام';
      const modeColor = phase === 0 ? C_PAPER : phase === 1 ? C_XRAY : C_HOLO;
      const scanY = ((t - 10) / 2.33) % 1;
      const activeIdx = Math.min(23, Math.floor(((t - 10) / 7) * 24));

      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);

      // Subtle atmospheric backdrop per mode
      const mg = ctx.createRadialGradient(LW * 0.5, LH * 0.5, 40, LW * 0.5, LH * 0.5, 680);
      mg.addColorStop(0, phase === 2 ? 'rgba(153,246,228,0.14)' : phase === 1 ? 'rgba(220,235,255,0.12)' : 'rgba(234,100,68,0.14)');
      mg.addColorStop(1, 'transparent');
      ctx.fillStyle = mg; ctx.fillRect(0, 0, LW, LH);

      drawAmbient(t, 0.45);

      // Body Silhouette in Center
      const pop = springOut(inv(t, 10, 10.7));
      drawBodySilhouette(LW / 2, LH / 2 + 28, 1.05 * pop, modeColor, t, scanY, activeIdx);

      // Right Headline
      rtlText('۲۴ اندام', 1680, 420, 86, 900, C_PAPER, 'right');
      rtlText('تعاملی', 1680, 520, 86, 900, C_ACCENT, 'right');

      // Left Mode Pills
      const pills = [
        ['واقعی', phase === 0],
        ['X-Ray', phase === 1],
        ['هولوگرام', phase === 2]
      ];
      pills.forEach(([lbl, active], i) => {
        const py = 400 + i * 76;
        ctx.fillStyle = active ? C_ACCENT : 'rgba(245,243,239,0.06)';
        ctx.strokeStyle = active ? C_ACCENT : 'rgba(245,243,239,0.22)';
        ctx.lineWidth = 2;
        roundRect(220, py - 26, 210, 52, 26); ctx.fill(); ctx.stroke();
        if (lbl === 'X-Ray') ltrMono(lbl, 325, py, 24, 800, active ? C_BG : C_PAPER);
        else rtlText(lbl, 325, py, 24, 800, active ? C_BG : C_PAPER);
      });

      // Bottom Caption
      rtlText('سه نگاه: واقعی · X-Ray · هولوگرام', LW / 2, 975, 28, 700, 'rgba(245,243,239,0.82)');
      ltrMono(`ACTIVE LAYER: ${modeName.toUpperCase()} · ${activeIdx + 1}/24`, LW / 2, 72, 18, 700, C_ACCENT);
    }

    // [00:17 → 00:24] — Atomic Body Composition (Particles → Donut Chart)
    function renderScene4(t) {
      const morph = easeInOutCubic(inv(t, 17.5, 20.0));
      const lock = inv(t, 20.0, 22.8);

      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);
      drawAmbient(t, 0.5);

      const dcx = LW * 0.36, dcy = LH * 0.54;
      // Particles morphing from body silhouette to donut ring
      MORPH_PTS.forEach(pt => {
        const m = clamp((morph - pt.delay) / 0.72);
        const em = easeInOutCubic(m);
        const x = lerp(LW / 2 + pt.bx, dcx + pt.tx, em);
        const y = lerp(LH / 2 + pt.by, dcy + pt.ty, em);
        ctx.fillStyle = pt.color;
        ctx.globalAlpha = 0.85;
        ctx.beginPath(); ctx.arc(x, y, pt.sz * (0.85 + lock * 0.25), 0, Math.PI * 2); ctx.fill();
      });
      ctx.globalAlpha = 1;

      // Crisp Donut Arcs fading in over settled particles
      if (morph > 0.65) {
        const aAlpha = inv(morph, 0.65, 1.0);
        ctx.save();
        ctx.globalAlpha = aAlpha;
        let ang = -Math.PI / 2;
        BODY_DATA.forEach(d => {
          const slice = (d.pct / 100) * Math.PI * 2 * easeOutCubic(inv(t, 19.2, 21.4));
          ctx.strokeStyle = d.color;
          ctx.lineWidth = 44;
          ctx.beginPath(); ctx.arc(dcx, dcy, 168, ang, ang + slice); ctx.stroke();
          ang += slice + 0.015;
        });
        ltrMono('100%', dcx, dcy - 10, 48, 800, C_PAPER);
        rtlText('وزن بدن تو', dcx, dcy + 36, 20, 600, C_MUTED);
        ctx.restore();
      }

      // Headline Top
      rtlText('تو از چه عناصری ساخته شده‌ای؟', LW / 2, 118, 62, 900, C_PAPER);

      // Right Side Animated Bar Chart & Locked Percentages
      const barX = 1120, barW = 540;
      BODY_DATA.forEach((d, i) => {
        const rowY = 290 + i * 102;
        const rp = easeOutCubic(inv(t, 19.4 + i * 0.16, 21.2 + i * 0.16));
        const pctShow = (d.pct * rp).toFixed(d.pct >= 10 ? 1 : 1);

        rtlText(`${d.fa}`, barX + barW, rowY, 26, 800, C_PAPER, 'right');
        ltrMono(d.sym, barX + barW - 135, rowY, 22, 800, d.color, 'right');
        ltrMono(`${pctShow}%`, barX, rowY, 30, 800, C_ACCENT, 'left');

        ctx.fillStyle = 'rgba(245,243,239,0.12)';
        roundRect(barX, rowY + 26, barW, 14, 7); ctx.fill();
        ctx.fillStyle = d.color;
        roundRect(barX + barW - (barW * (d.pct / 65) * rp), rowY + 26, barW * (d.pct / 65) * rp, 14, 7); ctx.fill();
      });
    }

    // [00:24 → 00:32] — Reaction Forge (Peak Energy Drop!)
    function renderScene5(t) {
      const segLen = 8 / COLLISIONS.length;
      const idx = Math.min(COLLISIONS.length - 1, Math.floor((t - 24) / segLen));
      const local = ((t - 24) - idx * segLen) / segLen; // 0..1
      const c = COLLISIONS[idx];

      // Background subtle flash on collision impact
      const hit = Math.max(0, 1 - Math.abs(local - 0.5) * 9);
      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);
      if (hit > 0) {
        const rg = ctx.createRadialGradient(LW / 2, LH / 2, 20, LW / 2, LH / 2, 720);
        rg.addColorStop(0, `rgba(234, 100, 68, ${hit * 0.52})`);
        rg.addColorStop(0.5, `rgba(245, 243, 239, ${hit * 0.16})`);
        rg.addColorStop(1, 'transparent');
        ctx.fillStyle = rg; ctx.fillRect(0, 0, LW, LH);
      }
      drawAmbient(t, 0.9);

      // Top Headline
      rtlText('ترکیب کن. کشف کن.', LW / 2, 118, 72, 900, C_PAPER);
      rtlText('۱۶ واکنش شیمیایی تعاملی', LW / 2, 182, 28, 700, C_ACCENT);

      // Element Collision Balls (0 → 0.5)
      if (local < 0.52) {
        const cp = easeInOutCubic(local / 0.52);
        const dist = lerp(520, 0, cp);
        [[-dist, c.a], [dist, c.b]].forEach(([dx, sym]) => {
          ctx.fillStyle = C_PAPER;
          ctx.strokeStyle = C_ACCENT;
          ctx.lineWidth = 4;
          ctx.beginPath(); ctx.arc(LW / 2 + dx, LH / 2 + 20, 72, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
          ltrMono(sym, LW / 2 + dx, LH / 2 + 20, 44, 800, C_BG);
        });
      } else {
        // Shockwave + Resulting Molecule Card
        const sp = inv(local, 0.52, 1.0);
        ctx.strokeStyle = C_ACCENT;
        ctx.lineWidth = (1 - sp) * 14 + 1;
        ctx.globalAlpha = 1 - sp;
        ctx.beginPath(); ctx.arc(LW / 2, LH / 2 + 20, 80 + sp * 420, 0, Math.PI * 2); ctx.stroke();
        ctx.globalAlpha = 1;

        const sc = springOut(inv(local, 0.52, 0.78));
        ctx.save();
        ctx.translate(LW / 2, LH / 2 + 20);
        ctx.scale(lerp(0.6, 1.0, sc), lerp(0.6, 1.0, sc));
        ctx.fillStyle = 'rgba(20, 20, 20, 0.94)';
        ctx.strokeStyle = C_ACCENT;
        ctx.lineWidth = 3;
        roundRect(-240, -110, 480, 220, 28); ctx.fill(); ctx.stroke();
        ltrMono(c.res, 0, -24, 78, 800, C_PAPER);
        rtlText(c.fa, 0, 56, 32, 800, C_ACCENT);
        ctx.restore();
      }

      // Discovery Counter 0/16 → 16/16
      const discovered = local > 0.52 ? c.n : Math.max(0, c.n - 1);
      ctx.fillStyle = 'rgba(245,243,239,0.08)';
      ctx.strokeStyle = C_ACCENT;
      ctx.lineWidth = 2;
      roundRect(LW / 2 - 140, 870, 280, 74, 37); ctx.fill(); ctx.stroke();
      ltrMono(`${discovered} / 16`, LW / 2, 908, 36, 800, C_PAPER);
    }

    // [00:32 → 00:37] — Unified Editorial Bento Montage
    function renderScene6(t) {
      const z = easeOutExpo(inv(t, 32, 33.2));
      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);
      drawAmbient(t, 0.65);

      const scale = lerp(1.18, 1.0, z);
      ctx.save();
      ctx.translate(LW / 2, LH / 2 + 30);
      ctx.scale(scale, scale);

      const cards = [
        { x:-470, y:-190, w:450, h:270, title:'جدول مندلیف', sub:'118 ELEMENTS · 0–6000K', draw:(cx,cy)=>drawAtom3D(cx,cy,68,t,C_ACCENT,3,1) },
        { x:20,   y:-190, w:450, h:270, title:'آناتومی بدن', sub:'24 ORGANS · X-RAY · HOLO', draw:(cx,cy)=>drawBodySilhouette(cx,cy,0.3,C_HOLO,t,(t*0.7)%1,Math.floor(t*4)%24) },
        { x:-470, y:100,  w:450, h:270, title:'ترکیب اتمی بدن', sub:'O 65% · C 18.5% · H 9.5%', draw:(cx,cy)=>{
          let a=-Math.PI/2; BODY_DATA.forEach(d=>{const s=(d.pct/100)*Math.PI*2;ctx.strokeStyle=d.color;ctx.lineWidth=18;ctx.beginPath();ctx.arc(cx,cy,56,a,a+s);ctx.stroke();a+=s+0.03;});
        }},
        { x:20,   y:100,  w:450, h:270, title:'کارگاه واکنش‌ها', sub:'16 / 16 DISCOVERED', draw:(cx,cy)=>{
          ltrMono('H₂O · ZnO',cx,cy-6,30,800,C_ACCENT);
          rtlText('کشف کامل واکنش‌ها',cx,cy+34,16,700,C_PAPER);
        }}
      ];

      cards.forEach(c => {
        ctx.fillStyle = 'rgba(22, 22, 22, 0.94)';
        ctx.strokeStyle = 'rgba(245, 243, 239, 0.18)';
        ctx.lineWidth = 2;
        roundRect(c.x, c.y, c.w, c.h, 24); ctx.fill(); ctx.stroke();
        c.draw(c.x + c.w / 2, c.y + 115);
        rtlText(c.title, c.x + c.w / 2, c.y + 215, 24, 900, C_PAPER);
        ltrMono(c.sub, c.x + c.w / 2, c.y + 244, 13, 700, C_ACCENT);
      });
      ctx.restore();

      // Top Headline
      rtlText('یک نمایشگاه کامل، در مرورگر تو', LW / 2, 118, 62, 900, C_PAPER);
    }

    // [00:37 → 00:42] — Calm Minimal Outro & CTA
    function renderScene7(t) {
      const p = inv(t, 37, 42);
      const inP = easeOutExpo(inv(t, 37, 38.2));
      const fadeOut = 1 - inv(t, 41.3, 42.0) * 0.2;

      ctx.fillStyle = C_BG;
      ctx.fillRect(0, 0, LW, LH);
      drawAmbient(t, 0.45 * fadeOut);

      // Minimal breathing atomic ring
      ctx.save();
      ctx.globalAlpha = inP * fadeOut;
      drawAtom3D(LW / 2, LH / 2 - 40, 260, t * 0.45, C_ACCENT, 2, 0.55);

      // Original GitHub PNG logo clean inside soft rounded square (NO double border!)
      if (logoImg.complete && logoImg.naturalWidth > 0) {
        ctx.save();
        roundRect(LW / 2 - 46, LH / 2 - 220, 92, 92, 20);
        ctx.clip();
        ctx.drawImage(logoImg, LW / 2 - 46, LH / 2 - 220, 92, 92);
        ctx.restore();
      }

      rtlText('اطلس علم', LW / 2, LH / 2 - 58, 108, 900, C_PAPER);
      rtlText('جدول مندلیف و آناتومی بدن — تعاملی و زنده', LW / 2, LH / 2 + 28, 32, 600, 'rgba(245,243,239,0.82)');

      // Clean URL pill
      ctx.fillStyle = 'rgba(234, 100, 68, 0.14)';
      ctx.strokeStyle = C_ACCENT;
      ctx.lineWidth = 2;
      roundRect(LW / 2 - 255, LH / 2 + 86, 510, 68, 34); ctx.fill(); ctx.stroke();
      ltrMono('arazj83.github.io/science_atlas', LW / 2, LH / 2 + 120, 26, 700, C_ACCENT);
      ctx.restore();
    }

    // Master Renderer
    function render(t) {
      if (t < 4) renderScene1(t);
      else if (t < 10) renderScene2(t);
      else if (t < 17) renderScene3(t);
      else if (t < 24) renderScene4(t);
      else if (t < 32) renderScene5(t);
      else if (t < 37) renderScene6(t);
      else renderScene7(t);

      // Update UI scrubber & scene pills
      scrubberFill.style.width = `${(t / DURATION) * 100}%`;
      scrubber.setAttribute('aria-valuenow', t.toFixed(1));
      timecode.textContent = `${fmtTime(t)} / 00:42.0`;
      const activeScene = t < 4 ? 0 : t < 10 ? 4 : t < 17 ? 10 : t < 24 ? 17 : t < 32 ? 24 : t < 37 ? 32 : 37;
      document.querySelectorAll('.scene-pill').forEach(p => p.classList.toggle('active', Number(p.dataset.t) === activeScene));
    }

    // 60FPS Playback Loop
    let playing = false, currentT = 0, lastPerf = 0, fpsFrames = 0, fpsLast = 0;

    function tick(now) {
      if (!lastPerf) lastPerf = now;
      const dt = Math.min(0.05, (now - lastPerf) / 1000);
      lastPerf = now;

      fpsFrames++;
      if (now - fpsLast >= 500) {
        const fps = Math.round((fpsFrames * 1000) / (now - fpsLast));
        fpsBadge.textContent = `${Math.min(60, fps)} FPS`;
        fpsFrames = 0; fpsLast = now;
      }

      if (playing) {
        currentT += dt;
        if (currentT >= DURATION) {
          currentT = DURATION;
          playing = false;
          playBtn.textContent = '▶ پخش مجدد';
        }
        triggerAudio(currentT);
      }
      render(currentT);
      requestAnimationFrame(tick);
    }

    function startPlayback(fromStart = false) {
      ensureAudio();
      if (fromStart || currentT >= DURATION) {
        currentT = 0; lastBeatIdx = -1; lastEventSet.clear();
      }
      playing = true;
      startOverlay.classList.add('hidden');
      playBtn.textContent = '⏸ توقف';
    }

    function togglePlay() {
      if (!playing) startPlayback(currentT >= DURATION);
      else { playing = false; playBtn.textContent = '▶ ادامه'; }
    }

    startOverlay.addEventListener('click', () => startPlayback(true));
    startOverlay.addEventListener('keydown', e => { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); startPlayback(true); } });
    playBtn.addEventListener('click', togglePlay);
    replayBtn.addEventListener('click', () => startPlayback(true));
    muteBtn.addEventListener('click', () => {
      muted = !muted;
      if (masterGain) masterGain.gain.value = muted ? 0 : 0.72;
      muteBtn.textContent = muted ? '🔇 بی‌صدا' : '🔊 صدا روشن';
      muteBtn.classList.toggle('active', muted);
    });
    guideBtn.addEventListener('click', () => {
      safeGuide.classList.toggle('on');
      guideBtn.classList.toggle('active');
    });

    function seekTo(sec) {
      currentT = clamp(sec, 0, DURATION);
      if (currentT > 0) startOverlay.classList.add('hidden');
      lastBeatIdx = Math.floor(currentT / BEAT);
      lastEventSet.clear();
      render(currentT);
    }
    scrubber.addEventListener('click', e => {
      const rect = scrubber.getBoundingClientRect();
      const ratio = clamp((e.clientX - rect.left) / rect.width);
      seekTo(ratio * DURATION);
      startOverlay.classList.add('hidden');
    });
    document.querySelectorAll('.scene-pill').forEach(p => {
      p.addEventListener('click', () => {
        ensureAudio();
        seekTo(Number(p.dataset.t));
        startOverlay.classList.add('hidden');
      });
    });

    document.addEventListener('keydown', e => {
      if (e.code === 'Space') { e.preventDefault(); togglePlay(); }
      if (e.key === 'r' || e.key === 'R') startPlayback(true);
      if (e.key === 'm' || e.key === 'M') muteBtn.click();
    });

    // Expose seek helper for deterministic visual inspection
    window.__seekMotion = seekTo;

    render(0);
    requestAnimationFrame(tick);
  </script>
</body>
</html>
