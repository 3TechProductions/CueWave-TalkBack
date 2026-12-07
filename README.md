<p align="center">
  <img src="assets/cuewave-mark.svg" width="96" height="96" alt="CueWave mark">
</p>

<h1 align="center">CueWave TalkBack</h1>

<p align="center">
  <strong>Engineer comms console for the CueWave family.</strong><br>
  Text talkback, live mic push-to-talk, and full session recording between monitor and FOH engineers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dependencies-0-FFB224?style=flat-square" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/license-MIT-3BC9FF?style=flat-square" alt="MIT license">
  <img src="https://img.shields.io/badge/stack-vanilla%20JS%20%2B%20Web%20Audio-35E08D?style=flat-square" alt="Vanilla JS + Web Audio">
  <img src="https://img.shields.io/badge/deploy-GitHub%20Pages-FF4FA0?style=flat-square" alt="GitHub Pages ready">
</p>

---

**CueWave TalkBack** is a single-file web app that gives monitor (MON) and front-of-house (FOH) engineers a shared comms surface during soundcheck and show: a text talkback log, a real microphone channel strip with push-to-talk, and a session archive that records every transmission. One HTML file, no build step, no dependencies — all audio and text stay on the device.

## Features

### Comms
- **Text talkback** between MON and FOH with delivery ticks, typing indicator, quick phrases, search with highlighting, filters (all / text / voice), inline message editing, delete with undo, and one-click transcript export (`.txt`).
- **Live peer link** between two windows of the same browser via `BroadcastChannel` — hit **PEER WINDOW** in the header and the simulated peer hands over to a real one. Text, edits, deletes, and voice clips all sync both ways.
- **Simulated FOH peer** when no second window is linked, so the console is fully usable solo during prep.

### Channel strip
- Real Web Audio DSP chain: **input gain**, **noise gate / VOX threshold**, **120 Hz HPF**, **4:1 compressor**, **monitor volume**, and **sidetone** — all applied live.
- **PTT modes:** HOLD (space bar), LATCH (tap on / tap off), VOX (auto key-up above threshold).
- Live LED meter with peak hold, oscilloscope, and input device selection.
- **Line check** button generates a 1 kHz reference + log sweep and sends it into the chat as a playable, downloadable WAV — test the path without a mic.

### Recording & archive
- Every PTT key-up is archived as a playable, renameable, downloadable clip (Opus/WebM, AAC on Safari).
- **Master tape:** one continuous recording of the whole mic session, started from the REC control.
- Clips persist in **IndexedDB**, the transcript in **localStorage**; export a show copy any time.
- Archive search, sort (newest / oldest / longest / largest), per-clip download, and delete with undo.

## Quick start

No build step. Clone or download, then either open `index.html` directly, or — recommended for microphone permissions — serve it locally:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

or

```bash
npx serve .
```

> Microphone capture requires a secure context (HTTPS or `localhost`). GitHub Pages provides HTTPS automatically.

## Two-engineer link

1. Open the app (you are **MON** by default).
2. Click **PEER WINDOW** — a second window opens as **FOH**.
3. The link chip flips to **LIVE PEER**; messages, edits, and voice clips now flow between the windows in real time.

The live link uses `BroadcastChannel`, so it works between windows of the **same browser on the same machine**. Cross-device comms (WebRTC + signaling) is on the roadmap.

## Keyboard

| Key | Action |
| --- | --- |
| `Space` (hold) | Push-to-talk, when not typing in a field |
| `Enter` | Send message |
| `Shift + Enter` | New line |
| `Esc` | Clear search / cancel an edit |

## Privacy

Everything stays on the device. No analytics, no telemetry, no server calls — the only network request is Google Fonts. Recordings live in IndexedDB, the transcript in localStorage; use the export and download actions to keep a show copy.

## Deploy to GitHub Pages

A workflow is included at `.github/workflows/deploy.yml`.

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Push to `main` — the site deploys automatically to `https://<user>.github.io/cuewave-talkback/`.

## Project structure

```
cuewave-talkback/
├── index.html                  # the entire app, self-contained
├── assets/cuewave-mark.svg     # CueWave family mark
├── .github/workflows/deploy.yml
├── README.md
├── LICENSE
└── .gitignore
```

## Browser support

| Browser | Notes |
| --- | --- |
| Chrome / Edge | Full support (Opus/WebM recording) |
| Firefox | Full support |
| Safari 14.1+ | AAC/MP4 recording; Web Audio DSP supported |
| Mobile browsers | Tabbed layout (Comms / Channel / Archive); mic needs permission |

## Roadmap

- WebRTC peer link for cross-device comms
- Cue markers on session tapes
- Show file export / import (JSON)

## License

[MIT](LICENSE) © 2026 CueWave