# 🧊 Face Parallax Wallpaper

> A 3D layered wallpaper that shifts as you move your head — face-tracking parallax, like looking through a window.

**Status:** 🚧 incomplete — **4 files still needed**: `style.css`, `faceTracker.js`, `renderer3D.js`, `app.js` (see `web/`).

## What it will do

- MediaPipe **Face Detection** tracks head position
- Three.js renders a **multi-layer 3D grid scene** (3-8 layers) that parallaxes with your head
- Controls: sensitivity, depth, smoothing, grid size, layer count, performance mode, debug overlay
- FPS + position stats

## To finish

Drop the missing files into `web/` next to `index.html`:

```
web/
├── index.html       ✅ here
├── style.css        ⬜ needed
├── faceTracker.js   ⬜ needed (MediaPipe face → normalized position)
├── renderer3D.js    ⬜ needed (Three.js layered scene)
└── app.js           ⬜ needed (glue + UI)
```
