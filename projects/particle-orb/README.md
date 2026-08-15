# ✨ Particle Orb

> Control up to 30,000 glowing particles with your hand while the normal system cursor remains visible for UI control.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/particle-orb/web/)

A hand-tracked 3D particle playground. MediaPipe reads palm position and fist state; Three.js renders spring-physics particles with additive glow.

## Interaction

| Input | Effect |
|---|---|
| ✋ **Open hand** | Push and scatter particles |
| ✊ **Fist** | Pull particles into a tight ball with turbulence |
| 🖐️ **Move palm** | Steer the force field in 3D |
| 🖱️ **System cursor** | Remains visible for buttons and sliders |
| ✨ **`handDot`** | Tracks the detected hand and indicates open-hand or fist state |

## Controls

**Settings** and **Open on Phone** share one responsive top toolbar across desktop and mobile. Settings opens the existing particle controls:

- **Particle count:** 5,000–30,000
- **Push force** and **pull force**
- **Effect radius** and **return speed**
- **Sensitivity threshold**
- **Shapes:** 🌐 Sphere · ❤️ Heart · 📦 Cube · 🌀 Spiral
- **Open on Phone:** QR hand-off for mobile play

The experience also includes an FPS counter, camera preview and additive-blend glow sprites.

## Tech

MediaPipe Hands (CDN) · Three.js (import map) · single-file static site, no build step.
