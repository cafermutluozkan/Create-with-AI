# ✨ Particle Orb

> Control 20,000 glowing particles with your bare hand — push them away with an open palm, crush them into a ball with a fist.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/particle-orb/web/)

A hand-tracked 3D particle playground. MediaPipe Hands reads your palm position and fist state; Three.js renders up to 30k spring-physics particles with additive glow.

## Gestures

| Gesture | Effect |
|---|---|
| ✋ Open hand | Push / scatter particles |
| ✊ Fist | Pull particles into a tight ball (with turbulence) |
| 🖐️ Move palm | Steer the force field in 3D |

## Extras

- **Shapes:** 🌐 Sphere · ❤️ Heart · 📦 Cube · 🌀 Spiral
- **Settings panel:** particle count, push/pull force, radius, return speed, sensitivity
- **📱 Open on phone:** QR button — scan & play on mobile instantly
- FPS counter, additive-blend glow sprites

## Tech

MediaPipe Hands (CDN) · Three.js (import map) · single-file, no build step.
