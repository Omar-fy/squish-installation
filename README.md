# SQUISH

A camera-based interactive installation built with p5.js and ml5.js. No controllers, no buttons, no instructions on screen. Your hands and body are the only input.

The project has two modes. The hand mode runs a particle field that responds to gesture. The body mode lets a performer conduct a song using full-body movement, with one hand controlling vocal distortion effects and the other controlling volume.

Presentation slides (with demo videos): https://canva.link/ff18rlq4h96li5b

---

## What it does

### Hand mode (`squish.html`)

A field of particles drifts across the screen. When you raise your hands in front of the camera, the field responds to what your hands are doing.

- **Fist** pulls particles toward your palm
- **Open palm** creates a gentle orbit around your hand
- **Fingers spread wide** explodes particles outward
- **Two fingers up** acts as a focused gravity well
- **Fast swipe** sends a shockwave through the field

The field also classifies itself into four zones depending on what is happening: Stillness, Surge, Convergence, and Void. Each zone changes the physics and the colour of the field.

When both hands are in frame, holding the same gesture at the same time triggers a combo event. There are seven combos total. Finding four of them unlocks body mode.

### Body mode (`conductor.html`)

A song plays. Your body conducts it.

- **Left hand height** controls a vocal FX chain. Hand low equals dry signal. Hand raised above the shoulder introduces ring modulation and a two-band formant filter that gives the audio an alien, distorted quality. The particle field shifts from blue to green as the effect increases.
- **Right hand height** controls the volume of the signal. Arm down equals muted. Arm raised to shoulder height equals full volume.
- **Both hands together** override individual control. The average height of both wrists sets the master volume. Both hands low fades everything out. Both hands raised opens the full mix.
- **Arm span** (the distance between wrists) controls the particle field. Wide arms scatter particles. Close arms cluster them.

---

## Tutorial

The first time `squish.html` loads, it shows five tutorial cards. Each card stays on screen for four seconds and cannot be skipped. The cards cover what the field is, what each gesture does, and how combos work.

After the cards finish, the screen asks you to place both hands in frame and hold them there for three seconds before the field activates.

If no hands are detected for ten seconds during play, the tutorial restarts from the beginning automatically.

---

## Unlocking body mode

Discover any four combos in hand mode. The combo counter appears at the bottom-right of the screen. Once four unique combos are found, a small body icon appears in the top-right corner. Hold either palm over the icon for five seconds to switch to body mode.

---

## File structure

```
project/
  server.js          main Express server with WebSocket
  public/
    squish.html      hand pose particle field (open this first)
    conductor.html   body pose conductor mode
```

---

## Requirements

- Node.js 18 or higher
- A browser with WebRTC camera support (Chrome recommended)
- A physical camera attached or built into the machine
- For the QR upload feature in conductor mode: the machine and the phone must be on the same local network

---

## Installation

```bash
git clone https://github.com/yourname/squish.git
cd squish
npm install
```

If you want QR-based song uploads in conductor mode, also install multer:

```bash
npm install multer
```

---

## Running the project

```bash
node server.js
```

Then open your browser and go to:

```
http://localhost:3000
```

This loads `squish.html` by default. To go directly to conductor mode:

```
http://localhost:3000/conductor
```

Allow camera access when the browser asks. The hand pose model loads within a few seconds on most machines. On a Raspberry Pi, allow up to fifteen seconds for the model to initialise.

---

## Adding the QR upload routes

The conductor's QR tab lets a visitor scan a code with their phone and upload a song from their device over local WiFi. This requires four additional routes in `server.js`. Copy the following into your server file:

