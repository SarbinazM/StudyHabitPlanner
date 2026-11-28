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

    .cat-bar-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      border-radius: 999px;
    }

    .filter-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    .pill {
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      background: var(--panel-2);
      color: var(--muted);
      border: 1px solid var(--border);
    }

    .pill.active {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    .tx-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .tx-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
    }

    .tx-main {
      min-width: 0;
    }

    .tx-title {
      font-weight: 700;
      font-size: 0.95rem;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .badge {
      font-size: 0.74rem;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(148, 163, 184, 0.15);
      color: var(--text);
      font-weight: 600;
    }

    .tx-note {
      font-size: 0.83rem;
      color: var(--muted);
      margin-top: 2px;
      word-break: break-word;
    }

    .tx-right {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
    }

    .tx-amount {
      font-weight: 800;
      font-size: 0.98rem;
      white-space: nowrap;
    }

    .empty {
      text-align: center;
      color: var(--muted);
      padding: 24px 12px;
      font-size: 0.92rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="topbar">
      <div class="brand">
        <h1>💸 SmartBudget</h1>
        <p>Kirim-xarajat, joriy qoldiq va oylik limitni jonli kuzatish sahifasi</p>
      </div>

      <div class="top-actions">
        <div class="limit-box">
          <label for="limitInput">Oylik limit:</label>
          <input id="limitInput" type="number" min="10000" step="10000" value="1500000" />
        </div>
        <button class="btn-ghost" id="resetDemoBtn" type="button">Namuna ma’lumot</button>
      </div>
    </div>

    <div class="kpi-grid">
      <div class="card">
        <div class="kpi-label">Jami kirim</div>
        <div class="kpi-value pos" id="totalIncome">+0 so'm</div>
      </div>
      <div class="card">
        <div class="kpi-label">Jami xarajat</div>
        <div class="kpi-value neg" id="totalExpense">-0 so'm</div>
      </div>
      <div class="card">
        <div class="kpi-label">Joriy qoldiq</div>
        <div class="kpi-value" id="currentBalance">0 so'm</div>
      </div>
      <div class="card">
        <div class="kpi-label">Limitdan qolgan</div>
        <div class="kpi-value" id="remainingLimit">0 so'm</div>
      </div>
    </div>

    <div class="card limit-card">
      <div class="limit-header">
        <strong>🎯 Oylik xarajat limiti holati</strong>
        <span id="limitStatusText" style="color: var(--muted); font-size: 0.9rem;">0% sarflandi</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="limitProgressBar"></div>
      </div>
      <div class="alert-banner" id="limitAlertBanner"></div>
    </div>

    <div class="main-grid">
      <div class="card">
        <div class="section-title">
          <span>➕ Yangi yozuv qo‘shish</span>
        </div>

        <div class="type-switch">
          <button type="button" class="type-btn active-expense" id="typeExpenseBtn">Xarajat (-)</button>
          <button type="button" class="type-btn" id="typeIncomeBtn">Kirim (+)</button>
        </div>

        <form id="txForm">
          <div class="field">
            <label for="amountInput">Summa (so‘m)</label>
            <input id="amountInput" type="number" min="1" step="any" placeholder="Masalan: 45000" required />
          </div>

          <div class="field" id="categoryField">
            <label for="categoryInput">Kategoriya</label>
            <select id="categoryInput">
              <option value="Oziq-ovqat">Oziq-ovqat</option>
              <option value="Transport">Transport</option>
              <option value="O'qish / Kurslar">O'qish / Kurslar</option>
              <option value="Salomatlik">Salomatlik</option>
              <option value="Kommunal va internet">Kommunal va internet</option>
              <option value="Boshqa">Boshqa</option>
            </select>
          </div>

          <div class="field" id="sourceField" style="display: none;">
            <label for="sourceInput">Kirim manbasi</label>
            <input id="sourceInput" type="text" placeholder="Masalan: Stipendiya yoki Frilans" />
          </div>

          <div class="field">
            <label for="noteInput">Izoh (ixtiyoriy)</label>
            <input id="noteInput" type="text" placeholder="Qisqacha izoh..." />
          </div>

          <button type="submit" class="btn-primary" style="width: 100%;">Saqlash</button>
        </form>
      </div>

      <div class="right-stack">
        <div class="card">
          <div class="section-title">
            <span>📊 Xarajatlar kategoriyalar bo‘yicha</span>
            <span style="font-size: 0.78rem; color: var(--muted); font-weight: 400;">Filtr uchun bosing</span>
          </div>
          <div class="cat-list" id="categoryBreakdown"></div>
        </div>

        <div class="card">
          <div class="section-title">
            <span>🧾 Yozuvlar tarixi</span>
            <span id="txCountBadge" class="badge">0 ta</span>
          </div>

          <div class="filter-pills">
            <button type="button" class="pill active" data-filter="ALL">Barchasi</button>
            <button type="button" class="pill" data-filter="EXPENSE">Xarajatlar</button>
            <button type="button" class="pill" data-filter="INCOME">Kirimlar</button>
          </div>

          <div class="tx-list" id="txList"></div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "smartbudget_web_state_v1";

    const DEFAULT_STATE = {
      monthlyLimit: 1500000,
      transactions: [
        { id: 1, type: "INCOME", amount: 1200000, label: "Stipendiya / Yordam", note: "Noyabr oyi" },
        { id: 2, type: "INCOME", amount: 450000, label: "Frilans mini-sayt", note: "HTML/CSS/JS buyurtma" },
        { id: 3, type: "EXPENSE", amount: 180000, label: "O'qish / Kurslar", note: "Kitob va o'quv materiallari" },
        { id: 4, type: "EXPENSE", amount: 95000, label: "Transport", note: "Yo'l haqi" },
        { id: 5, type: "EXPENSE", amount: 240000, label: "Oziq-ovqat", note: "Tushlik va mahsulotlar" },
        { id: 6, type: "EXPENSE", amount: 65000, label: "Kommunal va internet", note: "Mobil internet" }
      ]
    };

    let state = loadState();
    let currentType = "EXPENSE";
    let typeFilter = "ALL";
    let selectedCategory = null;

    const limitInput = document.getElementById("limitInput");
    const resetDemoBtn = document.getElementById("resetDemoBtn");
    const typeExpenseBtn = document.getElementById("typeExpenseBtn");
    const typeIncomeBtn = document.getElementById("typeIncomeBtn");
    const categoryField = document.getElementById("categoryField");
    const sourceField = document.getElementById("sourceField");
    const txForm = document.getElementById("txForm");
    const amountInput = document.getElementById("amountInput");
    const categoryInput = document.getElementById("categoryInput");
    const sourceInput = document.getElementById("sourceInput");
    const noteInput = document.getElementById("noteInput");

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(DEFAULT_STATE);
        const parsed = JSON.parse(raw);
        return {
          monthlyLimit: Number(parsed.monthlyLimit) > 0 ? Number(parsed.monthlyLimit) : DEFAULT_STATE.monthlyLimit,
          transactions: Array.isArray(parsed.transactions) ? parsed.transactions : structuredClone(DEFAULT_STATE.transactions)
        };
      } catch {
        return structuredClone(DEFAULT_STATE);
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function formatMoney(num) {
      return `${Math.round(num).toLocaleString("en-US")} so'm`;
    }

    function setTxType(type) {
      currentType = type;
      if (type === "EXPENSE") {
        typeExpenseBtn.className = "type-btn active-expense";
        typeIncomeBtn.className = "type-btn";
        categoryField.style.display = "block";
        sourceField.style.display = "none";
      } else {
        typeIncomeBtn.className = "type-btn active-income";
        typeExpenseBtn.className = "type-btn";
        categoryField.style.display = "none";
        sourceField.style.display = "block";
      }
    }

    function renderAll() {
      limitInput.value = state.monthlyLimit;

      const income = state.transactions
        .filter((t) => t.type === "INCOME")
        .reduce((sum, t) => sum + t.amount, 0);

      const expense = state.transactions
        .filter((t) => t.type === "EXPENSE")
        .reduce((sum, t) => sum + t.amount, 0);

      const balance = income - expense;
      const remaining = state.monthlyLimit - expense;

      document.getElementById("totalIncome").textContent = `+${formatMoney(income)}`;
      document.getElementById("totalExpense").textContent = `-${formatMoney(expense)}`;

      const balanceEl = document.getElementById("currentBalance");
      balanceEl.textContent = `${balance >= 0 ? "+" : "-"}${formatMoney(Math.abs(balance))}`;
      balanceEl.className = `kpi-value ${balance >= 0 ? "pos" : "neg"}`;

      const remEl = document.getElementById("remainingLimit");
      if (remaining >= 0) {
        remEl.textContent = formatMoney(remaining);
        remEl.className = "kpi-value pos";
      } else {
        remEl.textContent = `-${formatMoney(Math.abs(remaining))}`;
        remEl.className = "kpi-value neg";
      }

      const ratio = state.monthlyLimit > 0 ? (expense / state.monthlyLimit) * 100 : 0;
      const barWidth = Math.min(ratio, 100);
      const bar = document.getElementById("limitProgressBar");
      bar.style.width = `${barWidth}%`;
      bar.classList.toggle("over", ratio > 100);

      document.getElementById("limitStatusText").textContent =
        `${ratio.toFixed(1)}% sarflandi (${formatMoney(expense)} / ${formatMoney(state.monthlyLimit)})`;

      const alertBanner = document.getElementById("limitAlertBanner");
      alertBanner.className = "alert-banner";
      if (ratio > 100) {
        alertBanner.classList.add("show", "danger");
        alertBanner.textContent = `⚠️ Oylik limit ${formatMoney(Math.abs(remaining))} ga oshib ketdi!`;
      } else if (ratio >= 80) {
        alertBanner.classList.add("show", "warning");
        alertBanner.textContent = `🔔 Diqqat: oylik limitning ${ratio.toFixed(1)}% qismi ishlatildi.`;
      }

      renderCategories(expense);
      renderTransactions();
    }

    function renderCategories(totalExpense) {
      const container = document.getElementById("categoryBreakdown");
      const map = new Map();

      state.transactions
        .filter((t) => t.type === "EXPENSE")
        .forEach((t) => {
          map.set(t.label, (map.get(t.label) || 0) + t.amount);
        });

      const entries = [...map.entries()].sort((a, b) => b[1] - a[1]);

      if (entries.length === 0) {
        container.innerHTML = `<div class="empty">Hozircha xarajatlar yo‘q.</div>`;
        return;
      }

      container.innerHTML = entries
        .map(([cat, sum]) => {
          const pct = totalExpense > 0 ? (sum / totalExpense) * 100 : 0;
          const activeClass = selectedCategory === cat ? "active" : "";
          return `
            <div class="cat-item ${activeClass}" data-category="${escapeHtml(cat)}">
              <div class="cat-top">
                <strong>${escapeHtml(cat)}</strong>
                <span>${formatMoney(sum)} (${pct.toFixed(1)}%)</span>
              </div>
              <div class="cat-bar-bg">
                <div class="cat-bar-fill" style="width: ${pct.toFixed(1)}%"></div>
              </div>
            </div>
          `;
        })
        .join("");

      container.querySelectorAll(".cat-item").forEach((el) => {
        el.addEventListener("click", () => {
          const cat = el.getAttribute("data-category");
          selectedCategory = selectedCategory === cat ? null : cat;
          renderAll();
        });
      });
    }

    function renderTransactions() {
      const list = document.getElementById("txList");
      const filtered = state.transactions.filter((t) => {
        if (typeFilter !== "ALL" && t.type !== typeFilter) return false;
        if (selectedCategory && (t.type !== "EXPENSE" || t.label !== selectedCategory)) return false;
        return true;
      });

      document.getElementById("txCountBadge").textContent = `${filtered.length} ta`;

      if (filtered.length === 0) {
        list.innerHTML = `<div class="empty">Tanlangan filtr bo‘yicha yozuvlar topilmadi.</div>`;
        return;
      }

      list.innerHTML = [...filtered]
        .reverse()
        .map((t) => {
          const isIncome = t.type === "INCOME";
          const sign = isIncome ? "+" : "-";
          const colorClass = isIncome ? "pos" : "neg";
          return `
            <div class="tx-item">
              <div class="tx-main">
                <div class="tx-title">
                  <span>${escapeHtml(t.label)}</span>
                  <span class="badge">${isIncome ? "KIRIM" : "XARAJAT"}</span>
                </div>
                ${t.note ? `<div class="tx-note">${escapeHtml(t.note)}</div>` : ""}
              </div>
              <div class="tx-right">
                <div class="tx-amount ${colorClass}">${sign}${formatMoney(t.amount)}</div>
                <button type="button" class="btn-danger-soft" data-id="${t.id}" title="O‘chirish">✕</button>
              </div>
            </div>
          `;
        })
        .join("");

      list.querySelectorAll("[data-id]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const id = Number(btn.getAttribute("data-id"));
          state.transactions = state.transactions.filter((item) => item.id !== id);
          saveState();
          renderAll();
        });
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;");
    }

    typeExpenseBtn.addEventListener("click", () => setTxType("EXPENSE"));
    typeIncomeBtn.addEventListener("click", () => setTxType("INCOME"));

    limitInput.addEventListener("change", () => {
      const val = Number(limitInput.value);
      if (val > 0) {
        state.monthlyLimit = val;
        saveState();
        renderAll();
      } else {
        limitInput.value = state.monthlyLimit;
      }
    });

    txForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const amount = Number(amountInput.value);
      const note = noteInput.value.trim();

      if (!amount || amount <= 0) return;

      let label = "";
      if (currentType === "EXPENSE") {
        label = categoryInput.value;
      } else {
        label = sourceInput.value.trim() || "Qo‘shimcha kirim";
      }

      const nextId = state.transactions.reduce((max, t) => Math.max(max, t.id), 0) + 1;

      state.transactions.push({
        id: nextId,
        type: currentType,
        amount,
        label,
        note
      });

      saveState();
      renderAll();

      amountInput.value = "";
      sourceInput.value = "";
      noteInput.value = "";
      amountInput.focus();
    });

    document.querySelectorAll(".pill").forEach((pill) => {
      pill.addEventListener("click", () => {
        document.querySelectorAll(".pill").forEach((p) => p.classList.remove("active"));
        pill.classList.add("active");
        typeFilter = pill.getAttribute("data-filter");
        renderTransactions();
      });
    });

    resetDemoBtn.addEventListener("click", () => {
      state = structuredClone(DEFAULT_STATE);
      selectedCategory = null;
      typeFilter = "ALL";
      document.querySelectorAll(".pill").forEach((p) => {
        p.classList.toggle("active", p.getAttribute("data-filter") === "ALL");
      });
      saveState();
      renderAll();
    });

    renderAll();
  </script>
</body>
</html>
