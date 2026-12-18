<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>บันทึกการทานยา Simvastatin (ก่อนนอน) + ปฏิทินรายเดือน</title>
  <style>
    :root {
      --bg: #f0f9f7;
      --card: #ffffff;
      --primary: #0f766e;
      --primary-light: #e0f2ef;
      --green: #16a34a;
      --green-bg: #dcfce7;
      --yellow: #ca8a04;
      --yellow-bg: #fef9c3;
      --orange: #ea580c;
      --orange-bg: #ffedd5;
      --red: #dc2626;
      --red-bg: #fee2e2;
      --text: #0f172a;
      --muted: #475569;
      --border: #cbd5e1;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      font-size: 18px;
      line-height: 1.55;
      padding: 16px;
    }
    .app {
      max-width: 760px;
      margin: 0 auto;
      display: grid;
      gap: 16px;
    }
    .header {
      background: linear-gradient(135deg, #0f766e, #115e59);
      color: #fff;
      padding: 20px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 4px 12px rgba(15, 118, 110, 0.2);
    }
    .header h1 { margin: 0 0 4px; font-size: 1.5rem; }
    .header p { margin: 0; font-size: 1rem; opacity: 0.95; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 20px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
    }
    h2 { margin: 0 0 12px; font-size: 1.25rem; color: var(--primary); }

    /* ปฏิทินรายเดือน */
    .cal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 12px;
    }
    .cal-title { font-size: 1.2rem; font-weight: 800; color: var(--text); }
    .cal-nav-btn {
      border: 2px solid var(--primary);
      background: #fff;
      color: var(--primary);
      border-radius: 10px;
      padding: 8px 14px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
    }
    .cal-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }
    .stat-pill {
      text-align: center;
      padding: 8px 6px;
      border-radius: 12px;
      font-size: 0.92rem;
      font-weight: 700;
    }
    .cal-weekdays {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
      font-weight: 700;
      font-size: 0.92rem;
      color: var(--muted);
      margin-bottom: 6px;
    }
    .cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 6px;
    }
    .cal-day {
      aspect-ratio: 1 / 1.08;
      border-radius: 12px;
      border: 2px solid var(--border);
      background: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      padding: 2px;
      font-weight: 700;
      font-size: 1rem;
      color: var(--text);
      position: relative;
      transition: 0.12s;
    }
    .cal-day.empty { border: none; background: transparent; cursor: default; }
    .cal-day.today { border-color: var(--primary); box-shadow: 0 0 0 2px rgba(15, 118, 110, 0.25); }
    .cal-day.selected { outline: 3px solid #0f172a; outline-offset: 1px; }
    .cal-day.st-ok { background: var(--green-bg); border-color: var(--green); color: #14532d; }
    .cal-day.st-warn { background: var(--yellow-bg); border-color: var(--yellow); color: #713f12; }
    .cal-day.st-skip { background: var(--red-bg); border-color: var(--red); color: #7f1d1d; }
    .cal-sub { font-size: 0.72rem; font-weight: 700; line-height: 1.1; margin-top: 2px; }
    .cal-warn-icon {
      position: absolute;
      top: 3px;
      right: 4px;
      line-height: 0;
    }
    .legend {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-top: 12px;
      font-size: 0.9rem;
      color: var(--muted);
    }
    .dot {
      display: inline-block;
      width: 12px;
      height: 12px;
      border-radius: 4px;
      margin-right: 4px;
      vertical-align: middle;
    }

    /* ฟอร์มบันทึก */
    label { font-weight: 700; display: block; margin-bottom: 6px; }
    input[type="date"], input[type="time"], input[type="text"] {
      width: 100%;
      padding: 12px;
      border-radius: 12px;
      border: 2px solid var(--border);
      font-size: 1rem;
      background: #fff;
      color: var(--text);
    }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .dose-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 8px; }
    .dose-btn {
      padding: 14px 10px;
      border-radius: 14px;
      border: 2px solid var(--border);
      background: #fff;
      font-size: 1rem;
      font-weight: 700;
      color: var(--text);
      cursor: pointer;
      text-align: center;
    }
    .dose-btn small { display: block; font-weight: 400; font-size: 0.88rem; color: var(--muted); margin-top: 2px; }
    .dose-btn.active {
      border-color: var(--primary);
      background: var(--primary-light);
      color: var(--primary);
      box-shadow: 0 0 0 3px rgba(15, 118, 110, 0.15);
    }
    .dose-btn.skip.active { border-color: var(--red); background: var(--red-bg); color: #7f1d1d; }

    /* ตัวเลือกทางลัดเรื่องอาการในส่วนที่ 1 */
    .symptom-choice-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 8px;
    }
    .sym-choice-btn {
      padding: 14px 12px;
      border-radius: 14px;
      border: 2px solid var(--border);
      background: #fff;
      font-size: 1rem;
      font-weight: 700;
      color: var(--text);
      cursor: pointer;
      text-align: center;
    }
    .sym-choice-btn small {
      display: block;
      font-weight: 400;
      font-size: 0.86rem;
      color: var(--muted);
      margin-top: 2px;
    }
    .sym-choice-btn.no-sym.active {
      border-color: var(--green);
      background: var(--green-bg);
      color: #14532d;
      box-shadow: 0 0 0 3px rgba(22, 163, 74, 0.15);
    }
    .sym-choice-btn.has-sym.active {
      border-color: var(--orange);
      background: var(--orange-bg);
      color: #9a3412;
      box-shadow: 0 0 0 3px rgba(234, 88, 12, 0.15);
    }

    .btn-primary {
      width: 100%;
      border: none;
      border-radius: 14px;
      padding: 16px;
      font-size: 1.15rem;
      font-weight: 700;
      background: var(--primary);
      color: #fff;
      cursor: pointer;
      margin-top: 14px;
    }
    .status-box { padding: 14px 16px; border-radius: 14px; font-weight: 600; font-size: 1rem; margin-bottom: 14px; }
    .ok { background: var(--green-bg); color: #14532d; border: 2px solid var(--green); }
    .warn { background: var(--yellow-bg); color: #713f12; border: 2px solid var(--yellow); }
    .skip-box { background: var(--red-bg); color: #7f1d1d; border: 2px solid var(--red); }

    /* ส่วนที่ 2 */
    .sec2-card.collapsed {
      background: #f8fafc;
      border-style: dashed;
    }
    .sec2-badge {
      display: inline-block;
      background: var(--primary-light);
      color: var(--primary);
      font-size: 0.88rem;
      font-weight: 700;
      padding: 4px 14px;
      border-radius: 999px;
      margin-bottom: 10px;
    }
    .sec2-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }
    .sec2-title {
      margin: 0 0 4px;
      font-size: 1.32rem;
      font-weight: 800;
      color: var(--text);
    }
    .sec2-subtitle {
      margin: 0;
      font-size: 0.96rem;
      color: var(--muted);
    }
    .btn-clear {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--muted);
      border-radius: 12px;
      padding: 8px 16px;
      font-size: 0.92rem;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }
    .btn-clear:hover {
      background: #f8fafc;
      color: var(--text);
    }
    .sec2-skip-notice {
      padding: 14px 16px;
      border-radius: 14px;
      background: var(--green-bg);
      color: #14532d;
      font-weight: 600;
      font-size: 0.98rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }
    .btn-open-sec2 {
      border: 2px solid var(--primary);
      background: #fff;
      color: var(--primary);
      border-radius: 10px;
      padding: 8px 14px;
      font-size: 0.92rem;
      font-weight: 700;
      cursor: pointer;
    }
    .sec2-body { display: block; }
    .sec2-card.collapsed .sec2-body { display: none; }
    .cat-box {
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 12px;
      background: #fff;
    }
    .cat-title {
      font-weight: 700;
      font-size: 1.02rem;
      color: var(--text);
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .chip-group { display: flex; flex-wrap: wrap; gap: 10px; }
    .se-chip {
      border: 1.5px solid #cbd5e1;
      background: #fff;
      color: #1e293b;
      padding: 9px 18px;
      border-radius: 999px;
      font-size: 0.98rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.14s ease;
    }
    .se-chip:hover { border-color: var(--primary); background: #f8fafc; }
    .se-chip.active {
      background: var(--primary-light);
      border-color: var(--primary);
      color: var(--primary);
      box-shadow: 0 0 0 2px rgba(15, 118, 110, 0.15);
    }
    .se-chip.severe.active {
      background: var(--red-bg);
      border-color: var(--red);
      color: #991b1b;
      box-shadow: 0 0 0 2px rgba(220, 38, 38, 0.15);
    }
    .selected-bar {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 16px;
      font-size: 0.98rem;
      color: var(--muted);
      margin-top: 6px;
    }
    .selected-bar strong { color: var(--text); }
    .urgent-alert {
      margin-top: 12px;
      padding: 14px 16px;
      border-radius: 14px;
      background: var(--red-bg);
      border: 2px solid var(--red);
      color: #7f1d1d;
      font-weight: 700;
      font-size: 0.98rem;
      display: none;
    }

    /* ประวัติ */
    .history-item {
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      margin-top: 10px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
    }
    .badge { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 0.88rem; font-weight: 700; margin-top: 4px; margin-right: 4px; }
    .se-badge { background: var(--orange-bg); color: #9a3412; }
    .btn-del { border: none; background: transparent; color: var(--red); font-weight: 700; font-size: 0.95rem; cursor: pointer; padding: 4px 8px; }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <h1>🌙 ปฏิทินบันทึกยา Simvastatin</h1>
      <p>ทานก่อนนอนวันละ 1 ครั้ง (ขนาดตั้งต้น 40 mg · ปรับ/ลดขนาดยาได้)</p>
    </div>

    <!-- ปฏิทินรายเดือน -->
    <div class="card">
      <div class="cal-header">
        <button type="button" class="cal-nav-btn" onclick="changeMonth(-1)">◀ เดือนก่อน</button>
        <div class="cal-title" id="calTitle"></div>
        <button type="button" class="cal-nav-btn" onclick="changeMonth(1)">เดือนถัดไป ▶</button>
      </div>
      <div class="cal-stats" id="calStats"></div>
      <div class="cal-weekdays">
        <div>อา</div><div>จ</div><div>อ</div><div>พ</div><div>พฤ</div><div>ศ</div><div>ส</div>
      </div>
      <div class="cal-grid" id="calGrid"></div>
      <div class="legend">
        <span><span class="dot" style="background:var(--green-bg); border:1px solid var(--green);"></span>กินปกติ 40 mg</span>
        <span><span class="dot" style="background:var(--yellow-bg); border:1px solid var(--yellow);"></span>ลด/ปรับยา</span>
        <span><span class="dot" style="background:var(--red-bg); border:1px solid var(--red);"></span>งดยา</span>
        <span style="display:inline-flex; align-items:center; gap:4px;">
          <svg width="15" height="15" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12 2L22 20H2L12 2Z" fill="#f59e0b" stroke="#0f172a" stroke-width="2" stroke-linejoin="round"/>
            <rect x="11" y="8" width="2" height="6" rx="1" fill="#0f172a"/>
            <circle cx="12" cy="17" r="1.3" fill="#0f172a"/>
          </svg>
          มีผลข้างเคียง
        </span>
      </div>
    </div>

    <!-- ส่วนที่ 1: กล่องบันทึกการทานยา -->
    <div class="card">
      <h2>ส่วนที่ 1: บันทึกการทานยาก่อนนอน</h2>
      <div id="todayStatus"></div>

      <div class="grid-2">
        <div>
          <label for="medDate">วันที่ (จิ้มเลือกจากปฏิทินด้านบนได้)</label>
          <input type="date" id="medDate" />
        </div>
        <div>
          <label for="medTime">เวลาที่ทาน</label>
          <input type="time" id="medTime" value="21:30" />
        </div>
      </div>

      <div style="margin-top: 14px;">
        <label>เลือกขนาดยาที่ทานจริง (ปรับ/ลดขนาดยาได้)</label>
        <div class="dose-grid">
          <button type="button" class="dose-btn active" data-dose="40 mg" data-label="ขนาดปกติ (1 เม็ด)">
            40 mg
            <small>ขนาดปกติ (1 เม็ด)</small>
          </button>
          <button type="button" class="dose-btn" data-dose="20 mg" data-label="ลดขนาดยา (ครึ่งเม็ด)">
            20 mg
            <small>ลดขนาดยา (ครึ่งเม็ด)</small>
          </button>
          <button type="button" class="dose-btn" data-dose="10 mg" data-label="ลดขนาดยา (1/4 เม็ด)">
            10 mg
            <small>ลดขนาดยา (1/4 เม็ด)</small>
          </button>
          <button type="button" class="dose-btn skip" data-dose="งดยา" data-label="ไม่ได้ทานคืนนี้">
            งดยา / ไม่ได้ทาน
            <small>บันทึกเหตุผลด้านล่าง</small>
          </button>
        </div>
      </div>

      <div style="margin-top: 14px;">
        <label>วันนี้มีอาการข้างเคียงหรือไม่?</label>
        <div class="symptom-choice-grid">
          <button type="button" class="sym-choice-btn no-sym active" id="btnNoSym" onclick="chooseNoSymptom()">
            ✅ ไม่มีอาการข้างเคียง
            <small>ไม่ต้องไปส่วนที่ 2 กดบันทึกได้เลย</small>
          </button>
          <button type="button" class="sym-choice-btn has-sym" id="btnHasSym" onclick="chooseHasSymptom()">
            ⚠️ มีอาการ / ต้องการเลือก
            <small>เปิดส่วนที่ 2 เพื่อจิ้มเลือกอาการ</small>
          </button>
        </div>
      </div>

      <div style="margin-top: 14px;">
        <label for="medNote">หมายเหตุ (เช่น แพทย์สั่งลดยา / ลืมทาน)</label>
        <input type="text" id="medNote" placeholder="พิมพ์หมายเหตุสั้นๆ (ไม่บังคับ)" />
      </div>

      <button type="button" class="btn-primary" onclick="saveRecord()">✅ บันทึกข้อมูลการทานยา</button>
    </div>

    <!-- ส่วนที่ 2: จิ้มเลือกผลข้างเคียง (พับเก็บอัตโนมัติหากไม่มีอาการ) -->
    <div class="card sec2-card collapsed" id="sec2Card">
      <div class="sec2-badge">ส่วนที่ 2</div>
      <div class="sec2-header">
        <div>
          <h3 class="sec2-title">จิ้มเลือกผลข้างเคียงที่พบ (เลือกได้หลายอย่าง)</h3>
          <p class="sec2-subtitle">หากไม่มีอาการข้างเคียง ไม่จำเป็นต้องเลือกในส่วนนี้</p>
        </div>
        <button type="button" class="btn-clear" onclick="clearSideEffects()">ล้างที่เลือกทั้งหมด</button>
      </div>

      <div class="sec2-skip-notice" id="sec2SkipNotice">
        <span>✅ ขณะนี้เลือกเป็น <b>"ไม่มีอาการข้างเคียง"</b> จึงข้ามส่วนนี้ได้ทันที</span>
        <button type="button" class="btn-open-sec2" onclick="chooseHasSymptom()">+ เลือกอาการข้างเคียง</button>
      </div>

      <div class="sec2-body" id="sec2Body">
        <div class="cat-box">
          <div class="cat-title">💪 หมวดอาการกล้ามเนื้อ</div>
          <div class="chip-group">
            <button type="button" class="se-chip" data-se="ปวดเมื่อยกล้ามเนื้อเล็กน้อย">ปวดเมื่อยกล้ามเนื้อเล็กน้อย</button>
            <button type="button" class="se-chip" data-se="ตึง/ปวดกล้ามเนื้อชัดเจน">ตึง / ปวดกล้ามเนื้อชัดเจน</button>
            <button type="button" class="se-chip severe" data-se="ปวดกล้ามเนื้อรุนแรง/อ่อนแรง" data-urgent="true">ปวดกล้ามเนื้อรุนแรง / อ่อนแรง</button>
            <button type="button" class="se-chip severe" data-se="ปัสสาวะสีเข้มคล้ายน้ำชา" data-urgent="true">ปัสสาวะสีเข้มคล้ายน้ำชา</button>
          </div>
        </div>

        <div class="cat-box">
          <div class="cat-title">🤢 หมวดท้อง / ทางเดินอาหาร (พบได้น้อย)</div>
          <div class="chip-group">
            <button type="button" class="se-chip" data-se="คลื่นไส้">คลื่นไส้</button>
            <button type="button" class="se-chip" data-se="อาเจียน">อาเจียน</button>
            <button type="button" class="se-chip" data-se="ท้องเสีย">ท้องเสีย</button>
            <button type="button" class="se-chip" data-se="ท้องผูก">ท้องผูก</button>
            <button type="button" class="se-chip" data-se="ปวดท้อง">ปวดท้อง</button>
          </div>
        </div>

        <div class="selected-bar" id="selectedBar">
          <strong>รายการที่เลือก:</strong> <em>ไม่ได้เลือกอาการ (ไม่มีอาการข้างเคียง)</em>
        </div>

        <div class="urgent-alert" id="urgentAlert">
          🚨 คำเตือนสำคัญ: พบอาการที่อาจรุนแรง (ปวดกล้ามเนื้อรุนแรง หรือปัสสาวะสีเข้มคล้ายน้ำชา) แนะนำให้หยุดยาและรีบไปพบแพทย์ทันทีครับ
        </div>
      </div>
    </div>

    <!-- รายการย้อนหลังของเดือนที่เปิดดู -->
    <div class="card">
      <h2>รายการบันทึกในเดือนนี้</h2>
      <div id="historyList"></div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "simvastatin_bedtime_log_v3";
    const TH_MONTHS = [
      "มกราคม", "กุมภาพันธ์", "มีนาคม", "เมษายน", "พฤษภาคม", "มิถุนายน",
      "กรกฎาคม", "สิงหาคม", "กันยายน", "ตุลาคม", "พฤศจิกายน", "ธันวาคม"
    ];

    const WARN_SVG = '<svg width="14" height="14" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2L22 20H2L12 2Z" fill="#f59e0b" stroke="#0f172a" stroke-width="2" stroke-linejoin="round"/><rect x="11" y="8" width="2" height="6" rx="1" fill="#0f172a"/><circle cx="12" cy="17" r="1.3" fill="#0f172a"/></svg>';

    let selectedDose = "40 mg";
    let selectedLabel = "ขนาดปกติ (1 เม็ด)";
    let selectedSideEffects = [];
    let wantsSymptomSection = false;

    const now = new Date();
    let viewYear = now.getFullYear();
    let viewMonth = now.getMonth();

    const dateInput = document.getElementById("medDate");
    const timeInput = document.getElementById("medTime");
    const noteInput = document.getElementById("medNote");

    function pad(n) { return String(n).padStart(2, "0"); }
    function toDateStr(y, m, d) { return `${y}-${pad(m + 1)}-${pad(d)}`; }
    function getTodayStr() {
      const t = new Date();
      return toDateStr(t.getFullYear(), t.getMonth(), t.getDate());
    }

    function loadLogs() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
      } catch (e) {
        return {};
      }
    }

    function saveLogs(logs) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(logs));
    }

    function setActiveDoseBtn(dose) {
      document.querySelectorAll(".dose-btn").forEach(b => {
        const match = b.dataset.dose === dose;
        b.classList.toggle("active", match);
        if (match) {
          selectedDose = b.dataset.dose;
          selectedLabel = b.dataset.label;
        }
      });
    }

    document.querySelectorAll(".dose-btn").forEach(btn => {
      btn.addEventListener("click", () => setActiveDoseBtn(btn.dataset.dose));
    });

    function chooseNoSymptom() {
      wantsSymptomSection = false;
      selectedSideEffects = [];
      syncSideEffectUI();
    }

    function chooseHasSymptom() {
      wantsSymptomSection = true;
      syncSideEffectUI();
    }

    function syncSideEffectUI() {
      const hasAnySelected = selectedSideEffects.length > 0;
      const showSection2 = wantsSymptomSection || hasAnySelected;

      document.getElementById("btnNoSym").classList.toggle("active", !showSection2);
      document.getElementById("btnHasSym").classList.toggle("active", showSection2);

      const sec2Card = document.getElementById("sec2Card");
      const skipNotice = document.getElementById("sec2SkipNotice");
      sec2Card.classList.toggle("collapsed", !showSection2);
      skipNotice.style.display = showSection2 ? "none" : "flex";

      let hasUrgent = false;
      document.querySelectorAll(".se-chip").forEach(chip => {
        const active = selectedSideEffects.includes(chip.dataset.se);
        chip.classList.toggle("active", active);
        if (active && chip.dataset.urgent === "true") hasUrgent = true;
      });

      const bar = document.getElementById("selectedBar");
      if (selectedSideEffects.length === 0) {
        bar.innerHTML = `<strong>รายการที่เลือก:</strong> <em>ไม่ได้เลือกอาการ (ไม่มีอาการข้างเคียง)</em>`;
      } else {
        bar.innerHTML = `<strong>รายการที่เลือก:</strong> ⚠️ ${selectedSideEffects.join(", ")}`;
      }

      document.getElementById("urgentAlert").style.display = hasUrgent ? "block" : "none";
    }

    document.querySelectorAll(".se-chip").forEach(chip => {
      chip.addEventListener("click", () => {
        wantsSymptomSection = true;
        const val = chip.dataset.se;
        const idx = selectedSideEffects.indexOf(val);
        if (idx >= 0) selectedSideEffects.splice(idx, 1);
        else selectedSideEffects.push(val);
        syncSideEffectUI();
      });
    });

    function clearSideEffects() {
      selectedSideEffects = [];
      wantsSymptomSection = false;
      syncSideEffectUI();
    }

    function changeMonth(delta) {
      viewMonth += delta;
      if (viewMonth < 0) { viewMonth = 11; viewYear--; }
      if (viewMonth > 11) { viewMonth = 0; viewYear++; }
      renderCalendar();
      renderMonthHistory();
    }

    function selectDayFromCal(dateStr) {
      dateInput.value = dateStr;
      const logs = loadLogs();
      if (logs[dateStr]) {
        timeInput.value = logs[dateStr].time || "21:30";
        noteInput.value = logs[dateStr].note || "";
        setActiveDoseBtn(logs[dateStr].dose);
        selectedSideEffects = Array.isArray(logs[dateStr].sideEffects) ? [...logs[dateStr].sideEffects] : [];
        wantsSymptomSection = selectedSideEffects.length > 0;
      } else {
        noteInput.value = "";
        setActiveDoseBtn("40 mg");
        selectedSideEffects = [];
        wantsSymptomSection = false;
      }
      syncSideEffectUI();
      renderAll();
    }

    function saveRecord() {
      const d = dateInput.value || getTodayStr();
      const logs = loadLogs();
      const finalSymptoms = wantsSymptomSection ? [...selectedSideEffects] : [];

      logs[d] = {
        date: d,
        time: timeInput.value || "21:30",
        dose: selectedDose,
        label: selectedLabel,
        note: noteInput.value.trim(),
        sideEffects: finalSymptoms
      };
      saveLogs(logs);
      const [y, m] = d.split("-").map(Number);
      viewYear = y;
      viewMonth = m - 1;
      renderAll();
    }

    function deleteRecord(dateKey) {
      const logs = loadLogs();
      delete logs[dateKey];
      saveLogs(logs);
      renderAll();
    }

    function renderCalendar() {
      const logs = loadLogs();
      const todayStr = getTodayStr();
      const selStr = dateInput.value || todayStr;

      document.getElementById("calTitle").textContent = `${TH_MONTHS[viewMonth]} ${viewYear + 543}`;
      const firstDay = new Date(viewYear, viewMonth, 1).getDay();
      const daysInMonth = new Date(viewYear, viewMonth + 1, 0).getDate();

      let countOk = 0, countWarn = 0, countSkip = 0;
      let html = "";

      for (let i = 0; i < firstDay; i++) {
        html += `<div class="cal-day empty"></div>`;
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const dStr = toDateStr(viewYear, viewMonth, day);
        const rec = logs[dStr];
        let cls = "cal-day";
        let sub = "";
        let hasSE = false;

        if (dStr === todayStr) cls += " today";
        if (dStr === selStr) cls += " selected";

        if (rec) {
          hasSE = Array.isArray(rec.sideEffects) && rec.sideEffects.length > 0;
          if (rec.dose === "งดยา") {
            cls += " st-skip";
            sub = "งดยา";
            countSkip++;
          } else if (rec.dose === "40 mg") {
            cls += " st-ok";
            sub = "40";
            countOk++;
          } else {
            cls += " st-warn";
            sub = rec.dose.replace(" mg", "");
            countWarn++;
          }
        }

        html += `
          <button type="button" class="${cls}" onclick="selectDayFromCal('${dStr}')">
            ${hasSE ? `<span class="cal-warn-icon" title="มีผลข้างเคียง">${WARN_SVG}</span>` : ""}
            <span>${day}</span>
            ${sub ? `<span class="cal-sub">${sub}</span>` : ""}
          </button>
        `;
      }

      document.getElementById("calGrid").innerHTML = html;
      document.getElementById("calStats").innerHTML = `
        <div class="stat-pill ok">ปกติ: ${countOk} วัน</div>
        <div class="stat-pill warn">ลดยา: ${countWarn} วัน</div>
        <div class="stat-pill skip-box">งดยา: ${countSkip} วัน</div>
      `;
    }

    function renderStatus() {
      const d = dateInput.value || getTodayStr();
      const rec = loadLogs()[d];
      const statusEl = document.getElementById("todayStatus");

      if (!rec) {
        statusEl.innerHTML = `<div class="status-box warn">🟡 ยังไม่ได้บันทึกการทานยาก่อนนอนสำหรับวันที่ ${d}</div>`;
        return;
      }

      const seText = (rec.sideEffects && rec.sideEffects.length > 0)
        ? `<div style="margin-top:4px; font-size:0.95rem;">⚠️ อาการที่พบ: ${rec.sideEffects.join(", ")}</div>`
        : `<div style="margin-top:4px; font-size:0.92rem; opacity:0.9;">✅ ไม่มีอาการข้างเคียง</div>`;

      if (rec.dose === "งดยา") {
        statusEl.innerHTML = `<div class="status-box skip-box">🔴 วันที่ ${d}: <b>งดยา / ไม่ได้ทาน</b> ${rec.note ? `(${rec.note})` : ""}${seText}</div>`;
      } else {
        const isReduced = rec.dose !== "40 mg";
        statusEl.innerHTML = `
          <div class="status-box ${isReduced ? 'warn' : 'ok'}">
            ${isReduced ? '🟡' : '🟢'} วันที่ ${d}: บันทึกแล้ว <b>Simvastatin ${rec.dose}</b> เวลา ${rec.time} น. (${rec.label})
            ${seText}
          </div>
        `;
      }
    }

    function renderMonthHistory() {
      const logs = loadLogs();
      const prefix = `${viewYear}-${pad(viewMonth + 1)}-`;
      const dates = Object.keys(logs).filter(k => k.startsWith(prefix)).sort().reverse();
      const el = document.getElementById("historyList");

      if (dates.length === 0) {
        el.innerHTML = `<p style="color:var(--muted); margin:0;">ยังไม่มีประวัติการบันทึกในเดือนนี้</p>`;
        return;
      }

      el.innerHTML = dates.map(key => {
        const item = logs[key];
        const badgeClass = item.dose === "งดยา" ? "skip-box" : (item.dose === "40 mg" ? "ok" : "warn");
        const hasSE = Array.isArray(item.sideEffects) && item.sideEffects.length > 0;
        return `
          <div class="history-item">
            <div>
              <div style="font-weight:700;">📅 ${item.date} · เวลา ${item.time} น.</div>
              <span class="badge ${badgeClass}">Simvastatin ${item.dose} (${item.label})</span>
              ${hasSE ? `<span class="badge se-badge">⚠️ ${item.sideEffects.join(", ")}</span>` : ""}
              ${item.note ? `<div style="font-size:0.95rem; color:var(--muted); margin-top:4px;">📝 ${item.note}</div>` : ""}
            </div>
            <button type="button" class="btn-del" onclick="deleteRecord('${key}')">ลบ</button>
          </div>
        `;
      }).join("");
    }

    function renderAll() {
      renderCalendar();
      renderStatus();
      renderMonthHistory();
    }

    dateInput.value = getTodayStr();
    dateInput.addEventListener("change", () => {
      if (dateInput.value) {
        const [y, m] = dateInput.value.split("-").map(Number);
        viewYear = y;
        viewMonth = m - 1;
        selectDayFromCal(dateInput.value);
      }
    });

    syncSideEffectUI();
    renderAll();
  </script>
</body>
</html>
