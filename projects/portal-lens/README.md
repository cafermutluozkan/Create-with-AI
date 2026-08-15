# 🌀 Prism Frame

> Bend the camera with a fist, then open a styled world inside a two-hand frame.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/portal-lens/web/)

The visible product name is **Prism Frame**. The repository path remains `projects/portal-lens/` for compatibility with existing links and deployments.

## Gestures and modes

| Input | Effect |
|---|---|
| ✊ **Fist and drag** | Grabs the image and bends it with a liquid warp |
| ✌️ **Two-hand frame** | Opens a four-corner portal between both hands |
| ◇ **Prism** | Faceted spectral color treatment inside the frame |
| ☁ **Aurora** | Flowing atmospheric color treatment inside the frame |
| ✦ **Rift** | High-energy alternate-world treatment inside the frame |
| ⏺️ **Record** | Saves the rendered canvas as MP4 or WebM when supported |
| 📱 **Open on phone** | Generates a QR hand-off for mobile use |

## Tracking and demo

Frame corners are smoothed to reduce jitter. The last valid frame is held through brief tracking dropout, then fades only after the hold window, keeping the portal stable instead of blinking off immediately.

**Try demo pattern** needs no camera. Its deterministic cycle demonstrates fist warp first, then holds a two-hand frame while rotating through Prism, Aurora and Rift. Manual mode selection overrides the demo cycle.

## Reliability

MediaPipe Hand Landmarker tracks up to two hands, tries GPU acceleration first and falls back to CPU. Camera preflight, permission and model failures are reported inline; unavailable WebGL disables startup with guidance. Recording is enabled only when `MediaRecorder` and canvas capture are supported, and QR generation falls back to displaying the destination URL.

## Tech

MediaPipe Hand Landmarker + a single WebGL shader for liquid warp and three portal treatments. Single-file static site, zero build step.
