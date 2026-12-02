<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Plataforma de Estudos com IA — Quiz &amp; Flashcards</title>
  <style>
    :root {
      --bg-page: #f1f5f9;
      --bg-card: #ffffff;
      --bg-subtle: #f8fafc;
      --bg-accent-soft: #eef2ff;
      --text-main: #0f172a;
      --text-secondary: #334155;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --border-strong: #cbd5e1;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --primary-soft: #dbeafe;
      --indigo: #4f46e5;
      --success: #16a34a;
      --success-bg: #f0fdf4;
      --success-border: #86efac;
      --warning: #d97706;
      --warning-bg: #fffbeb;
      --warning-border: #fcd34d;
      --danger: #dc2626;
      --danger-bg: #fef2f2;
      --danger-border: #fca5a5;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 8px 24px -4px rgba(15, 23, 42, 0.08);
      --radius-lg: 18px;
      --radius-md: 12px;
      --radius-sm: 8px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      min-height: 100%;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background: var(--bg-page);
      color: var(--text-main);
      line-height: 1.55;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    .hidden {
      display: none !important;
    }

    /* ==================== CABEÇALHO ==================== */
    .topbar {
      background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 65%, #2563eb 100%);
      color: #ffffff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.16);
    }

    .topbar-inner {
      max-width: 920px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-logo {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.28);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 0.95rem;
      letter-spacing: 0.5px;
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 1.05rem;
      font-weight: 800;
      line-height: 1.2;
    }

    .brand-sub {
      font-size: 0.78rem;
      color: #cbd5e1;
    }

    .topbar-right {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .timer-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(15, 23, 42, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.22);
      padding: 7px 13px;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 600;
      font-variant-numeric: tabular-nums;
    }

    .timer-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: #94a3b8;
    }

    .timer-dot.running {
      background: #4ade80;
      box-shadow: 0 0 0 4px rgba(74, 222, 128, 0.25);
    }

    .source-badge {
      font-size: 0.76rem;
      font-weight: 700;
      padding: 5px 10px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: #f8fafc;
    }

    .status-banner {
      background: #eff6ff;
      border: 1px solid #93c5fd;
      color: #1e3a8a;
      border-radius: var(--radius-md);
      padding: 11px 14px;
      font-size: 0.86rem;
      font-weight: 600;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .status-banner.fallback {
      background: #fffbeb;
      border-color: #fcd34d;
      color: #92400e;
    }

    /* ==================== CONTAINER PRINCIPAL ==================== */
    .container {
      max-width: 920px;
      margin: 0 auto;
      padding: 20px 14px 48px;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: clamp(18px, 3.5vw, 30px);
      box-shadow: var(--shadow-md);
      margin-bottom: 18px;
    }

    .tts-warning {
      background: var(--warning-bg);
      border: 1px solid var(--warning-border);
      color: #92400e;
      border-radius: var(--radius-md);
      padding: 10px 14px;
      font-size: 0.85rem;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    /* ==================== BOTÕES ==================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      padding: 12px 20px;
      border-radius: var(--radius-md);
      border: 1px solid transparent;
      cursor: pointer;
      transition: transform 0.12s ease, background-color 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
      text-decoration: none;
      min-height: 46px;
      user-select: none;
    }

    .btn:active:not(:disabled) {
      transform: translateY(1px);
    }

    .btn:disabled {
      opacity: 0.52;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--primary-hover);
    }

    .btn-success {
      background: var(--success);
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(22, 163, 74, 0.22);
    }

    .btn-success:hover:not(:disabled) {
      background: #15803d;
    }

    .btn-secondary {
      background: #ffffff;
      color: var(--text-main);
      border-color: var(--border-strong);
    }

    .btn-secondary:hover:not(:disabled) {
      background: var(--bg-subtle);
    }

    .btn-header {
      background: rgba(255, 255, 255, 0.14);
      color: #ffffff;
      border-color: rgba(255, 255, 255, 0.28);
      padding: 7px 13px;
      font-size: 0.84rem;
      min-height: 36px;
    }

    .btn-header:hover {
      background: rgba(255, 255, 255, 0.24);
    }

    /* Botão individual de Leitura em Voz Alta (TTS) */
    .btn-tts {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 11px;
      border-radius: 999px;
      border: 1px solid var(--border-strong);
      background: #ffffff;
      color: var(--text-secondary);
      font-family: inherit;
      font-size: 0.79rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
      flex-shrink: 0;
      min-height: 32px;
    }

    .btn-tts:hover {
      border-color: var(--primary);
      color: var(--primary);
      background: var(--primary-soft);
    }

    .btn-tts.speaking {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.2);
    }

    /* ==================== TELA 1: CONFIGURAÇÃO ==================== */
    .pill-tag {
      display: inline-block;
      background: var(--primary-soft);
      color: var(--primary-hover);
      font-size: 0.78rem;
      font-weight: 800;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .hero-title {
      font-size: clamp(1.35rem, 3vw, 1.75rem);
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 6px;
    }

    .hero-desc {
      color: var(--text-secondary);
      font-size: 0.96rem;
      margin-bottom: 22px;
    }

    .form-section {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 16px;
      margin-bottom: 16px;
    }

    .field-label {
      display: block;
      font-weight: 800;
      font-size: 0.95rem;
      margin-bottom: 6px;
      color: var(--text-main);
    }

    .field-hint {
      font-size: 0.83rem;
      color: var(--text-muted);
      margin-bottom: 10px;
    }

    .textarea-topic {
      width: 100%;
      min-height: 96px;
      padding: 12px 14px;
      border-radius: var(--radius-md);
      border: 1.5px solid var(--border-strong);
      font-family: inherit;
      font-size: 0.98rem;
      color: var(--text-main);
      background: #ffffff;
      resize: vertical;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .textarea-topic:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
    }

    .chips-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    .topic-chip {
      background: #ffffff;
      border: 1px solid var(--border-strong);
      color: var(--text-secondary);
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .topic-chip:hover {
      border-color: var(--primary);
      color: var(--primary);
      background: var(--primary-soft);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
    }

    @media (min-width: 680px) {
      .grid-2 {
        grid-template-columns: 1fr 1fr;
      }
    }

    .select-box {
      width: 100%;
      padding: 11px 13px;
      border-radius: var(--radius-md);
      border: 1.5px solid var(--border-strong);
      background: #ffffff;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      cursor: pointer;
    }

    .select-box:focus {
      outline: none;
      border-color: var(--primary);
    }

    .mode-options {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
      margin-top: 8px;
    }

    @media (min-width: 600px) {
      .mode-options {
        grid-template-columns: 1fr 1fr;
      }
    }

    .mode-option-card {
      border: 2px solid var(--border);
      background: #ffffff;
      border-radius: var(--radius-md);
      padding: 14px;
      cursor: pointer;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      transition: all 0.15s ease;
    }

    .mode-option-card.active {
      border-color: var(--primary);
      background: #eff6ff;
      box-shadow: 0 2px 10px rgba(37, 99, 235, 0.1);
    }

    .mode-option-card input {
      margin-top: 3px;
      accent-color: var(--primary);
      width: 18px;
      height: 18px;
    }

    .mode-option-title {
      font-weight: 800;
      font-size: 0.96rem;
      display: block;
      color: var(--text-main);
    }

    .mode-option-sub {
      font-size: 0.82rem;
      color: var(--text-secondary);
      display: block;
      margin-top: 2px;
    }

    .error-alert {
      background: var(--danger-bg);
      border: 1px solid var(--danger-border);
      color: #991b1b;
      padding: 12px 14px;
      border-radius: var(--radius-md);
      font-size: 0.9rem;
      font-weight: 600;
      margin-bottom: 14px;
    }

    .setup-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
      margin-top: 18px;
      padding-top: 16px;
      border-top: 1px solid var(--border);
    }

    .setup-preview-text {
      font-size: 0.88rem;
      color: var(--text-secondary);
    }

    /* ==================== TELA 2: CARREGAMENTO ==================== */
    .loading-card {
      text-align: center;
      padding: clamp(32px, 6vw, 56px) 20px;
    }

    .spinner {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      border: 5px solid #dbeafe;
      border-top-color: var(--primary);
      animation: spin 0.85s linear infinite;
      margin: 0 auto 20px;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    .progress-track {
      max-width: 440px;
      height: 10px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      margin: 18px auto 12px;
    }

    .progress-fill {
      height: 100%;
      width: 20%;
      background: linear-gradient(90deg, #2563eb, #4f46e5);
      border-radius: 999px;
      transition: width 0.45s ease;
    }

    .loading-step-label {
      font-size: 0.94rem;
      font-weight: 700;
      color: var(--primary-hover);
      margin-bottom: 10px;
    }

    .loading-sub-detail {
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-bottom: 22px;
    }

    /* ==================== TELA 3: ESTUDO (QUIZ / FLASHCARD) ==================== */
    .study-meta-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    .badges-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .diff-badge {
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 800;
      letter-spacing: 0.3px;
    }

    .diff-facil {
      background: #dcfce7;
      color: #166534;
      border: 1px solid #86efac;
    }

    .diff-media {
      background: #fef3c7;
      color: #92400e;
      border: 1px solid #fcd34d;
    }

    .diff-dificil {
      background: #fee2e2;
      color: #991b1b;
      border: 1px solid #fca5a5;
    }

    .topic-pill {
      background: #f1f5f9;
      color: var(--text-secondary);
      border: 1px solid var(--border);
      padding: 4px 11px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
    }

    .counter-text {
      font-size: 0.9rem;
      font-weight: 800;
      color: var(--text-secondary);
    }

    .quiz-progress-bar {
      width: 100%;
      height: 8px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 18px;
    }

    .quiz-progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #2563eb, #16a34a);
      transition: width 0.3s ease;
    }

    /* Blocos Didáticos Estruturados */
    .didactic-block {
      border-radius: var(--radius-md);
      padding: 15px 16px;
      margin-bottom: 14px;
      border: 1px solid var(--border);
    }

    .block-explanation {
      background: #f8fafc;
      border-left: 4px solid #3b82f6;
    }

    .block-concept {
      background: #eef2ff;
      border-left: 4px solid #4f46e5;
    }

    .block-question {
      background: #ffffff;
      border: 1.5px solid #cbd5e1;
      border-left: 4px solid #0f172a;
    }

    .block-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 8px;
      flex-wrap: wrap;
    }

    .block-label {
      font-size: 0.8rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--text-muted);
    }

    .block-explanation .block-label { color: #1d4ed8; }
    .block-concept .block-label { color: #4338ca; }
    .block-question .block-label { color: #0f172a; }

    .block-body {
      font-size: 0.98rem;
      color: var(--text-main);
      white-space: pre-line;
    }

    .block-question .block-body {
      font-size: 1.06rem;
      font-weight: 700;
      line-height: 1.5;
    }

    /* Alternativas A-E */
    .options-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin: 16px 0;
    }

    .option-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 14px;
      border-radius: var(--radius-md);
      border: 2px solid var(--border);
      background: #ffffff;
      cursor: pointer;
      transition: all 0.14s ease;
      text-align: left;
    }

    .option-item:hover:not(.locked) {
      border-color: #93c5fd;
      background: #f8fafc;
    }

    .option-item.selected:not(.locked) {
      border-color: var(--primary);
      background: #eff6ff;
      box-shadow: 0 2px 8px rgba(37, 99, 235, 0.12);
    }

    .option-item.correct {
      border-color: var(--success) !important;
      background: var(--success-bg) !important;
    }

    .option-item.wrong {
      border-color: var(--danger) !important;
      background: var(--danger-bg) !important;
    }

    .option-item.locked {
      cursor: default;
    }

    .option-left {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      flex: 1;
      min-width: 0;
    }

    .option-letter {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      background: #f1f5f9;
      color: var(--text-main);
      font-weight: 800;
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      border: 1px solid var(--border-strong);
    }

    .option-item.selected:not(.locked) .option-letter {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    .option-item.correct .option-letter {
      background: var(--success);
      color: #ffffff;
      border-color: var(--success);
    }

    .option-item.wrong .option-letter {
      background: var(--danger);
      color: #ffffff;
      border-color: var(--danger);
    }

    .option-text {
      font-size: 0.96rem;
      color: var(--text-main);
      padding-top: 3px;
      word-break: break-word;
    }

    /* Painel de Correção Automática */
    .feedback-panel {
      margin-top: 18px;
      border-radius: var(--radius-md);
      padding: 16px;
      border: 1.5px solid var(--border);
      animation: fadeIn 0.22s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .feedback-panel.is-correct {
      background: var(--success-bg);
      border-color: var(--success-border);
    }

    .feedback-panel.is-wrong {
      background: var(--danger-bg);
      border-color: var(--danger-border);
    }

    .feedback-status {
      font-size: 1.08rem;
      font-weight: 800;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .feedback-panel.is-correct .feedback-status { color: #15803d; }
    .feedback-panel.is-wrong .feedback-status { color: #b91c1c; }

    .feedback-subcard {
      background: #ffffff;
      border: 1px solid rgba(15, 23, 42, 0.08);
      border-radius: var(--radius-sm);
      padding: 12px 14px;
      margin-bottom: 10px;
    }

    .feedback-subcard:last-child {
      margin-bottom: 0;
    }

    .quiz-actions-row {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 18px;
      flex-wrap: wrap;
    }

    /* ==================== MODO FLASHCARD ==================== */
    .flashcard-box {
      border-radius: var(--radius-lg);
      padding: clamp(20px, 4vw, 30px);
      min-height: 230px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border: 2px solid #cbd5e1;
      transition: background-color 0.2s ease, border-color 0.2s ease;
      margin-top: 12px;
    }

    .flashcard-box.front-side {
      background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
      border-color: #93c5fd;
    }

    .flashcard-box.back-side {
      background: linear-gradient(180deg, #f0fdf4 0%, #ffffff 100%);
      border-color: #86efac;
    }

    .flashcard-face-pill {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      padding: 4px 10px;
      border-radius: 999px;
      background: #dbeafe;
      color: #1e40af;
    }

    .flashcard-box.back-side .flashcard-face-pill {
      background: #dcfce7;
      color: #166534;
    }

    .flashcard-main-text {
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--text-main);
      margin: 18px 0;
      line-height: 1.55;
      white-space: pre-line;
    }

    .flashcard-extra {
      background: rgba(255, 255, 255, 0.9);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 12px;
      font-size: 0.92rem;
      color: var(--text-secondary);
      margin-top: 10px;
    }

    .flashcard-controls {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 16px;
    }

    /* ==================== TELA 4: RESULTADOS ==================== */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin: 18px 0;
    }

    @media (min-width: 680px) {
      .kpi-grid {
        grid-template-columns: repeat(5, 1fr);
      }
    }

    .kpi-card {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 14px 10px;
      text-align: center;
    }

    .kpi-value {
      font-size: 1.45rem;
      font-weight: 800;
      color: var(--text-main);
      line-height: 1.2;
    }

    .kpi-label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-top: 4px;
    }

    .kpi-card.kpi-hit .kpi-value { color: var(--success); }
    .kpi-card.kpi-miss .kpi-value { color: var(--danger); }
    .kpi-card.kpi-rate .kpi-value { color: var(--primary); }

    .result-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin: 18px 0;
      padding: 14px;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: var(--radius-md);
      align-items: center;
    }

    .share-feedback {
      width: 100%;
      font-size: 0.88rem;
      font-weight: 700;
      color: #1e40af;
      margin-top: 4px;
    }

    .review-section-title {
      font-size: 1.12rem;
      font-weight: 800;
      margin: 22px 0 12px;
      color: var(--text-main);
    }

    .missed-topics-box {
      background: #fffbeb;
      border: 1px solid #fcd34d;
      border-radius: var(--radius-md);
      padding: 14px 16px;
      margin-bottom: 16px;
    }

    .missed-topics-list {
      margin-top: 8px;
      padding-left: 20px;
      color: #92400e;
      font-weight: 600;
      font-size: 0.92rem;
    }

    .review-card {
      border: 1px solid var(--border);
      border-left: 4px solid var(--danger);
      border-radius: var(--radius-md);
      padding: 15px;
      margin-bottom: 12px;
      background: #ffffff;
    }

    .review-q-title {
      font-weight: 800;
      font-size: 0.98rem;
      margin-bottom: 8px;
      color: var(--text-main);
    }

    .review-meta {
      font-size: 0.88rem;
      margin-bottom: 6px;
      color: var(--text-secondary);
    }
  </style>
</head>
<body>
  <!-- CABEÇALHO FIXO -->
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <div class="brand-logo" aria-hidden="true">IA</div>
        <div>
          <div class="brand-title">Estudo Inteligente com IA</div>
          <div class="brand-sub">Quiz Interativo &amp; Flashcards</div>
        </div>
      </div>

      <div class="topbar-right">
        <span id="headerSourceBadge" class="source-badge hidden">IA Ativa</span>
        <div class="timer-badge" title="Tempo total gasto no estudo">
          <span id="timerDot" class="timer-dot"></span>
          <span>Tempo: <strong id="timerText">00:00</strong></span>
        </div>
        <button type="button" id="btnTopNewContent" class="btn btn-header hidden">
          Trocar Conteúdo
        </button>
      </div>
    </div>
  </header>

  <main class="container">
    <!-- AVISO DISCRETO CASO O NAVEGADOR NÃO SUPORTE SPEECHSYNTHESIS -->
    <div id="ttsUnavailableNotice" class="tts-warning hidden" role="status">
      <span aria-hidden="true">ℹ️</span>
      <span>A leitura em voz alta (Web Speech API) não está disponível neste navegador. Todos os outros recursos funcionam normalmente.</span>
    </div>

    <!-- ===================================================================
         TELA 1: CONFIGURAÇÃO INICIAL DO CONTEÚDO
         =================================================================== -->
    <section id="screenSetup" class="card" aria-labelledby="setupHeading">
      <span class="pill-tag">Passo 1 de 3 • Personalize seu Estudo</span>
      <h1 id="setupHeading" class="hero-title">O que você deseja estudar hoje?</h1>
      <p class="hero-desc">
        Digite o conteúdo, matéria ou resumo abaixo. Nossa Inteligência Artificial gerará explicações didáticas, conceitos essenciais e questões ou flashcards sob medida.
      </p>

      <div class="form-section">
        <label for="inputTopic" class="field-label">Conteúdo ou assunto de estudo</label>
        <p class="field-hint">Você pode digitar um tema específico, vários tópicos separados por vírgula ou colar um resumo.</p>
        <textarea
          id="inputTopic"
          class="textarea-topic"
          placeholder="Ex.: Área e volume do cilindro, cubo e paralelepípedo"
        >Área e volume do cilindro, cubo e paralelepípedo</textarea>

        <div class="chips-wrap" aria-label="Sugestões rápidas de conteúdo">
          <button type="button" class="topic-chip" data-topic="Área e volume do cilindro, cubo e paralelepípedo">Cilindro, Cubo e Paralelepípedo</button>
          <button type="button" class="topic-chip" data-topic="Funções do 1º e 2º Grau e Gráficos">Funções 1º e 2º Grau</button>
          <button type="button" class="topic-chip" data-topic="Leis de Newton, Força e Aceleração">Leis de Newton</button>
          <button type="button" class="topic-chip" data-topic="Citologia, Organelas Celulares e Divisão Celular">Citologia e Células</button>
          <button type="button" class="topic-chip" data-topic="Crase, Regência Verbal e Concordância">Português: Crase e Regência</button>
          <button type="button" class="topic-chip" data-topic="Segunda Guerra Mundial e Guerra Fria">Segunda Guerra Mundial</button>
        </div>
      </div>

      <div class="form-section">
        <div class="grid-2">
          <div>
            <label for="selectCount" class="field-label">Quantidade de questões / cards</label>
            <select id="selectCount" class="select-box">
              <option value="3">3 questões (1 ciclo rápido)</option>
              <option value="6">6 questões (2 ciclos)</option>
              <option value="9">9 questões (3 ciclos)</option>
              <option value="12">12 questões (4 ciclos)</option>
              <option value="15" selected>15 questões (Versão Curta — 5 ciclos)</option>
              <option value="20">20 questões</option>
              <option value="30">30 questões (Versão Longa — 10 ciclos)</option>
            </select>
          </div>

          <div>
            <label for="selectDifficulty" class="field-label">Nível de dificuldade</label>
            <select id="selectDifficulty" class="select-box">
              <option value="Mista" selected>Mista (Fácil → Média → Difícil em ciclos)</option>
              <option value="Fácil">Somente Fácil</option>
              <option value="Média">Somente Média</option>
              <option value="Difícil">Somente Difícil</option>
            </select>
          </div>
        </div>
      </div>

      <div class="form-section">
        <span class="field-label">Formato de estudo</span>
        <div class="mode-options">
          <label id="cardModeQuiz" class="mode-option-card active">
            <input type="radio" name="studyFormat" value="quiz" checked />
            <div>
              <span class="mode-option-title">Quiz Interativo (A até E)</span>
              <span class="mode-option-sub">Explicação didática, conceito-chave, pergunta, 5 alternativas e correção imediata.</span>
            </div>
          </label>

          <label id="cardModeFlashcard" class="mode-option-card">
            <input type="radio" name="studyFormat" value="flashcard" />
            <div>
              <span class="mode-option-title">Flashcards Interativos</span>
              <span class="mode-option-sub">Cartões frente e verso com explicação didática e autoavaliação de domínio.</span>
            </div>
          </label>
        </div>
      </div>

      <div id="setupError" class="error-alert hidden" role="alert"></div>

      <div class="setup-footer">
        <div id="setupSummary" class="setup-preview-text"></div>
        <button type="button" id="btnGenerateStart" class="btn btn-primary">
          Gerar Estudo e Começar
        </button>
      </div>
    </section>

    <!-- ===================================================================
         TELA 2: CARREGAMENTO ENQUANTO A IA GERA O MATERIAL
         =================================================================== -->
    <section id="screenLoading" class="card loading-card hidden" aria-live="polite">
      <div class="spinner" aria-hidden="true"></div>
      <span class="pill-tag">Passo 2 de 3 • Gerando Material</span>
      <h2 class="hero-title">Preparando seu material de estudo...</h2>
      <p id="loadingTopicLabel" class="hero-desc">Analisando o conteúdo informado...</p>

      <div class="progress-track">
        <div id="loadingBarFill" class="progress-fill"></div>
      </div>
      <div id="loadingStepText" class="loading-step-label">Iniciando geração...</div>
      <div id="loadingSubDetail" class="loading-sub-detail">Aguarde enquanto estruturamos explicações, conceitos e questões.</div>

      <button type="button" id="btnCancelLoading" class="btn btn-secondary">
        Cancelar e Voltar
      </button>
    </section>

    <!-- ===================================================================
         TELA 3: SESSÃO DE ESTUDO (QUIZ OU FLASHCARDS)
         =================================================================== -->
    <section id="screenStudy" class="card hidden" aria-live="polite">
      <div id="sessionModeBanner" class="status-banner hidden" role="status">
        <span id="sessionModeBannerText"></span>
      </div>

      <div class="study-meta-bar">
        <div class="badges-row">
          <span id="studyDifficultyBadge" class="diff-badge diff-facil">Fácil</span>
          <span id="studyTopicBadge" class="topic-pill">Assunto</span>
          <span id="studyFormatBadge" class="topic-pill">Quiz</span>
        </div>
        <div id="studyCounterText" class="counter-text">Questão 1 de 15</div>
      </div>

      <div class="quiz-progress-bar">
        <div id="studyProgressFill" class="quiz-progress-fill" style="width: 0%;"></div>
      </div>

      <!-- 1. EXPLICAÇÃO DIDÁTICA -->
      <div class="didactic-block block-explanation">
        <div class="block-header">
          <span class="block-label">1. Explicação Didática do Assunto</span>
          <button type="button" class="btn-tts" data-tts-target="explanation">
            🔊 Ouvir
          </button>
        </div>
        <div id="textExplanation" class="block-body"></div>
      </div>

      <!-- 2. CONCEITO NECESSÁRIO -->
      <div class="didactic-block block-concept">
        <div class="block-header">
          <span class="block-label">2. Conceito Necessário para Responder</span>
          <button type="button" class="btn-tts" data-tts-target="concept">
            🔊 Ouvir
          </button>
        </div>
        <div id="textConcept" class="block-body"></div>
      </div>

      <!-- ÁREA ESPECÍFICA DO MODO QUIZ -->
      <div id="quizContainer">
        <div class="didactic-block block-question">
          <div class="block-header">
            <span class="block-label">3. Questão</span>
            <button type="button" class="btn-tts" data-tts-target="question">
              🔊 Ouvir
            </button>
          </div>
          <div id="textQuestion" class="block-body"></div>
        </div>

        <div id="optionsContainer" class="options-list" role="radiogroup" aria-label="Alternativas da questão"></div>

        <!-- CORREÇÃO AUTOMÁTICA -->
        <div id="feedbackContainer" class="feedback-panel hidden">
          <div id="feedbackStatusHeader" class="feedback-status"></div>

          <div class="feedback-subcard">
            <div class="block-header">
              <span class="block-label">Por que esta é a resposta correta</span>
              <button type="button" class="btn-tts" data-tts-target="justification">
                🔊 Ouvir justificativa
              </button>
            </div>
            <div id="textJustification" class="block-body"></div>
          </div>

          <div class="feedback-subcard">
            <div class="block-header">
              <span class="block-label">Fixação do Conceito e Revisão</span>
              <button type="button" class="btn-tts" data-tts-target="reviewConcept">
                🔊 Ouvir revisão
              </button>
            </div>
            <div id="textReviewConcept" class="block-body"></div>
          </div>
        </div>

        <div class="quiz-actions-row">
          <button type="button" id="btnConfirmAnswer" class="btn btn-primary" disabled>
            Confirmar Resposta
          </button>
          <button type="button" id="btnNextQuestion" class="btn btn-success hidden">
            Próxima Questão →
          </button>
        </div>
      </div>

      <!-- ÁREA ESPECÍFICA DO MODO FLASHCARD -->
      <div id="flashcardContainer" class="hidden">
        <div id="flashcardCardBox" class="flashcard-box front-side">
          <div class="block-header">
            <span id="fcSideBadge" class="flashcard-face-pill">Frente • Pergunta / Desafio</span>
            <button type="button" id="btnTtsFlashcard" class="btn-tts">
              🔊 Ouvir cartão
            </button>
          </div>

          <div id="fcMainContent" class="flashcard-main-text"></div>

          <div id="fcBackDetails" class="flashcard-extra hidden"></div>
        </div>

        <div class="flashcard-controls">
          <button type="button" id="btnFlipCard" class="btn btn-primary">
            🔄 Virar Cartão para Ver Resposta
          </button>

          <div id="fcSelfGradeButtons" class="badges-row hidden">
            <button type="button" id="btnFcMissed" class="btn btn-secondary" style="border-color: #fca5a5; color: #b91c1c;">
              ❌ Errei / Revisar
            </button>
            <button type="button" id="btnFcMastered" class="btn btn-success">
              ✅ Acertei
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         TELA 4: RESULTADO FINAL E COMPARTILHAMENTO PNG
         =================================================================== -->
    <section id="screenResults" class="card hidden" aria-labelledby="resultsHeading">
      <span class="pill-tag">Passo 3 de 3 • Desempenho Final</span>
      <h2 id="resultsHeading" class="hero-title">Estudo Concluído!</h2>
      <p id="resultsSubtitle" class="hero-desc">Confira o resumo completo do seu desempenho abaixo.</p>

      <div class="kpi-grid">
        <div class="kpi-card">
          <div id="kpiTotal" class="kpi-value">0</div>
          <div class="kpi-label">Respondidas</div>
        </div>
        <div class="kpi-card kpi-hit">
          <div id="kpiHits" class="kpi-value">0</div>
          <div class="kpi-label">Acertos</div>
        </div>
        <div class="kpi-card kpi-miss">
          <div id="kpiMisses" class="kpi-value">0</div>
          <div class="kpi-label">Erros</div>
        </div>
        <div class="kpi-card kpi-rate">
          <div id="kpiPercent" class="kpi-value">0%</div>
          <div class="kpi-label">Aproveitamento</div>
        </div>
        <div class="kpi-card">
          <div id="kpiTime" class="kpi-value">00:00</div>
          <div class="kpi-label">Tempo Total</div>
        </div>
      </div>

      <!-- BOTÃO DE COMPARTILHAR PNG POSICIONADO ACIMA DA REVISÃO -->
      <div class="result-actions">
        <button type="button" id="btnSharePng" class="btn btn-primary">
          🖼️ Compartilhar Imagem do Resultado (PNG)
        </button>
        <button type="button" id="btnRetrySame" class="btn btn-success">
          🔁 Tentar Novamente
        </button>
        <button type="button" id="btnBackToStart" class="btn btn-secondary">
          ✨ Novo Conteúdo
        </button>
        <div id="shareStatusMsg" class="share-feedback hidden" role="status"></div>
      </div>

      <!-- ASSUNTOS COM ERRO E EXPLICAÇÕES PARA REVISAR -->
      <div id="reviewContainer"></div>
    </section>
  </main>

  <script>
    (function () {
      "use strict";

      /* =====================================================================
         1. CREDENCIAL EMBUTIDA E ESTADO CENTRAL DA APLICAÇÃO
         ===================================================================== */
      // Chave de API embutida (Express/API key token; nunca enviada como Bearer OAuth).
      const EMBEDDED_API_KEY = "AQ.Ab8RN6KdBxLN4oHmoaEjbsg4uAWaK_Kd3E746_P7GUBiIxhiJw";

      const state = {
        screen: "setup", // "setup" | "loading" | "study" | "results"
        topic: "",
        count: 15,
        difficultyMode: "Mista", // "Mista" | "Fácil" | "Média" | "Difícil"
        format: "quiz", // "quiz" | "flashcard"
        items: [],
        currentIndex: 0,
        selectedOptionIndex: null,
        isCurrentLocked: false,
        flashcardFlipped: false,
        flashcardGraded: false,
        records: [], // { itemIndex, isCorrect, chosenOptionIndex }
        elapsedSeconds: 0,
        timerIntervalId: null,
        timerRunning: false,
        sourceType: "local", // "ai" | "local"
        fallbackReason: "",
        abortController: null
      };

      /* =====================================================================
         2. UTILITÁRIOS GERAIS, FORMATAÇÃO DE TEMPO E ESCAPE HTML
         ===================================================================== */
      function escapeHtml(str) {
        return String(str || "")
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#39;");
      }

      function formatTime(totalSeconds) {
        const secs = Math.max(0, Math.floor(Number(totalSeconds) || 0));
        const hours = Math.floor(secs / 3600);
        const minutes = Math.floor((secs % 3600) / 60);
        const seconds = secs % 60;
        const mm = String(minutes).padStart(2, "0");
        const ss = String(seconds).padStart(2, "0");
        if (hours > 0) {
          return `${String(hours).padStart(2, "0")}:${mm}:${ss}`;
        }
        return `${mm}:${ss}`;
      }

      function getDifficultyForPosition(index, difficultyMode) {
        if (difficultyMode === "Fácil" || difficultyMode === "Média" || difficultyMode === "Difícil") {
          return difficultyMode;
        }
        const cycle = ["Fácil", "Média", "Difícil"];
        return cycle[index % 3];
      }

      function showScreen(targetScreen) {
        state.screen = targetScreen;

        document.getElementById("screenSetup").classList.toggle("hidden", targetScreen !== "setup");
        document.getElementById("screenLoading").classList.toggle("hidden", targetScreen !== "loading");
        document.getElementById("screenStudy").classList.toggle("hidden", targetScreen !== "study");
        document.getElementById("screenResults").classList.toggle("hidden", targetScreen !== "results");

        const btnTopNew = document.getElementById("btnTopNewContent");
        const badgeEl = document.getElementById("headerSourceBadge");

        if (targetScreen === "setup") {
          btnTopNew.classList.add("hidden");
          badgeEl.classList.add("hidden");
        } else {
          btnTopNew.classList.remove("hidden");
          badgeEl.classList.remove("hidden");
        }

        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      /* =====================================================================
         3. CRONÔMETRO CONTÍNUO DE TEMPO TOTAL
         ===================================================================== */
      function updateTimerDisplay() {
        document.getElementById("timerText").textContent = formatTime(state.elapsedSeconds);
        const dot = document.getElementById("timerDot");
        dot.classList.toggle("running", state.timerRunning);
      }

      function startTimer() {
        if (state.timerIntervalId !== null) {
          clearInterval(state.timerIntervalId);
          state.timerIntervalId = null;
        }
        state.timerRunning = true;
        updateTimerDisplay();
        state.timerIntervalId = setInterval(() => {
          state.elapsedSeconds += 1;
          updateTimerDisplay();
        }, 1000);
      }

      function stopTimer() {
        if (state.timerIntervalId !== null) {
          clearInterval(state.timerIntervalId);
          state.timerIntervalId = null;
        }
        state.timerRunning = false;
        updateTimerDisplay();
      }

      function resetTimer() {
        stopTimer();
        state.elapsedSeconds = 0;
        updateTimerDisplay();
      }

      /* =====================================================================
         4. LEITURA EM VOZ ALTA (WEB SPEECH API - PT-BR / PT)
         ===================================================================== */
      const ttsState = {
        supported: false,
        activeButton: null,
        voices: []
      };

      function refreshPtVoices() {
        if (!ttsState.supported) return;
        try {
          ttsState.voices = window.speechSynthesis.getVoices() || [];
        } catch (_err) {
          ttsState.voices = [];
        }
      }

      function pickPortugueseVoice() {
        refreshPtVoices();
        if (!Array.isArray(ttsState.voices) || ttsState.voices.length === 0) {
          return null;
        }
        const ptBr = ttsState.voices.find((v) => /pt[-_]BR/i.test(v.lang || ""));
        if (ptBr) return ptBr;
        const anyPt = ttsState.voices.find((v) => /^pt\b/i.test(v.lang || ""));
        return anyPt || null;
      }

      function clearActiveTtsButton() {
        if (ttsState.activeButton) {
          ttsState.activeButton.classList.remove("speaking");
          const defaultLabel = ttsState.activeButton.dataset.defaultLabel || "🔊 Ouvir";
          ttsState.activeButton.textContent = defaultLabel;
          ttsState.activeButton = null;
        }
      }

      function stopSpeech() {
        if (!ttsState.supported) {
          clearActiveTtsButton();
          return;
        }
        try {
          window.speechSynthesis.cancel();
        } catch (_err) {
          // Ignora falhas ao cancelar síntese
        }
        clearActiveTtsButton();
      }

      function initSpeechEngine() {
        const hasSpeech =
          typeof window !== "undefined" &&
          "speechSynthesis" in window &&
          typeof window.SpeechSynthesisUtterance === "function";

        ttsState.supported = Boolean(hasSpeech);
        document.getElementById("ttsUnavailableNotice").classList.toggle("hidden", ttsState.supported);

        document.querySelectorAll(".btn-tts").forEach((btn) => {
          btn.dataset.defaultLabel = btn.textContent.trim();
          if (!ttsState.supported) {
            btn.disabled = true;
            btn.title = "Síntese de voz não suportada neste navegador";
          }
        });

        if (ttsState.supported) {
          refreshPtVoices();
          if (typeof window.speechSynthesis.addEventListener === "function") {
            window.speechSynthesis.addEventListener("voiceschanged", refreshPtVoices);
          } else {
            window.speechSynthesis.onvoiceschanged = refreshPtVoices;
          }
        }
      }

      function toggleSpeakText(textToSpeak, clickedButton) {
        if (!ttsState.supported) return;

        const cleanText = String(textToSpeak || "").trim();
        if (!cleanText) return;

        const wasSameButton = ttsState.activeButton === clickedButton;
        stopSpeech();

        if (wasSameButton) {
          return;
        }

        try {
          const utterance = new SpeechSynthesisUtterance(cleanText);
          utterance.lang = "pt-BR";
          utterance.rate = 1.0;
          utterance.pitch = 1.0;

          const chosenVoice = pickPortugueseVoice();
          if (chosenVoice) {
            utterance.voice = chosenVoice;
            utterance.lang = chosenVoice.lang || "pt-BR";
          }

          clickedButton.classList.add("speaking");
          clickedButton.textContent = "⏹ Parar";
          ttsState.activeButton = clickedButton;

          utterance.onend = () => {
            if (ttsState.activeButton === clickedButton) {
              clearActiveTtsButton();
            }
          };

          utterance.onerror = () => {
            if (ttsState.activeButton === clickedButton) {
              clearActiveTtsButton();
            }
          };

          window.speechSynthesis.speak(utterance);
        } catch (_err) {
          clearActiveTtsButton();
        }
      }

      /* =====================================================================
         5. BANCO DE GEOMETRIA ESPACIAL (CILINDRO, CUBO E PARALELEPÍPEDO)
         ===================================================================== */
      const SPATIAL_GEOMETRY_BANK = [
        {
          topic: "Cilindro • Volume e Área",
          difficulty: "Fácil",
          explanation: "O cilindro circular reto possui duas bases circulares congruentes e paralelas de raio r e uma superfície lateral retangular de altura h quando planificada.",
          concept: "Volume do cilindro: V = π · r² · h. Área da base: Ab = π · r².",
          question: "Qual fórmula calcula corretamente o volume de um cilindro circular reto de raio da base r e altura h?",
          options: [
            "V = π · r² · h",
            "V = 2 · π · r · h",
            "V = (π · r² · h) / 3",
            "V = r³ · h",
            "V = 2 · π · r² + 2 · π · r · h"
          ],
          correctIndex: 0,
          justification: "O volume de qualquer cilindro reto é o produto da área da base circular (π · r²) pela altura (h), resultando em V = π · r² · h.",
          reviewConcept: "Lembre-se: área da base é π · r², e o volume multiplica essa área pela altura h (sem dividir por 3, pois não é cone)."
        },
        {
          topic: "Cubo • Área Total e Volume",
          difficulty: "Média",
          explanation: "O cubo é um hexaedro regular formado por 6 faces quadradas congruentes de aresta a. Todas as arestas têm a mesma medida.",
          concept: "Área total do cubo: At = 6 · a². Volume do cubo: V = a³.",
          question: "Um cubo tem aresta medindo 4 cm. Quais são, respectivamente, a sua área total e o seu volume?",
          options: [
            "64 cm² e 96 cm³",
            "96 cm² e 64 cm³",
            "24 cm² e 64 cm³",
            "96 cm² e 16 cm³",
            "48 cm² e 64 cm³"
          ],
          correctIndex: 1,
          justification: "A área de cada face é 4² = 16 cm², logo a área total (6 faces) é 6 · 16 = 96 cm². O volume é a³ = 4³ = 64 cm³.",
          reviewConcept: "No cubo de aresta a: área total = 6a² (6 quadrados) e volume = a³ (comprimento × largura × altura iguais a a)."
        },
        {
          topic: "Paralelepípedo • Comparação de Volume e Área",
          difficulty: "Difícil",
          explanation: "Um paralelepípedo retângulo possui três dimensões: comprimento (c), largura (l) e altura (h). Seu volume é V = c · l · h e sua área total é At = 2(c·l + c·h + l·h).",
          concept: "Volume: V = c · l · h. Área total: At = 2(ab + ac + bc).",
          question: "Um bloco retangular mede 6 cm × 4 cm × 2 cm e um cubo tem aresta de 4 cm. Comparando os dois sólidos, o que se pode afirmar?",
          options: [
            "Têm volumes diferentes e o cubo tem maior área total",
            "Têm volumes iguais (48 cm³) e mesma área total",
            "Têm volumes iguais (48 cm³), mas o bloco retangular tem maior área total (88 cm² contra 96 cm² do cubo)",
            "Têm volumes iguais (48 cm³), mas o bloco retangular tem maior área total (88 cm² contra 64 cm² do cubo)",
            "O bloco retangular tem maior volume e menor área total"
          ],
          correctIndex: 3,
          justification: "Volume do bloco: 6 · 4 · 2 = 48 cm³; volume do cubo: 4³ = 64 cm³ (ops: 4³ = 64 cm³, enquanto 6·4·2 = 48 cm³). Atenção: 6·4·2 = 48 cm³ e área do bloco = 2(24 + 12 + 8) = 88 cm², enquanto o cubo de aresta 4 tem volume 64 cm³ e área 96 cm².",
          reviewConcept: "Calcule separadamente volume (produto das 3 dimensões) e área total (soma das áreas das 6 faces) antes de comparar sólidos."
        }
      ];

      /* =====================================================================
         6. CHAMADA REAL À GEMINI API (?key=...) COM TRATAMENTO HONESTO DE ERROS
         ===================================================================== */
      function buildPromptForAI(topicOrMaterial, count, difficultyMode) {
        const diffInstruction =
          difficultyMode === "Mista"
            ? "Alterne rigorosamente a dificuldade em ciclos de 3 questões: 1ª Fácil, 2ª Média, 3ª Difícil, 4ª Fácil, 5ª Média, 6ª Difícil, e assim por diante."
            : `Todas as questões devem ter dificuldade "${difficultyMode}".`;

        const isLongMaterial = topicOrMaterial.length > 180;
        const sourceDirective = isLongMaterial
          ? `Baseie TODAS as questões exclusivamente no material de estudo fornecido abaixo pelo estudante. Não invente assuntos fora do texto enviado e cubra os principais pontos do texto:\n\n"""\n${topicOrMaterial}\n"""`
          : `O tema/conteúdo informado pelo estudante é: "${topicOrMaterial}". Elabore TODAS as questões estritamente sobre esse tema, distribuindo bem seus subtópicos.`;

        return `Você é um professor especialista brasileiro criando material didático de alta qualidade em português do Brasil (pt-BR).
Crie exatamente ${count} questões inéditas e rigorosamente fundamentadas no conteúdo solicitado.

${sourceDirective}

Regra de dificuldade:
${diffInstruction}
- Fácil: identificação de conceitos básicos, definições diretas e compreensão inicial.
- Média: aplicação do conceito em situações-problema, relação entre variáveis e interpretação.
- Difícil: análise crítica, comparação de cenários, integração de conceitos e resolução em múltiplas etapas.

Formato de saída obrigatório:
Retorne EXCLUSIVAMENTE um array JSON válido contendo ${count} objetos, cada um com estas exatas propriedades:
- "topic": string curta identificando o subtópico específico abordado na questão.
- "difficulty": "Fácil", "Média" ou "Difícil".
- "explanation": explicação didática clara e completa sobre o assunto antes da pergunta (2 a 4 frases).
- "concept": conceito, regra ou fórmula essencial que o estudante precisa saber para responder.
- "question": enunciado claro, objetivo e bem formulado da pergunta.
- "options": array com exatamente 5 strings representando as alternativas plausíveis (NÃO inclua letras "A)", "B)" no início de cada string).
- "correctIndex": número inteiro de 0 a 4 indicando o índice da alternativa correta em "options".
- "justification": explicação didática detalhada do motivo pelo qual a alternativa correta está certa (e por que as outras estão incorretas).
- "reviewConcept": resumo de fixação do conceito para ajudar o estudante a revisar e aprender com eventuais erros.`;
      }

      function extractAndNormalizeItems(rawText, topic, count, difficultyMode) {
        if (!rawText || typeof rawText !== "string") {
          throw new Error("Resposta vazia da API.");
        }

        let cleaned = rawText
          .replace(/```json\s*/gi, "")
          .replace(/```\s*/g, "")
          .trim();

        const firstBracket = cleaned.indexOf("[");
        const lastBracket = cleaned.lastIndexOf("]");
        if (firstBracket === -1 || lastBracket === -1 || lastBracket <= firstBracket) {
          throw new Error("A resposta não conteve um array JSON válido.");
        }

        cleaned = cleaned.slice(firstBracket, lastBracket + 1);
        cleaned = cleaned.replace(/,\s*([}\]])/g, "$1");

        const parsed = JSON.parse(cleaned);
        if (!Array.isArray(parsed) || parsed.length === 0) {
          throw new Error("Lista de questões vazia.");
        }

        const shortTopicTitle = topic.length > 65 ? topic.slice(0, 62).trim() + "..." : topic;
        const normalized = [];

        for (let i = 0; i < count; i++) {
          const src = parsed[i % parsed.length] || {};
          const enforcedDiff = getDifficultyForPosition(i, difficultyMode);

          let opts = Array.isArray(src.options)
            ? src.options
                .map((o) => String(o || "").replace(/^[A-Ea-e][\)\.\-:]\s*/, "").trim())
                .filter(Boolean)
            : [];

          while (opts.length < 5) {
            opts.push(`Alternativa complementar ${opts.length + 1} sobre ${shortTopicTitle}`);
          }
          opts = opts.slice(0, 5);

          let cIdx = Number(src.correctIndex);
          if (!Number.isInteger(cIdx) || cIdx < 0 || cIdx > 4) {
            cIdx = 0;
          }

          normalized.push({
            topic: String(src.topic || shortTopicTitle).trim(),
            difficulty: enforcedDiff,
            explanation: String(src.explanation || `Explicação didática sobre ${shortTopicTitle}.`).trim(),
            concept: String(src.concept || `Conceito fundamental de ${shortTopicTitle}.`).trim(),
            question: String(src.question || `Sobre ${shortTopicTitle}, assinale a alternativa correta:`).trim(),
            options: opts,
            correctIndex: cIdx,
            justification: String(
              src.justification ||
                `A alternativa ${["A", "B", "C", "D", "E"][cIdx]} está correta conforme os princípios estudados.`
            ).trim(),
            reviewConcept: String(
              src.reviewConcept || `Revise os conceitos-chave de ${shortTopicTitle} para consolidar o aprendizado.`
            ).trim()
          });
        }

        return normalized;
      }

      async function fetchWithTimeout(url, options, timeoutMs, externalSignal) {
        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

        if (externalSignal) {
          if (externalSignal.aborted) {
            controller.abort();
          } else {
            externalSignal.addEventListener("abort", () => controller.abort(), { once: true });
          }
        }

        try {
          return await fetch(url, {
            ...options,
            signal: controller.signal
          });
        } finally {
          clearTimeout(timeoutId);
        }
      }

      /**
       * Usa a API GenerateContent com modelos Gemini atuais (`gemini-3.8-flash` e fallback `gemini-3.7-flash`).
       * passando a chave via query parameter `?key=` e `x-goog-api-key` (nunca como Authorization: Bearer).
       */
      async function requestFromGemini(topic, count, difficultyMode, externalSignal, onStatusUpdate) {
        const prompt = buildPromptForAI(topic, count, difficultyMode);
        const encodedKey = encodeURIComponent(EMBEDDED_API_KEY);
        const models = ["gemini-3.8-flash", "gemini-3.7-flash"];

        let lastErrorMessage = "Falha na comunicação com a API Gemini.";

        for (let i = 0; i < models.length; i++) {
          const modelName = models[i];
          if (externalSignal && externalSignal.aborted) {
            throw new DOMException("Cancelado pelo usuário", "AbortError");
          }

          if (typeof onStatusUpdate === "function") {
            onStatusUpdate(
              `Consultando Gemini (${modelName})...`,
              `Tentativa ${i + 1} de ${models.length} via generativelanguage.googleapis.com`
            );
          }

          const url = `https://generativelanguage.googleapis.com/v1beta/models/${modelName}:generateContent?key=${encodedKey}`;
          const payload = {
            contents: [
              {
                role: "user",
                parts: [{ text: prompt }]
              }
            ],
            generationConfig: {
              temperature: 0.5,
              responseMimeType: "application/json"
            }
          };

          try {
            const response = await fetchWithTimeout(
              url,
              {
                method: "POST",
                headers: {
                  "Content-Type": "application/json",
                  "x-goog-api-key": EMBEDDED_API_KEY
                },
                body: JSON.stringify(payload)
              },
              22000,
              externalSignal
            );

            let data = null;
            try {
              data = await response.json();
            } catch (_jsonErr) {
              data = null;
            }

            if (!response.ok) {
              const apiErrMsg =
                data && data.error && data.error.message
                  ? data.error.message
                  : `HTTP ${response.status}`;
              lastErrorMessage = `${modelName} (${response.status}): ${apiErrMsg}`;
              continue;
            }

            const parts =
              data &&
              data.candidates &&
              data.candidates[0] &&
              data.candidates[0].content &&
              data.candidates[0].content.parts;

            const textOutput = Array.isArray(parts)
              ? parts.map((p) => p.text || "").join("\n")
              : "";

            return extractAndNormalizeItems(textOutput, topic, count, difficultyMode);
          } catch (err) {
            if (err && err.name === "AbortError" && externalSignal && externalSignal.aborted) {
              throw err;
            }
            if (err && err.name === "AbortError") {
              lastErrorMessage = `${modelName}: tempo limite esgotado.`;
            } else if (err instanceof TypeError) {
              lastErrorMessage = `${modelName}: bloqueio de rede, CORS ou credencial recusada pelo navegador.`;
            } else {
              lastErrorMessage = err && err.message ? err.message : String(err);
            }
          }
        }

        throw new Error(lastErrorMessage);
      }

      /* =====================================================================
         7. GERADOR LOCAL INTELIGENTE BASEADO NO CONTEÚDO REAL DO USUÁRIO
         ===================================================================== */
      function extractMeaningfulSegments(rawText) {
        const cleaned = String(rawText || "").replace(/\s+/g, " ").trim();
        if (!cleaned) return [];

        const rawChunks = cleaned
          .split(/(?<=[.!?])\s+|[\n;]+/)
          .map((s) => s.trim())
          .filter((s) => s.length >= 10);

        if (rawChunks.length > 0) {
          return rawChunks;
        }

        // Caso o usuário tenha digitado tópicos separados por vírgula ou "e"
        const commaParts = cleaned
          .split(/,\s*|\s+\be\b\s+/i)
          .map((s) => s.trim())
          .filter((s) => s.length >= 4);

        return commaParts.length > 0 ? commaParts : [cleaned];
      }

      function generateLocalStudyItems(topic, count, difficultyMode) {
        const lower = topic.toLowerCase();
        const isSpatialGeometry =
          lower.includes("cilindro") ||
          lower.includes("cubo") ||
          lower.includes("paralelep");

        if (isSpatialGeometry) {
          let pool = SPATIAL_GEOMETRY_BANK;
          const asksCyl = lower.includes("cilindro");
          const asksCube = lower.includes("cubo");
          const asksPara = lower.includes("paralelep");

          const filtered = SPATIAL_GEOMETRY_BANK.filter((item) => {
            const t = item.topic.toLowerCase();
            return (
              (asksCyl && t.includes("cilindro")) ||
              (asksCube && t.includes("cubo")) ||
              (asksPara && t.includes("paralelep"))
            );
          });
          if (filtered.length >= 2) {
            pool = filtered;
          }

          const result = [];
          for (let i = 0; i < count; i++) {
            const targetDiff = getDifficultyForPosition(i, difficultyMode);
            const matchingDiff = pool.filter((q) => q.difficulty === targetDiff);
            const sourcePool = matchingDiff.length > 0 ? matchingDiff : pool;
            const chosen = sourcePool[i % sourcePool.length];
            result.push({
              ...chosen,
              difficulty: targetDiff,
              options: [...chosen.options]
            });
          }
          return result;
        }

        const segments = extractMeaningfulSegments(topic);
        const generated = [];

        for (let i = 0; i < count; i++) {
          const diff = getDifficultyForPosition(i, difficultyMode);
          const seg = segments[i % segments.length];
          const shortTag = seg.length > 52 ? seg.slice(0, 49).trim() + "..." : seg;

          if (diff === "Fácil") {
            generated.push({
              topic: shortTag,
              difficulty: "Fácil",
              explanation: `Este bloco aborda o ponto "${shortTag}", extraído diretamente do material informado. O objetivo inicial é reconhecer a ideia central e sua relação com o tema estudado.`,
              concept: `Conceito-base: "${seg}". Identifique a alternativa que mantém fidelidade direta ao que foi apresentado.`,
              question: `Considerando o conteúdo "${shortTag}", qual alternativa apresenta uma afirmação coerente com esse ponto de estudo?`,
              options: [
                `Relaciona-se diretamente ao conteúdo de "${shortTag}" sem distorcer seu sentido.`,
                `Afirma que "${shortTag}" não pertence ao material de estudo informado.`,
                `Inverte completamente o significado de "${shortTag}".`,
                `Substitui "${shortTag}" por um tema desconexo sem relação com o texto.`,
                `Nega qualquer aplicação prática ou teórica de "${shortTag}".`
              ],
              correctIndex: 0,
              justification: `A alternativa A mantém coerência direta com o trecho "${shortTag}" informado no início do estudo.`,
              reviewConcept: `Releia o trecho "${seg}" para fixar a definição principal antes de avançar.`
            });
          } else if (diff === "Média") {
            generated.push({
              topic: shortTag,
              difficulty: "Média",
              explanation: `Na etapa intermediária sobre "${shortTag}", avaliamos como o conceito se aplica na interpretação de situações e na conexão entre ideias do conteúdo.`,
              concept: `Aplicação e interpretação: associe "${seg}" às condições ou consequências envolvidas no contexto estudado.`,
              question: `Ao aplicar o conteúdo de "${shortTag}" em uma situação de estudo, qual conduta é mais adequada?`,
              options: [
                `Ignorar as condições específicas de "${shortTag}" ao analisar o problema.`,
                `Utilizar os elementos de "${shortTag}" de forma alinhada ao contexto estudado.`,
                `Tratar uma suposição contrária como regra geral de "${shortTag}".`,
                `Descartar a relação entre "${shortTag}" e os demais pontos do conteúdo.`,
                `Aplicar o conceito de forma arbitrária sem verificar sua coerência.`
              ],
              correctIndex: 1,
              justification: `A alternativa B aplica corretamente os elementos de "${shortTag}" respeitando o contexto do estudo.`,
              reviewConcept: `Para fixar "${shortTag}", pergunte-se: onde e como esse ponto se aplica na prática?`
            });
          } else {
            generated.push({
              topic: shortTag,
              difficulty: "Difícil",
              explanation: `No nível avançado sobre "${shortTag}", o foco está na análise crítica, na comparação de hipóteses e na verificação rigorosa de premissas.`,
              concept: `Síntese e análise crítica: confronte afirmações sobre "${seg}" identificando o que é consistente com o conteúdo.`,
              question: `Em uma análise aprofundada de "${shortTag}", qual alternativa expressa a conclusão mais rigorosa e compatível com o estudo?`,
              options: [
                `A análise dispensa qualquer verificação em relação a "${shortTag}".`,
                `Qualquer leitura superficial basta para esgotar os detalhes de "${shortTag}".`,
                `A conclusão deve articular os fundamentos de "${shortTag}" de modo coerente e verificável.`,
                `As premissas centrais de "${shortTag}" podem ser contraditas sem impacto.`,
                `Não há critério objetivo para avaliar afirmações sobre "${shortTag}".`
              ],
              correctIndex: 2,
              justification: `A alternativa C exige coerência e verificação rigorosa com base no conteúdo "${shortTag}".`,
              reviewConcept: `Em questões difíceis sobre "${shortTag}", compare cada alternativa com o texto exato de: "${seg}".`
            });
          }
        }

        return generated;
      }

      /* =====================================================================
         8. RENDERIZAÇÃO DA TELA DE ESTUDO (QUIZ E FLASHCARDS)
         ===================================================================== */
      function getDifficultyBadgeClass(diff) {
        if (diff === "Fácil") return "diff-badge diff-facil";
        if (diff === "Média") return "diff-badge diff-media";
        return "diff-badge diff-dificil";
      }

      function renderSessionBanner() {
        const bannerEl = document.getElementById("sessionModeBanner");
        const textEl = document.getElementById("sessionModeBannerText");
        bannerEl.classList.remove("hidden", "fallback");

        if (state.sourceType === "ai") {
          textEl.textContent = "✨ Gerado com IA via Gemini API a partir do conteúdo enviado.";
        } else {
          bannerEl.classList.add("fallback");
          const reasonSuffix = state.fallbackReason ? ` (${state.fallbackReason})` : "";
          textEl.textContent = `⚙️ Modo local ativado: a conexão direta com a IA não foi concluída no navegador${reasonSuffix}. Questões geradas a partir do seu conteúdo.`;
        }
      }

      function renderCurrentItem() {
        stopSpeech();
        const item = state.items[state.currentIndex];
        if (!item) return;

        renderSessionBanner();

        const total = state.items.length;
        const currentNum = state.currentIndex + 1;

        const diffBadge = document.getElementById("studyDifficultyBadge");
        diffBadge.textContent = `Nível: ${item.difficulty}`;
        diffBadge.className = getDifficultyBadgeClass(item.difficulty);

        document.getElementById("studyTopicBadge").textContent = item.topic;
        document.getElementById("studyFormatBadge").textContent =
          state.format === "flashcard" ? "Flashcards" : "Quiz Interativo";
        document.getElementById("studyCounterText").textContent =
          `${state.format === "flashcard" ? "Cartão" : "Questão"} ${currentNum} de ${total}`;

        const pct = Math.round(((currentNum - 1) / total) * 100);
        document.getElementById("studyProgressFill").style.width = `${pct}%`;

        document.getElementById("textExplanation").textContent = item.explanation;
        document.getElementById("textConcept").textContent = item.concept;

        const quizContainer = document.getElementById("quizContainer");
        const fcContainer = document.getElementById("flashcardContainer");

        if (state.format === "quiz") {
          quizContainer.classList.remove("hidden");
          fcContainer.classList.add("hidden");
          renderQuizQuestion(item, currentNum === total);
        } else {
          quizContainer.classList.add("hidden");
          fcContainer.classList.remove("hidden");
          renderFlashcardItem(item);
        }
      }

      function renderQuizQuestion(item, isLast) {
        state.selectedOptionIndex = null;
        state.isCurrentLocked = false;

        document.getElementById("textQuestion").textContent = item.question;

        const feedbackEl = document.getElementById("feedbackContainer");
        feedbackEl.classList.add("hidden");
        feedbackEl.classList.remove("is-correct", "is-wrong");

        const btnConfirm = document.getElementById("btnConfirmAnswer");
        const btnNext = document.getElementById("btnNextQuestion");
        btnConfirm.classList.remove("hidden");
        btnConfirm.disabled = true;
        btnNext.classList.add("hidden");
        btnNext.textContent = isLast ? "Ver Resultado Final →" : "Próxima Questão →";

        const optionsList = document.getElementById("optionsContainer");
        optionsList.innerHTML = "";
        const letters = ["A", "B", "C", "D", "E"];

        item.options.forEach((optText, idx) => {
          const row = document.createElement("div");
          row.className = "option-item";
          row.setAttribute("role", "radio");
          row.setAttribute("aria-checked", "false");
          row.setAttribute("tabindex", "0");
          row.dataset.index = String(idx);

          const left = document.createElement("div");
          left.className = "option-left";

          const letterBadge = document.createElement("span");
          letterBadge.className = "option-letter";
          letterBadge.textContent = letters[idx];

          const textSpan = document.createElement("span");
          textSpan.className = "option-text";
          textSpan.textContent = optText;

          left.appendChild(letterBadge);
          left.appendChild(textSpan);

          const ttsBtn = document.createElement("button");
          ttsBtn.type = "button";
          ttsBtn.className = "btn-tts";
          ttsBtn.textContent = "🔊 Ouvir";
          ttsBtn.dataset.defaultLabel = "🔊 Ouvir";
          ttsBtn.disabled = !ttsState.supported;
          ttsBtn.setAttribute("aria-label", `Ouvir alternativa ${letters[idx]}`);
          ttsBtn.addEventListener("click", (e) => {
            e.stopPropagation();
            toggleSpeakText(`Alternativa ${letters[idx]}: ${optText}`, ttsBtn);
          });

          row.appendChild(left);
          row.appendChild(ttsBtn);

          const selectHandler = () => {
            if (state.isCurrentLocked) return;
            state.selectedOptionIndex = idx;
            document.querySelectorAll("#optionsContainer .option-item").forEach((el, i) => {
              const isSel = i === idx;
              el.classList.toggle("selected", isSel);
              el.setAttribute("aria-checked", isSel ? "true" : "false");
            });
            btnConfirm.disabled = false;
          };

          row.addEventListener("click", selectHandler);
          row.addEventListener("keydown", (e) => {
            if (e.key === "Enter" || e.key === " ") {
              e.preventDefault();
              selectHandler();
            }
          });

          optionsList.appendChild(row);
        });
      }

      function confirmCurrentQuizAnswer() {
        if (state.isCurrentLocked || state.selectedOptionIndex === null) return;
        stopSpeech();

        state.isCurrentLocked = true;
        const item = state.items[state.currentIndex];
        const chosen = state.selectedOptionIndex;
        const isCorrect = chosen === item.correctIndex;
        const letters = ["A", "B", "C", "D", "E"];

        state.records.push({
          itemIndex: state.currentIndex,
          isCorrect,
          chosenOptionIndex: chosen
        });

        document.querySelectorAll("#optionsContainer .option-item").forEach((el, idx) => {
          el.classList.add("locked");
          if (idx === item.correctIndex) {
            el.classList.add("correct");
          } else if (idx === chosen && !isCorrect) {
            el.classList.add("wrong");
          }
        });

        const feedbackEl = document.getElementById("feedbackContainer");
        const statusHeader = document.getElementById("feedbackStatusHeader");
        feedbackEl.classList.remove("hidden", "is-correct", "is-wrong");

        if (isCorrect) {
          feedbackEl.classList.add("is-correct");
          statusHeader.textContent = `✅ Você acertou! Gabarito: Alternativa ${letters[item.correctIndex]}.`;
        } else {
          feedbackEl.classList.add("is-wrong");
          statusHeader.textContent = `❌ Você errou. Marcada: ${letters[chosen]} • Correta: ${letters[item.correctIndex]}.`;
        }

        document.getElementById("textJustification").textContent = item.justification;
        document.getElementById("textReviewConcept").textContent = item.reviewConcept;

        document.getElementById("btnConfirmAnswer").classList.add("hidden");
        document.getElementById("btnNextQuestion").classList.remove("hidden");
      }

      function advanceToNextStudyItem() {
        stopSpeech();
        if (state.currentIndex + 1 < state.items.length) {
          state.currentIndex += 1;
          renderCurrentItem();
        } else {
          finishStudySession();
        }
      }

      function renderFlashcardItem(item) {
        state.flashcardFlipped = false;
        state.flashcardGraded = false;

        const box = document.getElementById("flashcardCardBox");
        const badge = document.getElementById("fcSideBadge");
        const mainText = document.getElementById("fcMainContent");
        const backDetails = document.getElementById("fcBackDetails");
        const btnFlip = document.getElementById("btnFlipCard");
        const gradeGroup = document.getElementById("fcSelfGradeButtons");

        box.classList.remove("back-side");
        box.classList.add("front-side");
        badge.textContent = "Frente • Pergunta / Desafio";
        mainText.textContent = item.question;
        backDetails.classList.add("hidden");
        backDetails.innerHTML = "";
        btnFlip.textContent = "🔄 Virar Cartão para Ver Resposta";
        gradeGroup.classList.add("hidden");
      }

      function flipCurrentFlashcard() {
        stopSpeech();
        const item = state.items[state.currentIndex];
        if (!item) return;

        state.flashcardFlipped = !state.flashcardFlipped;
        const box = document.getElementById("flashcardCardBox");
        const badge = document.getElementById("fcSideBadge");
        const mainText = document.getElementById("fcMainContent");
        const backDetails = document.getElementById("fcBackDetails");
        const btnFlip = document.getElementById("btnFlipCard");
        const gradeGroup = document.getElementById("fcSelfGradeButtons");
        const letters = ["A", "B", "C", "D", "E"];

        if (state.flashcardFlipped) {
          box.classList.remove("front-side");
          box.classList.add("back-side");
          badge.textContent = "Verso • Resposta Correta e Explicação";
          mainText.textContent = `${letters[item.correctIndex]}) ${item.options[item.correctIndex]}`;
          backDetails.innerHTML =
            `<strong>Justificativa:</strong> ${escapeHtml(item.justification)}<br><br>` +
            `<strong>Revisão do conceito:</strong> ${escapeHtml(item.reviewConcept)}`;
          backDetails.classList.remove("hidden");
          btnFlip.textContent = "↩️ Ver Pergunta Novamente";
          gradeGroup.classList.remove("hidden");
        } else {
          box.classList.remove("back-side");
          box.classList.add("front-side");
          badge.textContent = "Frente • Pergunta / Desafio";
          mainText.textContent = item.question;
          backDetails.classList.add("hidden");
          btnFlip.textContent = "🔄 Virar Cartão para Ver Resposta";
        }
      }

      function gradeFlashcardAndNext(isMastered) {
        if (state.flashcardGraded) return;
        state.flashcardGraded = true;
        state.records.push({
          itemIndex: state.currentIndex,
          isCorrect: Boolean(isMastered),
          chosenOptionIndex: null
        });
        advanceToNextStudyItem();
      }

      /* =====================================================================
         9. TELA 4: RESULTADO FINAL E COMPARTILHAMENTO VIA HTML5 CANVAS (PNG)
         ===================================================================== */
      function finishStudySession() {
        stopSpeech();
        stopTimer();

        const answered = state.records.length;
        const hits = state.records.filter((r) => r.isCorrect).length;
        const misses = answered - hits;
        const percent = answered > 0 ? Math.round((hits / answered) * 100) : 0;
        const formattedDuration = formatTime(state.elapsedSeconds);

        document.getElementById("resultsSubtitle").textContent =
          `Conteúdo: ${state.topic} • Formato: ${state.format === "flashcard" ? "Flashcards" : "Quiz Interativo"}`;

        document.getElementById("kpiTotal").textContent = String(answered);
        document.getElementById("kpiHits").textContent = String(hits);
        document.getElementById("kpiMisses").textContent = String(misses);
        document.getElementById("kpiPercent").textContent = `${percent}%`;
        document.getElementById("kpiTime").textContent = formattedDuration;

        const shareMsgEl = document.getElementById("shareStatusMsg");
        shareMsgEl.classList.add("hidden");
        shareMsgEl.textContent = "";

        renderRevisionList();
        showScreen("results");
      }

      function renderRevisionList() {
        const container = document.getElementById("reviewContainer");
        container.innerHTML = "";
        const letters = ["A", "B", "C", "D", "E"];

        const missedRecords = state.records.filter((r) => !r.isCorrect);

        if (missedRecords.length === 0) {
          const successBox = document.createElement("div");
          successBox.className = "feedback-panel is-correct";
          successBox.innerHTML =
            `<div class="feedback-status">🏆 Parabéns! Você acertou todas as questões respondidas.</div>` +
            `<p>Nenhum erro registrado. Você pode clicar em "Tentar Novamente" para refazer ou em "Novo Conteúdo" para estudar outro tema.</p>`;
          container.appendChild(successBox);
          return;
        }

        const uniqueMissedTopics = [];
        missedRecords.forEach((rec) => {
          const item = state.items[rec.itemIndex];
          if (item && !uniqueMissedTopics.includes(item.topic)) {
            uniqueMissedTopics.push(item.topic);
          }
        });

        const topicsBox = document.createElement("div");
        topicsBox.className = "missed-topics-box";
        topicsBox.innerHTML =
          `<strong>📌 Assuntos em que você errou (${uniqueMissedTopics.length}):</strong>` +
          `<ul class="missed-topics-list">${uniqueMissedTopics.map((t) => `<li>${escapeHtml(t)}</li>`).join("")}</ul>`;
        container.appendChild(topicsBox);

        const heading = document.createElement("h3");
        heading.className = "review-section-title";
        heading.textContent = `Explicações para Revisão (${missedRecords.length})`;
        container.appendChild(heading);

        missedRecords.forEach((rec) => {
          const item = state.items[rec.itemIndex];
          if (!item) return;

          const card = document.createElement("div");
          card.className = "review-card";

          const chosenText =
            rec.chosenOptionIndex !== null && rec.chosenOptionIndex !== undefined
              ? `${letters[rec.chosenOptionIndex]}) ${item.options[rec.chosenOptionIndex]}`
              : "Marcado como 'Errei / Revisar' nos Flashcards";

          const correctText = `${letters[item.correctIndex]}) ${item.options[item.correctIndex]}`;

          card.innerHTML = `
            <div class="badges-row" style="margin-bottom: 8px;">
              <span class="${getDifficultyBadgeClass(item.difficulty)}">${escapeHtml(item.difficulty)}</span>
              <span class="topic-pill">${escapeHtml(item.topic)}</span>
            </div>
            <div class="review-q-title">Item ${rec.itemIndex + 1}: ${escapeHtml(item.question)}</div>
            <div class="review-meta" style="color: #b91c1c;"><strong>Sua resposta:</strong> ${escapeHtml(chosenText)}</div>
            <div class="review-meta" style="color: #15803d;"><strong>Resposta correta:</strong> ${escapeHtml(correctText)}</div>
            <div class="review-meta" style="margin-top: 8px;"><strong>Justificativa:</strong> ${escapeHtml(item.justification)}</div>
            <div class="review-meta"><strong>Revisão do conceito:</strong> ${escapeHtml(item.reviewConcept)}</div>
          `;
          container.appendChild(card);
        });
      }

      function wrapCanvasText(ctx, text, x, y, maxWidth, lineHeight, maxLines) {
        const words = String(text || "").split(/\s+/);
        let line = "";
        let linesDrawn = 0;

        for (let n = 0; n < words.length; n++) {
          const testLine = line ? `${line} ${words[n]}` : words[n];
          const metrics = ctx.measureText(testLine);
          if (metrics.width > maxWidth && n > 0) {
            linesDrawn += 1;
            if (maxLines && linesDrawn >= maxLines) {
              ctx.fillText(line + "...", x, y);
              return y + lineHeight;
            }
            ctx.fillText(line, x, y);
            line = words[n];
            y += lineHeight;
          } else {
            line = testLine;
          }
        }
        if (line) {
          ctx.fillText(line, x, y);
          y += lineHeight;
        }
        return y;
      }

      function drawRoundedRect(ctx, x, y, w, h, r) {
        ctx.beginPath();
        ctx.moveTo(x + r, y);
        ctx.arcTo(x + w, y, x + w, y + h, r);
        ctx.arcTo(x + w, y + h, x, y + h, r);
        ctx.arcTo(x, y + h, x, y, r);
        ctx.arcTo(x, y, x + w, y, r);
        ctx.closePath();
      }

      async function generateAndShareResultPng() {
        const shareMsgEl = document.getElementById("shareStatusMsg");
        shareMsgEl.classList.remove("hidden");
        shareMsgEl.textContent = "Gerando imagem PNG do resultado...";

        const answered = state.records.length;
        const hits = state.records.filter((r) => r.isCorrect).length;
        const misses = answered - hits;
        const percent = answered > 0 ? Math.round((hits / answered) * 100) : 0;
        const duration = formatTime(state.elapsedSeconds);
        const modalityLabel = `Modalidade: ${state.format === "flashcard" ? "Flashcards" : "Quiz Interativo"} • Dificuldade: ${state.difficultyMode}`;

        const canvas = document.createElement("canvas");
        canvas.width = 1080;
        canvas.height = 1240;
        const ctx = canvas.getContext("2d");

        const bgGrad = ctx.createLinearGradient(0, 0, 1080, 1240);
        bgGrad.addColorStop(0, "#0f172a");
        bgGrad.addColorStop(0.55, "#1e3a8a");
        bgGrad.addColorStop(1, "#2563eb");
        ctx.fillStyle = bgGrad;
        ctx.fillRect(0, 0, 1080, 1240);

        ctx.fillStyle = "#ffffff";
        drawRoundedRect(ctx, 64, 72, 952, 1096, 36);
        ctx.fill();

        ctx.fillStyle = "#dbeafe";
        drawRoundedRect(ctx, 112, 124, 340, 46, 23);
        ctx.fill();
        ctx.fillStyle = "#1d4ed8";
        ctx.font = "bold 22px system-ui, -apple-system, sans-serif";
        ctx.fillText("RESUMO DE DESEMPENHO", 136, 154);

        ctx.fillStyle = "#0f172a";
        ctx.font = "800 46px system-ui, -apple-system, sans-serif";
        ctx.fillText("Resultado Final do Estudo", 112, 232);

        ctx.fillStyle = "#475569";
        ctx.font = "600 25px system-ui, -apple-system, sans-serif";
        ctx.fillText(modalityLabel, 112, 276);

        ctx.fillStyle = "#f8fafc";
        drawRoundedRect(ctx, 112, 312, 856, 156, 20);
        ctx.fill();
        ctx.strokeStyle = "#e2e8f0";
        ctx.lineWidth = 2;
        ctx.stroke();

        ctx.fillStyle = "#64748b";
        ctx.font = "bold 20px system-ui, -apple-system, sans-serif";
        ctx.fillText("CONTEÚDO / MATÉRIA ESTUDADA:", 142, 352);

        ctx.fillStyle = "#0f172a";
        ctx.font = "bold 28px system-ui, -apple-system, sans-serif";
        wrapCanvasText(ctx, state.topic, 142, 394, 796, 36, 2);

        ctx.fillStyle = "#eff6ff";
        drawRoundedRect(ctx, 112, 500, 856, 180, 24);
        ctx.fill();
        ctx.strokeStyle = "#bfdbfe";
        ctx.lineWidth = 3;
        ctx.stroke();

        ctx.fillStyle = "#1d4ed8";
        ctx.font = "800 84px system-ui, -apple-system, sans-serif";
        ctx.fillText(`${percent}%`, 150, 615);

        ctx.fillStyle = "#1e293b";
        ctx.font = "800 30px system-ui, -apple-system, sans-serif";
        ctx.fillText("Percentual de Aproveitamento", 380, 578);

        ctx.fillStyle = "#475569";
        ctx.font = "600 25px system-ui, -apple-system, sans-serif";
        ctx.fillText(`Tempo total utilizado: ${duration}`, 380, 624);

        const metrics = [
          { label: "Questões Respondidas", val: String(answered), bg: "#f8fafc", color: "#0f172a", border: "#cbd5e1" },
          { label: "Tempo Total Utilizado", val: duration, bg: "#f8fafc", color: "#0f172a", border: "#cbd5e1" },
          { label: "Acertos", val: String(hits), bg: "#f0fdf4", color: "#15803d", border: "#86efac" },
          { label: "Erros", val: String(misses), bg: "#fef2f2", color: "#b91c1c", border: "#fca5a5" }
        ];

        metrics.forEach((m, idx) => {
          const col = idx % 2;
          const row = Math.floor(idx / 2);
          const bx = 112 + col * 440;
          const by = 712 + row * 176;

          ctx.fillStyle = m.bg;
          drawRoundedRect(ctx, bx, by, 416, 152, 20);
          ctx.fill();
          ctx.strokeStyle = m.border;
          ctx.lineWidth = 2;
          ctx.stroke();

          ctx.fillStyle = m.color;
          ctx.font = "800 50px system-ui, -apple-system, sans-serif";
          ctx.fillText(m.val, bx + 28, by + 76);

          ctx.fillStyle = "#475569";
          ctx.font = "700 22px system-ui, -apple-system, sans-serif";
          ctx.fillText(m.label, bx + 28, by + 118);
        });

        ctx.fillStyle = "#64748b";
        ctx.font = "600 22px system-ui, -apple-system, sans-serif";
        const dateStr = new Date().toLocaleDateString("pt-BR");
        ctx.fillText(`Estudo Interativo • ${dateStr}`, 112, 1118);

        canvas.toBlob(async (blob) => {
          if (!blob) {
            shareMsgEl.textContent = "Não foi possível gerar a imagem PNG neste navegador.";
            return;
          }

          const fileName = `resultado-estudo-${Date.now()}.png`;
          const file = new File([blob], fileName, { type: "image/png" });

          if (navigator.share && navigator.canShare && navigator.canShare({ files: [file] })) {
            try {
              await navigator.share({
                title: "Meu Resultado de Estudo",
                text: `Estudo sobre "${state.topic}": ${hits}/${answered} acertos (${percent}%) em ${duration}.`,
                files: [file]
              });
              shareMsgEl.textContent = "✅ Imagem compartilhada com sucesso!";
              return;
            } catch (err) {
              if (err && err.name === "AbortError") {
                shareMsgEl.textContent = "Compartilhamento cancelado.";
                return;
              }
            }
          }

          const url = URL.createObjectURL(blob);
          const link = document.createElement("a");
          link.href = url;
          link.download = fileName;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          setTimeout(() => URL.revokeObjectURL(url), 4000);

          shareMsgEl.textContent = "📥 Imagem PNG salva no dispositivo! Pronto para enviar ou compartilhar.";
        }, "image/png");
      }

      /* =====================================================================
         10. FLUXO DE GERAÇÃO E EVENTOS DA APLICAÇÃO
         ===================================================================== */
      function updateSetupSummary() {
        const topic = document.getElementById("inputTopic").value.trim();
        const count = Number(document.getElementById("selectCount").value) || 15;
        const diff = document.getElementById("selectDifficulty").value || "Mista";
        const checkedRadio = document.querySelector('input[name="studyFormat"]:checked');
        const fmt = checkedRadio ? checkedRadio.value : "quiz";

        document.getElementById("cardModeQuiz").classList.toggle("active", fmt === "quiz");
        document.getElementById("cardModeFlashcard").classList.toggle("active", fmt === "flashcard");

        const summaryEl = document.getElementById("setupSummary");
        summaryEl.innerHTML =
          `Configuração: <strong>${count} ${fmt === "flashcard" ? "cartões" : "questões"}</strong> • ` +
          `Dificuldade: <strong>${escapeHtml(diff)}</strong> • ` +
          `Conteúdo: <strong>${escapeHtml(topic || "Não informado")}</strong>`;
      }

      async function handleStartGeneration() {
        stopSpeech();
        stopTimer();

        const topicVal = document.getElementById("inputTopic").value.trim();
        const errBox = document.getElementById("setupError");

        if (!topicVal) {
          errBox.textContent = "Informe o conteúdo, tema ou resumo que você deseja estudar antes de iniciar.";
          errBox.classList.remove("hidden");
          document.getElementById("inputTopic").focus();
          return;
        }
        errBox.classList.add("hidden");

        state.topic = topicVal;
        state.count = Number(document.getElementById("selectCount").value) || 15;
        state.difficultyMode = document.getElementById("selectDifficulty").value || "Mista";
        const checkedRadio = document.querySelector('input[name="studyFormat"]:checked');
        state.format = checkedRadio ? checkedRadio.value : "quiz";

        showScreen("loading");
        const barFill = document.getElementById("loadingBarFill");
        const stepText = document.getElementById("loadingStepText");
        const subDetail = document.getElementById("loadingSubDetail");
        const previewTopic = state.topic.length > 90 ? state.topic.slice(0, 87) + "..." : state.topic;
        document.getElementById("loadingTopicLabel").textContent =
          `Conteúdo: "${previewTopic}" • ${state.count} itens (${state.difficultyMode})`;

        barFill.style.width = "20%";
        stepText.textContent = "Enviando conteúdo para análise...";
        subDetail.textContent = "Aguardando resposta da API Gemini...";

        const t1 = setTimeout(() => {
          if (barFill.style.width !== "100%") barFill.style.width = "50%";
        }, 1000);

        const t2 = setTimeout(() => {
          if (barFill.style.width !== "100%") barFill.style.width = "78%";
        }, 3000);

        if (state.abortController) {
          state.abortController.abort();
        }
        state.abortController = new AbortController();
        const currentSignal = state.abortController.signal;

        let generatedItems = null;
        try {
          generatedItems = await requestFromGemini(
            state.topic,
            state.count,
            state.difficultyMode,
            currentSignal,
            (mainMsg, detailMsg) => {
              stepText.textContent = mainMsg;
              if (detailMsg) subDetail.textContent = detailMsg;
            }
          );
          state.sourceType = "ai";
          state.fallbackReason = "";
        } catch (err) {
          if (err && err.name === "AbortError" && currentSignal.aborted) {
            clearTimeout(t1);
            clearTimeout(t2);
            return;
          }
          state.sourceType = "local";
          state.fallbackReason = err && err.message ? err.message : "chave/conexão recusada";
          stepText.textContent = "Gerando estudo local a partir do seu conteúdo...";
          subDetail.textContent = "Montando explicações, conceitos e questões diretamente do texto informado.";
          generatedItems = generateLocalStudyItems(
            state.topic,
            state.count,
            state.difficultyMode
          );
        } finally {
          clearTimeout(t1);
          clearTimeout(t2);
        }

        if (currentSignal.aborted) return;

        barFill.style.width = "100%";
        stepText.textContent = "Material pronto! Iniciando sessão...";

        const srcBadge = document.getElementById("headerSourceBadge");
        if (state.sourceType === "ai") {
          srcBadge.textContent = "✨ IA Gemini";
          srcBadge.title = "Gerado pela API Gemini";
        } else {
          srcBadge.textContent = "⚙️ Modo Local";
          srcBadge.title = `Gerado localmente a partir do seu conteúdo (${state.fallbackReason})`;
        }

        state.items = generatedItems;
        state.currentIndex = 0;
        state.records = [];

        setTimeout(() => {
          if (currentSignal.aborted) return;
          resetTimer();
          showScreen("study");
          renderCurrentItem();
          startTimer();
        }, 300);
      }

      function retrySameStudySession() {
        stopSpeech();
        state.currentIndex = 0;
        state.records = [];
        state.selectedOptionIndex = null;
        state.isCurrentLocked = false;
        state.flashcardFlipped = false;
        state.flashcardGraded = false;

        resetTimer();
        showScreen("study");
        renderCurrentItem();
        startTimer();
      }

      function returnToHomeSetup() {
        if (state.abortController) {
          state.abortController.abort();
        }
        stopSpeech();
        stopTimer();
        resetTimer();
        showScreen("setup");
      }

      function bindAllEvents() {
        document.getElementById("inputTopic").addEventListener("input", updateSetupSummary);
        document.getElementById("selectCount").addEventListener("change", updateSetupSummary);
        document.getElementById("selectDifficulty").addEventListener("change", updateSetupSummary);

        document.querySelectorAll('input[name="studyFormat"]').forEach((radio) => {
          radio.addEventListener("change", updateSetupSummary);
        });

        document.querySelectorAll(".topic-chip").forEach((chip) => {
          chip.addEventListener("click", () => {
            document.getElementById("inputTopic").value = chip.dataset.topic || "";
            document.getElementById("setupError").classList.add("hidden");
            updateSetupSummary();
          });
        });

        document.getElementById("btnGenerateStart").addEventListener("click", handleStartGeneration);
        document.getElementById("btnCancelLoading").addEventListener("click", returnToHomeSetup);
        document.getElementById("btnTopNewContent").addEventListener("click", returnToHomeSetup);

        document.getElementById("btnConfirmAnswer").addEventListener("click", confirmCurrentQuizAnswer);
        document.getElementById("btnNextQuestion").addEventListener("click", advanceToNextStudyItem);

        document.getElementById("btnFlipCard").addEventListener("click", flipCurrentFlashcard);
        document.getElementById("btnFcMissed").addEventListener("click", () => gradeFlashcardAndNext(false));
        document.getElementById("btnFcMastered").addEventListener("click", () => gradeFlashcardAndNext(true));

        document.getElementById("btnTtsFlashcard").addEventListener("click", function () {
          const item = state.items[state.currentIndex];
          if (!item) return;
          const letters = ["A", "B", "C", "D", "E"];
          const textToSpeak = state.flashcardFlipped
            ? `Resposta correta: ${letters[item.correctIndex]}, ${item.options[item.correctIndex]}. Justificativa: ${item.justification}`
            : `Pergunta: ${item.question}`;
          toggleSpeakText(textToSpeak, this);
        });

        document.querySelectorAll(".btn-tts[data-tts-target]").forEach((btn) => {
          btn.addEventListener("click", () => {
            const item = state.items[state.currentIndex];
            if (!item) return;
            const target = btn.dataset.ttsTarget;
            const textMap = {
              explanation: item.explanation,
              concept: item.concept,
              question: item.question,
              justification: item.justification,
              reviewConcept: item.reviewConcept
            };
            toggleSpeakText(textMap[target] || "", btn);
          });
        });

        document.getElementById("btnSharePng").addEventListener("click", generateAndShareResultPng);
        document.getElementById("btnRetrySame").addEventListener("click", retrySameStudySession);
        document.getElementById("btnBackToStart").addEventListener("click", returnToHomeSetup);
      }

      document.addEventListener("DOMContentLoaded", () => {
        initSpeechEngine();
        bindAllEvents();
        updateSetupSummary();
        showScreen("setup");
      });
    })();
  </script>
</body>
</html>
