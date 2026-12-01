# Batch-sticker-
JSl batch sticker scanner 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Batch Code Scanner & QR Generator</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body { font-family: sans-serif; margin: 0; padding: 16px; background: #111; color: #fff; text-align: center; }
    video { width: 100%; max-width: 400px; border-radius: 8px; border: 2px solid #444; background: #000; }
    .controls { margin: 16px 0; display: flex; flex-direction: column; gap: 10px; align-items: center; }
    button { padding: 14px 24px; font-size: 16px; font-weight: bold; border: none; border-radius: 8px; background: #007bff; color: #fff; cursor: pointer; width: 100%; max-width: 400px; }
    button:disabled { background: #555; }
    input { padding: 12px; font-size: 18px; text-align: center; border-radius: 8px; border: 1px solid #444; background: #222; color: #0f0; width: 100%; max-width: 376px; font-family: monospace; }
    #qrcode { margin: 20px auto; padding: 16px; background: #fff; display: inline-block; border-radius: 8px; }
    #status { color: #aaa; font-size: 14px; min-height: 20px; }
  </style>
</head>
<body>
  <h3>Batch Scanner to QR</h3>
  <video id="video" autoplay playsinline></video>
  <canvas id="canvas" style="display:none;"></canvas>

  <div class="controls">
    <button id="scanBtn">Scan Sticker</button>
    <div id="status">Initializing camera...</div>
    <input type="text" id="batchInput" placeholder="Extracted Batch Code">
  </div>

  <div id="qrcode"></div>

  <script>
    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');
    const scanBtn = document.getElementById('scanBtn');
    const statusEl = document.getElementById('status');
    const batchInput = document.getElementById('batchInput');
    const qrContainer = document.getElementById('qrcode');

    navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'environment', width: { ideal: 1280 }, height: { ideal: 720 } }
    }).then(stream => {
      video.srcObject = stream;
      statusEl.textContent = 'Camera ready. Point at sticker and tap Scan.';
    }).catch(err => {
      statusEl.textContent = 'Camera error (HTTPS required): ' + err.message;
    });

    function generateQR(text) {
      qrContainer.innerHTML = '';
      if (!text.trim()) return;
      new QRCode(qrContainer, {
        text: text.trim(),
        width: 240,
        height: 240,
        correctLevel: QRCode.CorrectLevel.H
      });
    }

    batchInput.addEventListener('input', () => generateQR(batchInput.value));

    function extractBatchNumber(ocrText) {
      const labelMatch = ocrText.match(/batch\s*(?:no|num|number|code|id)?[\s.:#-]*([A-Z0-9-]{6,15})/i);
      if (labelMatch) return labelMatch[1].toUpperCase();

      const patternMatch = ocrText.match(/\b([A-Z]{1,2}\d{8}|\d{10})\b/);
      if (patternMatch) return patternMatch[1];

      return '';
    }

    scanBtn.addEventListener('click', async () => {
      scanBtn.disabled = true;
      statusEl.textContent = 'Capturing & reading text...';

      canvas.width = video.videoWidth;
      canvas.height = video.videoHeight;
      canvas.getContext('2d').drawImage(video, 0, 0);

      try {
        const { data: { text } } = await Tesseract.recognize(canvas, 'eng');
        const extracted = extractBatchNumber(text);

        if (extracted) {
          batchInput.value = extracted;
          generateQR(extracted);
          statusEl.textContent = 'Batch extracted: ' + extracted;
        } else {
          statusEl.textContent = 'Batch code not detected. Retry or type manually.';
        }
      } catch (e) {
        statusEl.textContent = 'OCR failed: ' + e.message;
      } finally {
        scanBtn.disabled = false;
      }
    });
  </script>
</body>
</html>
