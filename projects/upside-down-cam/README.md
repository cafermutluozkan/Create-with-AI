# 🔦 Upside Down Cam

> Raise both hands to open the gate, or use the manual control when gestures are unavailable.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/upside-down-cam/web/)

A Stranger-Things-style camera rift that runs **100% in the browser** with no paid API or server.

## The experience

| Input | What happens |
|---|---|
| 🙌 **Both hands up (hold 0.6s)** | Opens the gate with a red flash, screen shake and rift cracks |
| ⚡ **Open the gate / Escape back** | Manual gate control mirrors the gesture flow |
| 🌫️ **Inside the rift** | Cold grading, creeping edge vines, drifting spores, flicker and distant lightning |
| 👋 **Fast wave** | Escapes back to the real world |
| ⏺️ **Record** | Saves the rendered canvas as MP4 or WebM when supported |
| 📱 **Open on phone** | Generates a QR hand-off, with the URL shown if QR rendering fails |

## Demo and reliability

**Try demo pattern** needs no camera and runs a deterministic loop: idle, both-hands gate entry, rift showcase, then wave escape. The manual gate remains available in camera and demo sessions.

MediaPipe Hand Landmarker tries GPU acceleration first and falls back to CPU. Camera preflight and permission errors are reported inline, unsupported WebGL disables the experience with guidance, and recording is enabled only when `MediaRecorder` and canvas capture are available.

## Tech

MediaPipe Hand Landmarker + a single WebGL fragment shader for procedural vines, spores, grading, flicker and rift transitions. Single-file static site, zero build step.

*Fan project — not affiliated with Netflix or Stranger Things.*
