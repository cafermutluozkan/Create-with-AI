# 🔦 Upside Down Cam

> Raise both hands — a gate opens and your world decays into the Upside Down. Wave a hand to escape back.

[![Web Demo](https://img.shields.io/badge/🌐_Web_Demo-Open-blue)](https://cafermutluozkan.github.io/Create-with-AI/projects/upside-down-cam/web/)

A Stranger-Things-style camera portal, running **100% in the browser** — no paid API, no server. Works on phones too.

## The experience

| Step | What happens |
|---|---|
| 🙌 **Both hands up (hold 0.6s)** | The gate opens — red lightning flash, screen shake, reality cracks |
| 🌫️ **The Upside Down** | Cold blue grade, creeping vines from the edges, drifting spores, light flicker, distant lightning |
| 👋 **Fast wave** | You escape back to the real world |
| ⏺️ **Record** | One-tap MP4/WebM export — TikTok/Reels ready |
| 📱 **QR hand-off** | Scan on desktop, play on your phone |

## Tech

MediaPipe Hand Landmarker (gesture triggers) + a single WebGL fragment shader (procedural fbm vines, hash-based spores, color grading, flicker). Single-file static site, zero build step.

*Fan project — not affiliated with Netflix or Stranger Things.*
