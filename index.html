<!DOCTYPE html>
<html lang="es-MX">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="J.A.R.V.I.S." />
  <meta name="theme-color" content="#02060d" />
  <title>J.A.R.V.I.S. — Asistente Personal Inteligente</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;600&family=Orbitron:wght@600;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #02060d;
      --panel: #061326;
      --cyan: #00e5ff;
      --blue: #0066ff;
      --text: #e8f7ff;
      --muted: #7da7c4;
      --border: rgba(0, 229, 255, 0.25);
      --danger: #ff4769;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100dvh; overflow: hidden;
      background: var(--bg); color: var(--text);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    .hud-bg {
      position: fixed; inset: 0; z-index: 0; pointer-events: none;
      background:
        radial-gradient(circle at 50% 42%, rgba(0, 102, 255, 0.18) 0%, rgba(2, 6, 13, 0.94) 64%, #010308 100%),
        linear-gradient(rgba(0, 229, 255, 0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 229, 255, 0.03) 1px, transparent 1px);
      background-size: 100% 100%, 34px 34px, 34px 34px;
    }
    .app {
      position: relative; z-index: 1; display: grid;
      grid-template-rows: auto 1fr auto; height: 100dvh;
      padding-top: var(--safe-top); padding-bottom: var(--safe-bottom);
    }
    .header {
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      padding: 10px 16px; border-bottom: 1px solid var(--border);
      background: rgba(2, 9, 20, 0.86); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
    }
    .brand { display: flex; flex-direction: column; min-width: 0; }
    .brand-title {
      display: flex; align-items: center; gap: 8px; font-family: 'Orbitron', sans-serif;
      font-size: 1rem; font-weight: 800; letter-spacing: 0.2em; color: var(--cyan);
      text-shadow: 0 0 12px rgba(0, 229, 255, 0.5);
    }
    .pulse-dot {
      width: 8px; height: 8px; border-radius: 50%; background: var(--cyan);
      box-shadow: 0 0 10px var(--cyan); animation: pulse 2s infinite; flex-shrink: 0;
    }
    .brand-sub {
      font-family: 'JetBrains Mono', monospace; font-size: 0.65rem; color: var(--muted);
      white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    }
    .header-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
    .btn-hud {
      display: inline-flex; align-items: center; justify-content: center; gap: 5px;
      padding: 8px 10px; border-radius: 10px; border: 1px solid var(--border);
      background: rgba(0, 229, 255, 0.08); color: var(--cyan);
      font-family: 'JetBrains Mono', monospace; font-size: 0.74rem; cursor: pointer;
    }
    .btn-hud:hover, .btn-hud.active { background: rgba(0, 229, 255, 0.2); box-shadow: 0 0 14px rgba(0, 229, 255, 0.25); }
    .btn-hud.off { color: var(--muted); border-color: rgba(125, 167, 196, 0.22); background: rgba(255, 255, 255, 0.03); }
    .btn-hud svg { width: 16px; height: 16px; fill: currentColor; }
    .stage { position: relative; display: grid; grid-template-columns: 1fr; overflow: hidden; min-height: 0; }
    @media (min-width: 920px) { .stage.history-open { grid-template-columns: 1.1fr 0.9fr; } }
    .core-area {
      position: relative; display: flex; flex-direction: column; align-items: center;
      justify-content: center; padding: 12px 16px; overflow: hidden; min-height: 0;
    }
    .telemetry {
      position: absolute; top: 12px; left: 14px; right: 14px; display: flex;
      justify-content: space-between; gap: 8px; pointer-events: none;
      font-family: 'JetBrains Mono', monospace; font-size: 0.65rem; color: var(--muted);
    }
    .telemetry-chip {
      padding: 4px 8px; border-radius: 6px; background: rgba(4, 15, 30, 0.72);
      border: 1px solid rgba(0, 229, 255, 0.16);
    }
    .sphere-box {
      position: relative; width: min(64vw, 310px); height: min(64vw, 310px);
      display: flex; align-items: center; justify-content: center; cursor: pointer;
      user-select: none; flex-shrink: 0;
    }
    @media (max-height: 700px) { .sphere-box { width: min(50vw, 230px); height: min(50vw, 230px); } }
    #jarvis-canvas { width: 100%; height: 100%; display: block; }
    .state-label {
      margin-top: 4px; font-family: 'Orbitron', sans-serif; font-size: 0.74rem;
      letter-spacing: 0.24em; color: var(--cyan); text-shadow: 0 0 10px rgba(0, 229, 255, 0.5);
    }
    .live-caption {
      margin-top: 12px; width: 100%; max-width: 600px; max-height: 120px; overflow-y: auto;
      padding: 12px 16px; border-radius: 14px; background: rgba(5, 18, 36, 0.74);
      border: 1px solid rgba(0, 229, 255, 0.2); backdrop-filter: blur(10px);
      font-size: 0.92rem; line-height: 1.48; text-align: center;
    }
    .speaker-tag {
      display: block; font-family: 'JetBrains Mono', monospace; font-size: 0.68rem;
      letter-spacing: 0.12em; color: var(--cyan); margin-bottom: 4px;
    }
    .history-panel {
      position: fixed; inset: 0; z-index: 30; display: flex; flex-direction: column;
      background: rgba(3, 11, 23, 0.97); backdrop-filter: blur(16px);
      border-left: 1px solid var(--border); transform: translateX(100%);
      transition: transform 0.28s ease; padding-top: var(--safe-top); padding-bottom: var(--safe-bottom);
    }
    .history-panel.open { transform: translateX(0); }
    @media (min-width: 920px) {
      .history-panel { position: static; transform: none; display: none; padding: 0; background: rgba(4, 13, 27, 0.78); }
      .stage.history-open .history-panel { display: flex; }
    }
    .history-head {
      display: flex; align-items: center; justify-content: space-between; padding: 12px 16px;
      border-bottom: 1px solid var(--border); font-family: 'Orbitron', sans-serif;
      font-size: 0.8rem; letter-spacing: 0.14em; color: var(--cyan);
    }
    .history-list {
      flex: 1; overflow-y: auto; padding: 14px; display: flex; flex-direction: column;
      gap: 12px; -webkit-overflow-scrolling: touch;
    }
    .msg {
      max-width: 88%; padding: 10px 14px; border-radius: 14px; font-size: 0.9rem;
      line-height: 1.45; word-wrap: break-word; white-space: pre-wrap;
    }
    .msg.user {
      align-self: flex-end; border-bottom-right-radius: 4px;
      background: linear-gradient(135deg, rgba(0, 102, 255, 0.32), rgba(0, 180, 255, 0.18));
      border: 1px solid rgba(0, 174, 255, 0.35);
    }
    .msg.assistant {
      align-self: flex-start; border-bottom-left-radius: 4px;
      background: rgba(6, 22, 44, 0.9); border: 1px solid rgba(0, 229, 255, 0.24);
    }
    .msg-meta {
      display: flex; justify-content: space-between; gap: 10px; margin-bottom: 4px;
      font-family: 'JetBrains Mono', monospace; font-size: 0.64rem; color: var(--muted);
    }
    .composer-wrap {
      padding: 10px 14px 12px; border-top: 1px solid var(--border);
      background: rgba(2, 9, 20, 0.9); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
    }
    .quick-chips { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 8px; scrollbar-width: none; }
    .quick-chips::-webkit-scrollbar { display: none; }
    .chip {
      flex-shrink: 0; padding: 5px 10px; border-radius: 999px;
      border: 1px solid rgba(0, 229, 255, 0.24); background: rgba(0, 229, 255, 0.07);
      color: var(--text); font-size: 0.74rem; cursor: pointer;
    }
    .composer { display: flex; align-items: center; gap: 8px; max-width: 920px; margin: 0 auto; }
    .text-input {
      flex: 1; min-width: 0; height: 44px; padding: 0 14px; border-radius: 12px;
      border: 1px solid var(--border); background: rgba(5, 18, 36, 0.9);
      color: var(--text); font-family: inherit; font-size: 16px; outline: none;
    }
    .text-input:focus { border-color: var(--cyan); box-shadow: 0 0 12px rgba(0, 229, 255, 0.2); }
    .btn-circle {
      width: 44px; height: 44px; border-radius: 12px; border: 1px solid var(--border);
      background: rgba(0, 229, 255, 0.1); color: var(--cyan); display: flex;
      align-items: center; justify-content: center; cursor: pointer; flex-shrink: 0;
    }
    .btn-circle.mic-active {
      background: rgba(255, 71, 105, 0.22); border-color: var(--danger); color: var(--danger);
      box-shadow: 0 0 18px rgba(255, 71, 105, 0.45); animation: micPulse 1.3s infinite;
    }
    .btn-circle.send { background: linear-gradient(135deg, #0077ff, #00d4ff); color: #020812; border: none; }
    .btn-circle svg { width: 20px; height: 20px; fill: currentColor; }
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 50; background: rgba(1, 4, 10, 0.8);
      backdrop-filter: blur(8px); display: none; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%; max-width: 540px; max-height: 88dvh; overflow-y: auto;
      background: var(--panel); border: 1px solid var(--border); border-radius: 18px;
      box-shadow: 0 0 40px rgba(0, 140, 255, 0.25); padding: 18px;
      display: flex; flex-direction: column; gap: 12px;
    }
    .modal-title {
      display: flex; justify-content: space-between; align-items: center;
      font-family: 'Orbitron', sans-serif; font-size: 0.92rem; letter-spacing: 0.14em;
      color: var(--cyan); border-bottom: 1px solid var(--border); padding-bottom: 10px;
    }
    .section-tag {
      font-family: 'Orbitron', sans-serif; font-size: 0.72rem; letter-spacing: 0.14em;
      color: var(--cyan); margin-top: 4px; padding-top: 8px; border-top: 1px solid rgba(0,229,255,0.14);
    }
    .field { display: flex; flex-direction: column; gap: 5px; }
    .field label { font-family: 'JetBrains Mono', monospace; font-size: 0.71rem; color: var(--muted); }
    .field input, .field select {
      width: 100%; padding: 10px 12px; border-radius: 10px; border: 1px solid var(--border);
      background: rgba(2, 9, 20, 0.95); color: var(--text); font-family: inherit; font-size: 15px; outline: none;
    }
    .check-row {
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      padding: 10px 12px; border-radius: 10px; border: 1px solid var(--border); background: rgba(2,9,20,0.65);
      font-size: 0.85rem;
    }
    .field small { color: var(--muted); font-size: 0.73rem; line-height: 1.35; }
    .modal-actions { display: flex; justify-content: flex-end; gap: 10px; padding-top: 10px; border-top: 1px solid var(--border); }
    .hidden { display: none !important; }
    @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.45;transform:scale(.82)} }
    @keyframes micPulse { 0%,100%{transform:scale(1)} 50%{transform:scale(1.06)} }
  </style>