```js
const multer = require('multer');
const os = require('os');
const upload = multer({ storage: multer.memoryStorage(), limits: { fileSize: 80 * 1024 * 1024 } });

let uploadBuf = null;
let sseClients = [];

// Phone upload page
app.get('/upload', (req, res) => {
  res.send(`<!DOCTYPE html><html><head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <style>
      body { background:#05020f; display:flex; flex-direction:column;
             align-items:center; justify-content:center; min-height:100vh;
             font-family:monospace; color:#e8d5a3; gap:20px; padding:20px; }
      input[type=file] { display:none; }
      label { background:#e8d5a3; color:#05020f; padding:12px 24px; font-size:12px; cursor:pointer; }
      #s { font-size:10px; color:#ffd250; }
    </style></head>
    <body>
      <h2 style="font-size:14px;letter-spacing:2px">SQUISH CONDUCTOR</h2>
      <p style="font-size:11px;color:#7a6030">select your song</p>
      <label for="f">CHOOSE FILE</label>
      <input type="file" id="f" accept="audio/*">
      <div id="s"></div>
      <script>
        document.getElementById('f').addEventListener('change', async e => {
          const file = e.target.files[0]; if (!file) return;
          document.getElementById('s').textContent = 'UPLOADING ' + file.name + '...';
          const fd = new FormData(); fd.append('audio', file);
          const r = await fetch('/upload', { method: 'POST', body: fd });
          document.getElementById('s').textContent = r.ok ? 'SENT' : 'ERROR';
        });
      <\/script>
    </body></html>`);
});

// Receive uploaded file
app.post('/upload', upload.single('audio'), (req, res) => {
  uploadBuf = req.file.buffer;
  res.json({ ok: true });
  sseClients.forEach(c => c.write('data: ready\n\n'));
  sseClients = sseClients.filter(c => !c.writableEnded);
});

// SSE stream the installation listens to
app.get('/upload-events', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');
  sseClients.push(res);
  req.on('close', () => { sseClients = sseClients.filter(c => c !== res); });
});

// Installation fetches the file after SSE fires
app.get('/upload-file', (req, res) => {
  if (!uploadBuf) { res.status(404).end(); return; }
  res.setHeader('Content-Type', 'audio/mpeg');
  res.send(uploadBuf);
});

// Local IP for QR code URL
app.get('/local-ip', (req, res) => {
  const nets = os.networkInterfaces();
  let ip = 'localhost';
  for (const n of Object.values(nets).flat())
    if (n.family === 'IPv4' && !n.internal) { ip = n.address; break; }
  res.json({ ip });
});
```

If you do not add these routes, the QR tab in conductor mode falls back gracefully and shows the URL as text. The file drop tab always works without any server changes.

---

## Running on Raspberry Pi

The project runs on Raspberry Pi 4 with Raspberry Pi OS. A few things to be aware of:

The ml5.js MoveNet model uses the SinglePose Lightning variant which is the lightest available. Even so, allow ten to fifteen seconds for initialisation on first load.

Use Chromium. Firefox on Pi does not always support WebRTC in the way the hand pose model expects.

The canvas is fixed at 640x480. Do not change this if you are targeting Pi.

Keep the browser in a kiosk-style full-screen window to avoid memory pressure from other processes. A useful command for this:

```bash
chromium-browser --kiosk --disable-infobars http://localhost:3000
```

If the frame rate drops below 30fps, close other applications and make sure the Pi is not in power-saving mode.

---

## Controls summary

### Hand mode

| Gesture | Effect |
|---|---|
| Fist | Attracts particles |
| Open palm | Orbits particles |
| Spread fingers | Repels particles outward |
| Two fingers up | Focused gravity pull |
| Fast swipe | Shockwave through field |
| Fist and fist together | SINGULARITY combo |
| Open and open together | ORBIT combo |
| Spread and spread together | NOVA combo |
| Fist and open together | FEED combo |
| Pull and pull together | TETHER combo |

### Body mode

| Movement | Effect |
|---|---|
| Left hand raised | Adds ring modulation and formant distortion |
| Left hand lowered | Returns to dry signal |
| Right hand raised | Increases volume |
| Right hand lowered | Mutes signal |
| Both hands raised | Master volume up |
| Both hands lowered | Master volume down |
| Arms spread wide | Particles scatter |
| Arms close together | Particles cluster |

---

## Tech stack

- p5.js 1.9.0 for rendering and the main draw loop
- ml5.js 1.x with HandPose (MediaPipe) for gesture detection
- ml5.js 1.x with BodyPose (MoveNet SinglePose Lightning) for body tracking
- Web Audio API for all audio processing in conductor mode
- Express with WebSocket for the server and controller interface
- QRCode.js for QR code generation

---

## Theoretical background

SQUISH was developed as part of a practice-based research project exploring embodied interaction in gallery contexts. The work draws on Guy Debord's theory of the derive, Roger Caillois's categories of play (mimicry and ilinx), and Robin Livingstone's qualities of free play. The central argument is that the body should be structurally necessary to the interaction rather than decorative. Removing explicit instruction and placing the interface entirely in physical gesture is the formal expression of that argument.

---

## Notes

The project does not store any data. No images, video, or biometric information leaves the browser. The camera feed is used only for real-time pose detection and is never saved or transmitted.

There are no analytics or third-party data collection of any kind.
