# 🖐️ Avatar Hands

> Show your hand to the camera — each fingertip channels a different element: fire, lightning, water, ice, nature.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/avatar-hands/web/)

| Finger | Element | Effect |
|---|---|---|
| 👍 Thumb | 🔥 Fire | Flickering flame jet along your finger |
| ☝️ Index | ⚡ Lightning | Jagged crackling bolt with halo |
| 🖕 Middle | 💧 Water | Expanding ripple rings + droplets |
| 💍 Ring | ❄️ Ice | Frost halo with twinkling crystals |
| 🤙 Pinky | 🌿 Nature | Spiraling green leaf-spores |

## Extras

- ⏺️ **Record** — one-tap MP4/WebM export
- 📱 **QR hand-off** — scan on desktop, bend elements on your phone
- Works with **both hands** (10 elemental emitters!)

## Tech

MediaPipe Hand Landmarker (5 fingertips + direction per finger) → one WebGL fragment shader with five procedural element renderers (fbm flames, jittered bolt segments, ripple rings, hash sparkles, spiral noise). Single-file static site.

📓 **Coming soon:** feed your clip into [AI Restyle](../ai-restyle/) for a full cinematic look on free GPUs.