</head>
<body>
  <div class="hud-bg"></div>
  <div class="app">
    <header class="header">
      <div class="brand">
        <div class="brand-title"><span class="pulse-dot"></span><span>J.A.R.V.I.S.</span></div>
        <div class="brand-sub" id="provider-badge">NÚCLEO: LOCAL • VOZ: DISPOSITIVO</div>
      </div>
      <div class="header-actions">
        <button class="btn-hud" id="btn-voice-toggle" title="Activar o silenciar voz">
          <svg viewBox="0 0 24 24"><path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1-3.29-2.5-4.03v8.05c1.5-.73 2.5-2.25 2.5-4.02zM14 3.23v2.06c2.89.86 5 3.54 5 6.71s-2.11 5.85-5 6.71v2.06c4.01-.91 7-4.49 7-8.77s-2.99-7.86-7-8.77z"/></svg>
          <span id="voice-label">VOZ</span>
        </button>
        <button class="btn-hud" id="btn-history" title="Historial">
          <svg viewBox="0 0 24 24"><path d="M13 3a9 9 0 0 0-9 9H1l3.89 3.89L9 12H6a7 7 0 1 1 7 7c-1.93 0-3.68-.79-4.94-2.06l-1.42 1.42A8.95 8.95 0 0 0 13 21a9 9 0 0 0 0-18zm-1 5v5l4.28 2.54.72-1.21-3.5-2.08V8H12z"/></svg>
          <span>HISTORIAL</span>
        </button>
        <button class="btn-hud" id="btn-settings" title="Configuración">
          <svg viewBox="0 0 24 24"><path d="M19.14 12.94c.04-.31.06-.63.06-.94s-.02-.63-.06-.94l2.03-1.58a.5.5 0 0 0 .12-.61l-1.92-3.32a.5.5 0 0 0-.59-.22l-2.39.96a7 7 0 0 0-1.62-.94l-.36-2.54a.48.48 0 0 0-.48-.41h-3.84a.48.48 0 0 0-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96a.5.5 0 0 0-.59.22L2.74 8.87a.5.5 0 0 0 .12.61l2.03 1.58c-.04.31-.06.63-.06.94s.02.63.06.94l-2.03 1.58a.5.5 0 0 0-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32a.5.5 0 0 0-.12-.61l-2.01-1.58zM12 15.6A3.6 3.6 0 1 1 12 8.4a3.6 3.6 0 0 1 0 7.2z"/></svg>
        </button>
      </div>
    </header>

    <main class="stage" id="stage">
      <section class="core-area">
        <div class="telemetry">
          <div class="telemetry-chip" id="clock-chip">--:--:-- MX</div>
          <div class="telemetry-chip" id="timer-chip">SISTEMA NOMINAL</div>
        </div>
        <div class="sphere-box" id="sphere-trigger" title="Toca para hablar o detener">
          <canvas id="jarvis-canvas"></canvas>
        </div>
        <div class="state-label" id="state-label">EN ESPERA</div>
        <div class="live-caption">
          <span class="speaker-tag">J.A.R.V.I.S.</span>
          <span id="caption-text">Buenas tardes, señor. Todos los sistemas se encuentran en línea y a su entera disposición.</span>
        </div>
      </section>

      <aside class="history-panel" id="history-panel">
        <div class="history-head">
          <span>BITÁCORA</span>
          <div style="display:flex;gap:8px;">
            <button class="btn-hud" id="btn-export-history" style="padding:5px 8px;">EXPORTAR</button>
            <button class="btn-hud" id="btn-clear-history" style="padding:5px 8px;color:#ff7a92;border-color:rgba(255,71,105,0.35);">LIMPIAR</button>
            <button class="btn-hud" id="btn-close-history" style="padding:5px 8px;">✕</button>
          </div>
        </div>
        <div class="history-list" id="history-list"></div>
      </aside>
    </main>

    <footer class="composer-wrap">
      <div class="quick-chips">
        <button class="chip" data-prompt="¿Qué hora es y qué fecha tenemos hoy?">Hora y fecha</button>
        <button class="chip" data-prompt="Realiza un diagnóstico rápido del sistema.">Diagnóstico</button>
        <button class="chip" data-prompt="Anota pendiente: revisar agenda de mañana">Crear nota</button>
        <button class="chip" data-prompt="Muestra mis notas pendientes">Ver notas</button>
        <button class="chip" data-prompt="Pon un temporizador de 1 minuto">Temporizador 1 min</button>
      </div>
      <form class="composer" id="chat-form">
        <button type="button" class="btn-circle" id="btn-mic" title="Micrófono">
          <svg viewBox="0 0 24 24"><path d="M12 14a3 3 0 0 0 3-3V5a3 3 0 0 0-6 0v6a3 3 0 0 0 3 3zm5.91-3c-.49 0-.9.36-.98.85C16.52 14.2 14.47 16 12 16s-4.52-1.8-4.93-4.15a1 1 0 0 0-1.98.29C5.58 15.14 7.98 17.49 11 17.92V21h2v-3.08c3.02-.43 5.42-2.78 5.91-5.78.1-.6-.39-1.14-1-1.14z"/></svg>
        </button>
        <input type="text" id="text-input" class="text-input" placeholder="Escriba una instrucción para J.A.R.V.I.S..." autocomplete="off" />
        <button type="submit" class="btn-circle send" title="Enviar">
          <svg viewBox="0 0 24 24"><path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/></svg>
        </button>
      </form>
    </footer>
  </div>

  <div class="modal-backdrop" id="settings-modal">
    <div class="modal">
      <div class="modal-title">
        <span>CONFIGURACIÓN DEL NÚCLEO</span>
        <button class="btn-hud" id="btn-close-settings" style="padding:4px 8px;">✕</button>
      </div>

      <div class="field">
        <label>TRATO DEL USUARIO</label>
        <input type="text" id="cfg-username" placeholder="señor / Stark / Alejandro" />
      </div>

      <div class="section-tag">1. INTELIGENCIA (MODELO DE IA)</div>
      <div class="field">
        <label>PROVEEDOR DE IA</label>
        <select id="cfg-provider">
          <option value="local">Núcleo Local J.A.R.V.I.S. (Sin API Key)</option>
          <option value="openai">OpenAI (GPT-4o / GPT-4.1)</option>
          <option value="gemini">Google Gemini (Gemini 2.5 Flash / Pro)</option>
          <option value="custom">Endpoint Compatible OpenAI (Groq, Ollama, OpenRouter)</option>
        </select>
      </div>
      <div id="api-fields" class="hidden" style="display:flex;flex-direction:column;gap:10px;">
        <div class="field" id="custom-url-field">
          <label>ENDPOINT BASE URL</label>
          <input type="url" id="cfg-endpoint" placeholder="https://api.groq.com/openai/v1/chat/completions" />
        </div>
        <div class="field">
          <label>API KEY DE IA (SOLO LOCAL)</label>
          <input type="password" id="cfg-apikey" placeholder="sk-... / AIza..." />
        </div>
        <div class="field">
          <label>MODELO</label>
          <input type="text" id="cfg-model" placeholder="gpt-4o-mini / gemini-2.5-flash" />
        </div>
      </div>

      <div class="section-tag">2. MOTOR DE VOZ (ESTILO J.A.R.V.I.S.)</div>
      <div class="field">
        <label>MOTOR DE VOZ</label>
        <select id="cfg-tts-provider">
          <option value="browser">Voz del Dispositivo (Gratis, es-MX)</option>
          <option value="elevenlabs">ElevenLabs Neuronal (Calidad Cine / Español)</option>
          <option value="openai_tts">OpenAI Audio Speech (Onyx / Ash)</option>
        </select>
      </div>

      <div id="tts-browser-fields">
        <div class="field">
          <label>VOZ EN ESPAÑOL DEL DISPOSITIVO</label>
          <select id="cfg-voice"></select>
        </div>
        <div class="field">
          <label>GRAVEDAD: <span id="pitch-val">0.85</span></label>
          <input type="range" id="cfg-pitch" min="0.65" max="1.2" step="0.05" value="0.85" />
        </div>
        <div class="field">
          <label>VELOCIDAD: <span id="rate-val">1.00</span></label>
          <input type="range" id="cfg-rate" min="0.8" max="1.3" step="0.05" value="1.00" />
        </div>
      </div>

      <div id="tts-neural-fields" class="hidden" style="display:flex;flex-direction:column;gap:10px;">
        <div class="field">
          <label id="tts-key-label">API KEY DE VOZ</label>
          <input type="password" id="cfg-tts-key" placeholder="xi-... o sk-..." />
          <small id="tts-help">Para ElevenLabs usa el modelo eleven_multilingual_v2. Si lo dejas igual en OpenAI TTS, puedes usar tu misma API key de OpenAI si dejas este campo vacío.</small>
        </div>
        <div class="field">
          <label id="tts-voice-label">VOICE ID / VOZ</label>
          <input type="text" id="cfg-tts-voiceid" placeholder="onwK4e9Z4TAICkODo204 o onyx" />
          <small id="tts-voice-hint">En ElevenLabs pega cualquier Voice ID masculino elegante (ej. Daniel: onwK4e9Z4TAICkODo204). En OpenAI usa: onyx, ash o echo.</small>
        </div>
        <label class="check-row">
          <span>Efecto Acústico Cabina Mark VI (EQ + Holograma)</span>
          <input type="checkbox" id="cfg-hud-fx" style="width:auto;" />
        </label>
      </div>

      <div class="modal-actions">
        <button class="btn-hud" id="btn-test-voice">PROBAR VOZ</button>
        <button class="btn-hud active" id="btn-save-settings">GUARDAR</button>
      </div>
    </div>
  </div>

  <script>
    (() => {
      "use strict";
      const KEYS = { CONFIG: "jarvis_cfg_v2", HISTORY: "jarvis_hist_v1", NOTES: "jarvis_notes_v1" };
      const DEFAULT_CFG = {
        userName: "señor", provider: "local", endpoint: "", apiKey: "", model: "gpt-4o-mini",
        ttsProvider: "browser", ttsKey: "", ttsVoiceId: "onwK4e9Z4TAICkODo204", hudFx: true,
        voiceURI: "", pitch: 0.85, rate: 1.00, voiceEnabled: true
      };

      const readLS = (k, fb) => { try { const r = localStorage.getItem(k); return r ? JSON.parse(r) : fb; } catch { return fb; } };
      let config = { ...DEFAULT_CFG, ...readLS(KEYS.CONFIG, {}) };
      let history = Array.isArray(readLS(KEYS.HISTORY, [])) ? readLS(KEYS.HISTORY, []) : [];
      let notes = Array.isArray(readLS(KEYS.NOTES, [])) ? readLS(KEYS.NOTES, []) : [];

      const saveConfig = () => { try { localStorage.setItem(KEYS.CONFIG, JSON.stringify(config)); } catch {} };
      const saveHistory = () => { try { localStorage.setItem(KEYS.HISTORY, JSON.stringify(history.slice(-80))); } catch {} };
      const saveNotes = () => { try { localStorage.setItem(KEYS.NOTES, JSON.stringify(notes)); } catch {} };

      let appState = "idle", audioLevel = 0, activeTimer = null, timerSecs = 0;

      const $ = id => document.getElementById(id);
      const el = {
        stage: $("stage"), canvas: $("jarvis-canvas"), sphereTrigger: $("sphere-trigger"),
        stateLabel: $("state-label"), captionText: $("caption-text"), providerBadge: $("provider-badge"),
        clockChip: $("clock-chip"), timerChip: $("timer-chip"), historyPanel: $("history-panel"),
        historyList: $("history-list"), chatForm: $("chat-form"), textInput: $("text-input"),
        btnMic: $("btn-mic"), btnVoiceToggle: $("btn-voice-toggle"), voiceLabel: $("voice-label"),
        btnHistory: $("btn-history"), btnCloseHistory: $("btn-close-history"),
        btnClearHistory: $("btn-clear-history"), btnExportHistory: $("btn-export-history"),
        btnSettings: $("btn-settings"), settingsModal: $("settings-modal"),
        btnCloseSettings: $("btn-close-settings"), btnSaveSettings: $("btn-save-settings"),
        btnTestVoice: $("btn-test-voice"), cfgUsername: $("cfg-username"), cfgProvider: $("cfg-provider"),
        apiFields: $("api-fields"), customUrlField: $("custom-url-field"), cfgEndpoint: $("cfg-endpoint"),
        cfgApikey: $("cfg-apikey"), cfgModel: $("cfg-model"), cfgTtsProvider: $("cfg-tts-provider"),
        ttsBrowserFields: $("tts-browser-fields"), ttsNeuralFields: $("tts-neural-fields"),
        cfgTtsKey: $("cfg-tts-key"), cfgTtsVoiceid: $("cfg-tts-voiceid"), cfgHudFx: $("cfg-hud-fx"),
        ttsVoiceHint: $("tts-voice-hint"), cfgVoice: $("cfg-voice"),
        cfgPitch: $("cfg-pitch"), cfgRate: $("cfg-rate"), pitchVal: $("pitch-val"), rateVal: $("rate-val")
      };

      const getSystemPrompt = () => [
        "Eres J.A.R.V.I.S., asistente personal inteligente inspirado en Iron Man.",
        "Hablas español de México natural, culto, elegante y masculino.",
        `Llama al usuario "${config.userName || "señor"}".`,
        "Sé profesional, preciso, leal y con sutil ingenio cuando corresponda.",
        "Evita markdown pesado o emojis excesivos porque tus respuestas se leen en voz alta.",
        `Fecha y hora en México: ${new Date().toLocaleString("es-MX", { timeZone: "America/Mexico_City" })}.`
      ].join("\n");

      /* --- ESFERA 3D REACTIVA --- */
      const ctx = el.canvas.getContext("2d");
      const particles = Array.from({ length: 160 }, (_, i) => ({
        phi: Math.acos(1 - 2 * (i + 0.5) / 160),
        theta: Math.PI * (1 + Math.sqrt(5)) * i,
        size: 1.1 + (i % 3) * 0.5,
        phase: i * 0.37
      }));
      let rotY = 0, tick = 0;

      function resizeCanvas() {
        const r = el.canvas.parentElement.getBoundingClientRect();
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        el.canvas.width = r.width * dpr; el.canvas.height = r.height * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }
      window.addEventListener("resize", resizeCanvas);
      resizeCanvas();

      function renderSphere() {
        const rect = el.canvas.parentElement.getBoundingClientRect();
        const w = rect.width, h = rect.height, cx = w / 2, cy = h / 2, baseR = Math.min(w, h) * 0.29;
        ctx.clearRect(0, 0, w, h);
        tick += 0.025;

        let speed = 0.008, amp = 0.04, col = "0, 229, 255", acc = "0, 102, 255";
        if (appState === "listening") { speed = 0.018; amp = 0.1 + audioLevel * 0.24; col = "0, 255, 213"; }
        else if (appState === "thinking") { speed = 0.036; amp = 0.09 + Math.sin(tick * 4) * 0.05; col = "56, 152, 255"; }
        else if (appState === "speaking") {
          speed = 0.022;
          const wave = audioLevel > 0.02 ? audioLevel * 0.26 : (Math.abs(Math.sin(tick * 5.2)) * 0.13 + Math.abs(Math.cos(tick * 8.4)) * 0.06);
          amp = 0.05 + wave;
        }

        rotY += speed;
        const rotX = Math.sin(tick * 0.45) * 0.24;
        const dynR = baseR * (1 + Math.sin(tick * 2) * 0.025 + amp * 0.45);

        const glow = ctx.createRadialGradient(cx, cy, dynR * 0.1, cx, cy, dynR * 1.75);
        glow.addColorStop(0, `rgba(${col}, 0.55)`); glow.addColorStop(0.4, `rgba(${acc}, 0.22)`); glow.addColorStop(1, "rgba(0, 10, 25, 0)");
        ctx.fillStyle = glow; ctx.beginPath(); ctx.arc(cx, cy, dynR * 1.75, 0, Math.PI * 2); ctx.fill();

        [[1.38, [18, 12], 0.7, 0.35, 1.4], [1.24, [6, 10, 32, 10], -1.1, 0.5, 1.8], [1.11, [2, 8], 1.4, 0.28, 1.1]].forEach(([m, d, sp, al, lw]) => {
          ctx.save(); ctx.translate(cx, cy); ctx.rotate(tick * sp * 0.35);
          ctx.setLineDash(d); ctx.strokeStyle = `rgba(${col}, ${al})`; ctx.lineWidth = lw;
          ctx.beginPath(); ctx.arc(0, 0, baseR * m, 0, Math.PI * 2); ctx.stroke(); ctx.restore();
        });

        const cosY = Math.cos(rotY), sinY = Math.sin(rotY), cosX = Math.cos(rotX), sinX = Math.sin(rotX);
        const pts = particles.map(p => {
          const r = dynR * (1 + Math.sin(tick * 2.8 + p.phase) * amp);
          const x = r * Math.sin(p.phi) * Math.cos(p.theta), y = r * Math.cos(p.phi), z = r * Math.sin(p.phi) * Math.sin(p.theta);
          const x1 = x * cosY - z * sinY, z1 = z * cosY + x * sinY;
          const y2 = y * cosX - z1 * sinX, z2 = z1 * cosX + y * sinX;
          const sc = 340 / (340 + z2);
          return { x: cx + x1 * sc, y: cy + y2 * sc, z: z2, sc, size: p.size };
        }).sort((a, b) => a.z - b.z);

        ctx.lineWidth = 0.6;
        for (let i = 0; i < pts.length; i += 3) {
          const a = pts[i], b = pts[(i + 7) % pts.length];
          if (a.z <= 0 && Math.hypot(a.x - b.x, a.y - b.y) < baseR * 0.55) {
            ctx.strokeStyle = `rgba(${col}, ${0.14 * a.sc})`;
            ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(b.x, b.y); ctx.stroke();
          }
        }
        for (const pt of pts) {
          const alpha = Math.max(0.18, Math.min(1, (1 - pt.z / (baseR * 1.4)) * 0.65));
          ctx.fillStyle = `rgba(${col}, ${alpha})`;
          ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.size * pt.sc, 0, Math.PI * 2); ctx.fill();
        }
        const core = ctx.createRadialGradient(cx, cy, 2, cx, cy, baseR * 0.36);
        core.addColorStop(0, "rgba(225, 252, 255, 0.95)"); core.addColorStop(0.45, `rgba(${col}, 0.65)`); core.addColorStop(1, "rgba(0, 102, 255, 0)");
        ctx.fillStyle = core; ctx.beginPath(); ctx.arc(cx, cy, baseR * 0.36, 0, Math.PI * 2); ctx.fill();
        requestAnimationFrame(renderSphere);
      }
      requestAnimationFrame(renderSphere);

      /* --- AUDIO, FILTRO MARK VI Y VOZ NEURONAL --- */
      let audioCtx = null, voices = [], currentSource = null, ttsVisInt = null;

      function unlockAudio() {
        try {
          if (!audioCtx) { const C = window.AudioContext || window.webkitAudioContext; if (C) audioCtx = new C(); }
          if (audioCtx?.state === "suspended") audioCtx.resume();
        } catch {}
      }

      function playTone(freq = 880, dur = 0.09) {
        try {
          unlockAudio(); if (!audioCtx) return;
          const o = audioCtx.createOscillator(), g = audioCtx.createGain();
          o.frequency.setValueAtTime(freq, audioCtx.currentTime);
          g.gain.setValueAtTime(0.06, audioCtx.currentTime);
          g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + dur);
          o.connect(g); g.connect(audioCtx.destination); o.start(); o.stop(audioCtx.currentTime + dur);
        } catch {}
      }

      function pickVoice(list) {
        if (!list.length) return null;
        const males = ["raul","raúl","jorge","diego","carlos","juan","pablo","enrique","alvaro","álvaro","male","hombre"];
        const females = ["sabina","paulina","monica","mónica","helena","female"];
        return [...list].sort((a, b) => {
          const score = v => {
            let s = 0, l = (v.lang || "").toLowerCase(), n = (v.name || "").toLowerCase();
            if (l === "es-mx" || l === "es_mx") s += 50;
            else if (l.startsWith("es-419") || l.startsWith("es-us")) s += 30;
            else if (l.startsWith("es")) s += 15;
            if (males.some(h => n.includes(h))) s += 25;
            if (females.some(h => n.includes(h))) s -= 15;
            if (n.includes("google") || n.includes("natural") || n.includes("enhanced")) s += 8;
            return s;
          };
          return score(b) - score(a);
        })[0];
      }

      function loadVoices() {
        if (!("speechSynthesis" in window)) return;
        const all = window.speechSynthesis.getVoices();
        const es = all.filter(v => v.lang?.toLowerCase().startsWith("es"));
        voices = es.length ? es : all;
        el.cfgVoice.innerHTML = "";
        voices.forEach(v => {
          const o = document.createElement("option");
          o.value = v.voiceURI; o.textContent = `${v.name} (${v.lang})`;
          el.cfgVoice.appendChild(o);
        });
        if (config.voiceURI && voices.some(v => v.voiceURI === config.voiceURI)) el.cfgVoice.value = config.voiceURI;
        else { const p = pickVoice(voices); if (p) { config.voiceURI = p.voiceURI; el.cfgVoice.value = p.voiceURI; } }
      }
      if ("speechSynthesis" in window) { loadVoices(); window.speechSynthesis.onvoiceschanged = loadVoices; }

      function stopSpeaking() {
        if ("speechSynthesis" in window) window.speechSynthesis.cancel();
        if (ttsVisInt) { clearInterval(ttsVisInt); ttsVisInt = null; }
        if (currentSource) { try { currentSource.stop(); } catch {} currentSource = null; }
        audioLevel = 0;
        if (appState === "speaking") setState("idle");
      }

      // Reproduce MP3/Audio con Filtro Acústico Mark VI + Analizador de Esfera
      async function playNeuralBuffer(arrayBuffer) {
        unlockAudio();
        const decoded = await audioCtx.decodeAudioData(arrayBuffer);
        const src = audioCtx.createBufferSource();
        src.buffer = decoded;
        currentSource = src;

        const analyser = audioCtx.createAnalyser();
        analyser.fftSize = 64;

        if (config.hudFx) {
          // Cadena acústica estilo intercomunicador holográfico de Iron Man
          const hp = audioCtx.createBiquadFilter(); hp.type = "highpass"; hp.frequency.value = 115;
          const presence = audioCtx.createBiquadFilter(); presence.type = "peaking"; presence.frequency.value = 2300; presence.Q.value = 1.2; presence.gain.value = 3.6;
          const lp = audioCtx.createBiquadFilter(); lp.type = "lowpass"; lp.frequency.value = 8400;
          const dry = audioCtx.createGain(); dry.gain.value = 0.92;
          const delay = audioCtx.createDelay(); delay.delayTime.value = 0.015;
          const wet = audioCtx.createGain(); wet.gain.value = 0.09;

          src.connect(hp); hp.connect(presence); presence.connect(lp);
          lp.connect(dry); dry.connect(analyser);
          lp.connect(delay); delay.connect(wet); wet.connect(analyser);
        } else {
          src.connect(analyser);
        }
        analyser.connect(audioCtx.destination);

        const data = new Uint8Array(analyser.frequencyBinCount);
        setState("speaking");
        ttsVisInt = setInterval(() => {
          analyser.getByteFrequencyData(data);
          audioLevel = Math.min(1, (data.reduce((a, b) => a + b, 0) / data.length) / 85);
        }, 45);

        src.onended = () => {
          if (ttsVisInt) { clearInterval(ttsVisInt); ttsVisInt = null; }
          currentSource = null; audioLevel = 0;
          if (appState === "speaking") setState("idle");
        };
        src.start(0);
      }

      function speakBrowser(cleanText) {
        if (!("speechSynthesis" in window)) { setState("idle"); return; }
        const u = new SpeechSynthesisUtterance(cleanText);
        u.lang = "es-MX"; u.pitch = Number(config.pitch) || 0.85; u.rate = Number(config.rate) || 1.0;
        const v = voices.find(x => x.voiceURI === config.voiceURI) || pickVoice(voices);
        if (v) { u.voice = v; u.lang = v.lang || "es-MX"; }
        u.onstart = () => setState("speaking");
        u.onend = u.onerror = () => { if (appState === "speaking") setState("idle"); };
        window.speechSynthesis.speak(u);
      }

      async function speak(text) {
        if (!config.voiceEnabled) return;
        stopSpeaking();
        const clean = text.replace(/[*_`#>~]/g, "").replace(/https?:\/\/\S+/g, "enlace").replace(/\bJ\.A\.R\.V\.I\.S\.\b/gi, "Jarvis").trim();

        if (config.ttsProvider === "elevenlabs" && config.ttsKey) {
          try {
            const voiceId = (config.ttsVoiceId || "onwK4e9Z4TAICkODo204").trim();
            const res = await fetch(`https://api.elevenlabs.io/v1/text-to-speech/${encodeURIComponent(voiceId)}?output_format=mp3_44100_128`, {
              method: "POST",
              headers: { "xi-api-key": config.ttsKey.trim(), "Content-Type": "application/json" },
              body: JSON.stringify({
                text: clean,
                model_id: "eleven_multilingual_v2",
                voice_settings: { stability: 0.62, similarity_boost: 0.78, style: 0.25 }
              })
            });
            if (!res.ok) throw new Error("ElevenLabs HTTP " + res.status);
            await playNeuralBuffer(await res.arrayBuffer());
            return;
          } catch (e) { console.warn("Fallback a voz local:", e); }
        }

        if (config.ttsProvider === "openai_tts" && (config.ttsKey || config.apiKey)) {
          try {
            const key = (config.ttsKey || config.apiKey).trim();
            const voice = (config.ttsVoiceId || "onyx").trim().toLowerCase();
            const res = await fetch("https://api.openai.com/v1/audio/speech", {
              method: "POST",
              headers: { "Authorization": `Bearer ${key}`, "Content-Type": "application/json" },
              body: JSON.stringify({
                model: "gpt-4o-mini-tts",
                voice,
                input: clean,
                instructions: "Habla español de México con voz masculina grave, serena, educada, sofisticada y tecnológica, al estilo de J.A.R.V.I.S."
              })
            });
            if (!res.ok) throw new Error("OpenAI TTS HTTP " + res.status);
            await playNeuralBuffer(await res.arrayBuffer());
            return;
          } catch (e) { console.warn("Fallback a voz local:", e); }
        }

        speakBrowser(clean);
      }

      /* --- MICRÓFONO --- */
      const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
      let rec = null, listening = false, micStream = null, visInt = null;

      function stopMicVis() {
        if (visInt) { clearInterval(visInt); visInt = null; }
        if (micStream) { micStream.getTracks().forEach(t => t.stop()); micStream = null; }
        audioLevel = 0;
      }

      async function toggleListening() {
        unlockAudio(); stopSpeaking();
        if (!SpeechRec) {
          pushAssistant(`Lo lamento, ${config.userName}. Este navegador no admite dictado por voz nativo. Puede escribirme directamente o usar Safari o Chrome.`);
          return;
        }
        if (listening && rec) { rec.stop(); return; }
        try {
          if (navigator.mediaDevices?.getUserMedia) {
            micStream = await navigator.mediaDevices.getUserMedia({ audio: true });
            const src = audioCtx.createMediaStreamSource(micStream), an = audioCtx.createAnalyser();
            an.fftSize = 64; src.connect(an); const d = new Uint8Array(an.frequencyBinCount);
            visInt = setInterval(() => {
              an.getByteFrequencyData(d);
              audioLevel = Math.min(1, (d.reduce((a, b) => a + b, 0) / d.length) / 90);
            }, 50);
          }
        } catch {}

        rec = new SpeechRec();
        rec.lang = "es-MX"; rec.interimResults = true; rec.maxAlternatives = 1;
        let finalTxt = "";
        rec.onstart = () => {
          listening = true; setState("listening"); el.btnMic.classList.add("mic-active");
          playTone(740, 0.08); el.captionText.textContent = "Escuchando...";
        };
        rec.onresult = e => {
          let interim = "";
          for (let i = e.resultIndex; i < e.results.length; i++) {
            const t = e.results[i][0].transcript;
            if (e.results[i].isFinal) finalTxt += t + " "; else interim += t;
          }
          el.captionText.textContent = (finalTxt + interim).trim() || "Escuchando...";
        };
        rec.onerror = e => {
          listening = false; el.btnMic.classList.remove("mic-active"); stopMicVis(); setState("idle");
          if (e.error === "not-allowed") pushAssistant(`Permiso de micrófono denegado, ${config.userName}.`);
        };
        rec.onend = () => {
          listening = false; el.btnMic.classList.remove("mic-active"); stopMicVis();
          const t = finalTxt.trim();
          if (t) handlePrompt(t); else setState("idle");
        };
        rec.start();
      }

      /* --- PROVEEDORES DE IA --- */
      const Providers = {
        async local(prompt) {
          const text = prompt.trim(), low = text.toLowerCase(), u = config.userName || "señor";
          const nm = text.match(/(?:ll[aá]mame|dime|mi nombre es)\s+([a-zA-ZÁÉÍÓÚáéíóúñÑ\s]{2,25})/i);
          if (nm) { config.userName = nm[1].trim(); saveConfig(); return `Entendido. Me dirigiré a usted como ${config.userName}.`; }
          if (/^(hola|buenos d[ií]as|buenas tardes|buenas noches|qu[eé] tal|jarvis|hey jarvis)\b/i.test(low)) {
            const h = new Date().getHours();
            const s = h < 12 ? "Buenos días" : h < 19 ? "Buenas tardes" : "Buenas noches";
            return `${s}, ${u}. Todos los sistemas se encuentran operativos. ¿En qué puedo asistirle?`;
          }
          if (/(qu[eé] hora|la hora|qu[eé] d[ií]a|fecha|hoy es)/i.test(low)) {
            const n = new Date();
            return `Son las ${n.toLocaleTimeString("es-MX", { hour: "2-digit", minute: "2-digit", hour12: true })}, ${u}. Hoy es ${n.toLocaleDateString("es-MX", { weekday: "long", day: "numeric", month: "long", year: "numeric" })}.`;
          }
          if (/(diagn[oó]stico|estado del sistema|estatus|c[oó]mo est[aá]s)/i.test(low)) {
            return `Diagnóstico completado, ${u}. Núcleo estable al 100%, ${navigator.onLine ? "red activa" : "sin conexión"}, ${history.length} mensajes en bitácora y ${notes.length} notas almacenadas.`;
          }
          const nAdd = text.match(/(?:anota|agrega(?:r)? nota|recu[eé]rdame|pendiente)[:\s]+(.+)/i);
          if (nAdd) {
            notes.push({ id: Date.now(), text: nAdd[1].trim() }); saveNotes();
            return `Nota registrada, ${u}: "${nAdd[1].trim()}". Tiene ${notes.length} pendiente${notes.length === 1 ? "" : "s"}.`;
          }
          if (/(ver|muestra|mis|cu[aá]les son)\s+(notas|pendientes|recordatorios)/i.test(low)) {
            return notes.length ? `Sus notas, ${u}: ${notes.map((n, i) => `${i + 1}. ${n.text}`).join(". ")}.` : `No tiene pendientes registrados, ${u}.`;
          }
          if (/(borra|elimina|limpia)\s+(mis\s+)?(notas|pendientes)/i.test(low)) {
            notes = []; saveNotes(); return `Notas eliminadas, ${u}.`;
          }
          const tm = low.match(/temporizador(?:\s+de)?\s+(\d+)\s*(segundo|segundos|minuto|minutos)/i);
          if (tm) {
            const q = parseInt(tm[1], 10);
            startTimer(tm[2].startsWith("minuto") ? q * 60 : q);
            return `Temporizador de ${q} ${tm[2]} iniciado, ${u}.`;
          }
          const math = low.replace(/cu[aá]nto es|calcula|por favor|\?/gi, "").replace(/\bpor\b/g, "*").replace(/\bentre\b/g, "/").replace(/\bm[aá]s\b/g, "+").replace(/\bmenos\b/g, "-").trim();
          if (/^[0-9+\-*/().\s]+$/.test(math) && /[0-9]/.test(math) && /[+\-*/]/.test(math)) {
            try { const r = Function(`"use strict";return(${math})`)(); if (Number.isFinite(r)) return `El resultado es ${Number(r.toFixed(4))}, ${u}.`; } catch {}
          }
          if (/(qui[eé]n eres|qu[eé] puedes hacer|ayuda|comandos)/i.test(low)) {
            return `Soy Jarvis. En modo local gestiono hora, cálculos, notas, temporizadores y diagnósticos. Si vincula OpenAI, Gemini o un endpoint compatible en Configuración, responderé cualquier consulta avanzada.`;
          }
          return `Recibido, ${u}. Opero con el núcleo local. Para respuestas generativas avanzadas sobre esa solicitud, conecte un modelo de IA en Configuración.`;
        },
        async openai(prompt) {
          if (!config.apiKey) throw new Error("Falta la API Key de OpenAI.");
          const res = await fetch("https://api.openai.com/v1/chat/completions", {
            method: "POST",
            headers: { "Content-Type": "application/json", "Authorization": `Bearer ${config.apiKey}` },
            body: JSON.stringify({
              model: config.model || "gpt-4o-mini",
              messages: [{ role: "system", content: getSystemPrompt() }, ...history.slice(-12).map(m => ({ role: m.role, content: m.content })), { role: "user", content: prompt }],
              temperature: 0.7
            })
          });
          const data = await res.json();
          if (!res.ok) throw new Error(data.error?.message || "Error OpenAI");
          return data.choices?.[0]?.message?.content?.trim() || "Sin respuesta.";
        },
        async gemini(prompt) {
          if (!config.apiKey) throw new Error("Falta la API Key de Gemini.");
          const model = config.model || "gemini-2.5-flash";
          const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(model)}:generateContent?key=${encodeURIComponent(config.apiKey)}`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              systemInstruction: { parts: [{ text: getSystemPrompt() }] },
              contents: [...history.slice(-10).map(m => ({ role: m.role === "assistant" ? "model" : "user", parts: [{ text: m.content }] })), { role: "user", parts: [{ text: prompt }] }]
            })
          });
          const data = await res.json();
          if (!res.ok) throw new Error(data.error?.message || "Error Gemini");
          return data.candidates?.[0]?.content?.parts?.[0]?.text?.trim() || "Sin respuesta.";
        },
        async custom(prompt) {
          if (!config.endpoint) throw new Error("Falta la URL del endpoint.");
          const headers = { "Content-Type": "application/json" };
          if (config.apiKey) headers["Authorization"] = `Bearer ${config.apiKey}`;
          const res = await fetch(config.endpoint, {
            method: "POST", headers,
            body: JSON.stringify({
              model: config.model || "llama-3.3-70b-versatile",
              messages: [{ role: "system", content: getSystemPrompt() }, ...history.slice(-12).map(m => ({ role: m.role, content: m.content })), { role: "user", content: prompt }]
            })
          });
          const data = await res.json();
          if (!res.ok) throw new Error(data.error?.message || "Error en endpoint");
          return data.choices?.[0]?.message?.content?.trim() || "Sin respuesta.";
        }
      };

      /* --- FLUJO PRINCIPAL --- */
      function setState(s) {
        appState = s;
        el.stateLabel.textContent = ({ idle: "EN ESPERA", listening: "ESCUCHANDO", thinking: "PROCESANDO", speaking: "HABLANDO" })[s] || "EN LÍNEA";
      }
      function addMsg(role, content) {
        history.push({ role, content, time: new Date().toLocaleTimeString("es-MX", { hour: "2-digit", minute: "2-digit" }) });
        saveHistory(); renderHistory();
      }
      function pushAssistant(text, doSpeak = true) {
        addMsg("assistant", text);
        el.captionText.textContent = text;
        if (doSpeak) speak(text); else setState("idle");
      }
      async function handlePrompt(raw) {
        const text = raw.trim(); if (!text) return;
        unlockAudio(); stopSpeaking(); playTone(620, 0.06);
        addMsg("user", text);
        el.captionText.textContent = `Procesando: "${text}"`;
        setState("thinking");
        try {
          const reply = await (Providers[config.provider] || Providers.local)(text);
          pushAssistant(reply, true);
        } catch (err) {
          pushAssistant(`Disculpe, ${config.userName}. No fue posible conectar con el modelo: ${err.message}`, true);
        }
      }
      function renderHistory() {
        el.historyList.innerHTML = "";
        if (!history.length) {
          el.historyList.innerHTML = '<div style="color:var(--muted);text-align:center;margin-top:40px;font-size:0.86rem;">No hay registros previos en la bitácora.</div>';
          return;
        }
        history.forEach(m => {
          const b = document.createElement("div"); b.className = `msg ${m.role}`;
          const meta = document.createElement("div"); meta.className = "msg-meta";
          meta.innerHTML = `<span>${m.role === "user" ? (config.userName || "USUARIO").toUpperCase() : "J.A.R.V.I.S."}</span><span>${m.time || ""}</span>`;
          const body = document.createElement("div"); body.textContent = m.content;
          b.append(meta, body); el.historyList.appendChild(b);
        });
        el.historyList.scrollTop = el.historyList.scrollHeight;
      }

      /* --- RELOJ Y TEMPORIZADOR --- */
      function startTimer(secs) {
        if (activeTimer) clearInterval(activeTimer);
        timerSecs = secs;
        const paint = () => {
          const m = String(Math.floor(timerSecs / 60)).padStart(2, "0"), s = String(timerSecs % 60).padStart(2, "0");
          el.timerChip.textContent = `TEMP ${m}:${s}`;
        };
        paint();
        activeTimer = setInterval(() => {
          timerSecs--; paint();
          if (timerSecs <= 0) {
            clearInterval(activeTimer); activeTimer = null; el.timerChip.textContent = "SISTEMA NOMINAL";
            playTone(980, 0.2); setTimeout(() => playTone(1180, 0.25), 240);
            pushAssistant(`Atención, ${config.userName}. Su temporizador ha finalizado.`, true);
          }
        }, 1000);
      }
      const tickClock = () => el.clockChip.textContent = new Date().toLocaleTimeString("es-MX", { hour: "2-digit", minute: "2-digit", second: "2-digit" }) + " MX";
      setInterval(tickClock, 1000); tickClock();

      /* --- EVENTOS UI --- */
      function toggleFields() {
        const p = el.cfgProvider.value;
        el.apiFields.classList.toggle("hidden", p === "local");
        el.customUrlField.classList.toggle("hidden", p !== "custom");
        const tp = el.cfgTtsProvider.value;
        el.ttsBrowserFields.classList.toggle("hidden", tp !== "browser");
        el.ttsNeuralFields.classList.toggle("hidden", tp === "browser");
        if (tp === "openai_tts" && (!el.cfgTtsVoiceid.value || el.cfgTtsVoiceid.value.length > 15)) el.cfgTtsVoiceid.value = "onyx";
        if (tp === "elevenlabs" && (el.cfgTtsVoiceid.value === "onyx" || !el.cfgTtsVoiceid.value)) el.cfgTtsVoiceid.value = "onwK4e9Z4TAICkODo204";
      }

      function syncUI() {
        const aiNames = { local: "LOCAL", openai: "OPENAI", gemini: "GEMINI", custom: "CUSTOM" };
        const ttsNames = { browser: "ES-MX", elevenlabs: "ELEVENLABS", openai_tts: "OPENAI TTS" };
        el.providerBadge.textContent = `IA: ${aiNames[config.provider] || "LOCAL"} • VOZ: ${ttsNames[config.ttsProvider] || "ES-MX"}`;
        el.btnVoiceToggle.classList.toggle("off", !config.voiceEnabled);
        el.voiceLabel.textContent = config.voiceEnabled ? "VOZ" : "MUDO";

        el.cfgUsername.value = config.userName; el.cfgProvider.value = config.provider;
        el.cfgEndpoint.value = config.endpoint; el.cfgApikey.value = config.apiKey; el.cfgModel.value = config.model;
        el.cfgTtsProvider.value = config.ttsProvider; el.cfgTtsKey.value = config.ttsKey;
        el.cfgTtsVoiceid.value = config.ttsVoiceId; el.cfgHudFx.checked = Boolean(config.hudFx);
        el.cfgPitch.value = config.pitch; el.cfgRate.value = config.rate;
        el.pitchVal.textContent = Number(config.pitch).toFixed(2); el.rateVal.textContent = Number(config.rate).toFixed(2);
        toggleFields();
      }

      el.chatForm.addEventListener("submit", e => { e.preventDefault(); const v = el.textInput.value; el.textInput.value = ""; handlePrompt(v); });
      el.btnMic.addEventListener("click", toggleListening);
      el.sphereTrigger.addEventListener("click", () => appState === "speaking" ? stopSpeaking() : toggleListening());
      document.querySelectorAll(".chip").forEach(c => c.addEventListener("click", () => handlePrompt(c.dataset.prompt)));
      el.btnVoiceToggle.addEventListener("click", () => { unlockAudio(); config.voiceEnabled = !config.voiceEnabled; if (!config.voiceEnabled) stopSpeaking(); saveConfig(); syncUI(); });
      el.btnHistory.addEventListener("click", () => { el.stage.classList.toggle("history-open"); el.historyPanel.classList.toggle("open"); el.btnHistory.classList.toggle("active"); });
      el.btnCloseHistory.addEventListener("click", () => { el.stage.classList.remove("history-open"); el.historyPanel.classList.remove("open"); el.btnHistory.classList.remove("active"); });
      el.btnClearHistory.addEventListener("click", () => { history = []; saveHistory(); renderHistory(); el.captionText.textContent = `Historial reiniciado, ${config.userName}.`; });
      el.btnExportHistory.addEventListener("click", () => {
        const a = document.createElement("a");
        a.href = URL.createObjectURL(new Blob([JSON.stringify(history, null, 2)], { type: "application/json" }));
        a.download = `jarvis-historial-${new Date().toISOString().slice(0, 10)}.json`; a.click();
      });
      el.btnSettings.addEventListener("click", () => { loadVoices(); syncUI(); el.settingsModal.classList.add("open"); });
      el.btnCloseSettings.addEventListener("click", () => el.settingsModal.classList.remove("open"));
      el.cfgProvider.addEventListener("change", toggleFields);
      el.cfgTtsProvider.addEventListener("change", toggleFields);
      el.cfgPitch.addEventListener("input", () => el.pitchVal.textContent = Number(el.cfgPitch.value).toFixed(2));
      el.cfgRate.addEventListener("input", () => el.rateVal.textContent = Number(el.cfgRate.value).toFixed(2));

      el.btnTestVoice.addEventListener("click", () => {
        unlockAudio();
        config.ttsProvider = el.cfgTtsProvider.value; config.ttsKey = el.cfgTtsKey.value.trim();
        config.ttsVoiceId = el.cfgTtsVoiceid.value.trim(); config.hudFx = el.cfgHudFx.checked;
        config.voiceURI = el.cfgVoice.value; config.pitch = Number(el.cfgPitch.value);
        config.rate = Number(el.cfgRate.value); config.voiceEnabled = true;
        speak(`Calibración acústica completada, ${el.cfgUsername.value || "señor"}. Todos los sistemas de respuesta están en línea.`);
      });

      el.btnSaveSettings.addEventListener("click", () => {
        config.userName = el.cfgUsername.value.trim() || "señor";
        config.provider = el.cfgProvider.value; config.endpoint = el.cfgEndpoint.value.trim();
        config.apiKey = el.cfgApikey.value.trim(); config.model = el.cfgModel.value.trim();
        config.ttsProvider = el.cfgTtsProvider.value; config.ttsKey = el.cfgTtsKey.value.trim();
        config.ttsVoiceId = el.cfgTtsVoiceid.value.trim(); config.hudFx = el.cfgHudFx.checked;
        config.voiceURI = el.cfgVoice.value; config.pitch = Number(el.cfgPitch.value); config.rate = Number(el.cfgRate.value);
        saveConfig(); syncUI(); el.settingsModal.classList.remove("open");
        pushAssistant(`Configuración actualizada correctamente, ${config.userName}.`, true);
      });

      syncUI(); renderHistory();
      if (history.length) {
        const last = [...history].reverse().find(m => m.role === "assistant");
        if (last) el.captionText.textContent = last.content;
      } else {
        const h = new Date().getHours();
        el.captionText.textContent = `${h < 12 ? "Buenos días" : h < 19 ? "Buenas tardes" : "Buenas noches"}, ${config.userName}. Todos los sistemas se encuentran en línea y a su entera disposición.`;
      }
    })();
  </script>
</body>
</html>
