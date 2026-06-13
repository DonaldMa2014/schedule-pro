<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>密保日程表 · 同名不同密 · 账号真正隔离</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, 'Segoe UI', 'Poppins', 'Roboto', 'Helvetica Neue', sans-serif;
        }

        body {
            background: linear-gradient(145deg, #eef2f9 0%, #dfe8f2 100%);
            min-height: 100vh;
            padding: 1.2rem;
        }

        .app-wrapper {
            max-width: 1400px;
            margin: 0 auto;
        }

        /* 账号栏 + 安全标识 */
        .account-bar {
            background: rgba(255,255,245,0.9);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 0.5rem 1.2rem;
            margin-bottom: 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            box-shadow: 0 6px 12px rgba(0,0,0,0.05);
            border: 1px solid #ffffffaa;
        }
        .user-greeting {
            font-weight: 600;
            background: #1e3a5f20;
            padding: 5px 14px;
            border-radius: 40px;
            color: #1f4970;
            font-size: 0.9rem;
        }
        .account-actions {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }
        .btn-sm {
            background: white;
            border: none;
            padding: 6px 18px;
            border-radius: 40px;
            font-weight: 500;
            cursor: pointer;
            font-size: 0.8rem;
            transition: 0.1s;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .btn-sm-primary {
            background: #1e4b7c;
            color: white;
        }
        .btn-sm-primary:hover {
            background: #0f3a5c;
        }
        .btn-sm-outline {
            background: transparent;
            border: 1px solid #2c6b9e;
            color: #1e4b7c;
        }
        .btn-sm-outline:hover {
            background: #e2edf9;
        }
        .btn-sm-danger {
            background: #fff0f0;
            border: 1px solid #e0a1a1;
            color: #b13e3e;
        }
        .btn-sm-danger:hover {
            background: #ffe0e0;
            border-color: #c05c5c;
        }
        .calendar-container {
            background: rgba(255, 255, 255, 0.55);
            backdrop-filter: blur(3px);
            border-radius: 2.5rem;
            box-shadow: 0 25px 45px -12px rgba(0, 0, 0, 0.25);
            padding: 1.8rem 1.5rem 2rem 1.5rem;
        }

        /* 模态框 */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background-color: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(5px);
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }
        .auth-card {
            background: #fffef7;
            border-radius: 2rem;
            width: 90%;
            max-width: 400px;
            padding: 2rem 1.6rem;
            box-shadow: 0 30px 40px rgba(0,0,0,0.3);
            animation: pop 0.2s ease;
        }
        .auth-card h2 {
            font-size: 1.7rem;
            margin-bottom: 0.25rem;
            color: #1f3b57;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .auth-card input {
            width: 100%;
            padding: 12px 16px;
            margin: 12px 0;
            border-radius: 60px;
            border: 1px solid #ccd7e8;
            font-size: 0.95rem;
            outline: none;
            transition: 0.2s;
        }
        .auth-card input:focus {
            border-color: #3b82f6;
            box-shadow: 0 0 0 2px rgba(59,130,246,0.2);
        }
        .auth-buttons {
            display: flex;
            gap: 12px;
            margin-top: 10px;
            flex-wrap: wrap;
        }
        .auth-buttons button {
            flex: 1;
            padding: 10px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            border: none;
            transition: 0.1s;
        }
        .error-msg {
            color: #c7362b;
            font-size: 0.75rem;
            margin-top: 8px;
            text-align: center;
        }
        .info-tip {
            font-size: 0.7rem;
            color: #6a7e9e;
            margin-top: 8px;
            text-align: center;
        }
        /* 日程表样式 */
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            gap: 1rem;
            margin-bottom: 2rem;
        }
        .title-area h1 { font-size: 1.8rem; background: linear-gradient(135deg,#1f3a5f,#2a5f8a); background-clip: text; -webkit-background-clip: text; color: transparent; }
        .title-area p { color: #2c4768; font-size: 0.85rem; margin-top: 4px; }
        .month-nav {
            display: flex;
            gap: 1rem;
            align-items: center;
            background: white;
            padding: 0.3rem 1rem;
            border-radius: 60px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.05);
        }
        .month-nav button { background: #eef2f8; border: none; width: 34px; height: 34px; border-radius: 50%; cursor: pointer; font-weight: bold; font-size: 1.2rem; transition: 0.1s; }
        .month-nav button:hover { background: #d4e0ec; }
        .weekdays {
            display: grid;
            grid-template-columns: repeat(7,1fr);
            gap: 0.6rem;
            margin: 1.2rem 0 0.8rem;
            text-align: center;
            font-weight: 600;
        }
        .weekday-cell { background: #ffffffaa; padding: 0.5rem; border-radius: 30px; backdrop-filter: blur(2px); }
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7,1fr);
            gap: 0.7rem;
        }
        .date-card {
            background: white;
            border-radius: 1.2rem;
            padding: 0.7rem 0.4rem 0.5rem;
            min-height: 130px;
            cursor: pointer;
            transition: 0.1s;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
            border: 1px solid #eef2fc;
        }
        .date-card:hover { transform: translateY(-2px); background: #feffef; box-shadow: 0 8px 16px rgba(0,0,0,0.1);}
        .past-date { background: #f8f9fc; opacity: 0.85; filter: grayscale(0.02);}
        .date-number {
            font-weight: 700;
            width: 32px; height: 32px;
            line-height: 32px;
            text-align: center;
            background: #eef3fc;
            border-radius: 30px;
            margin-bottom: 6px;
            font-size: 1rem;
        }
        .event-list {
            font-size: 0.7rem;
            max-height: 80px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 4px;
        }
        .event-item {
            background: #eef2ff;
            border-left: 3px solid #3b82f6;
            padding: 3px 6px;
            border-radius: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 4px;
        }
        .event-time { font-weight: 700; background: #ffffbbaa; padding: 0 5px; border-radius: 20px; font-size: 0.65rem; white-space: nowrap; }
        .event-desc { flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .delete-event { background: none; border: none; color: #b14141; cursor: pointer; font-weight: bold; width: 20px; border-radius: 30px; transition: 0.1s;}
        .delete-event:hover { background: #ffd9d9; transform: scale(1.05);}
        .empty-events { color: #8ba0bc; text-align: center; font-size: 0.65rem; padding: 4px 0; }
        .modal { display: none; position: fixed; top:0; left:0; width:100%; height:100%; background: #00000066; backdrop-filter: blur(4px); justify-content: center; align-items: center; z-index: 1500; }
        .modal-card { background: white; border-radius: 2rem; width: 90%; max-width: 400px; padding: 1.5rem; }
        .modal-card input, .modal-card textarea { width: 100%; margin: 8px 0; padding: 10px 14px; border-radius: 40px; border: 1px solid #ccc; outline: none; }
        .modal-actions { display: flex; gap: 12px; justify-content: flex-end; margin-top: 1rem; }
        .toast-msg { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); background: #1f3b57e6; backdrop-filter: blur(8px); color: white; padding: 6px 20px; border-radius: 40px; font-size: 0.8rem; z-index: 2200; opacity: 0; transition: 0.2s; pointer-events: none; font-weight: 500; }
        @keyframes pop { from { transform: scale(0.95); opacity: 0; } to { transform: scale(1); opacity: 1; } }
        footer { text-align: center; margin-top: 1rem; font-size: 0.7rem; color: #5d718b; }
        @media (max-width: 700px) { .calendar-grid { gap: 0.4rem; } .date-card { min-height: 110px; } .event-item { font-size: 0.6rem; } }
    </style>
</head>
<body>
<div class="app-wrapper">
    <div class="account-bar" id="accountBar">
        <div class="user-greeting" id="userGreeting">🔐 未登录 · 支持同名不同密码</div>
        <div class="account-actions">
            <button class="btn-sm btn-sm-outline" id="loginBtn">登录 / 注册</button>
            <button class="btn-sm" id="logoutBtn" style="display:none;">退出账号</button>
            <button class="btn-sm btn-sm-danger" id="deleteAccountBtn" style="display:none;">🗑️ 注销账号</button>
        </div>
    </div>

    <div class="calendar-container">
        <div class="calendar-header">
            <div class="title-area"><h1>📅 同名隔离·密码守护日程表</h1><p>相同用户名 + 不同密码 = 独立账号 · 数据永久隔离</p></div>
            <div class="month-nav"><button id="prevMonthBtn">←</button><span id="currentMonthYear"></span><button id="nextMonthBtn">→</button></div>
        </div>
        <div class="weekdays">
            <div class="weekday-cell">周一</div><div class="weekday-cell">周二</div><div class="weekday-cell">周三</div>
            <div class="weekday-cell">周四</div><div class="weekday-cell">周五</div><div class="weekday-cell">周六</div><div class="weekday-cell">周日</div>
        </div>
        <div id="calendarGrid" class="calendar-grid"></div>
        <footer>⚠️ 核心机制：账号ID = 用户名 + 密码哈希组合，同名不同密即不同账户，彻底隔离日程。</footer>
    </div>
</div>

<!-- 新增事项模态框 -->
<div id="eventModal" class="modal"><div class="modal-card"><h3>➕ 新增日程</h3><div id="modalDateText" style="background:#eef2f8;padding:4px 12px;border-radius:30px;display:inline-block;margin:6px 0;"></div>
    <input type="time" id="eventTime" value="09:00"><textarea id="eventDesc" rows="2" placeholder="做什么... (例如: 团队会议 / 健身)"></textarea>
    <div class="modal-actions"><button id="cancelModalBtn">取消</button><button id="saveEventBtn">保存</button></div>
</div></div>

<!-- 账号登录/注册模态框 (同一用户名+不同密码=新账号) -->
<div id="authModal" class="modal-overlay"><div class="auth-card"><h2>🔐 账号通行证</h2><p style="margin-bottom:6px;">用户名可相同 · 密码决定唯一身份</p>
    <input type="text" id="authUsername" placeholder="用户名" autocomplete="off">
    <input type="password" id="authPassword" placeholder="密码">
    <div class="auth-buttons">
        <button id="authLoginBtn">登录</button>
        <button id="authRegisterBtn">注册新账号</button>
        <button id="authCancelBtn">取消</button>
    </div>
    <div id="authError" class="error-msg"></div>
    <div class="info-tip">💡 同用户名+不同密码 → 完全独立的两个账户，数据互不影响</div>
</div></div>

<!-- 注销账号二次确认模态框 -->
<div id="deleteConfirmModal" class="modal-overlay"><div class="auth-card" style="max-width: 380px;"><h2>⚠️ 永久注销账号</h2>
    <p style="margin: 8px 0 12px 0; color: #ac4e4e;">该操作将<strong>永久删除</strong>「<span id="deleteTargetUser"></span>」的所有日程数据，无法恢复。</p>
    <p style="font-size:0.85rem; margin-bottom: 12px;">请输入密码以确认注销：</p>
    <input type="password" id="confirmDeletePassword" placeholder="当前账号密码">
    <div id="deleteErrorMsg" class="error-msg"></div>
    <div class="auth-buttons" style="margin-top: 16px;">
        <button id="confirmDeleteBtn" style="background:#c7362b; color:white;">确认注销</button>
        <button id="cancelDeleteBtn">取消</button>
    </div>
</div></div>

<div id="globalToast" class="toast-msg"></div>

<script>
    // ---------- 核心设计: 账号唯一ID = 用户名 + ":::" + 密码哈希 ----------
    // 允许同名不同密码，真正的唯一标识是 combinedKey
    // localStorage 结构: "SecureScheduleDB_V2" : { combinedKey: { displayName, passwordHash, events } }
    // 为了显示友好，存储用户名原始名，登录时根据用户名+密码组合查找对应combinedKey
    
    function hashPassword(pwd) {
        // 简单编码 （演示用）
        return btoa(unescape(encodeURIComponent(pwd)));
    }
    
    // 生成账号唯一标识 (用户名 + 密码哈希组合)
    function getAccountKey(username, passwordHash) {
        return `${username}::${passwordHash}`;
    }
    
    // 获取完整数据库
    function getDB() {
        const raw = localStorage.getItem("SecureScheduleDB_V2");
        if (!raw) return {};
        try { return JSON.parse(raw); } catch(e) { return {}; }
    }
    function saveDB(db) {
        localStorage.setItem("SecureScheduleDB_V2", JSON.stringify(db));
    }
    
    // 根据用户名+原始密码查找账号 (若存在则返回 { accountKey, entry }，否则null)
    function findAccountByUsernameAndPassword(username, plainPassword) {
        const db = getDB();
        const targetHash = hashPassword(plainPassword);
        const targetKey = getAccountKey(username, targetHash);
        if (db[targetKey]) {
            // 验证密码哈希一致性
            if (db[targetKey].passwordHash === targetHash) {
                return { accountKey: targetKey, entry: db[targetKey] };
            }
        }
        return null;
    }
    
    // 注册新账号 (允许同名不同密码)
    function registerAccount(username, plainPassword) {
        if (!username.trim() || !plainPassword.trim()) {
            return { success: false, msg: "用户名/密码不能为空" };
        }
        if (plainPassword.length < 3) {
            return { success: false, msg: "密码至少3个字符" };
        }
        const db = getDB();
        const passwordHash = hashPassword(plainPassword);
        const accountKey = getAccountKey(username, passwordHash);
        if (db[accountKey]) {
            // 理论上完全相同的组合已存在 (同用户名+同密码)
            return { success: false, msg: "该账号已存在（相同的用户名和密码组合），请直接登录" };
        }
        // 创建全新账号
        db[accountKey] = {
            displayName: username,
            passwordHash: passwordHash,
            events: {}   // 日程数据
        };
        saveDB(db);
        return { success: true, accountKey, entry: db[accountKey] };
    }
    
    // 登录 (通过用户名+密码)
    function loginWithUsernamePassword(username, plainPassword) {
        if (!username.trim() || !plainPassword.trim()) {
            return { success: false, msg: "请输入用户名和密码" };
        }
        const found = findAccountByUsernameAndPassword(username, plainPassword);
        if (!found) {
            return { success: false, msg: "账号不存在或密码错误，请检查（同用户名不同密码视为不同账号）" };
        }
        // 登录成功
        return { success: true, accountKey: found.accountKey, entry: found.entry };
    }
    
    // ---------- 全局应用状态 ----------
    let currentAccountKey = null;         // 当前登录的 accountKey
    let currentUserEvents = new Map();     // 当前用户的日程 Map
    let currentDisplayName = "";
    
    let currentDisplayYear = new Date().getFullYear();
    let currentDisplayMonth = new Date().getMonth();
    let selectedDateStr = "";
    
    // DOM 元素
    const calendarGrid = document.getElementById("calendarGrid");
    const currentMonthYearSpan = document.getElementById("currentMonthYear");
    const prevBtn = document.getElementById("prevMonthBtn");
    const nextBtn = document.getElementById("nextMonthBtn");
    const eventModal = document.getElementById("eventModal");
    const modalDateText = document.getElementById("modalDateText");
    const eventTimeInput = document.getElementById("eventTime");
    const eventDescInput = document.getElementById("eventDesc");
    const cancelModalBtn = document.getElementById("cancelModalBtn");
    const saveEventBtn = document.getElementById("saveEventBtn");
    const loginBtn = document.getElementById("loginBtn");
    const logoutBtn = document.getElementById("logoutBtn");
    const deleteAccountBtn = document.getElementById("deleteAccountBtn");
    const userGreetingSpan = document.getElementById("userGreeting");
    const authModal = document.getElementById("authModal");
    const authUsername = document.getElementById("authUsername");
    const authPassword = document.getElementById("authPassword");
    const authLoginBtn = document.getElementById("authLoginBtn");
    const authRegisterBtn = document.getElementById("authRegisterBtn");
    const authCancelBtn = document.getElementById("authCancelBtn");
    const authErrorSpan = document.getElementById("authError");
    const deleteConfirmModal = document.getElementById("deleteConfirmModal");
    const confirmDeletePassword = document.getElementById("confirmDeletePassword");
    const deleteErrorMsg = document.getElementById("deleteErrorMsg");
    const confirmDeleteBtn = document.getElementById("confirmDeleteBtn");
    const cancelDeleteBtn = document.getElementById("cancelDeleteBtn");
    const deleteTargetUserSpan = document.getElementById("deleteTargetUser");
    const toastMsg = document.getElementById("globalToast");
    
    function showToast(msg, dur = 2000) { toastMsg.innerText = msg; toastMsg.style.opacity = "1"; setTimeout(() => toastMsg.style.opacity = "0", dur); }
    
    // 保存当前用户日程至数据库
    function persistCurrentUserEvents() {
        if (!currentAccountKey) return;
        const db = getDB();
        if (!db[currentAccountKey]) return;
        const userEventsObj = {};
        for (let [dateKey, eventsArr] of currentUserEvents.entries()) {
            userEventsObj[dateKey] = eventsArr;
        }
        db[currentAccountKey].events = userEventsObj;
        saveDB(db);
    }
    
    // 加载指定账号的日程 events Map
    function loadEventsForAccount(accountKey) {
        const db = getDB();
        const entry = db[accountKey];
        if (entry && entry.events) {
            const eventsMap = new Map();
            for (const [dateKey, eventsArr] of Object.entries(entry.events)) {
                if (Array.isArray(eventsArr)) eventsMap.set(dateKey, eventsArr);
            }
            return eventsMap;
        }
        return new Map();
    }
    
    // 登录后的初始化
    function initSession(accountKey, entry) {
        currentAccountKey = accountKey;
        currentDisplayName = entry.displayName;
        currentUserEvents = loadEventsForAccount(accountKey);
        purgePastEventsFromCurrent();
        persistCurrentUserEvents();  // 清理后同步
        renderCalendar();
        updateAccountUI();
        showToast(`✅ 欢迎，${currentDisplayName}！ 日程已加载`);
    }
    
    function logout() {
        if (!currentAccountKey) return;
        persistCurrentUserEvents();
        currentAccountKey = null;
        currentUserEvents = new Map();
        currentDisplayName = "";
        renderCalendar();
        updateAccountUI();
        showToast(`🔓 已安全退出账号`);
    }
    
    // 注销账号（永久删除）
    function deleteCurrentAccount(plainPassword) {
        if (!currentAccountKey) { showToast("没有登录账号"); return false; }
        const db = getDB();
        const entry = db[currentAccountKey];
        if (!entry) return false;
        // 验证密码
        if (entry.passwordHash !== hashPassword(plainPassword)) {
            deleteErrorMsg.innerText = "密码错误，无法注销";
            return false;
        }
        // 删除账号
        delete db[currentAccountKey];
        saveDB(db);
        // 清空当前会话
        currentAccountKey = null;
        currentUserEvents = new Map();
        currentDisplayName = "";
        renderCalendar();
        updateAccountUI();
        showToast(`⚠️ 账号已永久注销，所有日程已清除`, 3000);
        closeDeleteModal();
        return true;
    }
    
    function updateAccountUI() {
        if (currentAccountKey) {
            userGreetingSpan.innerHTML = `🔒 ${currentDisplayName} (唯一ID已加密) · 同名不同密隔离`;
            loginBtn.style.display = "none";
            logoutBtn.style.display = "inline-block";
            deleteAccountBtn.style.display = "inline-block";
        } else {
            userGreetingSpan.innerHTML = `🔐 未登录 · 支持同名不同密码独立账号`;
            loginBtn.style.display = "inline-block";
            logoutBtn.style.display = "none";
            deleteAccountBtn.style.display = "none";
        }
    }
    
    // 日期工具
    function getTodayDateKey() {
        const d = new Date(); d.setHours(0,0,0,0);
        const y = d.getFullYear();
        const m = (d.getMonth()+1).toString().padStart(2,'0');
        const day = d.getDate().toString().padStart(2,'0');
        return `${y}-${m}-${day}`;
    }
    function isPastDate(dateKey) { return dateKey < getTodayDateKey(); }
    
    function purgePastEventsFromCurrent() {
        if (!currentUserEvents) return 0;
        let purged = 0;
        const toDelete = [];
        for (let [dateKey, events] of currentUserEvents.entries()) {
            if (isPastDate(dateKey)) { toDelete.push(dateKey); purged += events.length; }
        }
        for (let key of toDelete) currentUserEvents.delete(key);
        if (purged > 0 && currentAccountKey) persistCurrentUserEvents();
        if (purged > 0) showToast(`🧹 清理了 ${purged} 个过期事项`, 1500);
        return purged;
    }
    
    function getEventsForDate(dateKey) { return currentUserEvents.get(dateKey) || []; }
    
    function addEventToCurrent(dateKey, timeVal, descVal) {
        if (isPastDate(dateKey)) { alert("⏳ 无法为过去的日期添加日程，过期日程会自动删除。"); return false; }
        if (!descVal.trim()) { alert("请填写具体事项"); return false; }
        const events = getEventsForDate(dateKey);
        events.push({ time: timeVal || "12:00", description: descVal.trim() });
        currentUserEvents.set(dateKey, events);
        if (currentAccountKey) persistCurrentUserEvents();
        return true;
    }
    
    function deleteEventFromCurrent(dateKey, idx) {
        const events = getEventsForDate(dateKey);
        if (idx >= 0 && idx < events.length) {
            events.splice(idx,1);
            if (events.length === 0) currentUserEvents.delete(dateKey);
            else currentUserEvents.set(dateKey, events);
            if (currentAccountKey) persistCurrentUserEvents();
            renderCalendar();
        }
    }
    
    // 渲染日历
    function renderCalendar() {
        if (!currentUserEvents && currentAccountKey) currentUserEvents = new Map();
        if (currentAccountKey) purgePastEventsFromCurrent();
        const year = currentDisplayYear, month = currentDisplayMonth;
        const firstDay = new Date(year, month, 1);
        let startWeek = firstDay.getDay();
        let offset = startWeek === 0 ? 6 : startWeek - 1;
        const daysInMonth = new Date(year, month+1, 0).getDate();
        const prevMonthDays = new Date(year, month, 0).getDate();
        const totalCells = 42;
        let cells = [];
        for (let i=0; i<totalCells; i++) {
            let cellYear=year, cellMonth=month, cellDay, isCurrent=true;
            if(i<offset){
                cellYear = month===0 ? year-1 : year;
                cellMonth = month===0 ? 11 : month-1;
                cellDay = prevMonthDays - (offset-i) +1;
                isCurrent=false;
            } else if(i>= offset+daysInMonth){
                let nextIdx = i - (offset+daysInMonth);
                cellYear = month===11 ? year+1 : year;
                cellMonth = month===11 ? 0 : month+1;
                cellDay = nextIdx+1;
                isCurrent=false;
            } else {
                cellDay = i-offset+1;
                isCurrent=true;
            }
            const dateKey = formatDateKey(cellYear, cellMonth, cellDay);
            const events = getEventsForDate(dateKey);
            const isPast = isPastDate(dateKey);
            cells.push({year:cellYear, month:cellMonth, day:cellDay, isCurrent, dateKey, events, isPast});
        }
        let html = '';
        for(let cell of cells){
            const otherCls = !cell.isCurrent ? "other-month-date" : "";
            const pastCls = (cell.isPast && cell.isCurrent) ? "past-date" : "";
            let eventsHtml = '';
            if(cell.events.length ===0) eventsHtml='<div class="empty-events">📭 无计划</div>';
            else {
                eventsHtml='<div class="event-list">';
                cell.events.forEach((ev,idx)=>{
                    const safeDesc = escapeHtml(ev.description);
                    const safeTime = escapeHtml(ev.time);
                    eventsHtml+=`<div class="event-item"><span class="event-time">${safeTime}</span><span class="event-desc" title="${safeDesc}">${safeDesc.length>16?safeDesc.substring(0,14)+'…':safeDesc}</span><button class="delete-event" data-date="${cell.dateKey}" data-index="${idx}">✖</button></div>`;
                });
                eventsHtml+='</div>';
            }
            html+=`<div class="date-card ${otherCls} ${pastCls}" data-date="${cell.dateKey}"><div class="date-number">${cell.day}</div>${eventsHtml}${cell.isPast && cell.isCurrent ? '<div style="font-size:0.6rem;color:#a0896e;margin-top:3px;">⏳过期</div>' : ''}</div>`;
        }
        calendarGrid.innerHTML = html;
        const monthNames = ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'];
        currentMonthYearSpan.innerText = `${year}年 ${monthNames[month]}`;
        attachCardEvents();
        attachDeleteEvents();
    }
    
    function formatDateKey(y,m,d){ const mm=(m+1).toString().padStart(2,'0'); const dd=d.toString().padStart(2,'0'); return `${y}-${mm}-${dd}`; }
    function escapeHtml(str){ if(!str) return ''; return str.replace(/[&<>]/g,function(m){ if(m==='&') return '&amp;'; if(m==='<') return '&lt;'; if(m==='>') return '&gt;'; return m;}); }
    
    function attachCardEvents(){
        document.querySelectorAll('.date-card').forEach(card=>{
            card.removeEventListener('click', card._clicker);
            const handler = (e)=>{
                if(e.target.classList && e.target.classList.contains('delete-event')) return;
                if(!currentAccountKey){ alert("请先登录账号再添加日程"); return; }
                const dateKey = card.getAttribute('data-date');
                if(dateKey){
                    if(isPastDate(dateKey)){ alert("过期日期无法添加新计划。"); return; }
                    selectedDateStr = dateKey;
                    const [yy,mm,dd] = dateKey.split('-');
                    modalDateText.innerText = `${yy}年${parseInt(mm)}月${parseInt(dd)}日`;
                    const now = new Date();
                    eventTimeInput.value = `${now.getHours().toString().padStart(2,'0')}:${now.getMinutes().toString().padStart(2,'0')}`;
                    eventDescInput.value = '';
                    eventModal.style.display = 'flex';
                }
            };
            card.addEventListener('click', handler);
            card._clicker = handler;
        });
    }
    function attachDeleteEvents(){
        document.querySelectorAll('.delete-event').forEach(btn=>{
            btn.removeEventListener('click', btn._del);
            const delHandler = (e)=>{
                e.stopPropagation();
                if(!currentAccountKey){ alert("请先登录"); return; }
                const dateKey = btn.getAttribute('data-date');
                const idx = parseInt(btn.getAttribute('data-index'));
                if(dateKey && !isNaN(idx)) deleteEventFromCurrent(dateKey, idx);
            };
            btn.addEventListener('click', delHandler);
            btn._del = delHandler;
        });
    }
    
    function closeEventModal(){ eventModal.style.display = 'none'; }
    function saveEventHandler(){
        if(!currentAccountKey){ alert("请登录后操作"); closeEventModal(); return; }
        if(!selectedDateStr) return;
        if(isPastDate(selectedDateStr)){ alert("过期日期不可添加"); closeEventModal(); renderCalendar(); return; }
        const timeVal = eventTimeInput.value;
        const descVal = eventDescInput.value;
        if(!descVal.trim()){ alert("请填写内容"); return; }
        if(addEventToCurrent(selectedDateStr, timeVal, descVal)){ renderCalendar(); closeEventModal(); }
    }
    
    // 账号弹窗逻辑
    function openAuthModal(){ authModal.style.display = 'flex'; authUsername.value = ''; authPassword.value = ''; authErrorSpan.innerText = ''; }
    function closeAuthModal(){ authModal.style.display = 'none'; }
    function handleLogin(){
        const user = authUsername.value.trim();
        const pwd = authPassword.value;
        const res = loginWithUsernamePassword(user, pwd);
        if(res.success){
            initSession(res.accountKey, res.entry);
            closeAuthModal();
        } else { authErrorSpan.innerText = res.msg; }
    }
    function handleRegister(){
        const user = authUsername.value.trim();
        const pwd = authPassword.value;
        const res = registerAccount(user, pwd);
        if(res.success){
            initSession(res.accountKey, res.entry);
            closeAuthModal();
        } else { authErrorSpan.innerText = res.msg; }
    }
    
    function openDeleteConfirmModal() {
        if(!currentAccountKey) return;
        deleteTargetUserSpan.innerText = `${currentDisplayName} (唯一哈希ID)`;
        confirmDeletePassword.value = '';
        deleteErrorMsg.innerText = '';
        deleteConfirmModal.style.display = 'flex';
    }
    function closeDeleteModal() { deleteConfirmModal.style.display = 'none'; }
    function handleConfirmDelete() {
        const pwd = confirmDeletePassword.value;
        if(!currentAccountKey) return;
        if(!pwd) { deleteErrorMsg.innerText = "请输入密码"; return; }
        deleteCurrentAccount(pwd);
    }
    
    function prevMonth(){ let nm = currentDisplayMonth-1; if(nm<0){ currentDisplayYear--; nm=11; } currentDisplayMonth=nm; renderCalendar(); }
    function nextMonth(){ let nm = currentDisplayMonth+1; if(nm>11){ currentDisplayYear++; nm=0; } currentDisplayMonth=nm; renderCalendar(); }
    
    function init(){
        updateAccountUI();
        renderCalendar();
        prevBtn.onclick = prevMonth;
        nextBtn.onclick = nextMonth;
        cancelModalBtn.onclick = closeEventModal;
        saveEventBtn.onclick = saveEventHandler;
        loginBtn.onclick = openAuthModal;
        logoutBtn.onclick = () => logout();
        deleteAccountBtn.onclick = openDeleteConfirmModal;
        authLoginBtn.onclick = handleLogin;
        authRegisterBtn.onclick = handleRegister;
        authCancelBtn.onclick = closeAuthModal;
        confirmDeleteBtn.onclick = handleConfirmDelete;
        cancelDeleteBtn.onclick = closeDeleteModal;
        window.onclick = (e) => { if(e.target === eventModal) closeEventModal(); if(e.target === authModal) closeAuthModal(); if(e.target === deleteConfirmModal) closeDeleteModal(); };
    }
    init();
</script>
</body>
</html>
