<!DOCTYPE html>  
<html lang="ru">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>WINTER TRUST STUDIO — Очередь поддержки</title>  
  <style>  
    :root {  
      --bg: #0b0f17;  
      --card: #131a26;  
      --card-2: #182232;  
      --text: #eef3fb;  
      --muted: #94a3b8;  
      --accent: #38bdf8;  
      --accent-2: #6366f1;  
      --ok: #22c55e;  
      --warn: #f59e0b;  
      --border: rgba(255, 255, 255, 0.08);  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
    }  
  
    body {  
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;  
      background: radial-gradient(circle at top, #152238 0%, var(--bg) 55%);  
      color: var(--text);  
      min-height: 100vh;  
      padding: 24px 16px 48px;  
      line-height: 1.5;  
    }  
  
    .container {  
      max-width: 820px;  
      margin: 0 auto;  
      display: grid;  
      gap: 20px;  
    }  
  
    .header {  
      background: var(--card);  
      border: 1px solid var(--border);  
      border-radius: 16px;  
      padding: 20px 22px;  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: space-between;  
      align-items: center;  
      gap: 12px;  
    }  
  
    .header h1 {  
      font-size: 1.45rem;  
      letter-spacing: 0.04em;  
    }  
  
    .header p {  
      color: var(--muted);  
      font-size: 0.92rem;  
    }  
  
    .badge {  
      background: rgba(56, 189, 248, 0.14);  
      color: var(--accent);  
      border: 1px solid rgba(56, 189, 248, 0.3);  
      padding: 6px 12px;  
      border-radius: 999px;  
      font-size: 0.82rem;  
      font-weight: 600;  
    }  
  
    .card {  
      background: var(--card);  
      border: 1px solid var(--border);  
      border-radius: 16px;  
      padding: 20px 22px;  
    }  
  
    .card h2 {  
      font-size: 1.1rem;  
      margin-bottom: 14px;  
    }  
  
    .form-grid {  
      display: grid;  
      gap: 12px;  
    }  
  
    input, textarea, button {  
      font: inherit;  
      border-radius: 10px;  
      border: 1px solid var(--border);  
    }  
  
    input, textarea {  
      width: 100%;  
      background: var(--card-2);  
      color: var(--text);  
      padding: 11px 13px;  
      outline: none;  
    }  
  
    input:focus, textarea:focus {  
      border-color: var(--accent);  
    }  
  
    textarea {  
      min-height: 92px;  
      resize: vertical;  
    }  
  
    button {  
      background: linear-gradient(135deg, var(--accent), var(--accent-2));  
      color: #07101c;  
      font-weight: 700;  
      padding: 11px 16px;  
      cursor: pointer;  
      border: none;  
    }  
  
    button.secondary {  
      background: var(--card-2);  
      color: var(--text);  
      border: 1px solid var(--border);  
      padding: 7px 12px;  
      font-size: 0.85rem;  
      font-weight: 600;  
    }  
  
    button.danger {  
      background: rgba(239, 68, 68, 0.16);  
      color: #fca5a5;  
      border: 1px solid rgba(239, 68, 68, 0.35);  
      padding: 7px 12px;  
      font-size: 0.85rem;  
      font-weight: 600;  
    }  
  
    .status-msg {  
      margin-top: 10px;  
      font-size: 0.9rem;  
      color: var(--accent);  
    }  
  
    .ticket-list {  
      display: grid;  
      gap: 12px;  
    }  
  
    .ticket {  
      background: var(--card-2);  
      border: 1px solid var(--border);  
      border-radius: 12px;  
      padding: 14px 16px;  
    }  
  
    .ticket-top {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      gap: 8px;  
      margin-bottom: 6px;  
    }  
  
    .nick {  
      font-weight: 700;  
    }  
  
    .pill {  
      font-size: 0.78rem;  
      padding: 3px 9px;  
      border-radius: 999px;  
      font-weight: 600;  
    }  
  
    .pill.open {  
      background: rgba(245, 158, 11, 0.16);  
      color: #fcd34d;  
    }  
  
    .pill.done {  
      background: rgba(34, 197, 94, 0.16);  
      color: #86efac;  
    }  
  
    .ticket-text {  
      color: var(--text);  
      margin-bottom: 8px;  
      white-space: pre-wrap;  
      word-break: break-word;  
    }  
  
    .reply-box {  
      margin-top: 10px;  
      padding: 10px 12px;  
      border-radius: 10px;  
      background: rgba(56, 189, 248, 0.08);  
      border-left: 3px solid var(--accent);  
      font-size: 0.9rem;  
    }  
  
    .admin-controls {  
      margin-top: 10px;  
      display: grid;  
      gap: 8px;  
    }  
  
    .admin-row {  
      display: flex;  
      flex-wrap: wrap;  
      gap: 8px;  
    }  
  
    .muted {  
      color: var(--muted);  
      font-size: 0.88rem;  
    }  
  
    .hidden {  
      display: none;  
    }  
  </style>  
</head>  
<body>  
  <div class="container">  
    <div class="header">  
      <div>  
        <h1>WINTER TRUST STUDIO</h1>  
        <p>Очередь заявок в поддержку (Roblox)</p>  
      </div>  
      <div class="badge" id="connBadge">Подключение к Firestore...</div>  
    </div>  
  
    <div class="card">  
      <h2>Написать в поддержку</h2>  
      <form id="ticketForm" class="form-grid">  
        <input id="nicknameInput" type="text" placeholder="Твой ник в Roblox" maxlength="40" required />  
        <textarea id="messageInput" placeholder="Опиши вопрос или проблему..." maxlength="600" required></textarea>  
        <button type="submit">Отправить в очередь</button>  
      </form>  
      <div id="formStatus" class="status-msg"></div>  
    </div>  
  
    <div class="card">  
      <h2>Очередь заявок</h2>  
      <div id="ticketList" class="ticket-list">  
        <p class="muted">Загрузка заявок...</p>  
      </div>  
    </div>  
  
    <div class="card">  
      <h2>Панель владельца</h2>  
      <div id="adminLoginBox" class="admin-row">  
        <input id="pinInput" type="password" placeholder="PIN-код владельца" style="max-width: 220px;" />  
        <button id="loginBtn" type="button">Войти</button>  
      </div>  
      <div id="adminActiveBox" class="hidden">  
        <p class="muted" style="margin-bottom: 10px;">Режим владельца активен — можно отвечать на заявки, менять статус и удалять их.</p>  
        <button id="logoutBtn" type="button" class="secondary">Выйти из панели владельца</button>  
      </div>  
      <div id="adminStatus" class="status-msg"></div>  
    </div>  
  </div>  
  
  <script type="module">  
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";  
    import {  
      getFirestore,  
      collection,  
      addDoc,  
      onSnapshot,  
      query,  
      orderBy,  
      updateDoc,  
      deleteDoc,  
      doc,  
      serverTimestamp  
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";  
  
    const firebaseConfig = {  
      apiKey: "AIzaSyACvWSe_nuR8zROAQZmwBqH2TbLY",  
      authDomain: "winter-trust-studio.firebaseapp.com",  
      projectId: "winter-trust-studio",  
      storageBucket: "winter-trust-studio.firebasestorage.app",  
      messagingSenderId: "856106828417",  
      appId: "1:856106828417:web:ee9e686950e158f7",  
      measurementId: "G-JMJLN85130"  
    };  
  
    const ADMIN_PIN = "2026";  
    const COLLECTION_NAME = "support_tickets";  
  
    const app = initializeApp(firebaseConfig);  
    const db = getFirestore(app);  
  
    const connBadge = document.getElementById("connBadge");  
    const ticketForm = document.getElementById("ticketForm");  
    const nicknameInput = document.getElementById("nicknameInput");  
    const messageInput = document.getElementById("messageInput");  
    const formStatus = document.getElementById("formStatus");  
    const ticketList = document.getElementById("ticketList");  
    const pinInput = document.getElementById("pinInput");  
    const loginBtn = document.getElementById("loginBtn");  
    const logoutBtn = document.getElementById("logoutBtn");  
    const adminLoginBox = document.getElementById("adminLoginBox");  
    const adminActiveBox = document.getElementById("adminActiveBox");  
    const adminStatus = document.getElementById("adminStatus");  
  
    let isAdmin = false;  
    let latestTickets = [];  
  
    function escapeHtml(str) {  
      return String(str || "")  
        .replace(/&/g, "&amp;")  
        .replace(/</g, "&lt;")  
        .replace(/>/g, "&gt;")  
        .replace(/"/g, "&quot;")  
        .replace(/'/g, "&#39;");  
    }  
  
    function setAdminState(active) {  
      isAdmin = active;  
      adminLoginBox.classList.toggle("hidden", active);  
      adminActiveBox.classList.toggle("hidden", !active);  
      renderTickets(latestTickets);  
    }  
  
    loginBtn.addEventListener("click", () => {  
      if (pinInput.value.trim() === ADMIN_PIN) {  
        pinInput.value = "";  
        adminStatus.textContent = "Вход выполнен.";  
        setAdminState(true);  
      } else {  
        adminStatus.textContent = "Неверный PIN-код.";  
      }  
    });  
  
    logoutBtn.addEventListener("click", () => {  
      adminStatus.textContent = "Вы вышли из панели владельца.";  
      setAdminState(false);  
    });  
  
    ticketForm.addEventListener("submit", async (e) => {  
      e.preventDefault();  
      const nickname = nicknameInput.value.trim();  
      const message = messageInput.value.trim();  
      if (!nickname || !message) return;  
  
      formStatus.textContent = "Отправка...";  
      try {  
        await addDoc(collection(db, COLLECTION_NAME), {  
          nickname,  
          message,  
          reply: "",  
          status: "open",  
          createdAt: serverTimestamp()  
        });  
        nicknameInput.value = "";  
        messageInput.value = "";  
        formStatus.textContent = "Заявка добавлена в очередь!";  
      } catch (err) {  
        formStatus.textContent = "Ошибка отправки: " + err.message;  
      }  
    });  
  
    function renderTickets(tickets) {  
      if (!tickets.length) {  
        ticketList.innerHTML = '<p class="muted">Заявок пока нет.</p>';  
        return;  
      }  
  
      ticketList.innerHTML = tickets.map((t) => {  
        const isDone = t.status === "done";  
        const pillClass = isDone ? "done" : "open";  
        const pillText = isDone ? "Решено" : "В очереди";  
  
        const replyHtml = t.reply  
          ? `<div class="reply-box"><strong>Ответ поддержки:</strong> ${escapeHtml(t.reply)}</div>`  
          : "";  
  
        const adminHtml = isAdmin  
          ? `  
            <div class="admin-controls">  
              <input type="text" data-reply-input="${t.id}" value="${escapeHtml(t.reply || "")}" placeholder="Написать ответ..." />  
              <div class="admin-row">  
                <button type="button" class="secondary" data-save-reply="${t.id}">Сохранить ответ</button>  
                <button type="button" class="secondary" data-toggle-status="${t.id}" data-next-status="${isDone ? "open" : "done"}">  
                  ${isDone ? "Вернуть в очередь" : "Отметить решённым"}  
                </button>  
                <button type="button" class="danger" data-delete-ticket="${t.id}">Удалить</button>  
              </div>  
            </div>  
          `  
          : "";  
  
        return `  
          <div class="ticket">  
            <div class="ticket-top">  
              <span class="nick">${escapeHtml(t.nickname)}</span>  
              <span class="pill ${pillClass}">${pillText}</span>  
            </div>  
            <div class="ticket-text">${escapeHtml(t.message)}</div>  
            ${replyHtml}  
            ${adminHtml}  
          </div>  
        `;  
      }).join("");  
    }  
  
    ticketList.addEventListener("click", async (e) => {  
      if (!isAdmin) return;  
      const target = e.target;  
  
      const saveId = target.getAttribute("data-save-reply");  
      if (saveId) {  
        const input = ticketList.querySelector(`[data-reply-input="${saveId}"]`);  
        const replyText = input ? input.value.trim() : "";  
        await updateDoc(doc(db, COLLECTION_NAME, saveId), { reply: replyText });  
        return;  
      }  
  
      const statusId = target.getAttribute("data-toggle-status");  
      if (statusId) {  
        const nextStatus = target.getAttribute("data-next-status") || "done";  
        await updateDoc(doc(db, COLLECTION_NAME, statusId), { status: nextStatus });  
        return;  
      }  
  
      const deleteId = target.getAttribute("data-delete-ticket");  
      if (deleteId) {  
        await deleteDoc(doc(db, COLLECTION_NAME, deleteId));  
      }  
    });  
  
    const q = query(collection(db, COLLECTION_NAME), orderBy("createdAt", "desc"));  
    onSnapshot(  
      q,  
      (snapshot) => {  
        connBadge.textContent = "Firestore подключён";  
        latestTickets = snapshot.docs.map((d) => ({ id: d.id, ...d.data() }));  
        renderTickets(latestTickets);  
      },  
      (err) => {  
        connBadge.textContent = "Ошибка базы";  
        ticketList.innerHTML = `<p class="muted">Не удалось загрузить очередь: ${escapeHtml(err.message)}</p>`;  
      }  
    );  
  </script>  
</body>  
</html>  
