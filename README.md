# -<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ตัวคำนวณมื้ออาหาร & สารอาหาร DASH</title>
  <!-- โหลด TensorFlow.js และ MobileNet สำหรับประมวลผลในเบราว์เซอร์ -->
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.20.0/dist/tf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/mobilenet@2.1.1/dist/mobilenet.min.js"></script>
  <style>
    :root {
      --bg: #f3f8f7;
      --card: #ffffff;
      --primary: #0f766e;
      --primary-light: #e6f4f1;
      --accent: #d97706;
      --danger: #dc2626;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 16px;
    }
    .container {
      max-width: 720px;
      margin: 0 auto;
      display: grid;
      gap: 16px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }
    h1, h2, h3 { margin: 0 0 10px; }
    h1 { font-size: 1.3rem; color: var(--primary); }
    h2 { font-size: 1.05rem; }
    .muted { color: var(--muted); font-size: 0.88rem; }
    .status-badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      background: var(--primary-light);
      color: var(--primary);
      font-weight: 600;
      margin-bottom: 10px;
    }
    .row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      align-items: center;
    }
    label.btn, button {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.15s;
    }
    label.btn, button.primary {
      background: var(--primary);
      color: #fff;
    }
    button.secondary {
      background: #f1f5f9;
      color: var(--text);
    }
    button.portion-btn.active {
      background: var(--accent);
      color: #fff;
    }
    button.danger-text {
      background: transparent;
      color: var(--danger);
      padding: 4px 8px;
      font-size: 0.82rem;
    }
    select, input[type="text"] {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 0.95rem;
      background: #fff;
      color: var(--text);
    }
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 12px;
      margin-top: 12px;
    }
    #previewImg {
      width: 100%;
      max-height: 240px;
      object-fit: cover;
      border-radius: 12px;
      border: 1px solid var(--border);
      display: none;
      margin-top: 12px;
    }
    .ai-box {
      background: #f8fafc;
      border: 1px dashed #cbd5e1;
      border-radius: 12px;
      padding: 10px 12px;
      margin-top: 10px;
      font-size: 0.86rem;
    }
    .summary-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-top: 10px;
    }
    @media (min-width: 560px) {
      .summary-grid { grid-template-columns: repeat(5, 1fr); }
    }
    .metric {
      background: var(--primary-light);
      border-radius: 12px;
      padding: 10px;
      text-align: center;
    }
    .metric .val {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--primary);
    }
    .metric .lbl {
      font-size: 0.76rem;
      color: var(--text);
      margin-top: 2px;
    }
    .dash-alert {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.88rem;
      background: #fef3c7;
      color: #92400e;
    }
    .dash-alert.ok {
      background: #dcfce7;
      color: #166534;
    }
