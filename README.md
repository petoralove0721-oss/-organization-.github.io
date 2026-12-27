# -organization-.github.io
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>カラースプラッシュ 3D</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      -webkit-user-select: none;
      -moz-user-select: none;
      -ms-user-select: none;
      user-select: none;
      -webkit-touch-callout: none;
      -webkit-user-drag: none;
      touch-action: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
      background: #07090d;
      touch-action: none;
      overscroll-behavior: none;
      -webkit-text-size-adjust: 100%;
    }

    #stage {
      position: fixed;
      top: 50%;
      left: 50%;
      transform-origin: center center;
      overflow: hidden;
      touch-action: none;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: crosshair;
      touch-action: none;
    }

    #reticle {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 18px;
      height: 18px;
      transform: translate(-50%, -50%);
      pointer-events: none;
      z-index: 5;
      filter: drop-shadow(0 0 2px rgba(0, 0, 0, 0.85));
    }

    #reticle .dot {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 2px;
      height: 2px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.95);
      transform: translate(-50%, -50%);
    }

    #reticle .bar {
      position: absolute;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 1px;
    }

    #reticle .t { top: 0; left: 50%; width: 1.5px; height: 4.5px; transform: translateX(-50%); }
    #reticle .b { bottom: 0; left: 50%; width: 1.5px; height: 4.5px; transform: translateX(-50%); }
    #reticle .l { left: 0; top: 50%; height: 1.5px; width: 4.5px; transform: translateY(-50%); }
    #reticle .r { right: 0; top: 50%; height: 1.5px; width: 4.5px; transform: translateY(-50%); }

    /* Radiating speed-lines (集中線) around center reticle on hit */
    #hitBurst {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 32px;
      height: 32px;
      transform: translate(-50%, -50%) scale(0.75);
      pointer-events: none;
      opacity: 0;
      z-index: 6;
      transition: transform 0.08s ease-out, opacity 0.14s ease-out;
    }

    #hitBurst.show {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1.12);
    }

    #hitBurst svg {
      width: 100%;
      height: 100%;
      filter: drop-shadow(0 0 2px rgba(0, 0, 0, 0.85));
    }

    /* Sleek vertical Ink Tank Gauge (right side) */
    #inkHud {
      position: absolute;
      top: max(12px, env(safe-area-inset-top));
      right: max(12px, env(safe-area-inset-right));
      z-index: 6;
      pointer-events: none;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    #inkTrack {
      position: relative;
      width: 13px;
      height: 68px;
      border-radius: 999px;
      background: rgba(10, 14, 22, 0.58);
      border: 1.5px solid rgba(255, 255, 255, 0.34);
      overflow: hidden;
      display: flex;
      align-items: flex-end;
      box-shadow: inset 0 1px 4px rgba(0, 0, 0, 0.5);
    }

    #inkFill {
      width: 100%;
      height: 100%;
      background: #00b8e6;
      transition: height 0.05s linear;
      box-shadow: 0 0 8px rgba(0, 184, 230, 0.6);
    }

    #inkTrack::after {
      content: "";
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(
        to top,
        transparent 0px,
        transparent 15px,
        rgba(255, 255, 255, 0.28) 15px,
        rgba(255, 255, 255, 0.28) 16px
      );
      pointer-events: none;
    }

    #stage {
      --btn-scale: 1;
    }

    #btnSizeBtn {
      position: relative;
      padding: 5px 9px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.26);
      background: rgba(255, 255, 255, 0.1);
      color: rgba(255, 255, 255, 0.92);
      font-family: "Inter", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      font-size: 10px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
      justify-content: center;
    }

    #aimHeightHud {
      position: relative;
      width: 34px;
      height: 152px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      touch-action: none;
      cursor: ns-resize;
      user-select: none;
      -webkit-user-select: none;
    }
    #aimHeightTrack {
      position: relative;
      width: 6px;
      height: 132px;
      border-radius: 999px;
      background: rgba(12, 16, 24, 0.52);
      border: 1px solid rgba(255, 255, 255, 0.28);
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.28);
    }
    #aimHeightTrack::before {
      content: "";
      position: absolute;
      left: -3px;
      right: -3px;
      top: 50%;
      height: 1px;
      background: rgba(255, 255, 255, 0.35);
      pointer-events: none;
    }
    #aimHeightThumb {
      position: absolute;
      left: 50%;
      top: 50%;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: #ffffff;
      border: 2px solid rgba(12, 16, 24, 0.72);
      box-shadow: 0 1px 6px rgba(0, 0, 0, 0.45);
      transform: translate(-50%, -50%);
      pointer-events: none;
    }
    .side-arrow-btn {
      width: 22px;
      height: 44px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0;
      border: 1px solid rgba(255, 255, 255, 0.28);
      background: rgba(12, 16, 24, 0.62);
      backdrop-filter: blur(5px);
      color: rgba(255, 255, 255, 0.92);
      font-size: 11px;
      font-weight: 900;
      cursor: pointer;
      touch-action: manipulation;
    }

    #aimDrawer {
      position: absolute;
      left: env(safe-area-inset-left, 0px);
      top: 50%;
      transform: translate(-124px, -50%);
      z-index: 10;
      display: flex;
      align-items: center;
      transition: transform 0.22s ease;
    }
    #aimDrawer.open {
      transform: translate(0, -50%);
    }
    #settingsPanelBody {
      width: 124px;
      height: 158px;
      padding: 8px 8px 8px 6px;
      display: flex;
      align-items: center;
      gap: 6px;
      border-radius: 0 14px 14px 0;
      background: rgba(12, 16, 24, 0.72);
      border: 1px solid rgba(255, 255, 255, 0.22);
      border-left: none;
      backdrop-filter: blur(8px);
      box-shadow: 0 6px 22px rgba(0, 0, 0, 0.42);
    }
    #settingsControlsCol {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: stretch;
      justify-content: center;
      gap: 8px;
      min-width: 0;
    }
    #settingsControlsCol .ctrl-label {
      font-size: 9px;
      font-weight: 800;
      color: rgba(255, 255, 255, 0.72);
      text-align: center;
      letter-spacing: 0.04em;
    }
    #settingsControlsCol #diveModeBtn {
      margin-top: 0;
      width: 100%;
      padding: 5px 8px;
      font-size: 10px;
      text-align: center;
    }
    #aimToggleArrow {
      border-left: none;
      border-radius: 0 10px 10px 0;
    }

    #diveModeBtn {
      margin-top: 6px;
      pointer-events: auto;
      padding: 3px 7px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.28);
      background: rgba(12, 16, 24, 0.62);
      backdrop-filter: blur(5px);
      color: rgba(255, 255, 255, 0.9);
      font-family: "Inter", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      font-size: 9px;
      font-weight: 800;
      letter-spacing: 0.02em;
      cursor: pointer;
      white-space: nowrap;
    }

    #diveModeBtn.manual {
      border-color: var(--active-color, #00b8e6);
      color: #ffffff;
    }

    #manualDiveBtn {
      position: absolute;
      top: max(16px, env(safe-area-inset-top));
      right: calc(max(12px, env(safe-area-inset-right)) + 36px);
      z-index: 7;
      width: calc(54px * var(--btn-scale, 1));
      height: calc(54px * var(--btn-scale, 1));
      font-size: calc(11px * var(--btn-scale, 1));
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.35);
      background: rgba(14, 18, 26, 0.64);
      backdrop-filter: blur(6px);
      color: rgba(255, 255, 255, 0.92);
      font-family: "Inter", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
      display: none;
      align-items: center;
      justify-content: center;
    }

    #manualDiveBtn.visible {
      display: flex;
    }

    #manualDiveBtn.held {
      background: var(--active-color, #00b8e6);
      border-color: #ffffff;
      color: #ffffff;
      transform: scale(0.93);
    }

    #inkHud.low #inkTrack {
      border-color: rgba(255, 77, 125, 0.9);
      box-shadow: 0 0 8px rgba(255, 77, 125, 0.65);
    }

    /* Top-left small plain text showing next weapon (no background pill) */
    #weaponHud {
      position: absolute;
      top: max(10px, env(safe-area-inset-top));
      left: max(12px, env(safe-area-inset-left));
      z-index: 6;
      pointer-events: none;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 0;
      background: none;
      border: none;
      color: rgba(255, 255, 255, 0.88);
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.9);
      font-family: "Inter", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    #weaponHudDot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #00b8e6;
      box-shadow: 0 0 8px rgba(0, 184, 230, 0.7);
      flex-shrink: 0;
    }

    /* Bottom weapon switch buttons */
    #weaponBar {
      position: absolute;
      bottom: max(12px, env(safe-area-inset-bottom));
      left: 50%;
      transform: translateX(-50%);
      z-index: 7;
      display: flex;
      align-items: center;
      gap: 8px;
      max-width: 94%;
    }

    .wbtn {
      position: relative;
      width: 50px;
      height: 46px;
      padding: 0;
      border-radius: 12px;
      border: 1.5px solid rgba(255, 255, 255, 0.22);
      background: rgba(14, 18, 26, 0.62);
      backdrop-filter: blur(6px);
      color: rgba(255, 255, 255, 0.88);
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.1s ease, border-color 0.14s ease, background 0.14s ease;
    }

    .wbtn:active {
      transform: scale(0.92);
    }

    .wbtn.active {
      background: rgba(28, 36, 52, 0.88);
      border-color: var(--active-color, #00b8e6);
      box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.12), 0 0 14px var(--active-color, #00b8e6);
      color: #ffffff;
    }

    .wbtn .wnum {
      position: absolute;
      top: 3px;
      left: 5px;
      font-family: "Inter", sans-serif;
      font-size: 9px;
      font-weight: 800;
      line-height: 1;
      color: rgba(255, 255, 255, 0.78);
    }

    .wbtn.active .wnum {
      color: #ffffff;
    }

    .wbtn svg {
      width: 30px;
      height: 24px;
      margin-top: 5px;
    }

    @media (max-height: 420px) {
      .wbtn { width: 44px; height: 40px; border-radius: 10px; }
      .wbtn svg { width: 26px; height: 20px; }
      #weaponBar { bottom: 8px; gap: 6px; }
      #weaponHud { top: 8px; left: 10px; font-size: 10px; }
    }

    #mpStatusBadge {
      position: absolute;
      top: max(10px, env(safe-area-inset-top));
      right: calc(max(12px, env(safe-area-inset-right)) + 42px);
      z-index: 8;
      display: none;
      align-items: center;
      gap: 5px;
      padding: 3px 9px;
      border-radius: 999px;
      background: rgba(12, 16, 28, 0.68);
      border: 1px solid rgba(124, 92, 255, 0.65);
      color: #e8efff;
      font-family: "Inter", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.02em;
      pointer-events: none;
      white-space: nowrap;
    }
    #mpStatusBadge.online {
      display: inline-flex;
    }
    #mpStatusBadge .dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 6px #22c55e;
    }

    #mpPanel {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      z-index: 20;
      display: none;
      width: min(296px, 84vw);
      padding: 14px 16px;
      border-radius: 16px;
      background: rgba(14, 18, 28, 0.88);
      border: 1px solid rgba(124, 92, 255, 0.55);
      box-shadow: 0 12px 34px rgba(0, 0, 0, 0.55);
      backdrop-filter: blur(10px);
      color: #f4f7ff;
      font-family: "Inter", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      touch-action: auto;
    }
    #mpPanel.open {
      display: block;
    }
    #mpPanel h3 {
      margin: 0 0 6px;
      font-size: 14px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    #mpPanel .mp-status {
      font-size: 11px;
      color: rgba(220, 232, 255, 0.82);
      margin-bottom: 10px;
      line-height: 1.4;
    }
    #mpPanel .mp-code-display {
      display: none;
      text-align: center;
      padding: 6px 10px;
      margin-bottom: 10px;
      border-radius: 10px;
      background: rgba(124, 92, 255, 0.18);
      border: 1px dashed rgba(168, 145, 255, 0.65);
      font-size: 20px;
      font-weight: 900;
      letter-spacing: 0.22em;
      color: #ffffff;
    }
    #mpPanel .mp-row {
      display: flex;
      gap: 6px;
      margin-bottom: 8px;
    }
    #mpPanel input[type="text"] {
      flex: 1;
      min-width: 0;
      padding: 7px 10px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(8, 11, 18, 0.8);
      color: #ffffff;
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-align: center;
      outline: none;
      -webkit-user-select: text;
      user-select: text;
    }
    #mpPanel button {
      border: 1px solid rgba(255, 255, 255, 0.22);
      border-radius: 10px;
      padding: 7px 11px;
      font-size: 12px;
      font-weight: 800;
      color: #ffffff;
      background: rgba(255, 255, 255, 0.12);
      cursor: pointer;
      white-space: nowrap;
    }
    #mpPanel button.primary {
      background: linear-gradient(135deg, #00b8e6, #7c5cff);
      border-color: transparent;
      flex: 1;
    }
    #mpPanel button.danger {
      background: rgba(255, 77, 125, 0.28);
      border-color: rgba(255, 77, 125, 0.55);
      flex: 1;
    }
  </style>
