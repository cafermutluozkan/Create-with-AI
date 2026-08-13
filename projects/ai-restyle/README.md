# 🎨 AI Restyle

> Upload a short clip — get it back as anime, claymation, 3D animation or watercolor. Free GPU, no paid API.

[![Kaggle](https://img.shields.io/badge/📓_Kaggle-Run-20BEFF)](https://www.kaggle.com/code)
[![Colab](https://img.shields.io/badge/📓_Colab-Run-F9AB00)](https://colab.research.google.com/github/cafermutluozkan/Create-with-AI/blob/main/projects/ai-restyle/notebook/ai-restyle.ipynb)

This is the **📓 notebook door** of Create with AI — the free, open-source answer to paid video-restyle APIs.

## How it works

- **Model:** Wan2.1-**VACE**-1.3B — ControlNet-style video-to-video (preserves your motion, changes the style)
- **Engine:** [Wan2GP](https://github.com/deepbeepmeep/Wan2GP) — built for "GPU-poor" machines, fits a free T4
- **UI:** Gradio web UI with a public link — works from your phone too

## Run it

1. Open [`notebook/ai-restyle.ipynb`](notebook/ai-restyle.ipynb) on **Kaggle** (GPU T4 + Internet ON) or **Colab** (T4)
2. Run All → wait for the Gradio public URL
3. Select **Vace 1.3B** → **Video-to-Video** → upload clip → style prompt → Generate

## Style prompts to try

`3D animated movie style` · `anime style, cel shaded` · `claymation, stop motion look` · `watercolor painting` · `cyberpunk neon style`

## Combo ideas 🔗

- Record a clip in [Portal Lens](../portal-lens/) → restyle it here → composite the AI world inside the finger frame
- Restyle your [Upside Down Cam](../upside-down-cam/) recording for full horror-grade decay
