# Lily Point-Lines (`flowers`)

> A procedural 3D WebGL point-cloud and fine-line lily sculpture with organic breathing animation, sparkle grains, and interactive pointer parallax — built in a single zero-dependency HTML file.

[![WebGL](https://img.shields.io/badge/Graphics-WebGL-990000?logo=webgl&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)](pp.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Features

- **Procedural Petal & Leaf Geometry** — Generates curved lily petals, wilted accent petals, leaves, nectar centers, and spotted surface pigmentation mathematically in JavaScript.
- **Layered WebGL Rendering** — Renders three GPU buffer passes: solid point grains (`GL_POINTS`), subtle connecting filaments (`GL_LINES`), and animated hair-like fibers (`GL_LINES`).
- **Custom Vertex Shader Motion** — Smooth multi-octave trigonometric flow fields create continuous breathing wobble, surface ripples, and grain shimmer.
- **Interactive Controls** — Move the pointer to smoothly tilt the camera angle; press `Space` to pause or resume animation.
- **Single-File & Zero Dependencies** — No build tools, bundlers, or external libraries required.

---

## Controls

| Input | Action |
|---|---|
| Move Mouse / Pointer | Smoothly orbit/tilt the 3D scene |
| `Space` | Pause / Resume animation |

---

## Getting Started

```bash
git clone https://github.com/Chandrajitbiswascloud/flowers.git
cd flowers
```

Open [`pp.html`](pp.html) directly in any modern WebGL-capable browser (Chrome, Edge, Firefox, Safari).

---

## Project Structure

```text
.
├── pp.html     # Self-contained WebGL lily point-cloud sculpture
├── LICENSE     # MIT License
└── README.md   # Documentation
```

---

## Tech Stack

- HTML5 Canvas & WebGL (GLSL vertex/fragment shaders)
- Vanilla JavaScript (ES6+)
- CSS3

---

## Author

**Chandrajit Biswas** — [github.com/Chandrajitbiswascloud](https://github.com/Chandrajitbiswascloud)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
