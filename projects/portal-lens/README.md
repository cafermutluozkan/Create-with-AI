# 🌀 Portal Lens

> A camera that speaks gestures — every hand move opens a different universe.

**Status:** 🚧 v0.1 — first project of *Create with AI*.

Inspired by (but not a copy of) the finger-frame concept. Portal Lens goes further: instead of a single gesture, it reads a **gesture language** — each move triggers its own original effect.

## The gesture language

| Gesture | Effect | Why it's fresh |
|---|---|---|
| ✊ **Fist (grab & drag)** | **Liquid Warp** — grab the image like jelly and bend it | Nobody has it |
| ✌️ **Two-hand frame** | **Portal Window** — a restyled world inside your finger frame | Familiar hook, but free (no paid API) |
| 🤏 **Pinch drag** | **Time Scrape** — rewind the last seconds, leave echo trails *(v1.1)* | Temporal effect, new |
| 🖐️ **Open palm** | **Depth Burst** — pin-art / 3D particles leap out *(v1.1)* | Depth + gesture combo, first |
| 🎤 **Voice (bonus)** | **Sound Paint** — your voice recolors the scene *(v1.1)* | Audio-reactive shader |
| ⏺️ | **Record & Share** — one-tap MP4/WebM export, TikTok/Reels ready | The viral engine |
| 📱 | **Open on phone** — QR button on desktop, scan & play on mobile | Zero friction |

## Browser experience

MediaPipe Hand Landmarker and WebGL shaders power a zero-install camera experience with a camera-safe demo mode and mobile QR handoff.

## Roadmap

- [x] `web/` v0.1 — camera + hand tracking + **Liquid Warp** + **Portal Window** + record
- [x] Browser demo with camera-safe fallback
- [x] Desktop-to-mobile QR handoff
- [ ] `web/` v1.1 — Time Scrape, Depth Burst, Sound Paint
