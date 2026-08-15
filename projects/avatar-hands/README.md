# 🖐️ Avatar Hands

> Select an element and channel it from the index fingertip of every tracked hand.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/avatar-hands/web/)

## Element modes

| Mode | Effect |
|---|---|
| 🔥 **Fire** | Flickering directional flame |
| ⚡ **Lightning** | Jagged crackling bolt with a bright core |
| 💧 **Water** | Ripple rings, glow and droplets |
| ❄️ **Ice** | Frost halo and crystal sparkles |
| 🌿 **Nature** | Spiraling green leaf-spores |

The selected mode is shared by all active emitters. Each tracked hand contributes one emitter at its index fingertip, with support for two hands at once.

## Demo and reliability

**Try demo pattern** runs without a camera, animates a synthetic tracked hand and cycles Fire, Lightning, Water, Ice and Nature every four seconds. Selecting a mode stops the automatic cycle.

MediaPipe Hand Landmarker tracks up to two hands, tries GPU acceleration first and falls back to CPU. Camera and model errors are reported inline, unavailable WebGL disables startup with guidance, recording is enabled only when browser capture APIs are present, and QR hand-off falls back to displaying the URL.

## Extras

- ⏺️ **Record** — save MP4 or WebM when supported
- 📱 **Open on phone** — scan the QR code to continue on mobile
- 🌐 **Web-first** — single-file static site with no build step

## Tech

MediaPipe Hand Landmarker → index-tip positions and directions → one WebGL fragment shader with five selectable procedural renderers.
