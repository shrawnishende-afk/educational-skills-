# educational-skills-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>StudySprint — Smart Study Planner</title>
  <style>
    :root {
      --bg: #f4f6fb;
      --card: #ffffff;
      --primary: #4f46e5;
      --primary-hover: #4338ca;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --danger: #ef4444;
      --warn-bg: #fef3c7;
      --warn-text: #92400e;
      --ok-bg: #dcfce7;
      --ok-text: #166534;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 16px; }
    .container { max-width: 900px; margin: 0 auto; display: grid; gap: 16px; }

    header {
      background: var(--primary);
      color: #fff;
      padding: 20px;
      border-radius: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    header h1 { margin: 0; font-size: 1.5rem; }
    header p { margin: 4px 0 0; opacity: 0.9; font-size: 0.9rem; }

    .goal-box { display: flex; align-items: center; gap: 8px; background: rgba(255,255,255,0.15); padding: 8px 12px; border-radius: 10px; }
    .goal-box input { width: 65px; padding: 6px; border: none; border-radius: 6px; font-weight: bold; }

    .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 16px; }
    .card h2 { margin: 0 0 12px; font-size: 1.15rem; }

    .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; }
    .stat { background: #f8fafc; border: 1px solid var(--border); padding: 12px; border-radius: 10px; }
    .stat .label { font-size: 0.8rem; color: var(--muted); }
    .stat .value { font-size: 1.35rem; font-weight: 700; margin-top: 4px; }

    .progress-wrap { margin-top: 12px; }
    .progress-bar-bg { height: 12px; background: #e2e8f0; border-radius: 999px; overflow: hidden; margin-top: 6px; }
    .progress-bar-fill { height: 100%; background: var(--primary); width: 0%; transition: width 0.3s ease; }

    .alerts-list { display: grid; gap: 8px; }
    .alert { padding: 10px 12px; border-radius: 10px; font-size: 0.92rem; font-weight: 500; }
    .alert.warn { background: var(--warn-bg); color: var(--warn-text); border: 1px solid #fcd34d; }
    .alert.ok { background: var(--ok-bg); color: var(--ok-text); border: 1px solid #86efac; }

    form { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 10px; align-items: end; }
    label { display: grid; gap: 4px; font-size: 0.85rem; font-weight: 600; color: var(--muted); }
    input, select, button {
      padding: 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      font-size: 0.95rem;
    }
    button {
      background: var(--primary);
      color: white;
      border: none;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: var(--primary-hover); }
    button.secondary { background: #64748b; }
    button.danger { background: var(--danger); padding: 6px 10px; font-size: 0.8rem; }
    button.edit { background: #0ea5e9; padding: 6px 10px; font-size: 0.8rem; }

    .error { color: var(--danger); font-size: 0.85rem; margin-top: 8px; font-weight: 600; }

    .chart { display: grid; gap: 8px; margin-top: 8px; }
    .bar-row { display: grid; grid-template-columns: 110px 1fr 70px; align-items: center; gap: 10px; font-size: 0.9rem; }
    .bar-bg { background: #e2e8f0; height: 14px; border-radius: 999px; overflow: hidden; }
    .bar-fill { background: #6366f1; height: 100%; border-radius: 999px; }

    .filters { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; margin-bottom: 12px; }
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
    th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid var(--border); }
    th { color: var(--muted); font-size: 0.8rem; text-transform: uppercase; }
    .actions { display: flex; gap: 6px; }
    .empty { color: var(--muted); font-size: 0.9rem; text-align: center; padding: 16px; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>StudySprint</h1>
        <p>Smart Study Planner & Revision Tracker</p>
      </div>
      <div class="goal-box">
        <label for="weeklyGoal" style="color:white; margin:0;">Weekly Goal (hrs):</label>
        <input id="weeklyGoal" type="number" min="1" max="100" value="10" />
      </div>
    </header>

    <!-- Smart Alerts -->
    <section class="card">
      <h2>Smart Alerts</h2>
      <div id="alerts" class="alerts-list"></div>
    </section>

    <!-- Dashboard -->
    <section class="card">
      <h2>Dashboard (Last 7 Days)</h2>
      <div class="stats-grid">
        <div class="stat">
          <div class="label">Total Hours (Last 7 Days)</div>
          <div class="value" id="totalHours">0.0 hrs</div>
        </div>
        <div class="stat">
          <div class="label">Weekly Target Progress</div>
          <div class="value" id="progressPercent">0%</div>
        </div>
        <div class="stat">
          <div class="label">Weakest Subject</div>
          <div class="value" id="weakestSubject">—</div>
        </div>
      </div>
      <div class="progress-wrap">
        <div class="progress-bar-bg">
          <div class="progress-bar-fill" id="progressFill"></div>
        </div>
      </div>
      <h3 style="margin:16px 0 8px; font-size:0.95rem; color:var(--muted);">Study Time per Subject (Last 7 Days)</h3>
      <div id="chart" class="chart"></div>
    </section>

    <!-- Add / Edit Form -->
    <section class="card">
      <h2 id="formTitle">Add Study Session</h2>
      <form id="studyForm">
        <input type="hidden" id="editId" />
        <label>
          Subject
          <input id="subject" type="text" placeholder="e.g. Maths" required />
        </label>
        <label>
          Duration (minutes)
          <input id="minutes" type="number" min="1" placeholder="e.g. 45" required />
        </label>
        <label>
          Date
          <input id="date" type="date" required />
        </label>
        <label>
          Confidence (1-5)
          <select id="confidence" required>
            <option value="1">1 - Very Low</option>
            <option value="2">2 - Low</option>
            <option value="3" selected>3 - Medium</option>
            <option value="4">4 - Good</option>
            <option value="5">5 - Strong</option>
          </select>
        </label>
        <div style="display:flex; gap:8px;">
          <button type="submit" id="submitBtn">Save Entry</button>
          <button type="button" id="cancelEdit" class="secondary" style="display:none;">Cancel</button>
        </div>
      </form>
      <div id="formError" class="error"></div>
    </section>

    <!-- Saved History + Filter/Search -->
    <section class="card">
      <h2>Saved Study History</h2>
      <div class="filters">
        <input id="searchInput" type="text" placeholder="Search subject..." />
        <input id="filterFrom" type="date" title="From date" />
        <input id="filterTo" type="date" title="To date" />
        <button type="button" id="clearFilters" class="secondary">Clear Filters</button>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Date</th>
              <th>Subject</th>
              <th>Minutes</th>
              <th>Confidence</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody id="historyBody"></tbody>
        </table>
      </div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "studysprint_entries_v1";
    const GOAL_KEY = "studysprint_goal_v1";

    const todayStr = () => new Date().toISOString().split("T")[0];

    let entries = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
    let weeklyGoal = Number(localStorage.getItem(GOAL_KEY) || 10);

    // Pre-fill demo sample data if completely empty (fictional data)
    if (entries.length === 0) {
      const d = new Date();
      const daysAgo = (n) => {
        const copy = new Date(d);
        copy.setDate(copy.getDate() - n);
        return copy.toISOString().split("T")[0];
      };
      entries = [
        { id: "1", subject: "Maths", minutes: 60, date: daysAgo(1), confidence: 3 },
        { id: "2", subject: "Science", minutes: 45, date: daysAgo(4), confidence: 2 },
        { id: "3", subject: "English", minutes: 50, date: daysAgo(2), confidence: 4 }
      ];
      saveData();
    }

    const weeklyGoalInput = document.getElementById("weeklyGoal");
    const studyForm = document.getElementById("studyForm");
    const editIdInput = document.getElementById("editId");
    const subjectInput = document.getElementById("subject");
    const minutesInput = document.getElementById("minutes");
    const dateInput = document.getElementById("date");
    const confidenceInput = document.getElementById("confidence");
    const formError = document.getElementById("formError");
    const formTitle = document.getElementById("formTitle");
    const submitBtn = document.getElementById("submitBtn");
    const cancelEditBtn = document.getElementById("cancelEdit");

    const searchInput = document.getElementById("searchInput");
    const filterFrom = document.getElementById("filterFrom");
    const filterTo = document.getElementById("filterTo");
    const clearFiltersBtn = document.getElementById("clearFilters");

    weeklyGoalInput.value = weeklyGoal;
    dateInput.value = todayStr();

    function saveData() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
      localStorage.setItem(GOAL_KEY, String(weeklyGoal));
    }

    function getLast7DaysEntries() {
      const now = new Date();
      now.setHours(23, 59, 59, 999);
      const start = new Date();
      start.setDate(start.getDate() - 6);
      start.setHours(0, 0, 0, 0);

      return entries.filter((e) => {
        const dt = new Date(e.date + "T12:00:00");
        return dt >= start && dt <= now;
      });
    }

    function render() {
      // Sort newest first
      const sorted = [...entries].sort((a, b) => b.date.localeCompare(a.date));

      // Dashboard calculations
      const weekEntries = getLast7DaysEntries();
      const totalMinutes = weekEntries.reduce((sum, e) => sum + e.minutes, 0);
      const totalHours = totalMinutes / 60;
      const pct = weeklyGoal > 0 ? Math.min(100, Math.round((totalHours / weeklyGoal) * 100)) : 0;

      document.getElementById("totalHours").textContent = `${totalHours.toFixed(1)} hrs`;
      document.getElementById("progressPercent").textContent = `${pct}%`;
      document.getElementById("progressFill").style.width = `${pct}%`;

      // Weakest subject (lowest recorded confidence across all entries)
      if (entries.length === 0) {
        document.getElementById("weakestSubject").textContent = "—";
      } else {
        const minConfMap = {};
        entries.forEach((e) => {
          const s = e.subject.trim();
          if (minConfMap[s] === undefined || e.confidence < minConfMap[s]) {
            minConfMap[s] = e.confidence;
          }
        });
        const weakest = Object.entries(minConfMap).sort((a, b) => a[1] - b[1])[0];
        document.getElementById("weakestSubject").textContent = `${weakest[0]} (${weakest[1]}/5)`;
      }

      // Subject chart (last 7 days)
      const subjectTotals = {};
      weekEntries.forEach((e) => {
        const s = e.subject.trim();
        subjectTotals[s] = (subjectTotals[s] || 0) + e.minutes;
      });
      const chartEl = document.getElementById("chart");
      const maxMin = Math.max(...Object.values(subjectTotals), 1);
      if (Object.keys(subjectTotals).length === 0) {
        chartEl.innerHTML = `<div class="empty">No sessions in the last 7 days.</div>`;
      } else {
        chartEl.innerHTML = Object.entries(subjectTotals)
          .sort((a, b) => b[1] - a[1])
          .map(([subj, mins]) => {
            const w = Math.round((mins / maxMin) * 100);
            return `
              <div class="bar-row">
                <div><strong>${escapeHtml(subj)}</strong></div>
                <div class="bar-bg"><div class="bar-fill" style="width:${w}%"></div></div>
                <div style="text-align:right;">${mins} min</div>
              </div>
            `;
          }).join("");
      }

      // Smart Alerts
      const alerts = [];
      const diffHrs = weeklyGoal - totalHours;
      if (diffHrs > 0) {
        alerts.push({ type: "warn", text: `You're ${diffHrs.toFixed(1)} hours short of this week's target (${weeklyGoal} hrs).` });
      } else {
        alerts.push({ type: "ok", text: `Great job! You met your weekly goal of ${weeklyGoal} hours.` });
      }

      const lastStudied = {};
      entries.forEach((e) => {
        const s = e.subject.trim();
        if (!lastStudied[s] || e.date > lastStudied[s]) {
          lastStudied[s] = e.date;
        }
      });
      const todayMs = new Date(todayStr() + "T12:00:00").getTime();
      Object.entries(lastStudied).forEach(([subj, dtStr]) => {
        const days = Math.floor((todayMs - new Date(dtStr + "T12:00:00").getTime()) / (1000 * 60 * 60 * 24));
        if (days >= 3) {
          alerts.push({ type: "warn", text: `You haven't studied ${subj} for ${days} days. Time to revise it!` });
        }
      });

      document.getElementById("alerts").innerHTML = alerts
        .map((a) => `<div class="alert ${a.type}">${escapeHtml(a.text)}</div>`)
        .join("");

      // Filtered history table
      const q = searchInput.value.trim().toLowerCase();
      const from = filterFrom.value;
      const to = filterTo.value;

      const filtered = sorted.filter((e) => {
        if (q && !e.subject.toLowerCase().includes(q)) return false;
        if (from && e.date < from) return false;
        if (to && e.date > to) return false;
        return true;
      });

      const tbody = document.getElementById("historyBody");
      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="5" class="empty">No matching study sessions found.</td></tr>`;
      } else {
        tbody.innerHTML = filtered
          .map((e) => `
            <tr>
              <td>${escapeHtml(e.date)}</td>
              <td>${escapeHtml(e.subject)}</td>
              <td>${e.minutes} min</td>
              <td>${e.confidence}/5</td>
              <td class="actions">
                <button class="edit" onclick="startEdit('${e.id}')">Edit</button>
                <button class="danger" onclick="deleteEntry('${e.id}')">Delete</button>
              </td>
            </tr>
          `).join("");
      }
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    weeklyGoalInput.addEventListener("input", () => {
      const val = Number(weeklyGoalInput.value);
      if (val > 0) {
        weeklyGoal = val;
        saveData();
        render();
      }
    });

    studyForm.addEventListener("submit", (e) => {
      e.preventDefault();
      formError.textContent = "";

      const subject = subjectInput.value.trim();
      const minutes = Number(minutesInput.value);
      const date = dateInput.value;
      const confidence = Number(confidenceInput.value);

      if (!subject) {
        formError.textContent = "Please enter a valid subject name.";
        return;
      }
      if (!Number.isFinite(minutes) || minutes <= 0) {
        formError.textContent = "Duration must be a positive number of minutes.";
        return;
      }
      if (!date || date > todayStr()) {
        formError.textContent = "Date cannot be empty or in the future.";
        return;
      }

      const editId = editIdInput.value;
      if (editId) {
        entries = entries.map((item) =>
          item.id === editId ? { ...item, subject, minutes, date, confidence } : item
        );
      } else {
        entries.push({
          id: String(Date.now()),
          subject,
          minutes,
          date,
          confidence
        });
      }

      saveData();
      resetForm();
      render();
    });

    window.startEdit = function(id) {
      const item = entries.find((e) => e.id === id);
      if (!item) return;
      editIdInput.value = item.id;
      subjectInput.value = item.subject;
      minutesInput.value = item.minutes;
      dateInput.value = item.date;
      confidenceInput.value = item.confidence;
      formTitle.textContent = "Edit Study Session";
      submitBtn.textContent = "Update Entry";
      cancelEditBtn.style.display = "inline-block";
      subjectInput.focus();
    };

    window.deleteEntry = function(id) {
      entries = entries.filter((e) => e.id !== id);
      saveData();
      render();
    };

    function resetForm() {
      editIdInput.value = "";
      studyForm.reset();
      dateInput.value = todayStr();
      confidenceInput.value = "3";
      formTitle.textContent = "Add Study Session";
      submitBtn.textContent = "Save Entry";
      cancelEditBtn.style.display = "none";
      formError.textContent = "";
    }

    cancelEditBtn.addEventListener("click", resetForm);
    searchInput.addEventListener("input", render);
    filterFrom.addEventListener("input", render);
    filterTo.addEventListener("input", render);
    clearFiltersBtn.addEventListener("click", () => {
      searchInput.value = "";
      filterFrom.value = "";
      filterTo.value = "";
      render();
    });

    render();
  </script>
</body>
</html>
