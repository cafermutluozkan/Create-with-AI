# 🧊 Face Parallax Wallpaper

> A 3D layered wallpaper that shifts as you move your head — face-tracking parallax, like looking through a window.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/face-parallax-wallpaper/web/)

**Status:** ✅ live — all files complete.

## What it does

- MediaPipe **Face Detection** tracks head position
- Three.js renders a **multi-layer 3D grid scene** (3-8 layers) that parallaxes with your head
- Controls: sensitivity, depth, smoothing, grid size, layer count, performance mode, debug overlay
- FPS + position stats

## Files

```
web/
├── index.html       ✅
├── style.css        ✅
├── faceTracker.js   ✅ (MediaPipe face → Kalman-smoothed position)
├── renderer3D.js    ✅ (Three.js layered wireframe room)
└── app.js           ✅ (glue + UI)
```
