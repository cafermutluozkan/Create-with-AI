# 🖐️ Finger Frame AI

> Make a two-hand finger-frame gesture on camera — an AI-generated world appears inside the frame.

**Status:** 🚧 under construction — first project of *Create with AI*.

Inspired by [sophiamyang/finger-frame-effect-ai](https://github.com/sophiamyang/finger-frame-effect-ai) — but rebuilt to run **fully free**: hand tracking in the browser (MediaPipe), restyle on free GPU notebooks (Wan2.1 / LTX-Video video-to-video) instead of a paid API.

## The plan — three doors

| Door | Approach |
|---|---|
| 🌐 **Web** | MediaPipe Hand Landmarker tracks the finger-frame quad live; local canvas effects (toon, Van Gogh, glitch) render instantly — works on phones |
| 📓 **Notebook** | Record a clip → video-to-video restyle with open models on free Kaggle/Colab GPU → composite the AI world inside the tracked frame |
| 💻 **Local** | Same pipeline as Python CLI for batch & frame-accurate H.264 output |

## Roadmap

- [ ] `web/` — live camera + finger-frame tracking + local effects
- [ ] `cli/` — track → restyle → composite → export (OpenCV + ffmpeg)
- [ ] `notebook/` — LTX-Video / Wan2.1 video-to-video restyle on free GPU
- [ ] First demo video + screenshots
