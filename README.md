<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SmartBudget — Shaxsiy Byudjet Nazoratchisi</title>
  <style>
    :root {
      --bg: #0b1020;
      --panel: rgba(20, 29, 56, 0.86);
      --panel-2: rgba(15, 23, 45, 0.92);
      --border: rgba(148, 163, 184, 0.18);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #7c5cff;
      --accent-2: #00d4aa;
      --danger: #ff4d6d;
      --warn: #ffb703;
      --shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      background:
        radial-gradient(circle at 12% 15%, rgba(124, 92, 255, 0.24), transparent 36%),
        radial-gradient(circle at 88% 12%, rgba(0, 212, 170, 0.18), transparent 34%),
        radial-gradient(circle at 50% 100%, rgba(56, 189, 248, 0.12), transparent 45%),
        var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 28px 16px 56px;
      line-height: 1.5;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      margin-bottom: 24px;
    }

    .brand h1 {
      font-size: clamp(1.6rem, 3vw, 2.2rem);
      font-weight: 800;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand p {
      color: var(--muted);
      font-size: 0.95rem;
      margin-top: 4px;
    }

    .top-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .limit-box {
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--panel);
      border: 1px solid var(--border);
      padding: 8px 12px;
      border-radius: 12px;
      box-shadow: var(--shadow);
    }

    .limit-box label {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .limit-box input {
      width: 125px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 6px 10px;
      border-radius: 8px;
      font-weight: 600;
      outline: none;
    }

    .limit-box input:focus {
      border-color: var(--accent);
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 12px;
      padding: 10px 16px;
      font-weight: 600;
      font-size: 0.92rem;
      transition: transform 0.14s ease, opacity 0.14s ease, background 0.2s ease;
    }

    button:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent), #5b3df5);
      color: #fff;
      box-shadow: 0 10px 24px rgba(124, 92, 255, 0.35);
    }

    .btn-ghost {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-ghost:hover {
      border-color: rgba(255, 255, 255, 0.32);
    }

    .btn-danger-soft {
      background: rgba(255, 77, 109, 0.14);
      color: #ff8fa3;
      border: 1px solid rgba(255, 77, 109, 0.28);
      padding: 6px 10px;
      font-size: 0.8rem;
      border-radius: 8px;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(225px, 1fr));
      gap: 16px;
      margin-bottom: 20px;
    }

    .card {
      background: var(--panel);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 20px;
      box-shadow: var(--shadow);
    }

    .kpi-label {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .kpi-value {
      font-size: 1.55rem;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .pos { color: var(--accent-2); }
    .neg { color: var(--danger); }
    .warn-text { color: var(--warn); }

    .limit-card {
      margin-bottom: 22px;
    }

    .limit-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    .progress-track {
      width: 100%;
      height: 14px;
      background: rgba(255, 255, 255, 0.08);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--accent-2), var(--accent));
      transition: width 0.35s ease, background 0.3s ease;
    }

    .progress-fill.over {
      background: linear-gradient(90deg, var(--warn), var(--danger));
    }

    .alert-banner {
      margin-top: 12px;
      padding: 10px 14px;
      border-radius: 12px;
      font-size: 0.9rem;
      display: none;
    }

    .alert-banner.show {
      display: block;
    }

    .alert-banner.warning {
      background: rgba(255, 183, 3, 0.14);
      border: 1px solid rgba(255, 183, 3, 0.35);
      color: #ffd166;
    }

    .alert-banner.danger {
      background: rgba(255, 77, 109, 0.16);
      border: 1px solid rgba(255, 77, 109, 0.4);
      color: #ff9ebb;
    }

    .main-grid {
      display: grid;
      grid-template-columns: 370px 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 900px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    .section-title {
      font-size: 1.1rem;
      font-weight: 700;
      margin-bottom: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .type-switch {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background: var(--panel-2);
      padding: 5px;
      border-radius: 12px;
      margin-bottom: 14px;
      border: 1px solid var(--border);
    }

    .type-btn {
      background: transparent;
      color: var(--muted);
      padding: 9px;
      border-radius: 9px;
    }

    .type-btn.active-expense {
      background: rgba(255, 77, 109, 0.2);
      color: #ff9ebb;
    }

    .type-btn.active-income {
      background: rgba(0, 212, 170, 0.2);
      color: #6ef7db;
    }

    .field {
      margin-bottom: 13px;
    }

    .field label {
      display: block;
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .field input,
    .field select {
      width: 100%;
      background: var(--panel-2);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.95rem;
      outline: none;
    }

    .field input:focus,
    .field select:focus {
      border-color: var(--accent);
    }

    .right-stack {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .cat-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .cat-item {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 11px 13px;
      cursor: pointer;
      transition: border-color 0.2s ease, transform 0.14s ease;
    }

    .cat-item:hover {
      border-color: rgba(255, 255, 255, 0.3);
      transform: translateY(-1px);
    }

    .cat-item.active {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px rgba(124, 92, 255, 0.45);
    }

    .cat-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.9rem;
      margin-bottom: 7px;
      gap: 8px;
    }

    .cat-bar-bg {
      height: 7px;
      background: rgba(255, 255, 255, 0.08);
      border-radius: 999px;
      overflow: hidden;
    }
