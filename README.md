<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SmartBudget — Byudjet Daftarchasi</title>
  <style>
    :root {
      --paper: #f7f5f0;
      --surface: #ffffff;
      --surface-alt: #f0ede6;
      --ink: #182026;
      --sub: #5c6770;
      --line: #e2ddd3;
      --emerald: #0f766e;
      --emerald-soft: #e6f4f1;
      --coral: #c2410c;
      --coral-soft: #fff1eb;
      --amber: #b45309;
      --amber-soft: #fef3c7;
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Inter", "Segoe UI", system-ui, sans-serif;
      background: var(--paper);
      color: var(--ink);
      padding: 32px 18px 64px;
      line-height: 1.55;
    }

    .wrap {
      max-width: 1080px;
      margin: 0 auto;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-end;
      gap: 18px;
      padding-bottom: 22px;
      border-bottom: 2px solid var(--ink);
      margin-bottom: 24px;
    }

    .tag {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      background: var(--emerald-soft);
      color: var(--emerald);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    h1 {
      font-size: clamp(1.7rem, 3.2vw, 2.35rem);
      font-weight: 800;
      letter-spacing: -0.03em;
    }

    .subtitle {
      color: var(--sub);
      font-size: 0.95rem;
      margin-top: 4px;
    }

    .header-tools {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .limit-pill {
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--surface);
      border: 1.5px solid var(--line);
      border-radius: 12px;
      padding: 7px 12px;
    }

    .limit-pill label {
      font-size: 0.82rem;
      color: var(--sub);
      font-weight: 600;
    }

    .limit-pill input {
      width: 120px;
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 5px 8px;
      font-weight: 700;
      color: var(--ink);
      background: var(--surface-alt);
      outline: none;
    }

    button {
      font: inherit;
      font-weight: 600;
      cursor: pointer;
      border-radius: 12px;
      border: none;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    button:active {
      transform: scale(0.98);
    }

    .btn-dark {
      background: var(--ink);
      color: #fff;
      padding: 11px 16px;
    }

    .btn-outline {
      background: var(--surface);
      color: var(--ink);
      border: 1.5px solid var(--line);
      padding: 9px 14px;
      font-size: 0.88rem;
    }

    .summary-strip {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      margin-bottom: 22px;
    }

    @media (max-width: 860px) {
      .summary-strip {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 480px) {
      .summary-strip {
        grid-template-columns: 1fr;
      }
    }

    .stat-box {
      background: var(--surface);
      border: 1.5px solid var(--line);
      border-radius: var(--radius);
      padding: 18px;
    }

    .stat-box .k {
      font-size: 0.8rem;
      color: var(--sub);
      font-weight: 600;
    }

    .stat-box .v {
      font-size: 1.45rem;
      font-weight: 800;
      margin-top: 6px;
    }

    .good { color: var(--emerald); }
    .bad { color: var(--coral); }
    .warn { color: var(--amber); }

    .meter-card {
      background: var(--surface);
      border: 1.5px solid var(--line);
      border-radius: var(--radius);
      padding: 18px 20px;
      margin-bottom: 24px;
    }

    .meter-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 10px;
      font-size: 0.92rem;
    }

    .meter-track {
      height: 12px;
      background: var(--surface-alt);
      border-radius: 999px;
      overflow: hidden;
    }

    .meter-fill {
      height: 100%;
      width: 0%;
      background: var(--emerald);
      border-radius: 999px;
      transition: width 0.3s ease, background 0.25s ease;
    }

    .meter-fill.over {
      background: var(--coral);
    }

    .notice {
      margin-top: 10px;
      padding: 9px 12px;
      border-radius: 10px;
      font-size: 0.88rem;
      font-weight: 600;
      display: none;
    }

    .notice.show { display: block; }
    .notice.warn-box { background: var(--amber-soft); color: var(--amber); }
    .notice.bad-box { background: var(--coral-soft); color: var(--coral); }

    .layout {
      display: grid;
      grid-template-columns: 350px 1fr;
      gap: 22px;
      align-items: start;
    }

    @media (max-width: 900px) {
      .layout {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--surface);
      border: 1.5px solid var(--line);
      border-radius: var(--radius);
      padding: 20px;
    }

    .panel-title {
      font-size: 1.05rem;
      font-weight: 800;
      margin-bottom: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .seg {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      background: var(--surface-alt);
      padding: 4px;
      border-radius: 11px;
      margin-bottom: 14px;
    }

    .seg button {
      padding: 8px;
      background: transparent;
      color: var(--sub);
      border-radius: 8px;
    }

    .seg button.active-exp {
      background: var(--coral-soft);
      color: var(--coral);
    }

    .seg button.active-inc {
      background: var(--emerald-soft);
      color: var(--emerald);
    }

    .form-row {
      margin-bottom: 13px;
    }

    .form-row label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--sub);
      margin-bottom: 5px;
    }

    .form-row input,
    .form-row select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1.5px solid var(--line);
      background: var(--paper);
      color: var(--ink);
      font-size: 0.95rem;
      outline: none;
    }

    .form-row input:focus,
    .form-row select:focus {
      border-color: var(--emerald);
      background: #fff;
    }

    .stack {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .cat-row {
      padding: 10px 12px;
      border-radius: 11px;
      border: 1px solid var(--line);
      background: var(--paper);
      cursor: pointer;
      margin-bottom: 10px;
    }

    .cat-row:last-child { margin-bottom: 0; }

    .cat-row.selected {
      border-color: var(--emerald);
      background: var(--emerald-soft);
    }

    .cat-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.88rem;
      margin-bottom: 6px;
    }

    .bar {
      height: 6px;
      background: var(--line);
      border-radius: 999px;
      overflow: hidden;
    }

    .bar > div {
      height: 100%;
      background: var(--emerald);
      border-radius: 999px;
    }

    .tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 14px;
    }

    .tab-btn {
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      background: var(--surface-alt);
      color: var(--sub);
    }

    .tab-btn.active {
      background: var(--ink);
      color: #fff;
    }

    .entry {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid var(--line);
      background: var(--paper);
      margin-bottom: 9px;
    }

    .entry:last-child { margin-bottom: 0; }

    .entry-name {
      font-weight: 700;
      font-size: 0.94rem;
    }

    .chip {
      font-size: 0.72rem;
      padding: 2px 7px;
      border-radius: 999px;
      background: var(--surface);
      border: 1px solid var(--line);
      color: var(--sub);
      margin-left: 6px;
      font-weight: 600;
    }

    .entry-sub {
      font-size: 0.82rem;
      color: var(--sub);
      margin-top: 2px;
    }

    .entry-right {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
    }

    .amount {
      font-weight: 800;
      font-size: 0.95rem;
      white-space: nowrap;
    }

    .del-btn {
      background: var(--coral-soft);
      color: var(--coral);
      padding: 5px 9px;
      font-size: 0.78rem;
      border-radius: 8px;
    }

    .empty-note {
      text-align: center;
      color: var(--sub);
      padding: 20px 10px;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <span class="tag">Shaxsiy Daftarcha</span>
        <h1>SmartBudget</h1>
        <p class="subtitle">Kundalik kirim-xarajat va oylik limitni soddalashtirilgan ko‘rinishda yuritish</p>
      </div>

      <div class="header-tools">
        <div class="limit-pill">
          <label for="limitInput">Limit:</label>
          <input id="limitInput" type="number" min="10000" step="10000" value="1500000" />
        </div>
        <button class="btn-outline" id="demoBtn" type="button">Namuna yuklash</button>
      </div>
    </header>

    <section class="summary-strip">
      <div class="stat-box">
        <div class="k">Jami kirim</div>
        <div class="v good" id="incTotal">+0 so'm</div>
      </div>
      <div class="stat-box">
        <div class="k">Jami xarajat</div>
        <div class="v bad" id="expTotal">-0 so'm</div>
      </div>
      <div class="stat-box">
        <div class="k">Joriy qoldiq</div>
        <div class="v" id="balTotal">0 so'm</div>
      </div>
      <div class="stat-box">
        <div class="k">Limitdan qolgan</div>
        <div class="v" id="remTotal">0 so'm</div>
      </div>
    </section>

    <section class="meter-card">
      <div class="meter-head">
        <strong>Oylik limit sarfi</strong>
        <span id="meterLabel" style="color: var(--sub);">0%</span>
      </div>
      <div class="meter-track">
        <div class="meter-fill" id="meterFill"></div>
      </div>
      <div class="notice" id="noticeBox"></div>
    </section>

    <div class="layout">
      <aside class="panel">
        <div class="panel-title">Yangi yozuv</div>

        <div class="seg">
          <button type="button" class="active-exp" id="expModeBtn">Xarajat (-)</button>
          <button type="button" id="incModeBtn">Kirim (+)</button>
        </div>

        <form id="entryForm">
          <div class="form-row">
            <label for="amtInput">Summa (so‘m)</label>
            <input id="amtInput" type="number" min="1" step="any" placeholder="Masalan: 35000" required />
          </div>

          <div class="form-row" id="catBox">
            <label for="catSelect">Kategoriya</label>
            <select id="catSelect">
              <option value="Oziq-ovqat">Oziq-ovqat</option>
              <option value="Transport">Transport</option>
              <option value="O'qish / Kurslar">O'qish / Kurslar</option>
              <option value="Salomatlik">Salomatlik</option>
              <option value="Kommunal va internet">Kommunal va internet</option>
              <option value="Boshqa">Boshqa</option>
            </select>
          </div>

          <div class="form-row" id="srcBox" style="display: none;">
            <label for="srcInput">Manba</label>
            <input id="srcInput" type="text" placeholder="Masalan: Stipendiya" />
          </div>

          <div class="form-row">
            <label for="noteBox">Izoh</label>
            <input id="noteBox" type="text" placeholder="Ixtiyoriy izoh" />
          </div>

          <button type="submit" class="btn-dark" style="width: 100%;">Qo‘shish</button>
        </form>
      </aside>

      <div class="stack">
        <section class="panel">
          <div class="panel-title">
            <span>Kategoriyalar</span>
            <small style="color: var(--sub); font-weight: 500;">Tanlab filtrlang</small>
          </div>
          <div id="catList"></div>
        </section>

        <section class="panel">
          <div class="panel-title">
            <span>Yozuvlar</span>
            <small id="countText" style="color: var(--sub); font-weight: 600;">0 ta</small>
          </div>

          <div class="tabs">
            <button type="button" class="tab-btn active" data-type="ALL">Hammasi</button>
            <button type="button" class="tab-btn" data-type="EXPENSE">Xarajatlar</button>
            <button type="button" class="tab-btn" data-type="INCOME">Kirimlar</button>
          </div>

          <div id="entryList"></div>
        </section>
      </div>
    </div>
  </div>

  <script>
    const KEY = "smartbudget_paper_v1";
    const INITIAL = {
      limit: 1500000,
      items: [
        { id: 1, type: "INCOME", amount: 1200000, title: "Stipendiya", note: "Oylik tushum" },
        { id: 2, type: "INCOME", amount: 450000, title: "Frilans", note: "Veb sahifa" },
        { id: 3, type: "EXPENSE", amount: 180000, title: "O'qish / Kurslar", note: "Kitoblar" },
        { id: 4, type: "EXPENSE", amount: 95000, title: "Transport", note: "Yo'l xarajati" },
        { id: 5, type: "EXPENSE", amount: 240000, title: "Oziq-ovqat", note: "Kundalik" }
      ]
    };

    let data = loadData();
    let mode = "EXPENSE";
    let filterType = "ALL";
    let activeCat = null;

    const limitInput = document.getElementById("limitInput");
    const demoBtn = document.getElementById("demoBtn");
    const expModeBtn = document.getElementById("expModeBtn");
    const incModeBtn = document.getElementById("incModeBtn");
    const catBox = document.getElementById("catBox");
    const srcBox = document.getElementById("srcBox");
    const entryForm = document.getElementById("entryForm");
    const amtInput = document.getElementById("amtInput");
    const catSelect = document.getElementById("catSelect");
    const srcInput = document.getElementById("srcInput");
    const noteBox = document.getElementById("noteBox");

    function loadData() {
      try {
        const raw = localStorage.getItem(KEY);
        if (!raw) return structuredClone(INITIAL);
        const p = JSON.parse(raw);
        return {
          limit: Number(p.limit) > 0 ? Number(p.limit) : INITIAL.limit,
          items: Array.isArray(p.items) ? p.items : structuredClone(INITIAL.items)
        };
      } catch {
        return structuredClone(INITIAL);
      }
    }

    function saveData() {
      localStorage.setItem(KEY, JSON.stringify(data));
    }

    function fmt(n) {
      return `${Math.round(n).toLocaleString("en-US")} so'm`;
    }

    function esc(s) {
      return String(s)
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;");
    }

    function switchMode(next) {
      mode = next;
      if (next === "EXPENSE") {
        expModeBtn.className = "active-exp";
        incModeBtn.className = "";
        catBox.style.display = "block";
        srcBox.style.display = "none";
      } else {
        incModeBtn.className = "active-inc";
        expModeBtn.className = "";
        catBox.style.display = "none";
        srcBox.style.display = "block";
      }
    }

    function render() {
      limitInput.value = data.limit;

      const inc = data.items.filter(i => i.type === "INCOME").reduce((a, b) => a + b.amount, 0);
      const exp = data.items.filter(i => i.type === "EXPENSE").reduce((a, b) => a + b.amount, 0);
      const bal = inc - exp;
      const rem = data.limit - exp;

      document.getElementById("incTotal").textContent = `+${fmt(inc)}`;
      document.getElementById("expTotal").textContent = `-${fmt(exp)}`;

      const balEl = document.getElementById("balTotal");
      balEl.textContent = `${bal >= 0 ? "+" : "-"}${fmt(Math.abs(bal))}`;
      balEl.className = `v ${bal >= 0 ? "good" : "bad"}`;

      const remEl = document.getElementById("remTotal");
      if (rem >= 0) {
        remEl.textContent = fmt(rem);
        remEl.className = "v good";
      } else {
        remEl.textContent = `-${fmt(Math.abs(rem))}`;
        remEl.className = "v bad";
      }

      const pct = data.limit > 0 ? (exp / data.limit) * 100 : 0;
      const fill = document.getElementById("meterFill");
      fill.style.width = `${Math.min(pct, 100)}%`;
      fill.classList.toggle("over", pct > 100);

      document.getElementById("meterLabel").textContent =
        `${pct.toFixed(1)}% (${fmt(exp)} / ${fmt(data.limit)})`;

      const notice = document.getElementById("noticeBox");
      notice.className = "notice";
      if (pct > 100) {
        notice.classList.add("show", "bad-box");
        notice.textContent = `Limit ${fmt(Math.abs(rem))} ga oshdi.`;
      } else if (pct >= 80) {
        notice.classList.add("show", "warn-box");
        notice.textContent = `Limitning ${pct.toFixed(1)}% qismi ishlatildi.`;
      }

      renderCats(exp);
      renderEntries();
    }

    function renderCats(expTotal) {
      const box = document.getElementById("catList");
      const totals = new Map();
      data.items
        .filter(i => i.type === "EXPENSE")
        .forEach(i => totals.set(i.title, (totals.get(i.title) || 0) + i.amount));

      const rows = [...totals.entries()].sort((a, b) => b[1] - a[1]);
      if (!rows.length) {
        box.innerHTML = `<div class="empty-note">Xarajatlar kiritilmagan.</div>`;
        return;
      }

      box.innerHTML = rows.map(([cat, sum]) => {
        const share = expTotal > 0 ? (sum / expTotal) * 100 : 0;
        const sel = activeCat === cat ? "selected" : "";
        return `
          <div class="cat-row ${sel}" data-cat="${esc(cat)}">
            <div class="cat-meta">
              <strong>${esc(cat)}</strong>
              <span>${fmt(sum)} (${share.toFixed(1)}%)</span>
            </div>
            <div class="bar"><div style="width:${share.toFixed(1)}%"></div></div>
          </div>
        `;
      }).join("");

      box.querySelectorAll(".cat-row").forEach(el => {
        el.addEventListener("click", () => {
          const c = el.getAttribute("data-cat");
          activeCat = activeCat === c ? null : c;
          render();
        });
      });
    }

    function renderEntries() {
      const box = document.getElementById("entryList");
      const list = data.items.filter(i => {
        if (filterType !== "ALL" && i.type !== filterType) return false;
        if (activeCat && (i.type !== "EXPENSE" || i.title !== activeCat)) return false;
        return true;
      });

      document.getElementById("countText").textContent = `${list.length} ta`;

      if (!list.length) {
        box.innerHTML = `<div class="empty-note">Mos yozuv topilmadi.</div>`;
        return;
      }

      box.innerHTML = [...list].reverse().map(i => {
        const isInc = i.type === "INCOME";
        return `
          <div class="entry">
            <div>
              <div class="entry-name">
                ${esc(i.title)}
                <span class="chip">${isInc ? "Kirim" : "Xarajat"}</span>
              </div>
              ${i.note ? `<div class="entry-sub">${esc(i.note)}</div>` : ""}
            </div>
            <div class="entry-right">
              <span class="amount ${isInc ? "good" : "bad"}">${isInc ? "+" : "-"}${fmt(i.amount)}</span>
              <button type="button" class="del-btn" data-id="${i.id}">O‘chir</button>
            </div>
          </div>
        `;
      }).join("");

      box.querySelectorAll(".del-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const id = Number(btn.getAttribute("data-id"));
          data.items = data.items.filter(x => x.id !== id);
          saveData();
          render();
        });
      });
    }

    expModeBtn.addEventListener("click", () => switchMode("EXPENSE"));
    incModeBtn.addEventListener("click", () => switchMode("INCOME"));

    limitInput.addEventListener("change", () => {
      const v = Number(limitInput.value);
      if (v > 0) {
        data.limit = v;
        saveData();
        render();
      } else {
        limitInput.value = data.limit;
      }
    });

    entryForm.addEventListener("submit", e => {
      e.preventDefault();
      const amount = Number(amtInput.value);
      if (!amount || amount <= 0) return;

      const title = mode === "EXPENSE"
        ? catSelect.value
        : (srcInput.value.trim() || "Kirim");
      const note = noteBox.value.trim();
      const nextId = data.items.reduce((m, x) => Math.max(m, x.id), 0) + 1;

      data.items.push({ id: nextId, type: mode, amount, title, note });
      saveData();
      render();

      amtInput.value = "";
      srcInput.value = "";
      noteBox.value = "";
      amtInput.focus();
    });

    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        filterType = btn.getAttribute("data-type");
        renderEntries();
      });
    });

    demoBtn.addEventListener("click", () => {
      data = structuredClone(INITIAL);
      activeCat = null;
      filterType = "ALL";
      document.querySelectorAll(".tab-btn").forEach(b =>
        b.classList.toggle("active", b.getAttribute("data-type") === "ALL")
      );
      saveData();
      render();
    });

    render();
  </script>
</body>
</html>