</head>
<body>
  <div id="stage">
    <div id="reticle" aria-hidden="true">
      <div class="dot"></div>
    </div>
    <div id="hitBurst" aria-hidden="true">
      <svg viewBox="0 0 40 40" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round">
        <line x1="7"  y1="7"  x2="13" y2="13"/>
        <line x1="27" y1="27" x2="33" y2="33"/>
        <line x1="33" y1="7"  x2="27" y2="13"/>
        <line x1="13" y1="27" x2="7"  y2="33"/>
      </svg>
    </div>
    <div id="inkHud" aria-label="インク残量">
      <div id="inkTrack"><div id="inkFill"></div></div>

    </div>
    <button id="manualDiveBtn" type="button" aria-label="潜る">潜る</button>
    <div id="weaponHud" aria-live="polite">
      <span id="weaponHudDot"></span>
      <span id="weaponHudName">2 ショットガン</span>
    </div>
    <div id="aimDrawer">
      <div id="settingsPanelBody">
        <div id="aimHeightHud" role="slider" aria-label="照準の高さ" aria-valuemin="0" aria-valuemax="100" aria-valuenow="50">
          <div id="aimHeightTrack"><div id="aimHeightThumb"></div></div>
        </div>
        <div id="settingsControlsCol">
          <div class="ctrl-label">照準・潜り</div>
          <button id="diveModeBtn" type="button" aria-label="潜伏モード切替">自動</button>
          <button id="btnSizeBtn" type="button" aria-label="潜るボタンサイズ切替">潜る: 小</button>
        </div>
      </div>
      <button id="aimToggleArrow" class="side-arrow-btn" type="button" aria-label="設定パネル矢印">▶</button>
    </div>
    <div id="weaponBar"></div>
    <div id="mpStatusBadge" aria-live="polite"><span class="dot"></span><span id="mpStatusBadgeText">マルチ: 1人</span></div>
    <div id="mpPanel" role="dialog" aria-label="マルチプレイ">
      <h3>
        <span>マルチプレイ</span>
        <button id="mpCloseBtn" type="button" style="padding:2px 8px;font-size:11px;">閉じる</button>
      </h3>
      <div id="mpStatus" class="mp-status">ルームを作成するか、4桁コードで参加できます。</div>
      <div id="mpCodeDisplay" class="mp-code-display"></div>
      <div class="mp-row">
        <button id="mpHostBtn" class="primary" type="button">ルーム作成</button>
      </div>
      <div class="mp-row">
        <input id="mpCodeInput" type="text" inputmode="numeric" maxlength="4" placeholder="4桁" aria-label="ルームコード" />
        <button id="mpJoinBtn" type="button">参加</button>
      </div>
      <div class="mp-row" style="margin-bottom:0;">
        <button id="mpLeaveBtn" class="danger" type="button" style="display:none;">退出</button>
      </div>
    </div>
  </div>
  <script>
    (() => {
      // --- Arena Constants (Wide Landscape 16:9 ratio) ---
      const ARENA_W = 120;
      const ARENA_D = 72;
      const HALF_W = ARENA_W / 2;
      const HALF_D = ARENA_D / 2;

      const GRID_W = 480;
      const GRID_H = 288;
      const grid = new Uint8Array(GRID_W * GRID_H);

      const PALETTE = [
        { hex: 0x00b8e6, css: "#00b8e6", rgb: [0, 184, 230] },
        { hex: 0xff4d7d, css: "#ff4d7d", rgb: [255, 77, 125] },
        { hex: 0xffb703, css: "#ffb703", rgb: [255, 183, 3] },
        { hex: 0x22c55e, css: "#22c55e", rgb: [34, 197, 94] },
        { hex: 0x7c5cff, css: "#7c5cff", rgb: [124, 92, 255] },
        { hex: 0xff7b00, css: "#ff7b00", rgb: [255, 123, 0] }
      ];

      // --- Web Audio API (silent until first gesture) ---
      let audioCtx = null;
      function tryLandscapeLock() {
        try {
          if (screen.orientation && screen.orientation.lock) {
            screen.orientation.lock("landscape").catch(() => {});
          }
        } catch (e) {}
      }

      function ensureAudio() {
        if (!audioCtx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) audioCtx = new AC();
        }
        if (audioCtx && audioCtx.state === "suspended") {
          audioCtx.resume().catch(() => {});
        }
      }

      function playTone(freq, dur, type = "sine", vol = 0.06, slideTo = null) {
        if (!audioCtx) return;
        try {
          const now = audioCtx.currentTime;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          if (slideTo) osc.frequency.exponentialRampToValueAtTime(slideTo, now + dur);
          gain.gain.setValueAtTime(vol, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + dur);
        } catch (e) {}
      }

      function sfxDash() { playTone(260, 0.14, "sawtooth", 0.035, 620); }
      function sfxBomb() {
        playTone(145, 0.28, "sine", 0.12, 46);
        playTone(420, 0.16, "triangle", 0.06, 150);
      }
      function sfxItem() {
        playTone(523, 0.08, "sine", 0.07, 784);
        setTimeout(() => playTone(784, 0.13, "sine", 0.07, 1046), 65);
      }
      function sfxColor() { playTone(380, 0.08, "triangle", 0.06, 620); }
      function sfxSwitch() { playTone(300, 0.07, "square", 0.04, 520); }
      function sfxShoot(type) {
        if (type === "shooter") playTone(520 + Math.random() * 80, 0.06, "triangle", 0.05, 220);
        else if (type === "shotgun") { playTone(180, 0.14, "sawtooth", 0.09, 58); playTone(460, 0.08, "square", 0.04, 120); }
        else if (type === "bazooka") { playTone(115, 0.24, "sine", 0.12, 42); playTone(260, 0.16, "sawtooth", 0.05, 80); }
        else if (type === "laser") playTone(880 + Math.random() * 120, 0.05, "sine", 0.04, 620);
        else if (type === "gatling") playTone(420 + Math.random() * 120, 0.04, "sawtooth", 0.038, 190);
      }

      // --- Three.js Scene ---
      const scene = new THREE.Scene();
      scene.background = new THREE.Color(0x090c12);
      scene.fog = new THREE.Fog(0x090c12, 65, 160);

      const stageEl = document.getElementById("stage");
      let isPortraitRotated = false;
      let stageW = window.innerWidth;
      let stageH = window.innerHeight;

      function getViewportSize() {
        if (window.visualViewport) {
          return { vw: window.visualViewport.width, vh: window.visualViewport.height };
        }
        return { vw: window.innerWidth, vh: window.innerHeight };
      }

      function applyStageLayout() {
        const { vw, vh } = getViewportSize();
        isPortraitRotated = vh > vw;
        if (isPortraitRotated) {
          // Rotate 90deg clockwise so a portrait screen renders full-bleed landscape!
          stageW = Math.max(160, vh);
          stageH = Math.max(90, vw);
          stageEl.style.width = stageW + "px";
          stageEl.style.height = stageH + "px";
          stageEl.style.transform = "translate(-50%, -50%) rotate(90deg)";
        } else {
          stageW = Math.max(160, vw);
          stageH = Math.max(90, vh);
          stageEl.style.width = stageW + "px";
          stageEl.style.height = stageH + "px";
          stageEl.style.transform = "translate(-50%, -50%)";
        }
      }

      function toLocalPoint(clientX, clientY) {
        if (!isPortraitRotated) return { x: clientX, y: clientY };
        const { vw, vh } = getViewportSize();
        const dx = clientX - vw * 0.5;
        const dy = clientY - vh * 0.5;
        // Inverse of CSS rotate(90deg)
        return { x: dy + stageW * 0.5, y: -dx + stageH * 0.5 };
      }

      applyStageLayout();
      const camera = new THREE.PerspectiveCamera(68, stageW / Math.max(1, stageH), 0.5, 120);
      const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.setSize(stageW, stageH, false);
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      stageEl.appendChild(renderer.domElement);

      // Lighting
      const hemi = new THREE.HemisphereLight(0xffffff, 0x1b2230, 0.78);
      hemi.position.set(0, 30, 0);
      scene.add(hemi);

      const sun = new THREE.DirectionalLight(0xffffff, 0.85);
      sun.position.set(12, 26, 14);
      sun.castShadow = true;
      sun.shadow.mapSize.width = 2048;
      sun.shadow.mapSize.height = 2048;
      sun.shadow.camera.near = 5;
      sun.shadow.camera.far = 65;
      const sd = 68;
      sun.shadow.camera.left = -sd;
      sun.shadow.camera.right = sd;
      sun.shadow.camera.top = sd;
      sun.shadow.camera.bottom = -sd;
      sun.shadow.bias = -0.0005;
      scene.add(sun);

      // Soft outer backdrop floor
      const outerGeo = new THREE.PlaneGeometry(360, 300);
      const outerMat = new THREE.MeshStandardMaterial({ color: 0x0b0e15, roughness: 0.95 });
      const outerFloor = new THREE.Mesh(outerGeo, outerMat);
      outerFloor.rotation.x = -Math.PI / 2;
      outerFloor.position.y = -0.55;
      outerFloor.receiveShadow = true;
      scene.add(outerFloor);

      // --- Dynamic Paint Texture on 3D Arena Floor ---
      const paintCanvas = document.createElement("canvas");
      paintCanvas.width = GRID_W;
      paintCanvas.height = GRID_H;
      const paintCtx = paintCanvas.getContext("2d");
      const paintImg = paintCtx.createImageData(GRID_W, GRID_H);
      const paintTex = new THREE.CanvasTexture(paintCanvas);
      paintTex.magFilter = THREE.NearestFilter;
      paintTex.minFilter = THREE.NearestFilter;
      paintTex.generateMipmaps = false;

      const floorGeo = new THREE.PlaneGeometry(ARENA_W, ARENA_D);
      const floorMat = new THREE.MeshStandardMaterial({
        map: paintTex,
        roughness: 0.28,
        metalness: 0.08
      });
      const floorMesh = new THREE.Mesh(floorGeo, floorMat);
      floorMesh.rotation.x = -Math.PI / 2;
      floorMesh.receiveShadow = true;
      scene.add(floorMesh);

      // Plain solid floor (no grid lines)

      // Raised Arena Base & Rounded Border Walls
      const baseGeo = new THREE.BoxGeometry(ARENA_W + 1.4, 0.6, ARENA_D + 1.4);
      const baseMat = new THREE.MeshStandardMaterial({ color: 0x0e1118, roughness: 0.6 });
      const baseMesh = new THREE.Mesh(baseGeo, baseMat);
      baseMesh.position.y = -0.32;
      baseMesh.receiveShadow = true;
      scene.add(baseMesh);

      const wallMat = new THREE.MeshStandardMaterial({ color: 0x1b212d, roughness: 0.38, metalness: 0.15 });
      const wallThick = 0.65;
      const wallH = 0.72;
      function addWall(w, d, x, z) {
        const m = new THREE.Mesh(new THREE.BoxGeometry(w, wallH, d), wallMat);
        m.position.set(x, wallH / 2 - 0.05, z);
        m.castShadow = true;
        m.receiveShadow = true;
        scene.add(m);
      }
      const doorHalfW = 5.5;
      const northSegW = HALF_W + wallThick - doorHalfW;
      addWall(northSegW, wallThick, -(doorHalfW + northSegW / 2), -HALF_D - wallThick / 2);
      addWall(northSegW, wallThick, (doorHalfW + northSegW / 2), -HALF_D - wallThick / 2);
      addWall(ARENA_W + wallThick * 2, wallThick, 0, HALF_D + wallThick / 2);
      addWall(wallThick, ARENA_D, -HALF_W - wallThick / 2, 0);
      addWall(wallThick, ARENA_D, HALF_W + wallThick / 2, 0);

      // --- 3D Sleek Round Orb Character Builder ---
      function createPainterMesh(colorHex, isPlayer) {
        const group = new THREE.Group();

        const bodyMat = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.2, metalness: 0.1 });
        const whiteMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.3 });
        const darkMat = new THREE.MeshStandardMaterial({ color: 0x182235, roughness: 0.4 });
        const metalMat = new THREE.MeshStandardMaterial({ color: 0x3a4354, roughness: 0.35, metalness: 0.55 });
        const gunAccentMat = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.22, metalness: 0.12 });
        const glowMat = new THREE.MeshStandardMaterial({ color: colorHex, emissive: colorHex, emissiveIntensity: 0.8, roughness: 0.15 });

        const charPivot = new THREE.Group();
        group.add(charPivot);

        // --- Minimalist body with only googly eyes & hinged flap mouth ---
        const innerMat = new THREE.MeshStandardMaterial({ color: 0x0e1015, roughness: 0.9, metalness: 0.08 });
        const pupilMat = new THREE.MeshStandardMaterial({ color: 0x090b10, roughness: 0.15, metalness: 0.1 });
        const eyeMat = new THREE.MeshStandardMaterial({ color: 0xf4f5f7, roughness: 0.22, metalness: 0.0 });

        const capR = 0.50;
        const mouthY = 1.18;

        // Lower body: smooth rounded bottom + cylinder up to the mouth seam
        const botCap = new THREE.Mesh(new THREE.SphereGeometry(capR, 32, 20), bodyMat);
        botCap.position.y = capR;
        botCap.castShadow = true;
        botCap.receiveShadow = true;
        charPivot.add(botCap);

        const lowerH = mouthY - capR;
        const lowerBody = new THREE.Mesh(new THREE.CylinderGeometry(capR, capR, lowerH, 32), bodyMat);
        lowerBody.position.y = capR + lowerH * 0.5;
        lowerBody.castShadow = true;
        lowerBody.receiveShadow = true;
        charPivot.add(lowerBody);

        // Dark inside surface visible when the mouth flaps open
        const mouthBottom = new THREE.Mesh(new THREE.CylinderGeometry(capR - 0.02, capR - 0.02, 0.02, 28), innerMat);
        mouthBottom.position.y = mouthY - 0.005;
        charPivot.add(mouthBottom);

        // Hinged upper head/lid (flaps open backward on each step)
        const headPivot = new THREE.Group();
        headPivot.position.set(0, mouthY, -capR + 0.06);
        charPivot.add(headPivot);

        const upperRimH = 0.24;
        const headRim = new THREE.Mesh(new THREE.CylinderGeometry(capR, capR, upperRimH, 32), bodyMat);
        headRim.position.set(0, upperRimH * 0.5, capR - 0.06);
        headRim.castShadow = true;
        headRim.receiveShadow = true;
        headPivot.add(headRim);

        const headDome = new THREE.Mesh(new THREE.SphereGeometry(capR, 32, 20, 0, Math.PI * 2, 0, Math.PI * 0.5), bodyMat);
        headDome.position.set(0, upperRimH, capR - 0.06);
        headDome.castShadow = true;
        headDome.receiveShadow = true;
        headPivot.add(headDome);

        const mouthTop = new THREE.Mesh(new THREE.CylinderGeometry(capR - 0.02, capR - 0.02, 0.02, 28), innerMat);
        mouthTop.position.set(0, 0.005, capR - 0.06);
        headPivot.add(mouthTop);

        // Giant protruding googly eyes
        function makeGooglyEye(side) {
          const eyeGroup = new THREE.Group();
          eyeGroup.position.set(side * 0.225, 0.27, (capR - 0.06) + 0.39);
          eyeGroup.rotation.y = side * 0.28;
          const sclera = new THREE.Mesh(new THREE.SphereGeometry(0.175, 22, 16), eyeMat);
          sclera.scale.set(1.0, 1.0, 0.9);
          sclera.castShadow = true;
          eyeGroup.add(sclera);
          const pupil = new THREE.Mesh(new THREE.SphereGeometry(0.072, 14, 12), pupilMat);
          pupil.position.set(0, 0.0, 0.124);
          pupil.scale.set(1.0, 1.0, 0.55);
          eyeGroup.add(pupil);
          headPivot.add(eyeGroup);
        }
        makeGooglyEye(-1);
        makeGooglyEye(1);

        const leftLeg = null;
        const rightLeg = null;
        const leftArm = null;
        const rightArm = null;
        const mouthParts = { headPivot, open: 0 };
        const ponytailPivot = null;
        const rollerPivot = new THREE.Group();

        // 5: Roller (Mega Paint Roller)
        rollerPivot.position.set(0, 0.36, 1.15);
        const rollerMat = gunAccentMat;
        const roller = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 2.2, 18), rollerMat);
        roller.rotation.z = Math.PI / 2;
        roller.castShadow = true;
        rollerPivot.add(roller);
        const capGeo = new THREE.CylinderGeometry(0.34, 0.34, 0.12, 16);
        [-1.12, 1.12].forEach((cx) => {
          const cap = new THREE.Mesh(capGeo, darkMat);
          cap.rotation.z = Math.PI / 2;
          cap.position.x = cx;
          rollerPivot.add(cap);
        });

        group.add(rollerPivot);

        // Weapon mount on right/front side
        const weaponMount = new THREE.Group();
        weaponMount.position.set(0.66, 1.02, 0.25);
        group.add(weaponMount);

        // 1: Shooter (Rapid Paint Gun)
        const shooterMesh = new THREE.Group();
        const shBody = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.32, 1.05), metalMat);
        shBody.position.set(0, 0, 0.35);
        shBody.castShadow = true;
        shooterMesh.add(shBody);
        const shTank = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.18, 0.55, 14), gunAccentMat);
        shTank.rotation.x = Math.PI / 2;
        shTank.position.set(0, 0.28, 0.25);
        shooterMesh.add(shTank);
        const shTip = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.14, 0.32, 12), whiteMat);
        shTip.rotation.x = Math.PI / 2;
        shTip.position.set(0, 0, 0.98);
        shooterMesh.add(shTip);
        weaponMount.add(shooterMesh);

        // 2: Shotgun (Wide Double-Barrel Paint Blaster)
        const shotgunMesh = new THREE.Group();
        const sgStock = new THREE.Mesh(new THREE.BoxGeometry(0.46, 0.34, 0.85), metalMat);
        sgStock.position.set(0, 0, 0.25);
        sgStock.castShadow = true;
        shotgunMesh.add(sgStock);
        [-0.14, 0.14].forEach((bx) => {
          const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.12, 0.88, 12), gunAccentMat);
          barrel.rotation.x = Math.PI / 2;
          barrel.position.set(bx, 0.04, 0.72);
          barrel.castShadow = true;
          shotgunMesh.add(barrel);
        });
        const sgMuzzle = new THREE.Mesh(new THREE.BoxGeometry(0.54, 0.32, 0.14), whiteMat);
        sgMuzzle.position.set(0, 0.04, 1.12);
        shotgunMesh.add(sgMuzzle);
        weaponMount.add(shotgunMesh);

        // 3: Bazooka (Heavy Paint Cannon)
        const bazookaMesh = new THREE.Group();
        const bzTube = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.24, 1.65, 16), metalMat);
        bzTube.rotation.x = Math.PI / 2;
        bzTube.position.set(0.05, 0.22, 0.42);
        bzTube.castShadow = true;
        bazookaMesh.add(bzTube);
        const bzRing = new THREE.Mesh(new THREE.CylinderGeometry(0.33, 0.33, 0.28, 16), gunAccentMat);
        bzRing.rotation.x = Math.PI / 2;
        bzRing.position.set(0.05, 0.22, 1.15);
        bazookaMesh.add(bzRing);
        const bzBack = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.22, 0.24, 16), darkMat);
        bzBack.rotation.x = Math.PI / 2;
        bzBack.position.set(0.05, 0.22, -0.45);
        bazookaMesh.add(bzBack);
        weaponMount.add(bazookaMesh);

        // 4: Laser (Ink Beam Emitter)
        const laserMesh = new THREE.Group();
        const lzCore = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.28, 1.15), whiteMat);
        lzCore.position.set(0, 0.04, 0.38);
        lzCore.castShadow = true;
        laserMesh.add(lzCore);
        const lzCoil = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.18, 0.65, 12), glowMat);
        lzCoil.rotation.x = Math.PI / 2;
        lzCoil.position.set(0, 0.04, 0.68);
        laserMesh.add(lzCoil);
        const lzTip = new THREE.Mesh(new THREE.ConeGeometry(0.16, 0.4, 8), glowMat);
        lzTip.rotation.x = Math.PI / 2;
        lzTip.position.set(0, 0.04, 1.2);
        laserMesh.add(lzTip);
        weaponMount.add(laserMesh);

        // 5: Gatling (Rotary Mini-Gun)
        const gatlingMesh = new THREE.Group();
        const gtHousing = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.26, 0.65, 14), metalMat);
        gtHousing.rotation.x = Math.PI / 2;
        gtHousing.position.set(0, 0, 0.18);
        gatlingMesh.add(gtHousing);
        const gtBarrels = new THREE.Group();
        gtBarrels.position.set(0, 0, 0.85);
        for (let i = 0; i < 4; i++) {
          const a = (i / 4) * Math.PI * 2;
          const b = new THREE.Mesh(new THREE.CylinderGeometry(0.065, 0.065, 1.1, 10), gunAccentMat);
          b.rotation.x = Math.PI / 2;
          b.position.set(Math.cos(a) * 0.14, Math.sin(a) * 0.14, 0);
          gtBarrels.add(b);
        }
        gatlingMesh.add(gtBarrels);
        const gtDrum = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.24, 0.34, 14), gunAccentMat);
        gtDrum.rotation.z = Math.PI / 2;
        gtDrum.position.set(0.28, -0.22, 0.25);
        gatlingMesh.add(gtDrum);
        weaponMount.add(gatlingMesh);

        // Muzzle Flash Sphere
        const muzzleFlash = new THREE.Mesh(
          new THREE.SphereGeometry(0.28, 10, 8),
          new THREE.MeshBasicMaterial({ color: 0xffffff, transparent: true, opacity: 0 })
        );
        muzzleFlash.position.set(0, 0.05, 1.38);
        weaponMount.add(muzzleFlash);

        // Laser Beam Mesh (world-oriented forward)
        const beamGeo = new THREE.CylinderGeometry(0.2, 0.2, 1, 10);
        beamGeo.rotateX(Math.PI / 2);
        beamGeo.translate(0, 0, 0.5);
        const beamMesh = new THREE.Mesh(beamGeo, glowMat);
        beamMesh.position.set(0.66, 1.02, 1.41);
        beamMesh.visible = false;
        group.add(beamMesh);

                // 6: Brush (筆 — cleanly aligned single-axis handle -> ferrule -> belly -> tip)
        const brushPivot = new THREE.Group();
        brushPivot.position.set(0.32, 0.92, 0.25);

        const brushShaft = new THREE.Group();
        // Angle gently forward & downward toward the floor
        brushShaft.rotation.x = 0.42;
        brushPivot.add(brushShaft);

        const woodMat = new THREE.MeshStandardMaterial({ color: 0x7c583c, roughness: 0.6 });
        // Handle along local +Z from z = -0.15 to z = +1.45
        const handleGeo = new THREE.CylinderGeometry(0.068, 0.056, 1.6, 16);
        handleGeo.rotateX(Math.PI / 2);
        const brushHandle = new THREE.Mesh(handleGeo, woodMat);
        brushHandle.position.set(0, 0, 0.65);
        brushHandle.castShadow = true;
        brushShaft.add(brushHandle);

        // Metal ferrule collar flush at handle front end (z = 1.45..1.69)
        const ferruleGeo = new THREE.CylinderGeometry(0.095, 0.072, 0.24, 16);
        ferruleGeo.rotateX(Math.PI / 2);
        const ferrule = new THREE.Mesh(ferruleGeo, metalMat);
        ferrule.position.set(0, 0, 1.57);
        ferrule.castShadow = true;
        brushShaft.add(ferrule);

        // Rounded brush bristle belly seated snugly in ferrule (z = 1.69..2.02)
        const bristleBelly = new THREE.Mesh(new THREE.SphereGeometry(0.21, 20, 16), gunAccentMat);
        bristleBelly.scale.set(1.0, 0.85, 1.25);
        bristleBelly.position.set(0, 0, 1.84);
        bristleBelly.castShadow = true;
        brushShaft.add(bristleBelly);

        // Tapered brush tip pointing cleanly forward along +Z (z = 1.92..2.42)
        const tipGeo = new THREE.ConeGeometry(0.185, 0.52, 20);
        tipGeo.rotateX(Math.PI / 2);
        const bristleTip = new THREE.Mesh(tipGeo, gunAccentMat);
        bristleTip.scale.set(1.0, 0.85, 1.0);
        bristleTip.position.set(0, 0, 2.18);
        bristleTip.castShadow = true;
        brushShaft.add(bristleTip);

        group.add(brushPivot);

        const weaponMeshes = [shooterMesh, shotgunMesh, bazookaMesh, laserMesh, gatlingMesh, rollerPivot, brushPivot];

        // No rings at feet and no floating cone above head
        const dashRing = null;
        const bombRing = null;

        scene.add(group);
        return { group, charPivot, leftLeg, rightLeg, leftArm, rightArm, ponytailPivot, bodyMat, rollerMat, glowMat, roller, weaponMount, weaponMeshes, gtBarrels, muzzleFlash, beamMesh, dashRing, bombRing, mouthParts };
      }

      // --- Shared Geometries for Particles / Bombs / Items ---
      const dropGeo = new THREE.SphereGeometry(0.18, 10, 8);
      const bulletGeo = new THREE.SphereGeometry(0.22, 10, 8);
      const rocketGeo = new THREE.SphereGeometry(0.52, 14, 12);
      const bombGeo = new THREE.SphereGeometry(0.45, 18, 14);
      const itemGeo = new THREE.OctahedronGeometry(0.55, 0);

      // Weapons: 0=shooter, 1=shotgun, 2=bazooka, 3=laser, 4=gatling, 5=roller
      const WEAPONS = ["shooter", "shotgun", "bazooka", "laser", "gatling", "roller", "brush"];
      const WEAPON_NAMES = ["シューター", "ショットガン", "バズーカ", "レーザー", "ガトリング", "メガローラー", "ブラシ"];
      const WEAPON_SVGS = [
        // Shooter (Paint Gun)
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="8" width="22" height="7" rx="2" fill="currentColor" fill-opacity="0.22"/><rect x="10" y="3" width="11" height="5" rx="2" fill="currentColor"/><path d="M26 10h6v3h-6"/><path d="M8 15l-2 6h4l2-6"/></svg>`,
        // Shotgun (Double-barrel)
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 16l5-2v-4l22-1v3H10"/><path d="M10 13h22v3H10"/><path d="M3 16l-1 4h4l2-5"/></svg>`,
        // Bazooka (Heavy Cannon)
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="7" width="25" height="9" rx="3" fill="currentColor" fill-opacity="0.24"/><path d="M29 6v11l4-2V8l-4-2z" fill="currentColor"/><path d="M2 6v11l2-2V8L2 6z"/><path d="M12 16l-1 4"/></svg>`,
        // Laser (Ink Beam Emitter)
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="8" width="16" height="8" rx="2" fill="currentColor" fill-opacity="0.2"/><path d="M20 9l5 3-5 3V9z" fill="currentColor"/><path d="M26 12h7" stroke-width="2.5"/></svg>`,
        // Gatling (Rotary Mini-Gun)
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="8" width="10" height="8" rx="2" fill="currentColor" fill-opacity="0.25"/><path d="M14 9h18M14 12h18M14 15h18"/><rect x="19" y="7" width="2" height="10" fill="currentColor"/><rect x="27" y="7" width="2" height="10" fill="currentColor"/><path d="M7 16l-1 4h5l1-4"/></svg>`,
        // Mega Roller
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="6" y="4" width="24" height="7" rx="3" fill="currentColor" fill-opacity="0.3"/><path d="M30 7.5h2v6H18v7"/><rect x="16" y="17" width="4" height="4" rx="1" fill="currentColor"/></svg>`,
        // Ink Brush (筆)
        `<svg viewBox="0 0 36 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 19L22 5"/><path d="M21 6c2-2 6-3 9-1-1 4-4 7-8 7-1 0-2-2-1-6z" fill="currentColor" fill-opacity="0.4"/><path d="M20 11l-4 4"/></svg>`
      ];

      const weaponHudDot = document.getElementById("weaponHudDot");
      const weaponHudName = document.getElementById("weaponHudName");
      const weaponBar = document.getElementById("weaponBar");

      let weaponCycleBtn = null;

      function buildWeaponBar() {
        weaponBar.innerHTML = "";
        weaponCycleBtn = document.createElement("button");
        weaponCycleBtn.type = "button";
        weaponCycleBtn.id = "weaponCycleBtn";
        weaponCycleBtn.className = "wbtn active";
        weaponCycleBtn.setAttribute("aria-label", "武器切替");
        weaponCycleBtn.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          ensureAudio();
          switchWeapon(1);
        });
        weaponCycleBtn.addEventListener("click", (e) => {
          e.stopPropagation();
        });
        weaponBar.appendChild(weaponCycleBtn);
        syncWeaponHud();
      }

      function syncWeaponHud() {
        const col = PALETTE[playerColorIdx] ? PALETTE[playerColorIdx].css : "#00b8e6";
        weaponBar.style.setProperty("--active-color", col);
        if (weaponHudDot) {
          weaponHudDot.style.background = col;
          weaponHudDot.style.boxShadow = `0 0 8px ${col}`;
        }
        if (weaponHudName) {
          const nextIdx = (weaponIdx + 1) % WEAPONS.length;
          weaponHudName.textContent = `${nextIdx + 1} ${WEAPON_NAMES[nextIdx] || ""}`;
        }
        if (weaponCycleBtn) {
          weaponCycleBtn.innerHTML = `<span class="wnum">${weaponIdx + 1}</span>${WEAPON_SVGS[weaponIdx]}`;
          weaponCycleBtn.setAttribute("aria-label", `${weaponIdx + 1} ${WEAPON_NAMES[weaponIdx]}（タップで次へ）`);
        }
      }

      // --- State ---
      let actors = [];
      let projectiles = [];
      let targets = [];      // Moving 3D target CPUs
      let slashWaves = [];   // Vertical crescent slash waves from jumping roller
      const TARGET_COUNT = 5;
      let droplets = [];
      let bombs = [];
      let items = [];
      let weaponIdx = 0; // Start with Paint Shooter Gun!
      let fireCooldown = 0;
      let muzzleTimer = 0;
      let recoilZ = 0;
      let laserCharge = 0;          // 0 -> 0.8s charge timer
      const LASER_CHARGE_TIME = 0.8;
      let laserBlastTimer = 0;      // visible lingering thick beam after firing
      let laserChargeSfxTimer = 0;
      let playerY = 0;
      let playerVy = 0;
      let isJumping = false;
      let hasSlashedThisJump = false;
      let lastLookTapTime = 0;
      let rollerSwingTimer = 0;     // 0 -> 0.36s vertical slash animation
      let rollerSwingCooldown = 0;
      let brushSwipeTimer = 0;
      let brushSwipeDir = 1;
      let ink = 100;                // 0 -> 100 ink tank
      const MAX_INK = 100;
      let emptyInkSfxTimer = 0;
      let hitBurstTimer = null;
      const inkHudEl = document.getElementById("inkHud");
      const inkFillEl = document.getElementById("inkFill");
      const diveModeBtn = document.getElementById("diveModeBtn");
      const manualDiveBtn = document.getElementById("manualDiveBtn");
      const btnSizeBtn = document.getElementById("btnSizeBtn");
      const aimDrawer = document.getElementById("aimDrawer");
      const aimToggleArrow = document.getElementById("aimToggleArrow");

      if (aimToggleArrow && aimDrawer) {
        aimToggleArrow.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          e.preventDefault();
          const opened = aimDrawer.classList.toggle("open");
          aimToggleArrow.textContent = opened ? "◀" : "▶";
        });
        aimToggleArrow.addEventListener("click", (e) => e.stopPropagation());
      }

      const aimHeightHud = document.getElementById("aimHeightHud");
      const aimHeightThumb = document.getElementById("aimHeightThumb");
      const reticleEl = document.getElementById("reticle");
      const hitBurstEl = document.getElementById("hitBurst");
      let aimSliderT = 0.5; // 0 = top (18%), 0.5 = center (50%), 1 = bottom (82%)
      let aimSlidingId = null;
      const BTN_SCALES = [
        { label: "潜る: 小", val: 1.0 },
        { label: "潜る: 中", val: 1.28 },
        { label: "潜る: 大", val: 1.56 }
      ];
      let btnSizeIdx = 0;

      // 0 = 自動 (Auto), 1 = 長押 (Hold)
      let diveMode = 0;
      let manualDiveTouch = false;

      function syncDiveModeUi() {
        const col = PALETTE[playerColorIdx] ? PALETTE[playerColorIdx].css : "#00b8e6";
        const labels = ["自動", "長押"];
        if (diveModeBtn) {
          diveModeBtn.textContent = labels[diveMode];
          diveModeBtn.classList.toggle("manual", diveMode === 1);
          diveModeBtn.style.setProperty("--active-color", col);
        }
        if (manualDiveBtn) {
          manualDiveBtn.classList.toggle("visible", diveMode === 1);
          manualDiveBtn.style.setProperty("--active-color", col);
          manualDiveBtn.classList.toggle("held", manualDiveTouch);
          manualDiveBtn.textContent = "潜る";
        }
        if (btnSizeBtn) {
          btnSizeBtn.style.display = diveMode === 1 ? "inline-flex" : "none";
        }

      }

      if (btnSizeBtn) {
        btnSizeBtn.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          ensureAudio();
          btnSizeIdx = (btnSizeIdx + 1) % BTN_SCALES.length;
          stageEl.style.setProperty("--btn-scale", String(BTN_SCALES[btnSizeIdx].val));
          btnSizeBtn.textContent = BTN_SCALES[btnSizeIdx].label;
          sfxSwitch();
        });
        btnSizeBtn.addEventListener("click", (e) => e.stopPropagation());
      }
      function applyAimHeight() {
        const topPct = 18 + aimSliderT * 64; // 18% (high) .. 50% (center) .. 82% (low)
        const ndcY = 1 - (topPct / 50);      // +0.64 .. 0 .. -0.64
        if (reticleEl) reticleEl.style.top = topPct + "%";
        if (hitBurstEl) hitBurstEl.style.top = topPct + "%";
        if (aimHeightThumb) aimHeightThumb.style.top = (aimSliderT * 100) + "%";
        if (aimHeightHud) aimHeightHud.setAttribute("aria-valuenow", String(Math.round((1 - aimSliderT) * 100)));
        if (typeof centerNDC !== "undefined") centerNDC.y = ndcY;
      }
      function updateAimFromPointer(e) {
        const pt = toLocalPoint(e.clientX, e.clientY);
        const trackH = 132;
        const trackTop = stageH * 0.5 - trackH * 0.5;
        aimSliderT = Math.max(0, Math.min(1, (pt.y - trackTop) / trackH));
        applyAimHeight();
      }
      if (aimHeightHud) {
        aimHeightHud.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          e.preventDefault();
          aimSlidingId = e.pointerId;
          if (aimHeightHud.setPointerCapture) {
            try { aimHeightHud.setPointerCapture(e.pointerId); } catch (_) {}
          }
          updateAimFromPointer(e);
        });
        aimHeightHud.addEventListener("pointermove", (e) => {
          if (e.pointerId !== aimSlidingId) return;
          e.stopPropagation();
          e.preventDefault();
          updateAimFromPointer(e);
        });
        const endAimSlide = (e) => {
          if (e.pointerId !== aimSlidingId) return;
          e.stopPropagation();
          aimSlidingId = null;
        };
        aimHeightHud.addEventListener("pointerup", endAimSlide);
        aimHeightHud.addEventListener("pointercancel", endAimSlide);
        aimHeightHud.addEventListener("click", (e) => e.stopPropagation());
      }

      if (diveModeBtn) {
        diveModeBtn.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          ensureAudio();
          diveMode = (diveMode + 1) % 2;
          manualDiveTouch = false;
          syncDiveModeUi();
          sfxSwitch();
        });
        diveModeBtn.addEventListener("click", (e) => e.stopPropagation());
      }

      if (manualDiveBtn) {
        manualDiveBtn.addEventListener("pointerdown", (e) => {
          e.stopPropagation();
          ensureAudio();
          manualDiveTouch = true;
          syncDiveModeUi();
        });
        const releaseDive = (e) => {
          e.stopPropagation();
          manualDiveTouch = false;
          syncDiveModeUi();
        };
        manualDiveBtn.addEventListener("pointerup", releaseDive);
        manualDiveBtn.addEventListener("pointercancel", releaseDive);
        manualDiveBtn.addEventListener("pointerleave", releaseDive);
        manualDiveBtn.addEventListener("click", (e) => e.stopPropagation());
      }

      function triggerHitBurst() {
        if (!hitBurstEl) return;
        hitBurstEl.classList.remove("show");
        void hitBurstEl.offsetWidth; // restart quick flash
        hitBurstEl.classList.add("show");
        clearTimeout(hitBurstTimer);
        hitBurstTimer = setTimeout(() => {
          hitBurstEl.classList.remove("show");
        }, 160);
      }

      function syncInkHud() {
        if (!inkFillEl) return;
        const pct = Math.max(0, Math.min(100, (ink / MAX_INK) * 100));
        inkFillEl.style.height = pct.toFixed(1) + "%";
        const col = PALETTE[playerColorIdx] ? PALETTE[playerColorIdx].css : "#00b8e6";
        const inkCol = pct < 18 ? "#ff4d7d" : col;
        inkFillEl.style.background = inkCol;
        inkFillEl.style.boxShadow = `0 0 8px ${inkCol}`;
        if (inkHudEl) inkHudEl.classList.toggle("low", pct < 18);
      }

      const INK_PER_CELL = 0.04; // Ink cost scales directly with newly painted area!

      function hasInk() {
        if (ink > 0.15) return true;
        if (emptyInkSfxTimer <= 0) {
          emptyInkSfxTimer = 0.25;
          playTone(170, 0.08, "square", 0.035, 130);
        }
        return false;
      }

      function consumeInkForPaintedCells(cells) {
        if (cells <= 0) return;
        ink = Math.max(0, ink - cells * INK_PER_CELL);
        syncInkHud();
      }
      let gridDirty = true;
      let itemSpawnTimer = 4.2;
      let activePadIndex = -1;
      let prevPadButtons = [];
      let playerColorIdx = 0;
      let screenShake = 0;
      let animTime = 0;
      // Camera orbit state (Right Stick / Right-drag / IJKL / Wheel)
      let camYaw = -Math.PI / 2;
      let camPitch = 0.42; // low third-person angle (~24 deg)
      let camDist = 10.2;
      const DEFAULT_YAW = -Math.PI / 2;
      const DEFAULT_PITCH = 0.42;
      const DEFAULT_DIST = 10.2;
      let camDragging = false;
      let lastCamX = 0;
      let lastCamY = 0;

      let lastTime = performance.now();
      let rafId = null;

      // Keyboard & 3-Zone Multi-Touch/Pointer Input (Left 1/3: Walk, Mid 1/3: Fire, Right 1/3: Look)
      const keys = new Set();
      let moveTouchId = null;
      let moveOrigin = { x: 0, y: 0 };
      let moveVec = { x: 0, y: 0 };
      let lookTouchId = null;
      let lookLast = { x: 0, y: 0 };
      let fireTouchId = null;
      let fireTouchActive = false;

      // --- Actors & Arena Setup ---
      function makeActor(id, isPlayer, colorObj, x, z) {
        const meshData = createPainterMesh(colorObj.hex, isPlayer);
        meshData.group.position.set(x, 0, z);
        meshData.group.scale.setScalar(0.72);
        return {
          id,
          isPlayer,
          color: colorObj,
          mesh: meshData.group,
          bodyMat: meshData.bodyMat,
          rollerMat: meshData.rollerMat,
          glowMat: meshData.glowMat,
          roller: meshData.roller,
          weaponMount: meshData.weaponMount,
          weaponMeshes: meshData.weaponMeshes,
          gtBarrels: meshData.gtBarrels,
          muzzleFlash: meshData.muzzleFlash,
          beamMesh: meshData.beamMesh,
          charPivot: meshData.charPivot,
          leftLeg: meshData.leftLeg,
          rightLeg: meshData.rightLeg,
          leftArm: meshData.leftArm,
          rightArm: meshData.rightArm,
          ponytailPivot: meshData.ponytailPivot,
          dashRing: meshData.dashRing,
          bombRing: meshData.bombRing,
          mouthParts: meshData.mouthParts,
          x,
          z,
          vx: 0,
          vz: 0,
          angle: id === 2 ? -Math.PI / 2 : Math.PI / 2,
          baseSpeed: isPlayer ? 9.8 : 8.2,
          dashEnergy: 100,
          bombEnergy: 100,
          rollerTimer: 0,
          speedTimer: 0,
          dashing: false,
          aiTimer: 0,
          aiAngle: Math.random() * Math.PI * 2,
          splatTimer: 0
        };
      }

      function clearArena() {
        grid.fill(0);
        projectiles.forEach((pr) => scene.remove(pr.mesh));
        projectiles = [];
        slashWaves.forEach((sw) => scene.remove(sw.mesh));
        slashWaves = [];
        bombs.forEach((b) => scene.remove(b.mesh));
        bombs = [];
        items.forEach((it) => scene.remove(it.mesh));
        items = [];
        droplets.forEach((d) => scene.remove(d.mesh));
        droplets = [];

        actors.forEach((a) => {
          a.x = 0;
          a.z = 0;
          a.angle = Math.PI / 2;
          a.vx = 0;
          a.vz = 0;
          a.dashEnergy = 100;
          a.bombEnergy = 100;
          a.rollerTimer = 0;
          a.speedTimer = 0;
        });
        ink = MAX_INK;
        syncInkHud();
        initTargets();
        gridDirty = true;
      }

      function initActors() {
        const pColor = PALETTE[playerColorIdx];
        actors = [
          makeActor(1, true, pColor, 0, 0)
        ];
        applyWeaponVisuals();
        gridDirty = true;
      }

      function applyWeaponVisuals() {
        const p = actors[0];
        if (!p || !p.weaponMeshes) return;
        if (p.weaponMount) p.weaponMount.visible = !p._submerged;
        p.weaponMeshes.forEach((m, i) => {
          m.visible = (i === weaponIdx) && !(i === 5 && p._submerged);
        });
        laserCharge = 0;
        laserBlastTimer = 0;
        if (p.beamMesh) p.beamMesh.visible = false;
        syncWeaponHud();
      }

      function switchWeapon(dir) {
        weaponIdx = (weaponIdx + dir + WEAPONS.length) % WEAPONS.length;
        applyWeaponVisuals();
        sfxSwitch();
        rumble(0.1, 0.16, 40);
      }

      function setWeapon(idx) {
        if (idx < 0 || idx >= WEAPONS.length || idx === weaponIdx) return;
        weaponIdx = idx;
        applyWeaponVisuals();
        sfxSwitch();
        rumble(0.1, 0.16, 40);
      }

      function cyclePlayerColor() {
        const usedByBots = actors.filter((a) => !a.isPlayer).map((a) => a.color.hex);
        let next = (playerColorIdx + 1) % PALETTE.length;
        let guard = 0;
        while (usedByBots.includes(PALETTE[next].hex) && guard < PALETTE.length) {
          next = (next + 1) % PALETTE.length;
          guard++;
        }
        playerColorIdx = next;
        const p = actors[0];
        if (p) {
          p.color = PALETTE[playerColorIdx];
          p.bodyMat.color.setHex(p.color.hex);
          p.rollerMat.color.setHex(p.color.hex);
          if (p.glowMat) {
            p.glowMat.color.setHex(p.color.hex);
            p.glowMat.emissive.setHex(p.color.hex);
          }
          if (p.bombRing) p.bombRing.material.color.setHex(p.color.hex);
          gridDirty = true;
          syncWeaponHud();
          syncDiveModeUi();
          sfxColor();
          rumble(0.12, 0.18, 45);
        }
      }

      // --- Painting ---
      function worldToGrid(wx, wz) {
        const gx = ((wx + HALF_W) / ARENA_W) * GRID_W;
        const gy = ((wz + HALF_D) / ARENA_D) * GRID_H;
        return [gx, gy];
      }

      function getFloorTeamAt(wx, wz) {
        const [gx, gy] = worldToGrid(wx, wz);
        const ix = Math.max(0, Math.min(GRID_W - 1, Math.floor(gx)));
        const iy = Math.max(0, Math.min(GRID_H - 1, Math.floor(gy)));
        return grid[iy * GRID_W + ix];
      }

      function paintCircleWorld(wx, wz, worldRadius, teamId) {
        if (!teamId) return 0;
        const [gx, gy] = worldToGrid(wx, wz);
        const r = (worldRadius / ARENA_W) * GRID_W;
        const minX = Math.max(0, Math.floor(gx - r));
        const maxX = Math.min(GRID_W - 1, Math.ceil(gx + r));
        const minY = Math.max(0, Math.floor(gy - r));
        const maxY = Math.min(GRID_H - 1, Math.ceil(gy + r));
        const r2 = r * r;
        let changed = 0;
        let covered = 0;
        for (let y = minY; y <= maxY; y++) {
          const dy = y - gy;
          const row = y * GRID_W;
          for (let x = minX; x <= maxX; x++) {
            const dx = x - gx;
            if (dx * dx + dy * dy <= r2) {
              const idx = row + x;
              covered++;
              if (grid[idx] !== teamId) {
                grid[idx] = teamId;
                changed++;
              }
            }
          }
        }
        if (changed > 0) gridDirty = true;
        if (teamId === 1 && !mpApplyingRemotePaint && covered > 0) {
          mpBroadcastPaint(wx, wz, worldRadius);
        }
        return covered;
      }

      function syncPaintTexture() {
        if (!gridDirty) return;
        const data = paintImg.data;
        const teamRgbs = [[18, 20, 26]];
        actors.forEach((a) => { teamRgbs[a.id] = a.color.rgb; });
        for (let ci = 0; ci < PALETTE.length; ci++) { teamRgbs[10 + ci] = PALETTE[ci].rgb; }

        for (let i = 0; i < grid.length; i++) {
          const rgb = teamRgbs[grid[i]] || teamRgbs[0];
          const p = i * 4;
          data[p] = rgb[0];
          data[p + 1] = rgb[1];
          data[p + 2] = rgb[2];
          data[p + 3] = 255;
        }
        paintCtx.putImageData(paintImg, 0, 0);
        paintTex.needsUpdate = true;
        gridDirty = false;
      }

      // --- 3D Droplets & Bombs ---
      function spawnDroplets(wx, wz, colorHex, count = 6, spread = 4.5) {
        const mat = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.25 });
        for (let i = 0; i < count; i++) {
          const mesh = new THREE.Mesh(dropGeo, mat);
          const ang = Math.random() * Math.PI * 2;
          const spd = spread * (0.4 + Math.random() * 0.8);
          mesh.position.set(wx, 0.55, wz);
          const s = 0.7 + Math.random() * 1.1;
          mesh.scale.setScalar(s);
          scene.add(mesh);
          droplets.push({
            mesh,
            vx: Math.cos(ang) * spd,
            vy: 3.2 + Math.random() * 4.2,
            vz: Math.sin(ang) * spd,
            life: 0.55 + Math.random() * 0.25
          });
        }
      }

      const aimRaycaster = new THREE.Raycaster();
      const centerNDC = new THREE.Vector2(0, 0);
      applyAimHeight();
      const aimFloorPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
      const aimTarget = new THREE.Vector3();

      function getReticleAimPoint(actor) {
        aimRaycaster.setFromCamera(centerNDC, camera);
        const rayDir = aimRaycaster.ray.direction;
        const isUpward = (camPitch < 0.02 || rayDir.y >= -0.04);
        if (isUpward) {
          // True 3D upward aim point along camera ray so balls arc skyward!
          aimTarget.copy(camera.position).addScaledVector(rayDir, 28);
          return { pt: aimTarget, upward: true, rayDir: rayDir.clone() };
        }
        const hit = aimRaycaster.ray.intersectPlane(aimFloorPlane, aimTarget);
        if (!hit) {
          aimTarget.copy(camera.position).addScaledVector(rayDir, 28);
          return { pt: aimTarget, upward: true, rayDir: rayDir.clone() };
        }
        const dx = aimTarget.x - actor.x;
        const dz = aimTarget.z - actor.z;
        const dist = Math.hypot(dx, dz);
        if (dist > 48) {
          aimTarget.x = actor.x + (dx / dist) * 48;
          aimTarget.z = actor.z + (dz / dist) * 48;
        }
        return { pt: aimTarget, upward: false, rayDir: rayDir.clone() };
      }

      function isInMpBuilding(x, z) {
        return z < -HALF_D + 0.1;
      }

      function fireWeapon(actor, dt) {
        if (actor.isPlayer && typeof tryShootReceptionist === "function" && tryShootReceptionist()) {
          return;
        }
        if (actor.isPlayer && isInMpBuilding(actor.x, actor.z)) {
          if (actor.beamMesh) actor.beamMesh.visible = false;
          return;
        }
        const wtype = WEAPONS[weaponIdx];
        if (wtype === "roller") {
          if (actor.beamMesh) actor.beamMesh.visible = false;
          if (isJumping && actor.isPlayer) {
            rollerVerticalSlash(actor);
          }
          return;
        }

        if (wtype === "brush") {
          if (actor.beamMesh) actor.beamMesh.visible = false;
          if (isJumping && actor.isPlayer) {
            rollerVerticalSlash(actor, true); // Same vertical slash wave as Roller, just narrower!
          }
          return;
        }

        const aimInfo = getReticleAimPoint(actor);
        const aimPt = aimInfo.pt;
        const toTargetX = aimPt.x - actor.x;
        const toTargetZ = aimPt.z - actor.z;
        const flatDist = Math.hypot(toTargetX, toTargetZ);
        if (flatDist > 0.25) {
          actor.angle = Math.atan2(toTargetX, toTargetZ);
        }

        const dirX = Math.sin(actor.angle);
        const dirZ = Math.cos(actor.angle);
        const sideX = Math.cos(actor.angle);
        const sideZ = -Math.sin(actor.angle);
        const muzzleX = actor.x + sideX * 0.48 + dirX * 1.0;
        const muzzleY = 0.74;
        const muzzleZ = actor.z + sideZ * 0.48 + dirZ * 1.0;

        // 3D vector from muzzle straight to reticle hit point on floor
        const aimDx = aimPt.x - muzzleX;
        const aimDy = 0.1 - muzzleY;
        const aimDz = aimPt.z - muzzleZ;
        const aimDist = Math.max(0.5, Math.hypot(aimDx, aimDy, aimDz));
        const aimYaw = Math.atan2(aimDx, aimDz);

        if (wtype === "laser") {
          const maxLen = 95;
          let beamLen = maxLen;
          for (let d = 1.0; d <= maxLen; d += 0.6) {
            const tx = muzzleX + dirX * d;
            const tz = muzzleZ + dirZ * d;
            if (Math.abs(tx) > HALF_W - 0.2 || Math.abs(tz) > HALF_D - 0.2) {
              beamLen = d;
              break;
            }
          }

          if (laserBlastTimer > 0) {
            return;
          }

          // Charge up over 0.8 seconds
          laserCharge += dt;
          const pct = Math.min(1, laserCharge / LASER_CHARGE_TIME);

          if (actor.beamMesh) {
            actor.beamMesh.visible = true;
            const thin = 0.12 + pct * 0.26 + Math.sin(animTime * 55) * 0.04;
            actor.beamMesh.scale.set(thin, thin, Math.max(1, beamLen));
          }
          if (actor.muzzleFlash) {
            actor.muzzleFlash.material.opacity = 0.25 + pct * 0.7;
            actor.muzzleFlash.scale.setScalar(0.35 + pct * 0.95);
          }
          laserChargeSfxTimer -= dt;
          if (laserChargeSfxTimer <= 0) {
            laserChargeSfxTimer = 0.11;
            playTone(320 + pct * 540, 0.1, "sine", 0.032, 380 + pct * 620);
          }

          // Full charge reached! Fire & paint path scaled by remaining ink!
          if (laserCharge >= LASER_CHARGE_TIME) {
            if (!hasInk()) { laserCharge = LASER_CHARGE_TIME * 0.92; return; }
            laserCharge = 0;
            laserBlastTimer = 0.24;
            recoilZ = 0.42;
            muzzleTimer = 0.16;
            screenShake = 0.42;
            // Full charge Laser costs exactly 1/2 ink tank (50). If less remains, range & width scale down!
            const LASER_COST = MAX_INK * 0.5;
            const startInkRatio = Math.min(1, ink / LASER_COST);
            const actualLen = Math.max(1.5, beamLen * startInkRatio);
            const paintR = 0.65 + startInkRatio * 0.7;
            for (let d = 0.4; d <= actualLen; d += 0.5) {
              const bx = muzzleX + dirX * d;
              const bz = muzzleZ + dirZ * d;
              paintCircleWorld(bx, bz, paintR, actor.id);
              if (Math.random() < 0.14) {
                spawnDroplets(bx, bz, actor.color.hex, 1, 3.2);
              }
              targets.forEach((t) => {
                if (!t.dead && Math.hypot(t.x - bx, t.z - bz) < Math.max(1.0, paintR)) {
                  damageTarget(t, 4, actor);
                }
              });
            }
            ink = Math.max(0, ink - LASER_COST);
            syncInkHud();
            if (actor.beamMesh) {
              actor.beamMesh.visible = true;
              const beamThick = 0.7 + startInkRatio * 0.95;
              actor.beamMesh.scale.set(beamThick, beamThick, Math.max(0.8, actualLen));
            }
            playTone(980, 0.18, "sawtooth", 0.09, 240);
            playTone(620, 0.24, "sine", 0.08, 180);
            rumble(0.35, 0.55, 120);
          }
          return;
        }

        if (actor.beamMesh) actor.beamMesh.visible = false;
        if (fireCooldown > 0) return;

        const mat = new THREE.MeshStandardMaterial({
          color: actor.color.hex,
          emissive: actor.color.hex,
          emissiveIntensity: 0.45,
          roughness: 0.18
        });

        function spawnShot(speed, spreadAng, radius, isRocket = false, gravity = 15, life = 2.0, damage = 1, inkMult = 1.0) {
          const ang = aimYaw + spreadAng;
          let vx, vy, vz, actualLife = life;
          if (aimInfo.upward) {
            // Launch skyward along camera's upward pitch for a clean high parabolic arc!
            const elev = Math.max(0.08, Math.min(1.15, Math.asin(Math.max(-1, Math.min(1, aimInfo.rayDir.y))) + 0.14));
            const cosE = Math.cos(elev);
            const sinE = Math.sin(elev);
            const launchSpeed = speed * 1.05;
            vx = Math.sin(ang) * cosE * launchSpeed;
            vy = sinE * launchSpeed;
            vz = Math.cos(ang) * cosE * launchSpeed;
            actualLife = 4.5; // let high arcs fall naturally back to the floor
          } else {
            const tFlight = Math.max(0.08, aimDist / speed);
            // Exact ballistic vertical velocity so shot lands right on the reticle dot!
            vy = Math.max(-14, Math.min(20, (aimDy + 0.5 * gravity * tFlight * tFlight) / tFlight));
            vx = Math.sin(ang) * speed;
            vz = Math.cos(ang) * speed;
          }
          const m = new THREE.Mesh(isRocket ? rocketGeo : bulletGeo, mat);
          m.position.set(muzzleX, muzzleY, muzzleZ);
          if (!isRocket) m.scale.setScalar(0.85 + Math.random() * 0.35);
          scene.add(m);
          projectiles.push({
            actorId: actor.id,
            colorHex: actor.color.hex,
            mesh: m,
            x: muzzleX,
            y: muzzleY,
            z: muzzleZ,
            vx,
            vy,
            vz,
            radius,
            isRocket,
            gravity,
            life: actualLife,
            damage,
            inkMult
          });
        }

        if (wtype === "shooter") {
          if (!hasInk()) return;
          spawnShot(28, (Math.random() - 0.5) * 0.04, 1.35, false, 12, 2.0);
          fireCooldown = 0.075;
          recoilZ = 0.22;
          muzzleTimer = 0.05;
          sfxShoot("shooter");
        } else if (wtype === "shotgun") {
          if (!hasInk()) return;
          for (let i = 0; i < 6; i++) {
            const spread = ((i / 5) - 0.5) * 0.42 + (Math.random() - 0.5) * 0.05;
            spawnShot(24 + Math.random() * 4, spread, 1.55, false, 13, 1.4);
          }
          fireCooldown = 0.42;
          recoilZ = 0.48;
          muzzleTimer = 0.08;
          screenShake = 0.28;
          sfxShoot("shotgun");
          rumble(0.32, 0.48, 95);
        } else if (wtype === "bazooka") {
          if (!hasInk()) return;
          spawnShot(22, 0, 3.85, true, 10, 2.8);
          fireCooldown = 0.65;
          recoilZ = 0.55;
          muzzleTimer = 0.1;
          screenShake = 0.35;
          sfxShoot("bazooka");
          rumble(0.4, 0.65, 130);
        } else if (wtype === "gatling") {
          if (!hasInk()) return;
          spawnShot(32, (Math.random() - 0.5) * 0.18, 0.92, false, 12, 1.8, 0.35, 0.45);
          fireCooldown = 0.02;
          recoilZ = 0.11;
          muzzleTimer = 0.03;
          if (actor.gtBarrels) actor.gtBarrels.rotation.z += 1.05;
          if (Math.random() < 0.55) sfxShoot("gatling");
          rumble(0.1, 0.15, 25);
        }
      }

      function fireSingleShooterShot(actor) {
        if (!hasInk()) return;
        const aimInfo = getReticleAimPoint(actor);
        const aimPt = aimInfo.pt;
        const toTargetX = aimPt.x - actor.x;
        const toTargetZ = aimPt.z - actor.z;
        if (Math.hypot(toTargetX, toTargetZ) > 0.25) {
          actor.angle = Math.atan2(toTargetX, toTargetZ);
        }
        const dirX = Math.sin(actor.angle);
        const dirZ = Math.cos(actor.angle);
        const sideX = Math.cos(actor.angle);
        const sideZ = -Math.sin(actor.angle);
        const muzzleX = actor.x + sideX * 0.48 + dirX * 1.0;
        const muzzleY = 0.74;
        const muzzleZ = actor.z + sideZ * 0.48 + dirZ * 1.0;

        const aimDx = aimPt.x - muzzleX;
        const aimDy = 0.1 - muzzleY;
        const aimDz = aimPt.z - muzzleZ;
        const aimDist = Math.max(0.5, Math.hypot(aimDx, aimDy, aimDz));
        const aimYaw = Math.atan2(aimDx, aimDz);
        const speed = 28;
        const gravity = 12;

        let vx, vy, vz, actualLife = 2.0;
        if (aimInfo.upward) {
          const elev = Math.max(0.08, Math.min(1.15, Math.asin(Math.max(-1, Math.min(1, aimInfo.rayDir.y))) + 0.14));
          const cosE = Math.cos(elev);
          const sinE = Math.sin(elev);
          const launchSpeed = speed * 1.05;
          vx = Math.sin(aimYaw) * cosE * launchSpeed;
          vy = sinE * launchSpeed;
          vz = Math.cos(aimYaw) * cosE * launchSpeed;
          actualLife = 4.5;
        } else {
          const tFlight = Math.max(0.08, aimDist / speed);
          vy = Math.max(-14, Math.min(20, (aimDy + 0.5 * gravity * tFlight * tFlight) / tFlight));
          vx = Math.sin(aimYaw) * speed;
          vz = Math.cos(aimYaw) * speed;
        }

        const mat = new THREE.MeshStandardMaterial({
          color: actor.color.hex,
          emissive: actor.color.hex,
          emissiveIntensity: 0.45,
          roughness: 0.18
        });
        const m = new THREE.Mesh(bulletGeo, mat);
        m.position.set(muzzleX, muzzleY, muzzleZ);
        scene.add(m);
        projectiles.push({
          actorId: actor.id,
          colorHex: actor.color.hex,
          mesh: m,
          x: muzzleX,
          y: muzzleY,
          z: muzzleZ,
          vx,
          vy,
          vz,
          radius: 1.35,
          isRocket: false,
          gravity,
          life: actualLife
        });
        recoilZ = 0.22;
        muzzleTimer = 0.05;
        sfxShoot("shooter");
      }

      function jumpPlayer() {
        if (isJumping) return;
        isJumping = true;
        hasSlashedThisJump = false;
        playerVy = 11.2;
        playTone(300, 0.14, "sine", 0.08, 620);
        rumble(0.14, 0.22, 60);
      }

      function rollerVerticalSlash(actor, isBrush = false) {
        if (hasSlashedThisJump || rollerSwingCooldown > 0) return;
        if (!hasInk()) return;
        hasSlashedThisJump = true;
        rollerSwingTimer = 0.4;
        rollerSwingCooldown = 0.48;
        const aimInfo = getReticleAimPoint(actor);
        const aimPt = aimInfo.pt;
        const toTargetX = aimPt.x - actor.x;
        const toTargetZ = aimPt.z - actor.z;
        if (Math.hypot(toTargetX, toTargetZ) > 0.25) {
          actor.angle = Math.atan2(toTargetX, toTargetZ);
        }
        const dirX = Math.sin(actor.angle);
        const dirZ = Math.cos(actor.angle);

        // Create dramatic vertical crescent slash wave (立ち昇る縦斬撃エフェクト!)
        const waveGroup = new THREE.Group();
        const outerMat = new THREE.MeshBasicMaterial({
          color: actor.color.hex,
          transparent: true,
          opacity: 0.92,
          side: THREE.DoubleSide
        });
        const coreMat = new THREE.MeshBasicMaterial({
          color: 0xffffff,
          transparent: true,
          opacity: 0.95,
          side: THREE.DoubleSide
        });

        // Tall vertical arc crescent standing upright along the cut plane
        const arcGeo = new THREE.TorusGeometry(isBrush ? 1.5 : 2.15, isBrush ? 0.17 : 0.26, 10, 28, Math.PI * 0.92);
        const arcOuter = new THREE.Mesh(arcGeo, outerMat);
        arcOuter.rotation.z = -Math.PI * 0.46;
        arcOuter.rotation.y = Math.PI / 2;
        waveGroup.add(arcOuter);

        const coreGeo = new THREE.TorusGeometry(isBrush ? 1.55 : 2.22, isBrush ? 0.065 : 0.095, 8, 28, Math.PI * 0.85);
        const arcCore = new THREE.Mesh(coreGeo, coreMat);
        arcCore.rotation.z = -Math.PI * 0.425;
        arcCore.rotation.y = Math.PI / 2;
        waveGroup.add(arcCore);

        // Launch wave in the EXACT 3D direction & elevation the player is looking at!
        const rayD = aimInfo.rayDir.clone().normalize();
        const launchSpeed = 26;
        const sx = actor.x + rayD.x * 1.5;
        const sy = Math.max(0.85, playerY + 1.55);
        const sz = actor.z + rayD.z * 1.5;
        const wavePitch = Math.asin(Math.max(-0.9, Math.min(0.9, rayD.y)));
        waveGroup.position.set(sx, sy, sz);
        waveGroup.rotation.order = "YXZ";
        waveGroup.rotation.y = Math.atan2(rayD.x, rayD.z);
        waveGroup.rotation.x = -wavePitch;
        scene.add(waveGroup);

        slashWaves.push({
          actorId: actor.id,
          colorHex: actor.color.hex,
          mesh: waveGroup,
          outerMat,
          coreMat,
          x: sx,
          y: sy,
          z: sz,
          vx: rayD.x * launchSpeed,
          vy: rayD.y * launchSpeed,
          vz: rayD.z * launchSpeed,
          life: 0.65,
          touchR: isBrush ? 0.56 : 0.92,
          maxLife: 0.65
        });

        screenShake = Math.max(screenShake, 0.42);
        playTone(680, 0.14, "sawtooth", 0.09, 190);
        playTone(320, 0.18, "triangle", 0.08, 100);
        rumble(0.36, 0.55, 115);
      }

      function triggerBomb(actor) {
        if (actor.bombEnergy < 100) return;
        if (actor.isPlayer && !hasInk()) return;
        actor.bombEnergy = 0;
        const mat = new THREE.MeshStandardMaterial({
          color: actor.color.hex,
          emissive: actor.color.hex,
          emissiveIntensity: 0.25,
          roughness: 0.2
        });
        const mesh = new THREE.Mesh(bombGeo, mat);
        mesh.position.set(actor.x, 0.9, actor.z);
        mesh.castShadow = true;
        scene.add(mesh);
        bombs.push({
          actorId: actor.id,
          colorHex: actor.color.hex,
          mesh,
          x: actor.x,
          y: 0.9,
          z: actor.z,
          vx: Math.sin(actor.angle) * 11.5,
          vy: 5.8,
          vz: Math.cos(actor.angle) * 11.5,
          fuse: 0.62
        });
        if (actor.isPlayer) {
          playTone(300, 0.1, "sine", 0.07, 500);
          rumble(0.15, 0.25, 60);
        }
      }

      function createTargetMesh(colorHex) {
        const g = new THREE.Group();
        const mat = new THREE.MeshStandardMaterial({
          color: colorHex,
          roughness: 0.28,
          metalness: 0.1
        });
        const r = 0.56;
        const h = 1.05;
        const cy = r + h * 0.5;
        const cyl = new THREE.Mesh(new THREE.CylinderGeometry(r, r, h, 24), mat);
        cyl.position.y = cy;
        cyl.castShadow = true;
        cyl.receiveShadow = true;
        g.add(cyl);
        const top = new THREE.Mesh(new THREE.SphereGeometry(r, 24, 16), mat);
        top.position.y = cy + h * 0.5;
        top.castShadow = true;
        g.add(top);
        const bot = new THREE.Mesh(new THREE.SphereGeometry(r, 24, 16), mat);
        bot.position.y = cy - h * 0.5;
        bot.castShadow = true;
        g.add(bot);
        // Subtle white bullseye ring around middle so it reads cleanly as a target
        const ring = new THREE.Mesh(
          new THREE.TorusGeometry(r + 0.02, 0.055, 10, 28),
          new THREE.MeshBasicMaterial({ color: 0xffffff })
        );
        ring.rotation.x = Math.PI / 2;
        ring.position.y = cy;
        g.add(ring);

        scene.add(g);
        return { group: g, mat };
      }

      function spawnTarget() {
        const p = actors[0];
        let x = 0, z = 0;
        for (let tries = 0; tries < 12; tries++) {
          x = (Math.random() * 2 - 1) * (HALF_W - 6);
          z = (Math.random() * 2 - 1) * (HALF_D - 6);
          if (!p || Math.hypot(x - p.x, z - p.z) > 10) break;
        }
        // Pick a vivid contrasting color distinct from player's active paint color
        const colorHex = 0xff4d7d;
        const { group, mat } = createTargetMesh(colorHex);
        group.position.set(x, 0, z);
        group.scale.setScalar(0.88);
        targets.push({
          mesh: group,
          mat,
          baseColor: colorHex,
          x,
          z,
          vx: 0,
          vz: 0,
          dir: Math.random() * Math.PI * 2,
          turnTimer: 1.0 + Math.random() * 2.0,
          speed: 3.2 + Math.random() * 2.4,
          hp: 4,
          hitFlash: 0,
          dead: false,
          respawnTimer: 0
        });
      }

      function damageTarget(t, dmg, attacker) {
        if (t.dead) return;
        t.hp -= dmg;
        t.hitFlash = 0.09;
        t.mat.emissive.setHex(0xffffff);
        t.mat.emissiveIntensity = 0.85;
        triggerHitBurst();
        playTone(620 + Math.random() * 140, 0.05, "triangle", 0.055, 840);
        if (t.hp <= 0) {
          t.dead = true;
          t.respawnTimer = 2.6;
          t.mesh.visible = false;
          const splashColor = attacker ? attacker.color.hex : 0x00b8e6;
          if (attacker) paintCircleWorld(t.x, t.z, 3.2, attacker.id);
          spawnDroplets(t.x, t.z, splashColor, 18, 8.2);
          screenShake = Math.max(screenShake, 0.35);
          playTone(520, 0.1, "sine", 0.09, 980);
          setTimeout(() => playTone(880, 0.14, "triangle", 0.08, 1240), 55);
          rumble(0.28, 0.45, 95);
        }
      }

      function initTargets() {
        targets.forEach((t) => scene.remove(t.mesh));
        targets = [];
        for (let i = 0; i < TARGET_COUNT; i++) spawnTarget();
      }

      function spawnItem() {
        const types = [
          { type: "roller", color: 0x00b8e6 },
          { type: "speed",  color: 0xffbe0b },
          { type: "burst",  color: 0xff4d7d }
        ];
        const chosen = types[Math.floor(Math.random() * types.length)];
        const mat = new THREE.MeshStandardMaterial({
          color: chosen.color,
          emissive: chosen.color,
          emissiveIntensity: 0.35,
          roughness: 0.18,
          metalness: 0.2
        });
        const mesh = new THREE.Mesh(itemGeo, mat);
        const x = (Math.random() * 2 - 1) * (HALF_W - 3.2);
        const z = (Math.random() * 2 - 1) * (HALF_D - 2.6);
        mesh.position.set(x, 0.95, z);
        mesh.castShadow = true;
        scene.add(mesh);
        items.push({ type: chosen.type, mesh, x, z });
      }

      // --- Gamepad API ---
      window.addEventListener("gamepadconnected", (e) => {
        activePadIndex = e.gamepad.index;
        rumble(0.2, 0.35, 110);
      });

      window.addEventListener("gamepaddisconnected", (e) => {
        if (activePadIndex === e.gamepad.index) activePadIndex = -1;
      });

      function readGamepad() {
        if (!navigator.getGamepads) return null;
        const pads = navigator.getGamepads();
        if (activePadIndex >= 0 && pads[activePadIndex] && pads[activePadIndex].connected) {
          return pads[activePadIndex];
        }
        for (let i = 0; i < pads.length; i++) {
          if (pads[i] && pads[i].connected) {
            activePadIndex = i;
            return pads[i];
          }
        }
        return null;
      }

      function rumble(weak = 0.2, strong = 0.4, ms = 85) {
        if (activePadIndex < 0) return;
        const gp = navigator.getGamepads ? navigator.getGamepads()[activePadIndex] : null;
        if (!gp || !gp.vibrationActuator) return;
        try {
          gp.vibrationActuator.playEffect("dual-rumble", {
            duration: ms,
            weakMagnitude: weak,
            strongMagnitude: strong
          }).catch(() => {});
        } catch (e) {}
      }

      // --- Responsive Orbit Camera (Right Stick / Right-drag / IJKL / Wheel) ---
      function resetCamera() {
        camYaw = DEFAULT_YAW;
        camPitch = DEFAULT_PITCH;
        camDist = DEFAULT_DIST;
      }

      function updateCamera(dt) {
        const p = actors[0];
        const px = p ? p.x : 0;
        const pz = p ? p.z : 0;

        // Pull camera closer to player when pitch drops near eye-level or looks upward
        let closeFactor = 1.0;
        if (camPitch < 0.25) {
          const t = Math.max(0, Math.min(1, (0.25 - camPitch) / 0.65));
          closeFactor = 1.0 - t * 0.62; // smoothly zooms in close up to ~38% distance
        }
        const effectiveDist = Math.max(3.1, camDist * closeFactor);

        const lookAhead = 2.6 + (camPitch < 0 ? Math.abs(camPitch) * 6.5 : 0);
        const fwdX = -Math.sin(camYaw);
        const fwdZ = -Math.cos(camYaw);
        const targetX = px + fwdX * lookAhead;
        const targetZ = pz + fwdZ * lookAhead;
        // Raise look target smoothly when tilting upward so player can aim high into the sky!
        const targetY = camPitch < 0
          ? 0.72 + Math.sin(-camPitch) * 22.0
          : 0.72;

        const cosP = Math.cos(Math.max(0.02, camPitch));
        const sinP = Math.sin(Math.max(0.0, camPitch));
        const desiredX = px + Math.sin(camYaw) * cosP * effectiveDist;
        const desiredY = Math.max(0.92, 0.95 + playerY * 0.65 + sinP * effectiveDist);
        const desiredZ = pz + Math.cos(camYaw) * cosP * effectiveDist;

        let shakeX = 0;
        let shakeY = 0;
        if (screenShake > 0.01) {
          shakeX = (Math.random() - 0.5) * screenShake;
          shakeY = (Math.random() - 0.5) * screenShake;
          screenShake = Math.max(0, screenShake - dt * 2.2);
        }

        // Immediate camera response: stops instantly when hand/stick is released
        camera.position.set(desiredX + shakeX, desiredY + shakeY, desiredZ);
        camera.lookAt(targetX, targetY + playerY * 0.45, targetZ);
      }

      function onResize() {
        applyStageLayout();
        camera.aspect = stageW / Math.max(1, stageH);
        camera.updateProjectionMatrix();
        renderer.setSize(stageW, stageH, false);
      }
      window.addEventListener("resize", onResize);
      window.addEventListener("orientationchange", () => setTimeout(onResize, 120));
      if (window.visualViewport) window.visualViewport.addEventListener("resize", onResize);

      // --- 3-Zone Multi-Touch / Pointer Control (Left 1/3: Walk, Mid 1/3: Fire, Right 1/3: Camera) ---
      window.addEventListener("contextmenu", (e) => e.preventDefault());
      window.addEventListener("selectstart", (e) => e.preventDefault());
      window.addEventListener("dblclick", (e) => e.preventDefault());
      window.addEventListener("gesturestart", (e) => e.preventDefault(), { passive: false });
      window.addEventListener("gesturechange", (e) => e.preventDefault(), { passive: false });
      window.addEventListener("gestureend", (e) => e.preventDefault(), { passive: false });
      window.addEventListener("touchstart", (e) => {
        if (!e.target.closest("#weaponBar, #diveModeBtn, #manualDiveBtn, #btnSizeBtn, #aimHeightHud, #aimDrawer, #settingsPanelBody, #aimToggleArrow, #mpPanel")) e.preventDefault();
      }, { passive: false });
      window.addEventListener("touchmove", (e) => {
        if (!e.target.closest("#weaponBar, #diveModeBtn, #manualDiveBtn, #btnSizeBtn, #aimHeightHud, #aimDrawer, #settingsPanelBody, #aimToggleArrow, #mpPanel")) e.preventDefault();
      }, { passive: false });

      window.addEventListener("pointerdown", (e) => {
        ensureAudio();
        const pt = toLocalPoint(e.clientX, e.clientY);

        // Right-click or middle-click always orbits camera
        if (e.button === 2 || e.button === 1) {
          camDragging = true;
          lookTouchId = e.pointerId;
          lookLast = pt;
          return;
        }

        if (pt.y < stageH * 0.5) {
          // Entire Top Half: Fire Weapon
          if (fireTouchId === null) {
            fireTouchId = e.pointerId;
            fireTouchActive = true;
          }
        } else if (pt.x < stageW * 0.5) {
          // Bottom-Left: Walk (invisible virtual stick)
          if (moveTouchId === null) {
            moveTouchId = e.pointerId;
            moveOrigin = pt;
            moveVec = { x: 0, y: 0 };
          }
        } else {
          // Bottom-Right: Camera Look / Orbit (+ double-tap to Jump!)
          const nowMs = performance.now();
          if (nowMs - lastLookTapTime < 320 && !isJumping) {
            jumpPlayer();
            lastLookTapTime = 0;
          } else {
            lastLookTapTime = nowMs;
          }
          if (lookTouchId === null) {
            lookTouchId = e.pointerId;
            lookLast = pt;
            camDragging = true;
          }
        }
      });

      window.addEventListener("pointermove", (e) => {
        const pt = toLocalPoint(e.clientX, e.clientY);

        if (e.pointerId === moveTouchId) {
          const maxR = Math.max(36, Math.min(stageW, stageH) * 0.16);
          const dx = pt.x - moveOrigin.x;
          const dy = pt.y - moveOrigin.y;
          const dist = Math.hypot(dx, dy);
          if (dist > 4) {
            const scale = Math.min(1, dist / maxR);
            moveVec.x = (dx / dist) * scale;
            moveVec.y = (dy / dist) * scale;
          } else {
            moveVec.x = 0;
            moveVec.y = 0;
          }
        } else if (e.pointerId === lookTouchId && camDragging) {
          const dx = pt.x - lookLast.x;
          const dy = pt.y - lookLast.y;
          lookLast = pt;
          camYaw -= dx * 0.0078;
          camPitch = Math.max(-1.22, Math.min(1.34, camPitch + dy * 0.0058));
        }
      });

      function endPointer(e) {
        if (e.pointerId === moveTouchId) {
          moveTouchId = null;
          moveVec = { x: 0, y: 0 };
        }
        if (e.pointerId === lookTouchId) {
          lookTouchId = null;
          camDragging = false;
        }
        if (e.pointerId === fireTouchId) {
          fireTouchId = null;
          fireTouchActive = false;
        }
      }
      window.addEventListener("pointerup", endPointer);
      window.addEventListener("pointercancel", endPointer);

      window.addEventListener("wheel", (e) => {
        e.preventDefault();
        camDist = Math.max(5.5, Math.min(28, camDist + e.deltaY * 0.015));
      }, { passive: false });

      // --- Keyboard Input ---
      window.addEventListener("keydown", (e) => {
        if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", "Space"].includes(e.code)) {
          e.preventDefault();
        }
        keys.add(e.code);
        ensureAudio();
        if (e.code === "KeyE" && actors[0]) triggerBomb(actors[0]);
        if (e.code === "KeyC" || e.code === "KeyQ") cyclePlayerColor();
        if (e.code === "KeyR") { clearArena(); sfxBomb(); }
        if (e.code === "KeyV") resetCamera();
        if (e.code === "Tab" || e.code === "KeyN") { e.preventDefault(); switchWeapon(1); }
        if (e.code === "Digit1") setWeapon(0);
        if (e.code === "Digit2") setWeapon(1);
        if (e.code === "Digit3") setWeapon(2);
        if (e.code === "Digit4") setWeapon(3);
        if (e.code === "Digit5") setWeapon(4);
        if (e.code === "Digit6") setWeapon(5);
        if (e.code === "Digit7") setWeapon(6);
      });
      window.addEventListener("keyup", (e) => { keys.delete(e.code); });

      // --- Main Simulation Update ---
      function update(dt) {
        animTime += dt;

        const gp = readGamepad();
        let pressedBomb = false;
        let pressedColor = false;
        let pressedReset = false;

        if (gp) {
          const b = gp.buttons.map((btn) => btn.pressed || btn.value > 0.5);
          const was = (idx) => Boolean(prevPadButtons[idx]);
          pressedBomb = (b[2] && !was(2));
          pressedColor = (b[3] && !was(3));
          pressedReset = (b[9] && !was(9));
          if (b[5] && !was(5)) switchWeapon(1);
          if (b[4] && !was(4)) switchWeapon(-1);
          const pressedR3 = (b[11] && !was(11));
          if (pressedR3) resetCamera();

          // Right stick camera orbit
          const rx = gp.axes[2] || 0;
          const ry = gp.axes[3] || 0;
          const rmag = Math.hypot(rx, ry);
          const rdead = 0.16;
          if (rmag > rdead) {
            const rs = Math.min(1, (rmag - rdead) / (1 - rdead));
            camYaw -= (rx / rmag) * rs * dt * 2.4;
            camPitch = Math.max(-1.22, Math.min(1.34, camPitch + (ry / rmag) * rs * dt * 1.45));
          }

          prevPadButtons = b;
        } else {
          prevPadButtons = [];
        }

        // Keyboard camera controls (I/J/K/L orbit, U/O zoom)
        if (keys.has("KeyJ")) camYaw += dt * 2.0;
        if (keys.has("KeyL")) camYaw -= dt * 2.0;
        if (keys.has("KeyI")) camPitch = Math.min(1.34, camPitch + dt * 1.3);
        if (keys.has("KeyK")) camPitch = Math.max(-1.22, camPitch - dt * 1.3);
        if (keys.has("KeyU")) camDist = Math.max(5.5, camDist - dt * 12);
        if (keys.has("KeyO")) camDist = Math.min(28, camDist + dt * 12);

        if (pressedReset) {
          ensureAudio();
          clearArena();
          sfxBomb();
        }
        if (pressedColor) {
          ensureAudio();
          cyclePlayerColor();
        }

        // Item spawn
        itemSpawnTimer -= dt;
        if (itemSpawnTimer <= 0 && items.length < 3) {
          itemSpawnTimer = 5.5 + Math.random() * 4;
        }

        // Actors update
        actors.forEach((a) => {
          a.dashEnergy = Math.min(100, a.dashEnergy + dt * 32);
          a.bombEnergy = Math.min(100, a.bombEnergy + dt * 24);
          if (a.rollerTimer > 0) a.rollerTimer -= dt;
          if (a.speedTimer > 0) a.speedTimer -= dt;

          let mx = 0;
          let mz = 0;
          let wantDash = false;
          let wantBomb = false;

          if (a.isPlayer) {
            if (gp) {
              const ax = gp.axes[0] || 0;
              const ay = gp.axes[1] || 0;
              const mag = Math.hypot(ax, ay);
              const dead = 0.16;
              if (mag > dead) {
                const s = Math.min(1, (mag - dead) / (1 - dead));
                mx += (ax / mag) * s;
                mz += (ay / mag) * s;
              }
              if (gp.buttons[12] && gp.buttons[12].pressed) mz -= 1;
              if (gp.buttons[13] && gp.buttons[13].pressed) mz += 1;
              if (gp.buttons[14] && gp.buttons[14].pressed) mx -= 1;
              if (gp.buttons[15] && gp.buttons[15].pressed) mx += 1;
              const rt = gp.buttons[7] ? gp.buttons[7].value : 0;
              if (gp.buttons[0] && gp.buttons[0].pressed) wantDash = true;
              if (rt > 0.3 || (gp.buttons[1] && gp.buttons[1].pressed)) a._wantFire = true;
              else a._wantFire = false;
              if (pressedBomb) wantBomb = true;
            } else {
              a._wantFire = false;
            }

            if (keys.has("ArrowUp") || keys.has("KeyW")) mz -= 1;
            if (keys.has("ArrowDown") || keys.has("KeyS")) mz += 1;
            if (keys.has("ArrowLeft") || keys.has("KeyA")) mx -= 1;
            if (keys.has("ArrowRight") || keys.has("KeyD")) mx += 1;
            if (keys.has("ShiftLeft") || keys.has("ShiftRight")) wantDash = true;
            if (keys.has("Space") || keys.has("KeyF") || fireTouchActive) a._wantFire = true;

            // Add Left 1/3 touch virtual stick vector
            if (moveTouchId !== null) {
              mx += moveVec.x;
              mz += moveVec.y;
            }

            if (mx !== 0 || mz !== 0) {
              // Rotate stick/keyboard/touch input relative to camera yaw
              const cosY = Math.cos(camYaw);
              const sinY = Math.sin(camYaw);
              const rmx = mx * cosY + mz * sinY;
              const rmz = -mx * sinY + mz * cosY;
              mx = rmx;
              mz = rmz;
            }
          } else {
            // Smart 3D CPU painters
            a.aiTimer -= dt;
            if (a.aiTimer <= 0) {
              a.aiTimer = 0.25 + Math.random() * 0.45;
              let bestScore = -99;
              let bestAng = a.aiAngle;
              for (let k = 0; k < 10; k++) {
                const ang = Math.random() * Math.PI * 2;
                const tx = a.x + Math.sin(ang) * 3.8;
                const tz = a.z + Math.cos(ang) * 3.8;
                const [gx, gy] = worldToGrid(tx, tz);
                const ix = Math.max(0, Math.min(GRID_W - 1, Math.floor(gx)));
                const iy = Math.max(0, Math.min(GRID_H - 1, Math.floor(gy)));
                const cell = grid[iy * GRID_W + ix];
                let sc = Math.random() * 0.5;
                if (cell === 0) sc += 1.4;
                else if (cell !== a.id) sc += 1.9;
                if (Math.abs(tx) > HALF_W - 1.8 || Math.abs(tz) > HALF_D - 1.8) sc -= 2.5;
                if (sc > bestScore) {
                  bestScore = sc;
                  bestAng = ang;
                }
              }
              a.aiAngle = bestAng;
            }
            mx = Math.sin(a.aiAngle);
            mz = Math.cos(a.aiAngle);
            if (a.dashEnergy > 88 && Math.random() < 0.01) wantDash = true;
            if (a.bombEnergy >= 100 && Math.random() < 0.012) wantBomb = true;
          }

          if (wantBomb) triggerBomb(a);

          const mlen = Math.hypot(mx, mz);
          if (mlen > 1) { mx /= mlen; mz /= mlen; }

          const canDash = wantDash && a.dashEnergy > 8;
          if (canDash && !a.dashing && a.isPlayer) {
            ensureAudio();
            sfxDash();
            rumble(0.16, 0.24, 55);
          }
          a.dashing = canDash;
          if (canDash) a.dashEnergy = Math.max(0, a.dashEnergy - dt * 62);

          const speedMult = (a.dashing ? 1.55 : 1) * (a.speedTimer > 0 ? 1.38 : 1) * (a._submerged ? 1.26 : 1);
          const tvx = mx * a.baseSpeed * speedMult;
          const tvz = mz * a.baseSpeed * speedMult;
          a.vx += (tvx - a.vx) * Math.min(1, dt * 13);
          a.vz += (tvz - a.vz) * Math.min(1, dt * 13);

          a.x += a.vx * dt;
          a.z += a.vz * dt;

          // Keep inside walls (with doorway opening leading to the multiplayer building outside the north wall)
          const limX = HALF_W - 1.0;
          const limZ = HALF_D - 1.0;
          if (a.isPlayer && a.z < -limZ) {
            const bLimX = 6.8;
            const bMinZ = -HALF_D - 11.4;
            if (a.x < -bLimX) { a.x = -bLimX; a.vx = 0; }
            if (a.x > bLimX) { a.x = bLimX; a.vx = 0; }
            if (a.z < bMinZ) { a.z = bMinZ; a.vz = 0; }
          } else {
            if (a.x < -limX) { a.x = -limX; a.vx = 0; }
            if (a.x > limX) { a.x = limX; a.vx = 0; }
            const inDoorway = a.isPlayer && Math.abs(a.x) <= 4.7;
            if (!inDoorway && a.z < -limZ) { a.z = -limZ; a.vz = 0; }
          }
          if (a.z > limZ) { a.z = limZ; a.vz = 0; }

          const speed = Math.hypot(a.vx, a.vz);
          if (speed > 0.35) {
            const targetAngle = Math.atan2(a.vx, a.vz);
            let diff = targetAngle - a.angle;
            while (diff > Math.PI) diff -= Math.PI * 2;
            while (diff < -Math.PI) diff += Math.PI * 2;
            a.angle += diff * Math.min(1, dt * 14);
          }

          // Update 3D transform & lively human run animation
          const isMoving = speed > 0.45;
          const runPhase = animTime * (a.dashing ? 18 : 13);
          const swing = isMoving ? Math.min(0.85, speed * 0.085) : 0;
          if (a.isPlayer) {
            if (rollerSwingCooldown > 0) rollerSwingCooldown -= dt;
            if (isJumping) {
              playerVy -= 28 * dt;
              playerY += playerVy * dt;
              if (playerY <= 0) {
                playerY = 0;
                playerVy = 0;
                isJumping = false;
                hasSlashedThisJump = false;
              }
            }
            if (rollerSwingTimer > 0) {
              rollerSwingTimer = Math.max(0, rollerSwingTimer - dt);
              const tProg = 1 - (rollerSwingTimer / 0.38); // 0 -> 1
              // Dramatic overhead raise -> fast vertical downward chop!
              let swingAngle;
              if (tProg < 0.32) {
                swingAngle = -(tProg / 0.32) * 1.65; // swing up above head
              } else {
                const downT = (tProg - 0.32) / 0.68;
                swingAngle = -1.65 + downT * 2.55;   // slam forward & down vertically!
              }
              a.roller.rotation.x = swingAngle;
              if (a.weaponMeshes && a.weaponMeshes[5]) {
                // Hold roller blade VERTICALLY and chop down!
                a.weaponMeshes[5].rotation.z = Math.PI / 2;
                a.weaponMeshes[5].rotation.x = swingAngle * 0.85;
                a.weaponMeshes[5].position.y = 1.0 + Math.sin(tProg * Math.PI) * 1.25;
              }
            } else {
              if (a.weaponMeshes && a.weaponMeshes[5]) {
                a.weaponMeshes[5].rotation.z = 0;
                a.weaponMeshes[5].rotation.x = 0;
                a.weaponMeshes[5].position.y = 0.36;
              }
            }
          }
          const frozenBody = !!(a.isPlayer && a._squished);
          const bobY = frozenBody ? 0 : (isMoving && !isJumping ? Math.abs(Math.sin(runPhase)) * 0.14 : (!isJumping ? Math.sin(animTime * 3) * 0.02 : 0));
          a.mesh.position.set(a.x, (a.isPlayer ? playerY : 0) + bobY, a.z);
          a.mesh.rotation.y = a.angle;
          if (a.charPivot) a.charPivot.rotation.x = frozenBody ? 0 : (isMoving ? Math.min(0.24, speed * 0.02) : 0);
          if (a.mouthParts && a.mouthParts.headPivot) {
            const targetOpen = frozenBody
              ? 0
              : (isMoving
                ? (0.08 + Math.abs(Math.sin(runPhase)) * 0.92)
                : (0.015 + (Math.sin(animTime * 2.2) * 0.5 + 0.5) * 0.035));
            a.mouthParts.open += (targetOpen - a.mouthParts.open) * Math.min(1, dt * 24);
            a.mouthParts.headPivot.rotation.x = -a.mouthParts.open * 0.62;
          }
          if (a.leftLeg && a.rightLeg) {
            a.leftLeg.rotation.x = Math.sin(runPhase) * swing;
            a.rightLeg.rotation.x = -Math.sin(runPhase) * swing;
          }
          if (a.leftArm) {
            a.leftArm.rotation.x = -Math.sin(runPhase) * swing * 0.72;
          }
          if (a.rightArm) {
            a.rightArm.rotation.x = Math.sin(runPhase) * swing * 0.72;
          }
          if (a.ponytailPivot) {
            a.ponytailPivot.rotation.x = isMoving ? -0.35 - Math.abs(Math.cos(runPhase)) * 0.25 : Math.sin(animTime * 2.5) * 0.06;
            a.ponytailPivot.rotation.z = isMoving ? Math.sin(runPhase * 0.5) * 0.22 : Math.sin(animTime * 2) * 0.05;
          }
          a.roller.rotation.x += speed * dt * 1.4;

          const scaleMul = a.rollerTimer > 0 ? 0.96 : 0.72;
          a.mesh.scale.lerp(new THREE.Vector3(scaleMul, scaleMul, scaleMul), Math.min(1, dt * 10));

          // Diegetic rings for player
          if (a.isPlayer && a.dashRing && a.bombRing) {
            const ds = 0.72 + (a.dashEnergy / 100) * 0.35;
            a.dashRing.scale.setScalar(ds);
            a.dashRing.material.opacity = a.dashing ? 0.95 : (a.dashEnergy > 20 ? 0.55 : 0.18);

            const ready = a.bombEnergy >= 100;
            a.bombRing.scale.setScalar(ready ? (1.0 + Math.sin(animTime * 10) * 0.07) : (0.65 + (a.bombEnergy / 100) * 0.32));
            a.bombRing.material.opacity = ready ? 0.92 : 0.24;
          }

          // Weapon firing & animation
          if (a.isPlayer) {
            if (fireCooldown > 0) fireCooldown -= dt;
            if (muzzleTimer > 0) muzzleTimer -= dt;
            recoilZ *= Math.pow(0.002, dt);
            // Continuously pitch the held gun up/down to match the center reticle!
            const aimLive = getReticleAimPoint(a);
            const liveElev = aimLive.upward
              ? Math.asin(Math.max(-0.9, Math.min(0.9, aimLive.rayDir.y)))
              : Math.atan2(0.1 - 0.74, Math.max(0.8, Math.hypot(aimLive.pt.x - a.x, aimLive.pt.z - a.z)));
            const gunPitch = Math.max(-0.85, Math.min(0.65, -liveElev));
            if (a.weaponMount) {
              a.weaponMount.position.z = 0.25 - recoilZ;
              a.weaponMount.rotation.x = WEAPONS[weaponIdx] === "roller" ? 0 : gunPitch;
            }
            if (a.beamMesh) {
              a.beamMesh.rotation.x = WEAPONS[weaponIdx] === "laser" ? gunPitch : 0;
            }
            if (a.muzzleFlash) {
              a.muzzleFlash.material.opacity = muzzleTimer > 0 ? 0.92 : 0;
              a.muzzleFlash.scale.setScalar(muzzleTimer > 0 ? (0.8 + Math.random() * 0.6) : 0.01);
            }
            if (laserBlastTimer > 0) {
              laserBlastTimer -= dt;
              if (a.beamMesh) {
                const fade = Math.max(0.05, laserBlastTimer / 0.24);
                a.beamMesh.visible = true;
                a.beamMesh.scale.x = 1.65 * fade;
                a.beamMesh.scale.y = 1.65 * fade;
              }
              if (laserBlastTimer <= 0 && a.beamMesh) {
                a.beamMesh.visible = false;
              }
            } else if (a._wantFire) {
              fireWeapon(a, dt);
            } else {
              if (WEAPONS[weaponIdx] === "laser" && laserCharge > 0) {
                // Released before full 0.8s charge -> fire 1 single Shooter shot!
                laserCharge = 0;
                fireSingleShooterShot(a);
              }
              if (a.beamMesh) a.beamMesh.visible = false;
            }
          }

          // Do not paint while walking; only paint with weapons (Roller paints when firing!)
          if (a.isPlayer) {
            if (emptyInkSfxTimer > 0) emptyInkSfxTimer -= dt;
            const onOwnInk = (getFloorTeamAt(a.x, a.z) === a.id);
            const padLT = (gp && gp.buttons[6] && gp.buttons[6].value > 0.35);
            const wantHoldDive = manualDiveTouch || padLT || keys.has("ShiftLeft") || keys.has("ShiftRight");
            const canDive = diveMode === 0
              ? (!a._wantFire && !isJumping)
              : (wantHoldDive && !a._wantFire && !isJumping);
            const submerged = onOwnInk && canDive;
            const squished = (diveMode === 1 && wantHoldDive && !onOwnInk && !a._wantFire && !isJumping);
            a._submerged = submerged;
            a._squished = squished;
            if (submerged) {
              ink = Math.min(MAX_INK, ink + dt * 44);
              if (speed > 1.8 && Math.random() < 0.09) {
                spawnDroplets(a.x, a.z, a.color.hex, 1, 1.6);
              }
            }
            // Visually sink down into the ink puddle while submerged, or flatten like a pancake when diving on dry ground!
            const targetSubY = submerged ? -0.95 : 0;
            a._subOffsetY = (a._subOffsetY || 0) + (targetSubY - (a._subOffsetY || 0)) * Math.min(1, dt * 14);
            const targetSX = squished ? 1.42 : 1.0;
            const targetSY = squished ? 0.24 : 1.0;
            const sLerp = Math.min(1, dt * 18);
            if (a.charPivot) {
              a.charPivot.position.y = a._subOffsetY;
              a.charPivot.visible = !submerged;
              a.charPivot.scale.x += (targetSX - a.charPivot.scale.x) * sLerp;
              a.charPivot.scale.y += (targetSY - a.charPivot.scale.y) * sLerp;
              a.charPivot.scale.z += (targetSX - a.charPivot.scale.z) * sLerp;
            }
            if (a.weaponMount) {
              a.weaponMount.visible = !submerged && !squished;
            }
            if (a.weaponMeshes && WEAPONS[weaponIdx] === "roller") {
              a.weaponMeshes[5].visible = !submerged && !squished;
            }
            syncInkHud();
          }

          if (a.isPlayer && (WEAPONS[weaponIdx] === "roller" || WEAPONS[weaponIdx] === "brush") && a._wantFire && !isJumping && !isInMpBuilding(a.x, a.z)) {
            if (hasInk()) {
              const isBrush = WEAPONS[weaponIdx] === "brush";
              let brushR = isBrush ? 0.95 : 1.65;
              if (a.dashing) brushR *= 1.35;
              if (a.rollerTimer > 0) brushR *= 1.45;
              const painted = paintCircleWorld(a.x, a.z, brushR, a.id);
              // Gentle ink drain while rolling/brushing across floor
              consumeInkForPaintedCells(painted * 0.06);
              a.splatTimer -= dt;
              if (painted > 0 && a.splatTimer <= 0 && speed > 0.6) {
                a.splatTimer = isBrush ? 0.09 : 0.08;
                spawnDroplets(a.x, a.z, a.color.hex, isBrush ? 1 : 2, 3.2);
              }
            }
          }

          // Keep Brush vertical slash animation synced with Roller
          if (a.isPlayer && a.weaponMeshes && a.weaponMeshes[6]) {
            const bm = a.weaponMeshes[6];
            if (rollerSwingTimer > 0 && WEAPONS[weaponIdx] === "brush") {
              const tProg = 1 - (rollerSwingTimer / 0.4);
              const swAng = tProg < 0.32 ? -(tProg / 0.32) * 1.65 : -1.65 + ((tProg - 0.32) / 0.68) * 2.55;
              bm.rotation.x = swAng * 0.85;
              bm.position.y = 0.92 + Math.sin(tProg * Math.PI) * 0.95;
            } else {
              bm.rotation.x = 0;
              bm.position.y = 0.92;
            }
            bm.visible = (WEAPONS[weaponIdx] === "brush") && !a._submerged && !a._squished;
          }

          // Item pickup
          for (let i = items.length - 1; i >= 0; i--) {
            const it = items[i];
            if (Math.hypot(it.x - a.x, it.z - a.z) < 1.55) {
              scene.remove(it.mesh);
              items.splice(i, 1);
              if (it.type === "roller") a.rollerTimer = 6.5;
              else if (it.type === "speed") a.speedTimer = 5.5;
              else {
                paintCircleWorld(a.x, a.z, 3.8, a.id);
                spawnDroplets(a.x, a.z, a.color.hex, 18, 9.0);
                screenShake = 0.55;
              }
              if (a.isPlayer) {
                sfxItem();
                rumble(0.28, 0.42, 110);
              }
            }
          }
        });

        // Vertical crescent slash waves update
        for (let i = slashWaves.length - 1; i >= 0; i--) {
          const sw = slashWaves[i];
          sw.x += sw.vx * dt;
          sw.y += sw.vy * dt;
          sw.z += sw.vz * dt;
          sw.life -= dt;
          const prog = 1 - Math.max(0, sw.life / sw.maxLife);
          const waveY = Math.max(0.85, sw.y);
          sw.mesh.position.set(sw.x, waveY, sw.z);
          const sc = 0.85 + prog * 0.7;
          sw.mesh.scale.set(sc, sc * 1.12, sc);
          const fade = Math.max(0, 1 - Math.pow(prog, 1.5));
          sw.outerMat.opacity = 0.92 * fade;
          sw.coreMat.opacity = 0.95 * fade;

          // Paint ONLY when the crescent wave's bottom edge actually touches the floor!
          const bottomEdgeY = waveY - (1.85 * sc);
          if (bottomEdgeY <= 0.45) {
            const touchR = sw.touchR || 0.92;
            if (sw.actorId === 1) consumeInkForPaintedCells(paintCircleWorld(sw.x, sw.z, touchR, sw.actorId));
            else paintCircleWorld(sw.x, sw.z, touchR, sw.actorId);
          }
          if (Math.random() < 0.55) {
            spawnDroplets(sw.x, sw.z, sw.colorHex, 2, 4.2);
          }

          // Slice through any target CPUs!
          targets.forEach((t) => {
            if (!t.dead && Math.hypot(t.x - sw.x, t.z - sw.z) < 2.2) {
              damageTarget(t, 4, actors[0]);
            }
          });

          const hitWall = Math.abs(sw.x) > HALF_W - 0.5 || Math.abs(sw.z) > HALF_D - 0.5;
          if (hitWall || sw.life <= 0) {
            scene.remove(sw.mesh);
            slashWaves.splice(i, 1);
          }
        }

        // Projectiles update
        for (let i = projectiles.length - 1; i >= 0; i--) {
          const pr = projectiles[i];
          pr.x += pr.vx * dt;
          pr.z += pr.vz * dt;
          pr.vy -= pr.gravity * dt;
          pr.y += pr.vy * dt;
          pr.life -= dt;
          pr.mesh.position.set(pr.x, Math.max(0.15, pr.y), pr.z);

          // Rocket trail splashes
          if (pr.isRocket && Math.random() < 0.45) {
            spawnDroplets(pr.x, pr.z, pr.colorHex, 1, 2.2);
          }
          // Very rough, sparse splattery trail under flying projectiles (fills in organically over multiple shots!)
          if (pr.y <= 4.8 && !isInMpBuilding(pr.x, pr.z)) {
            pr.trailTimer = (pr.trailTimer || 0) + dt;
            if (pr.trailTimer >= 0.048) {
              pr.trailTimer = 0;
              if (Math.random() < 0.34) {
                const jx = (Math.random() - 0.5) * 1.15;
                const jz = (Math.random() - 0.5) * 1.15;
                const sr = Math.max(0.18, (pr.radius || 1.0) * (0.16 + Math.random() * 0.24));
                paintCircleWorld(pr.x + jx, pr.z + jz, sr, pr.actorId);
              }
            }
          }

          let hitTarget = false;
          for (let ti = 0; ti < targets.length; ti++) {
            const t = targets[ti];
            if (!t.dead && pr.y < 2.2 && Math.hypot(t.x - pr.x, t.z - pr.z) < (pr.isRocket ? 1.4 : 0.95)) {
              damageTarget(t, pr.isRocket ? 4 : (pr.damage !== undefined ? pr.damage : 1), actors[0]);
              hitTarget = true;
              break;
            }
          }

          const hitWall = Math.abs(pr.x) > HALF_W - 0.3 || Math.abs(pr.z) > HALF_D - 0.3;
          const hitFloor = pr.y <= 0.22;

          if (hitTarget || hitWall || hitFloor || pr.life <= 0) {
            const cx = Math.max(-HALF_W + 0.4, Math.min(HALF_W - 0.4, pr.x));
            const cz = Math.max(-HALF_D + 0.4, Math.min(HALF_D - 0.4, pr.z));
            if (pr.actorId === 1) consumeInkForPaintedCells(paintCircleWorld(cx, cz, pr.radius, pr.actorId) * (pr.isRocket ? 1.65 : (pr.inkMult !== undefined ? pr.inkMult : 1.0)));
            else paintCircleWorld(cx, cz, pr.radius, pr.actorId);
            spawnDroplets(cx, cz, pr.colorHex, pr.isRocket ? 22 : 4, pr.isRocket ? 9.5 : 3.8);
            if (pr.isRocket) {
              targets.forEach((t) => {
                if (!t.dead && Math.hypot(t.x - cx, t.z - cz) < 4.0) {
                  damageTarget(t, 4, actors[0]);
                }
              });
              screenShake = 0.65;
              sfxBomb();
              rumble(0.45, 0.7, 140);
            }
            scene.remove(pr.mesh);
            projectiles.splice(i, 1);
          }
        }

        // Bombs update
        for (let i = bombs.length - 1; i >= 0; i--) {
          const b = bombs[i];
          b.x += b.vx * dt;
          b.z += b.vz * dt;
          b.vy -= 18 * dt;
          b.y += b.vy * dt;
          if (b.y < 0.42) {
            b.y = 0.42;
            b.vy *= -0.45;
            b.vx *= 0.6;
            b.vz *= 0.6;
          }
          if (Math.abs(b.x) > HALF_W - 0.7) { b.x = Math.sign(b.x) * (HALF_W - 0.7); b.vx *= -0.6; }
          if (Math.abs(b.z) > HALF_D - 0.7) { b.z = Math.sign(b.z) * (HALF_D - 0.7); b.vz *= -0.6; }

          b.mesh.position.set(b.x, b.y, b.z);
          const pulse = 1 + Math.sin(animTime * 28) * 0.16;
          b.mesh.scale.setScalar(pulse);

          b.fuse -= dt;
          if (b.fuse <= 0) {
            if (b.actorId === 1) consumeInkForPaintedCells(paintCircleWorld(b.x, b.z, 3.3, b.actorId));
            else paintCircleWorld(b.x, b.z, 3.3, b.actorId);
            targets.forEach((t) => {
              if (!t.dead && Math.hypot(t.x - b.x, t.z - b.z) < 3.6) {
                damageTarget(t, 4, actors[0]);
              }
            });
            spawnDroplets(b.x, b.z, b.colorHex, 20, 8.5);
            screenShake = 0.6;
            sfxBomb();
            if (b.actorId === 1) rumble(0.38, 0.6, 130);
            scene.remove(b.mesh);
            bombs.splice(i, 1);
          }
        }

        // Target CPUs patrol & respawn update
        targets.forEach((t) => {
          if (t.dead) {
            t.respawnTimer -= dt;
            if (t.respawnTimer <= 0) {
              const p = actors[0];
              for (let tries = 0; tries < 10; tries++) {
                t.x = (Math.random() * 2 - 1) * (HALF_W - 6);
                t.z = (Math.random() * 2 - 1) * (HALF_D - 6);
                if (!p || Math.hypot(t.x - p.x, t.z - p.z) > 10) break;
              }
              t.hp = 4;
              t.dead = false;
              t.hitFlash = 0;
              t.mat.emissiveIntensity = 0;
              t.mesh.visible = true;
              t.mesh.position.set(t.x, 0, t.z);
            }
            return;
          }

          // Wander around map smoothly
          t.turnTimer -= dt;
          if (t.turnTimer <= 0) {
            t.turnTimer = 1.2 + Math.random() * 2.2;
            t.dir += (Math.random() - 0.5) * 2.4;
          }
          t.x += Math.sin(t.dir) * t.speed * dt;
          t.z += Math.cos(t.dir) * t.speed * dt;

          const lx = HALF_W - 2.2;
          const lz = HALF_D - 2.2;
          if (t.x < -lx || t.x > lx) {
            t.x = Math.max(-lx, Math.min(lx, t.x));
            t.dir = -t.dir;
          }
          if (t.z < -lz || t.z > lz) {
            t.z = Math.max(-lz, Math.min(lz, t.z));
            t.dir = Math.PI - t.dir;
          }

          // Roller collision while active
          const pl = actors[0];
          if (pl && (WEAPONS[weaponIdx] === "roller" || WEAPONS[weaponIdx] === "brush") && pl._wantFire && Math.hypot(t.x - pl.x, t.z - pl.z) < (WEAPONS[weaponIdx] === "brush" ? 1.75 : 2.0)) {
            damageTarget(t, 4, pl);
          }

          // Hit flash & subtle bobbing
          if (t.hitFlash > 0) {
            t.hitFlash -= dt;
            if (t.hitFlash <= 0) {
              t.mat.emissiveIntensity = 0;
            }
          }
          const bob = Math.abs(Math.sin(animTime * 6 + t.speed)) * 0.1;
          const sc = t.hitFlash > 0 ? 1.02 : 0.88;
          t.mesh.scale.setScalar(sc);
          t.mesh.position.set(t.x, bob, t.z);
        });

        // Items animation
        items.forEach((it) => {
          it.mesh.rotation.y += dt * 2.4;
          it.mesh.rotation.x += dt * 1.2;
          it.mesh.position.y = 0.95 + Math.sin(animTime * 4 + it.x) * 0.22;
        });

        // Droplets physics
        for (let i = droplets.length - 1; i >= 0; i--) {
          const d = droplets[i];
          d.x = d.mesh.position.x + d.vx * dt;
          d.y = d.mesh.position.y + d.vy * dt;
          d.z = d.mesh.position.z + d.vz * dt;
          d.vy -= 16 * dt;
          d.mesh.position.set(d.x, Math.max(0.08, d.y), d.z);
          d.life -= dt;
          const s = Math.max(0.01, d.life * 1.6);
          d.mesh.scale.setScalar(s);
          if (d.life <= 0) {
            scene.remove(d.mesh);
            droplets.splice(i, 1);
          }
        }

        updateMultiplayer(dt);
        syncPaintTexture();
        updateCamera(dt);
      }


      // --- Multiplayer Entry Zone & P2P / BroadcastChannel Sync ---
      const MP_ZONE_X = 0;
      const MP_ZONE_Z = -HALF_D - 6.6;
      const MP_ZONE_R = 5.2;

      const mpPanel = document.getElementById("mpPanel");
      const mpStatus = document.getElementById("mpStatus");
      const mpCodeDisplay = document.getElementById("mpCodeDisplay");
      const mpHostBtn = document.getElementById("mpHostBtn");
      const mpJoinBtn = document.getElementById("mpJoinBtn");
      const mpLeaveBtn = document.getElementById("mpLeaveBtn");
      const mpCloseBtn = document.getElementById("mpCloseBtn");
      const mpCodeInput = document.getElementById("mpCodeInput");
      const mpStatusBadge = document.getElementById("mpStatusBadge");
      const mpStatusBadgeText = document.getElementById("mpStatusBadgeText");

      const mpSelfId = "p_" + Math.random().toString(36).slice(2, 9);
      let mpPeer = null;
      let mpBc = null;
      let mpRoomCode = "";
      let mpIsHost = false;
      let mpConns = new Map();       // peerId -> DataConnection
      let mpRemotes = new Map();     // selfId -> remote player state + mesh
      let mpSendTimer = 0;
      let mpPaintQueue = [];
      let mpApplyingRemotePaint = false;
      let mpInZone = false;
      let mpDismissedThisVisit = false;

      // Glowing in-world portal pad on the floor
      const mpZoneGroup = new THREE.Group();
      mpZoneGroup.position.set(MP_ZONE_X, 0.03, MP_ZONE_Z);
      // Clean lobby interior (no floor ring or floating crystal)

      // Crisp floating label sprite ("マルチプレイ")
      const mpLabelCanvas = document.createElement("canvas");
      mpLabelCanvas.width = 256;
      mpLabelCanvas.height = 64;
      const mpLCtx = mpLabelCanvas.getContext("2d");
      mpLCtx.fillStyle = "rgba(12, 16, 28, 0.78)";
      mpLCtx.fillRect(10, 8, 236, 48);
      mpLCtx.strokeStyle = "#00e5ff";
      mpLCtx.lineWidth = 3;
      mpLCtx.strokeRect(10, 8, 236, 48);
      mpLCtx.fillStyle = "#ffffff";
      mpLCtx.font = "bold 28px sans-serif";
      mpLCtx.textAlign = "center";
      mpLCtx.textBaseline = "middle";
      mpLCtx.fillText("マルチプレイ", 128, 33);
      const mpLabelTex = new THREE.CanvasTexture(mpLabelCanvas);
      const mpLabelMat = new THREE.SpriteMaterial({ map: mpLabelTex, transparent: true, depthTest: false });
      const mpLabel = new THREE.Sprite(mpLabelMat);
      mpLabel.scale.set(6.4, 1.6, 1);
      mpLabel.position.set(0, 7.6, 6.4);
      mpZoneGroup.add(mpLabel);

      // Sleek 3D Multiplayer Lobby Building standing outside the north map wall
      const bWallMat = new THREE.MeshStandardMaterial({ color: 0x1a2233, roughness: 0.42, metalness: 0.25 });
      const bFloorMat = new THREE.MeshStandardMaterial({ color: 0x131826, roughness: 0.55, metalness: 0.15 });
      const bNeonCyan = new THREE.MeshStandardMaterial({ color: 0x00e5ff, emissive: 0x00e5ff, emissiveIntensity: 0.95, roughness: 0.2 });
      const bNeonViolet = new THREE.MeshStandardMaterial({ color: 0x7c5cff, emissive: 0x7c5cff, emissiveIntensity: 0.95, roughness: 0.2 });

      const bW = 16.0;
      const bD = 13.0;
      const bH = 6.2;

      // Building floor deck connected flush to the north wall doorway
      const bFloor = new THREE.Mesh(new THREE.BoxGeometry(bW, 0.22, bD + 0.8), bFloorMat);
      bFloor.position.set(0, -0.14, 0.4);
      bFloor.receiveShadow = true;
      mpZoneGroup.add(bFloor);

      // Side & back walls
      const bLeftWall = new THREE.Mesh(new THREE.BoxGeometry(0.6, bH, bD), bWallMat);
      bLeftWall.position.set(-bW / 2 + 0.3, bH / 2 - 0.03, 0);
      bLeftWall.castShadow = true;
      bLeftWall.receiveShadow = true;
      mpZoneGroup.add(bLeftWall);

      const bRightWall = new THREE.Mesh(new THREE.BoxGeometry(0.6, bH, bD), bWallMat);
      bRightWall.position.set(bW / 2 - 0.3, bH / 2 - 0.03, 0);
      bRightWall.castShadow = true;
      bRightWall.receiveShadow = true;
      mpZoneGroup.add(bRightWall);

      const bBackWall = new THREE.Mesh(new THREE.BoxGeometry(bW, bH, 0.6), bWallMat);
      bBackWall.position.set(0, bH / 2 - 0.03, -bD / 2 + 0.3);
      bBackWall.castShadow = true;
      bBackWall.receiveShadow = true;
      mpZoneGroup.add(bBackWall);

      // Front entrance pillars flanking the open doorway
      const bPillarL = new THREE.Mesh(new THREE.BoxGeometry(2.5, bH, 0.7), bWallMat);
      bPillarL.position.set(-bW / 2 + 1.25, bH / 2 - 0.03, bD / 2 - 0.2);
      bPillarL.castShadow = true;
      mpZoneGroup.add(bPillarL);

      const bPillarR = new THREE.Mesh(new THREE.BoxGeometry(2.5, bH, 0.7), bWallMat);
      bPillarR.position.set(bW / 2 - 1.25, bH / 2 - 0.03, bD / 2 - 0.2);
      bPillarR.castShadow = true;
      mpZoneGroup.add(bPillarR);

      // Flat overhanging roof canopy
      const bRoof = new THREE.Mesh(new THREE.BoxGeometry(bW + 1.2, 0.55, bD + 1.4), bWallMat);
      bRoof.position.set(0, bH + 0.24, 0.2);
      bRoof.castShadow = true;
      mpZoneGroup.add(bRoof);

      // Glowing cyan/violet neon trim framing the building & entrance arch
      const trimFrontTop = new THREE.Mesh(new THREE.BoxGeometry(bW + 1.3, 0.22, 0.25), bNeonCyan);
      trimFrontTop.position.set(0, bH + 0.24, bD / 2 + 0.92);
      mpZoneGroup.add(trimFrontTop);

      const trimDoorL = new THREE.Mesh(new THREE.BoxGeometry(0.22, bH - 0.2, 0.22), bNeonViolet);
      trimDoorL.position.set(-5.45, bH / 2 - 0.1, bD / 2 + 0.16);
      mpZoneGroup.add(trimDoorL);

      const trimDoorR = new THREE.Mesh(new THREE.BoxGeometry(0.22, bH - 0.2, 0.22), bNeonViolet);
      trimDoorR.position.set(5.45, bH / 2 - 0.1, bD / 2 + 0.16);
      mpZoneGroup.add(trimDoorR);

      // Glowing bridge strip guiding players out through the doorway into the building
      const walkStrip = new THREE.Mesh(new THREE.BoxGeometry(8.6, 0.05, 3.0), new THREE.MeshBasicMaterial({ color: 0x00e5ff, transparent: true, opacity: 0.28 }));
      walkStrip.position.set(0, 0.02, bD / 2 + 1.2);
      mpZoneGroup.add(walkStrip);

      // Make sure the building is clearly visible from across the map
      if (scene.fog && scene.fog.far) scene.fog.far = Math.max(scene.fog.far, 180);
      camera.far = 220;
      camera.updateProjectionMatrix();

      // Reception Desk & Receptionist NPC inside the multiplayer building
      const deskMat = new THREE.MeshStandardMaterial({ color: 0x1e2638, roughness: 0.35, metalness: 0.25 });
      const deskBody = new THREE.Mesh(new THREE.BoxGeometry(5.6, 1.15, 1.45), deskMat);
      deskBody.position.set(0, 0.575, -3.2);
      deskBody.castShadow = true;
      deskBody.receiveShadow = true;
      mpZoneGroup.add(deskBody);

      const deskTop = new THREE.Mesh(new THREE.BoxGeometry(5.9, 0.14, 1.7), bNeonCyan);
      deskTop.position.set(0, 1.18, -3.2);
      mpZoneGroup.add(deskTop);

      // Receptionist character (same iconic R.E.P.O. eye-and-mouth capsule look in warm gold)
      const npcMeshData = createPainterMesh(0xffb703, true);
      npcMeshData.group.scale.setScalar(0.84);
      npcMeshData.group.position.set(0, 0.0, -4.55);
      // Hide weapon meshes on receptionist
      if (npcMeshData.weaponMount) npcMeshData.weaponMount.visible = false;
      if (npcMeshData.weaponMeshes) {
        for (let i = 0; i < npcMeshData.weaponMeshes.length; i++) {
          if (npcMeshData.weaponMeshes[i]) npcMeshData.weaponMeshes[i].visible = false;
        }
      }
      mpZoneGroup.add(npcMeshData.group);

      // Floating "受付" sign above receptionist
      const npcLabelCanvas = document.createElement("canvas");
      npcLabelCanvas.width = 160;
      npcLabelCanvas.height = 52;
      const npcLCtx = npcLabelCanvas.getContext("2d");
      npcLCtx.fillStyle = "rgba(18, 22, 34, 0.86)";
      npcLCtx.fillRect(6, 6, 148, 40);
      npcLCtx.strokeStyle = "#ffb703";
      npcLCtx.lineWidth = 3;
      npcLCtx.strokeRect(6, 6, 148, 40);
      npcLCtx.fillStyle = "#ffffff";
      npcLCtx.font = "bold 26px sans-serif";
      npcLCtx.textAlign = "center";
      npcLCtx.textBaseline = "middle";
      npcLCtx.fillText("受付", 80, 27);
      const npcLabelTex = new THREE.CanvasTexture(npcLabelCanvas);
      const npcLabel = new THREE.Sprite(new THREE.SpriteMaterial({ map: npcLabelTex, transparent: true, depthTest: false }));
      npcLabel.scale.set(2.8, 0.9, 1);
      npcLabel.position.set(0, 2.75, -4.55);
      mpZoneGroup.add(npcLabel);

      // Receptionist world-space hit sphere for aim-and-shoot opening
      const mpNpcHitSphere = new THREE.Sphere(
        new THREE.Vector3(MP_ZONE_X, 1.35, MP_ZONE_Z - 4.55),
        1.85
      );
      let mpNpcFlash = 0;
      let mpNpcCooldown = 0;
      let mpNpcHovered = false;
      const mpNpcHitPt = new THREE.Vector3();

      function tryShootReceptionist() {
        if (mpNpcCooldown > 0) return false;
        aimRaycaster.setFromCamera(centerNDC, camera);
        if (aimRaycaster.ray.intersectSphere(mpNpcHitSphere, mpNpcHitPt)) {
          const p = actors[0];
          if (p && Math.hypot(p.x - mpNpcHitSphere.center.x, p.z - mpNpcHitSphere.center.z) <= 32) {
            mpNpcFlash = 0.28;
            mpNpcCooldown = 0.55;
            if (typeof triggerHitBurst === "function") triggerHitBurst();
            if (typeof sfxJump === "function") sfxJump();
            if (mpPanel) mpPanel.classList.add("open");
            return true;
          }
        }
        return false;
      }

      scene.add(mpZoneGroup);

      function mpUpdateBadge() {
        const count = mpRemotes.size + 1;
        const active = !!mpRoomCode;
        if (mpStatusBadge) {
          mpStatusBadge.classList.toggle("online", active);
        }
        if (mpStatusBadgeText) {
          mpStatusBadgeText.textContent = "マルチ: " + count + "人";
        }
        if (mpLeaveBtn) mpLeaveBtn.style.display = active ? "inline-flex" : "none";
      }

      function mpSetStatus(msg) {
        if (mpStatus) mpStatus.textContent = msg;
      }

      function mpSendRaw(payload) {
        if (mpBc) {
          try { mpBc.postMessage(payload); } catch (_) {}
        }
        mpConns.forEach((conn) => {
          if (conn && conn.open) {
            try { conn.send(payload); } catch (_) {}
          }
        });
      }

      function mpBroadcastPaint(wx, wz, r) {
        if (!mpRoomCode) return;
        const p = actors[0];
        const ci = p ? PALETTE.indexOf(p.color) : 0;
        mpPaintQueue.push([Number(wx.toFixed(2)), Number(wz.toFixed(2)), Number(r.toFixed(2)), ci >= 0 ? ci : 0]);
        if (mpPaintQueue.length >= 8) {
          mpSendRaw({ t: "paints", id: mpSelfId, list: mpPaintQueue.splice(0, mpPaintQueue.length) });
        }
      }

      function mpEnsureRemote(rid, colorIdx) {
        let r = mpRemotes.get(rid);
        if (!r) {
          const ci = ((colorIdx | 0) % PALETTE.length + PALETTE.length) % PALETTE.length;
          const m = createPainterMesh(PALETTE[ci].hex, true);
          m.group.scale.setScalar(0.72);
          r = {
            id: rid,
            colorIdx: ci,
            meshData: m,
            tx: 0, ty: 0, tz: 0, tangle: 0,
            x: 0, y: 0, z: 0, angle: 0,
            weaponIdx: 0,
            submerged: false,
            mouthOpen: 0,
            lastSeen: performance.now()
          };
          mpRemotes.set(rid, r);
          mpUpdateBadge();
        } else if (colorIdx !== undefined && colorIdx !== r.colorIdx) {
          const ci = ((colorIdx | 0) % PALETTE.length + PALETTE.length) % PALETTE.length;
          r.colorIdx = ci;
          r.meshData.bodyMat.color.setHex(PALETTE[ci].hex);
        }
        return r;
      }

      function mpRemoveRemote(rid) {
        const r = mpRemotes.get(rid);
        if (!r) return;
        scene.remove(r.meshData.group);
        mpRemotes.delete(rid);
        mpUpdateBadge();
      }

      function mpHandleMsg(msg) {
        if (!msg || msg.id === mpSelfId) return;
        if (msg.t === "state") {
          const r = mpEnsureRemote(msg.id, msg.c);
          r.tx = msg.x; r.ty = msg.y; r.tz = msg.z; r.tangle = msg.a;
          r.weaponIdx = msg.w | 0;
          r.submerged = !!msg.sub;
          r.squished = !!msg.sq;
          r.mouthOpen = msg.m || 0;
          r.lastSeen = performance.now();
          if (mpIsHost) {
            mpConns.forEach((conn, pid) => {
              if (pid !== msg.id && conn && conn.open) {
                try { conn.send(msg); } catch (_) {}
              }
            });
          }
        } else if (msg.t === "paints" && Array.isArray(msg.list)) {
          mpApplyingRemotePaint = true;
          for (const item of msg.list) {
            paintCircleWorld(item[0], item[1], item[2], 10 + (item[3] | 0));
          }
          mpApplyingRemotePaint = false;
          if (mpIsHost) {
            mpConns.forEach((conn, pid) => {
              if (pid !== msg.id && conn && conn.open) {
                try { conn.send(msg); } catch (_) {}
              }
            });
          }
        } else if (msg.t === "bye") {
          mpRemoveRemote(msg.id);
        }
      }

      function mpAttachConn(conn) {
        conn.on("open", () => {
          mpConns.set(conn.peer, conn);
          mpSetStatus("接続済み (" + (mpConns.size + 1) + "人) — ルーム: " + mpRoomCode);
          mpUpdateBadge();
        });
        conn.on("data", (data) => mpHandleMsg(data));
        conn.on("close", () => {
          mpConns.delete(conn.peer);
          mpUpdateBadge();
        });
        conn.on("error", () => {
          mpConns.delete(conn.peer);
          mpUpdateBadge();
        });
      }

      function mpLeaveRoom() {
        if (mpRoomCode) {
          mpSendRaw({ t: "bye", id: mpSelfId });
        }
        mpConns.forEach((c) => { try { c.close(); } catch (_) {} });
        mpConns.clear();
        if (mpPeer) { try { mpPeer.destroy(); } catch (_) {} mpPeer = null; }
        if (mpBc) { try { mpBc.close(); } catch (_) {} mpBc = null; }
        Array.from(mpRemotes.keys()).forEach((rid) => mpRemoveRemote(rid));
        mpRoomCode = "";
        mpIsHost = false;
        mpPaintQueue = [];
        if (mpCodeDisplay) { mpCodeDisplay.style.display = "none"; mpCodeDisplay.textContent = ""; }
        mpSetStatus("ルームを作成するか、4桁コードで参加できます。");
        mpUpdateBadge();
      }

      function mpOpenBroadcast(code) {
        if (typeof BroadcastChannel === "undefined") return;
        try {
          mpBc = new BroadcastChannel("cs3d-room-" + code);
          mpBc.onmessage = (ev) => mpHandleMsg(ev.data);
        } catch (_) {}
      }

      function mpHostRoom() {
        mpLeaveRoom();
        const code = String(1000 + Math.floor(Math.random() * 9000));
        mpRoomCode = code;
        mpIsHost = true;
        if (mpCodeDisplay) { mpCodeDisplay.style.display = "block"; mpCodeDisplay.textContent = code; }
        mpOpenBroadcast(code);
        mpSetStatus("ルーム作成済み！友達に「" + code + "」を伝えてください。");
        mpUpdateBadge();
        if (typeof Peer !== "undefined") {
          try {
            mpPeer = new Peer("cs3d-room-" + code);
            mpPeer.on("connection", (conn) => mpAttachConn(conn));
            mpPeer.on("error", () => {
              mpSetStatus("ルーム " + code + "（同じ端末タブ間で同期中）");
            });
          } catch (_) {}
        }
      }

      function mpJoinRoom(rawCode) {
        const code = String(rawCode || "").replace(/\D/g, "").slice(0, 4);
        if (code.length !== 4) {
          mpSetStatus("4桁の数字コードを入力してください。");
          return;
        }
        mpLeaveRoom();
        mpRoomCode = code;
        mpIsHost = false;
        if (mpCodeDisplay) { mpCodeDisplay.style.display = "block"; mpCodeDisplay.textContent = code; }
        mpOpenBroadcast(code);
        mpSetStatus("ルーム " + code + " に接続中...");
        mpUpdateBadge();
        if (typeof Peer !== "undefined") {
          try {
            mpPeer = new Peer();
            mpPeer.on("open", () => {
              const conn = mpPeer.connect("cs3d-room-" + code, { reliable: true });
              mpAttachConn(conn);
              conn.on("open", () => mpSetStatus("ルーム " + code + " に参加しました！"));
              conn.on("error", () => mpSetStatus("接続に失敗しました。コードを確認してください。"));
            });
            mpPeer.on("error", () => {
              mpSetStatus("同じ端末タブ間モードで待機中（" + code + "）");
            });
          } catch (_) {}
        } else {
          mpSetStatus("同じ端末タブ間で接続中（" + code + "）");
        }
      }

      if (mpHostBtn) mpHostBtn.addEventListener("click", (e) => { e.stopPropagation(); mpHostRoom(); });
      if (mpJoinBtn) mpJoinBtn.addEventListener("click", (e) => { e.stopPropagation(); mpJoinRoom(mpCodeInput ? mpCodeInput.value : ""); });
      if (mpLeaveBtn) mpLeaveBtn.addEventListener("click", (e) => { e.stopPropagation(); mpLeaveRoom(); });
      if (mpCloseBtn) mpCloseBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        mpDismissedThisVisit = true;
        if (mpPanel) mpPanel.classList.remove("open");
      });
      if (mpCodeInput) {
        mpCodeInput.addEventListener("keydown", (e) => {
          e.stopPropagation();
          if (e.key === "Enter") mpJoinRoom(mpCodeInput.value);
        });
      }

      function updateMultiplayer(dt) {


        // Update receptionist hover/hit animation & only auto-close panel when leaving the building
        if (mpNpcCooldown > 0) mpNpcCooldown = Math.max(0, mpNpcCooldown - dt);
        if (mpNpcFlash > 0) mpNpcFlash = Math.max(0, mpNpcFlash - dt);
        aimRaycaster.setFromCamera(centerNDC, camera);
        mpNpcHovered = !!aimRaycaster.ray.intersectSphere(mpNpcHitSphere, mpNpcHitPt);
        if (npcMeshData) {
          const bob = mpNpcHovered ? Math.abs(Math.sin(animTime * 8)) * 0.14 : Math.sin(animTime * 2.4) * 0.03;
          npcMeshData.group.position.y = bob;
          npcMeshData.bodyMat.color.setHex(mpNpcFlash > 0 ? 0xffffff : (mpNpcHovered ? 0xffdf5a : 0xffb703));
          if (npcMeshData.mouthParts && npcMeshData.mouthParts.headPivot) {
            const mouthTarget = mpNpcFlash > 0 ? 0.85 : (mpNpcHovered ? 0.25 + Math.abs(Math.sin(animTime * 6)) * 0.35 : 0.04);
            npcMeshData.mouthParts.open += (mouthTarget - npcMeshData.mouthParts.open) * Math.min(1, dt * 16);
            npcMeshData.mouthParts.headPivot.rotation.x = -npcMeshData.mouthParts.open * 0.62;
          }
        }
        const p = actors[0];
        if (p) {
          const dist = Math.hypot(p.x - MP_ZONE_X, p.z - MP_ZONE_Z);
          mpInZone = dist <= MP_ZONE_R;
          if (dist > MP_ZONE_R + 3.5 && mpPanel && mpPanel.classList.contains("open")) {
            mpPanel.classList.remove("open");
          }
        }

        // Broadcast local state & flush queued paint events at ~20Hz
        if (mpRoomCode && p) {
          mpSendTimer += dt;
          if (mpSendTimer >= 0.05) {
            mpSendTimer = 0;
            const ci = PALETTE.indexOf(p.color);
            mpSendRaw({
              t: "state",
              id: mpSelfId,
              x: Number(p.x.toFixed(2)),
              y: Number(playerY.toFixed(2)),
              z: Number(p.z.toFixed(2)),
              a: Number(p.angle.toFixed(3)),
              c: ci >= 0 ? ci : 0,
              w: weaponIdx,
              sub: !!p._submerged,
              sq: !!p._squished,
              m: p.mouthParts ? Number(p.mouthParts.open.toFixed(2)) : 0
            });
            if (mpPaintQueue.length > 0) {
              mpSendRaw({ t: "paints", id: mpSelfId, list: mpPaintQueue.splice(0, mpPaintQueue.length) });
            }
          }
        }

        // Smoothly interpolate remote players & expire stale ones
        const now = performance.now();
        const k = Math.min(1, dt * 14);
        mpRemotes.forEach((r, rid) => {
          if (now - r.lastSeen > 6000) {
            mpRemoveRemote(rid);
            return;
          }
          r.x += (r.tx - r.x) * k;
          r.y += (r.ty - r.y) * k;
          r.z += (r.tz - r.z) * k;
          let da = r.tangle - r.angle;
          while (da > Math.PI) da -= Math.PI * 2;
          while (da < -Math.PI) da += Math.PI * 2;
          r.angle += da * k;
          const m = r.meshData;
          m.group.position.set(r.x, r.y, r.z);
          m.group.rotation.y = r.angle;
          m.charPivot.visible = !r.submerged;
          const rTSX = r.squished ? 1.42 : 1.0;
          const rTSY = r.squished ? 0.24 : 1.0;
          m.charPivot.scale.x += (rTSX - m.charPivot.scale.x) * k;
          m.charPivot.scale.y += (rTSY - m.charPivot.scale.y) * k;
          m.charPivot.scale.z += (rTSX - m.charPivot.scale.z) * k;
          if (m.weaponMount) m.weaponMount.visible = !r.submerged && !r.squished;
          if (m.weaponMeshes) {
            for (let i = 0; i < m.weaponMeshes.length; i++) {
              if (m.weaponMeshes[i]) m.weaponMeshes[i].visible = (i === r.weaponIdx) && !r.submerged && !r.squished;
            }
          }
          if (m.mouthParts && m.mouthParts.headPivot) {
            m.mouthParts.headPivot.rotation.x = r.squished ? 0 : (-r.mouthOpen * 0.62);
          }
        });
      }

      function loop(now) {
        const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) / 1000));
        lastTime = now;
        update(dt);
        renderer.render(scene, camera);
        rafId = requestAnimationFrame(loop);
      }

      window.addEventListener("load", () => {
        onResize();
        buildWeaponBar();
        initActors();
        initTargets();
        syncWeaponHud();
        syncPaintTexture();
        lastTime = performance.now();
        if (rafId) cancelAnimationFrame(rafId);
        rafId = requestAnimationFrame(loop);
      });
    })();
  </script>
</body>
</html>
