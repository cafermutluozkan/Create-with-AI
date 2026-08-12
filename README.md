# 🎨 Create with AI

**A growing collection of AI projects you can run anywhere — in your browser, on free GPU notebooks, or locally on your PC. Even on your phone.**

Every project ships with three doors in:

| | Where | What runs there | Cost |
|---|---|---|---|
| 🌐 | **Web Demo** (GitHub Pages) | Small/medium models — via MediaPipe, Transformers.js, ONNX Runtime Web, WebGPU | Free, instant |
| 📓 | **Notebook** (Kaggle · Colab · Lightning AI) | Heavy models — video, 12B+ LLMs, image gen | Free GPU tier |
| 💻 | **Local** (Python CLI / app) | Batch work, offline use, privacy | Your hardware |

No paid servers. No lock-in. Fork it, learn from it, build on it.

---

## 🚀 Projects

| Project | What it does | 🌐 Web | 📓 Notebook | 💻 Local |
|---|---|---|---|---|
| 🌀 **Portal Lens** | A camera that speaks gestures — fist = liquid warp, two-hand frame = portal window, one-tap recording | [Demo](https://cafermutluozkan.github.io/Create-with-AI/projects/portal-lens/web/) | *coming soon* | *coming soon* |

> More projects on the way. Got an idea? [Open an issue](../../issues) or send a PR!

---

## 🧭 How to use a project

Each project lives under [`projects/`](projects/) and follows the same layout:

```
projects/<project-name>/
├── README.md      ← what it does + launch badges
├── web/           ← static site (open with any static server / GitHub Pages)
├── notebook/      ← .ipynb for Kaggle / Colab / Lightning AI
└── cli/           ← Python scripts for local & batch use
```

1. **Just want to try it?** Click the 🌐 Web badge — it runs in your browser, works on mobile too.
2. **Want the heavy model?** Click 📓 Kaggle/Colab — free GPU, one click, no setup.
3. **Want it offline?** Run the 💻 Python CLI on your own machine.

---

## 🧱 Templates

New projects are bootstrapped from [`templates/`](templates/):

- [`templates/project-readme.md`](templates/project-readme.md) — standard project page with badge blocks
- [`templates/notebook-template.ipynb`](templates/) — notebook skeleton with GPU check, Gradio UI pattern, OOM guard *(coming soon)*

---

## 🛠️ Tech stack per door

| Door | Common tools |
|---|---|
| 🌐 Web | MediaPipe · Transformers.js · ONNX Runtime Web · WebGPU · vanilla JS |
| 📓 Notebook | PyTorch · Gradio · Wan2GP/mmgp · diffusers |
| 💻 Local | Python · OpenCV · ffmpeg · Gradio |

---

## 🤝 Contributing

1. Fork the repo
2. `cp -r templates/ projects/my-new-project` and fill it in
3. Add your project to the table above
4. Open a Pull Request

Keep it free to run. Keep every door (web 📓 💻) open where possible.

## 📜 License

MIT — see [LICENSE](LICENSE).

---

*Built with ❤️ by [@cafermutluozkan](https://github.com/cafermutluozkan) — also see [free-ai-notebooks](https://github.com/cafermutluozkan/free-ai-notebooks), the free-GPU notebook collection.*
