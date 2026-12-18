<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>စာတန်းထိုး နှင့် Blur ချိန်ညှိရန်</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    body { font-family: sans-serif; background: #0f172a; color: #f8fafc; margin: 0; padding: 16px; text-align: center; }
    h3 { margin: 0 0 12px; color: #38bdf8; }
    .preview { position: relative; width: 100%; max-width: 380px; height: 220px; margin: 0 auto 14px; background: #1e293b; border-radius: 12px; overflow: hidden; border: 2px solid #3b82f6; }
    .blur-box { position: absolute; background: rgba(239, 68, 68, 0.35); border: 2px dashed #ef4444; color: #fff; font-size: 12px; font-weight: bold; display: flex; align-items: center; justify-content: center; }
    .sub-line { position: absolute; left: 5%; width: 90%; background: rgba(15, 23, 42, 0.85); color: #facc15; padding: 5px; font-size: 13px; border-radius: 6px; border: 1px solid #facc15; }
    .ctrl { text-align: left; max-width: 380px; margin: 0 auto 10px; font-size: 14px; background: #1e293b; padding: 8px 12px; border-radius: 8px; }
    input[type="range"] { width: 100%; accent-color: #2563eb; }
    .btn-row { display: flex; gap: 10px; max-width: 380px; margin: 14px auto 0; }
    .btn-green { flex: 1; padding: 12px; background: #16a34a; color: #fff; border: none; border-radius: 10px; font-size: 15px; font-weight: bold; cursor: pointer; }
    .btn-red { padding: 12px 16px; background: #dc2626; color: #fff; border: none; border-radius: 10px; font-size: 15px; font-weight: bold; cursor: pointer; }
  </style>
</head>
<body>
  <h3>🎛️ စာတန်းထိုး နှင့် Blur နေရာချိန်ပါ</h3>
  <div class="preview">
    <div id="blur" class="blur-box">BLUR နေရာ</div>
    <div id="sub" class="sub-line">မြန်မာစာတန်းထိုး နမူနာ</div>
  </div>

  <div class="ctrl">စာတန်း အမြင့် (Y): <span id="subYVal">80</span>%
    <input id="subY" type="range" min="10" max="95" value="80">
  </div>
  <div class="ctrl">Blur ဘယ်/ညာ (X): <span id="bxVal">0</span>%
    <input id="bx" type="range" min="0" max="90" value="0">
  </div>
  <div class="ctrl">Blur အပေါ်/အောက် (Y): <span id="byVal">75</span>%
    <input id="by" type="range" min="0" max="90" value="75">
  </div>
  <div class="ctrl">Blur အကျယ် (Width): <span id="bwVal">100</span>%
    <input id="bw" type="range" min="10" max="100" value="100">
  </div>
  <div class="ctrl">Blur အမြင့် (Height): <span id="bhVal">15</span>%
    <input id="bh" type="range" min="5" max="50" value="15">
  </div>

  <div class="btn-row">
    <button class="btn-green" onclick="saveSettings()">✅ သိမ်းဆည်းမည်</button>
    <button class="btn-red" onclick="Telegram.WebApp.close()">❌ ပိတ်မည်</button>
  </div>

  <script>
    const tg = window.Telegram.WebApp;
    tg.expand();

    function updatePreview() {
      const subY = document.getElementById('subY').value;
      const bx = document.getElementById('bx').value;
      const by = document.getElementById('by').value;
      const bw = document.getElementById('bw').value;
      const bh = document.getElementById('bh').value;

      document.getElementById('subYVal').innerText = subY;
      document.getElementById('bxVal').innerText = bx;
      document.getElementById('byVal').innerText = by;
      document.getElementById('bwVal').innerText = bw;
      document.getElementById('bhVal').innerText = bh;

      document.getElementById('sub').style.top = subY + '%';
      const blur = document.getElementById('blur');
      blur.style.left = bx + '%';
      blur.style.top = by + '%';
      blur.style.width = bw + '%';
      blur.style.height = bh + '%';
    }

    document.querySelectorAll('input').forEach(el => el.addEventListener('input', updatePreview));
    updatePreview();

    function saveSettings() {
      const payload = {
        sub_y: Number(document.getElementById('subY').value),
        blur_x: Number(document.getElementById('bx').value),
        blur_y: Number(document.getElementById('by').value),
        blur_w: Number(document.getElementById('bw').value),
        blur_h: Number(document.getElementById('bh').value),
      };
      tg.sendData(JSON.stringify(payload));
      tg.close();
    }
  </script>
</body>
</html>
