# Create with AI

**A curated collection of browser-first AI experiences.**

Create with AI is a web-only playground for expressive camera, hand, face and shader experiments. Every experience opens instantly in a browser, works on desktop and mobile, and includes a QR handoff so a desktop session can move to a phone in one scan.

## Live collection

| Experience | What it is | Open |
|---|---|---|
| **Prism Frame** | A gesture-controlled portal camera: bend the image with a fist, compose a two-hand frame, and choose Prism, Aurora or Rift inside it. | [Launch](https://cafermutluozkan.github.io/Create-with-AI/projects/portal-lens/web/) |
| **Upside Down Cam** | Raise both hands to transform a live scene with cold grading, spores, creeping edges and a cinematic gate transition. | [Launch](https://cafermutluozkan.github.io/Create-with-AI/projects/upside-down-cam/web/) |
| **Avatar Hands** | Select Fire, Lightning, Water, Ice or Nature and emit it from each tracked index fingertip. | [Launch](https://cafermutluozkan.github.io/Create-with-AI/projects/avatar-hands/web/) |
| **Particle Orb** | A hand-controlled 3D particle sculpture with shape presets and force fields. | [Launch](https://cafermutluozkan.github.io/Create-with-AI/projects/particle-orb/web/) |
| **Face Parallax** | A responsive wireframe room that shifts with your head position. | [Launch](https://cafermutluozkan.github.io/Create-with-AI/projects/face-parallax-wallpaper/web/) |

## Product principles

- **Browser first:** no install, account or local setup for the public experiences.
- **Mobile ready:** camera permissions, touch-sized controls and QR handoff are part of the flow.
- **Original effects:** references inform interaction patterns; the visual language and effect systems are built for this collection.
- **Private by default:** camera frames stay in the browser unless a future experience explicitly says otherwise.

## A typical flow

1. Open an experience from the collection.
2. Choose **Try demo** to preview without a camera, or start the camera.
3. Use the gesture or touch control shown in the scene.
4. On desktop, open **QR / phone** to continue on a mobile device.
5. Record the result when the experience supports capture.

## Project structure

```text
projects/<experience>/
├── README.md
└── web/
    └── index.html
```

The repository keeps earlier experiments and source stubs for history, but they are not part of the public product navigation. The public surface is web-only.

## Contributing

Add a focused browser experience under `projects/<experience>/web/`, include a demo mode, responsive camera flow, inline error state, and a QR handoff. Keep the first screen usable rather than explanatory.

## License

MIT. See [LICENSE](LICENSE).
