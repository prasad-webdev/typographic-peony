<div align="center">

<br />

<img src="assets/preview.png" alt="Typographic Peony — 3D Love Words Flower" width="760" />

# 🌹 Typographic Peony — The Language of Love

### *117 Languages · ~22,000 Sentences · Zero 3D Models · Pure Code*

> *"Every petal, leaf, sepal, and stem is made solely of sentences that mean **'I love you'**. Remove the text, and nothing remains."*

<p>
  <a href="https://prasad-webdev.github.io/typographic-peony/">
    <img src="https://img.shields.io/badge/🌹_Live_Demo-Watch_It_Bloom-f43f8e?style=for-the-badge&labelColor=0b0509" alt="Live Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Languages-117-f43f8e?style=for-the-badge&labelColor=0b0509" alt="117 Languages" />
  <img src="https://img.shields.io/badge/Three.js-0.169-ff6ea8?style=for-the-badge&logo=threedotjs&logoColor=white&labelColor=0b0509" alt="Three.js" />
  <img src="https://img.shields.io/badge/React_Three_Fiber-8.18-e11d74?style=for-the-badge&logo=react&logoColor=white&labelColor=0b0509" alt="React Three Fiber" />
  <img src="https://img.shields.io/badge/GSAP-3.15-4ade80?style=for-the-badge&logo=greensock&logoColor=white&labelColor=0b0509" alt="GSAP" />
  <img src="https://img.shields.io/badge/GLSL-Custom_Shaders-ff85b3?style=for-the-badge&labelColor=0b0509" alt="GLSL Shaders" />
  <img src="https://img.shields.io/badge/Vite-5.4-c084fc?style=for-the-badge&logo=vite&logoColor=white&labelColor=0b0509" alt="Vite" />
</p>

<p>
  <code>I Love You</code> · <code>मैं तुमसे प्यार करता हूँ</code> · <code>Je t'aime</code> · <code>愛してる</code> · <code>사랑해</code> · <code>أحبك</code> · <code>Σ' αγαπώ</code> · <code>我爱你</code>
</p>

</div>

---

## ✨ What Makes It Special

- **No Mesh. Only Words.** — There is no flower geometry file (`.glb` / `.obj`). Invisible mathematical curves and surfaces guide **one `InstancedBufferGeometry`** drawn in **2 GPU draw calls** (solid glyphs + additive neon glow).
- **117 Native Scripts, Properly Shaped** — Each phrase is rendered once by the browser's own text shaper into a single `4096px`-wide WebGL texture atlas, preserving Devanagari conjuncts, Arabic ligatures, Nastaliq Urdu, Tamil, Thai, Khmer, and CJK scripts.
- **Charged Electric Bloom** — Sentences drift in from the dark along curved Bezier paths glowing **neon green** (stem & leaves) or **hot pink** (petals), before cooling into velvety raspberry, magenta, blush, and champagne tones.
- **Black Lacquer Mirror Floor** — A planar `MeshReflectorMaterial` surface with subtle procedural noise ripples, radial contact shadows, and warm drifting dust motes.

---

## 🎬 The 30-Second Bloom Choreography

One master GSAP timeline (`src/animations/growthTimeline.js`) animates the flower and camera together before handing control to you:

| Timestamp | Stage | Visual Choreography |
| :---: | :--- | :--- |
| **`0s – 5s`** | **Genesis** | Warm dust motes awaken; a tiny closed bud of sentences forms on a rising stem. |
| **`5s – 10s`** | **Ascent** | The stem curves upward; sepals and three veined leaves unfold outward. |
| **`10s – 16s`** | **Awakening** | Outer peony petals uncurl one by one around their hinges along a golden-angle spiral (`137.5°`). |
| **`16s – 23s`** | **Heart of the Rose** | Inner petals assemble and bloom; the dual-arm spiral centre forms. |
| **`23s – 27s`** | **Full Bloom** | Gentle breathing sway kicks in as the camera pulls back for the full silhouette. |
| **`27s – 30s`** | **Mirror Reveal** | Final wide framing over the black lacquer reflection, then **free orbit** unlocks. |

---

## ⚙️ Architecture: From Text to Living Petal

```text
languageData.json (117 phrases)
        │
        ▼
  textAtlas.js ──────────► 2D Canvas Texture Atlas (4096px shelf-packed)
        │
        ▼
  petalCoordinates.js ───► Invisible Guides (Stem, 3 Leaves, 5 Sepals, 72 Petals, 2 Spiral Domes)
        │
        ▼
  typographyPlacement.js ► Lays words end-to-end & packs 12 GPU InstancedBufferAttributes
        │
        ▼
  wordShaders.js ────────► Vertex flight, hinge unfolding, surface bending, lighting + glow pass
```

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/prasad-webdev/typographic-peony.git
cd typographic-peony

# 2. Install dependencies (Node.js 18+)
npm install

# 3. Launch the experience
npm run dev
```

Open the local URL printed in your terminal (usually `http://localhost:5173`).

### 📦 Build for Production

```bash
# Standard Vite bundle
npm run build

# Single self-contained HTML file (assets & fonts inlined)
npm run build:single
```

---

## 🎮 Interactive Controls & Dev URL Flags

| Action / Flag | Effect |
| :--- | :--- |
| **Drag** | Orbit around the bloom *(after 30s animation)* |
| **Scroll** | Zoom right into individual petals to read every language |
| **Press `R`** | Replay the 30-second growth animation from `0s` |
| `?seek=18&pause` | Jump to any second (e.g. `18s`) and freeze the frame |
| `?view=21,236,5,0.6` | Lock camera to custom `radius,azimuth,elevation,targetY` |

---

<details>
<summary>🎨 <b>Customization Guide (Colors, Petals, Density, Languages)</b></summary>

<br />

| What to tweak | Where to edit |
| :--- | :--- |
| **Add your own phrase / language** | `src/utils/languageData.json` |
| **Petal count & phyllotaxis** | `NP = 72` loop in `src/utils/petalCoordinates.js` |
| **Neon glow colors** | `vNeon` in `src/shaders/wordShaders.js` |
| **Sentence density** | `density` option in `src/App.jsx` *(phones auto-use `0.6`)* |
| **Timing & camera path** | `src/animations/growthTimeline.js` |
| **Mirror floor & shadows** | `src/components/ReflectiveFloor.jsx` |

</details>

<details>
<summary>🔤 <b>Font Setup (System Fonts vs. Exact Subset Noto Fonts)</b></summary>

<br />

- **Default (Option A):** `src/fonts/manifest.json` is `[]`, using the fonts installed on your OS (Windows & macOS cover nearly all 117 scripts natively).
- **Exact Subset Fonts (Option B):** Install `fonttools` & `brotli` in Python, download the `@fontsource/*` packages listed in `tools/build_fonts.py`, and run:
  ```bash
  python tools/build_fonts.py <extracted-fontsource-dir>
  ```

</details>

<details>
<summary>🗂️ <b>Project Structure</b></summary>

<br />

```text
├── .github/workflows/deploy.yml   # Auto-deploy live demo to GitHub Pages
├── assets/preview.png             # README preview image
├── index.html
├── package.json
├── vite.config.js
├── tools/
│   └── build_fonts.py             # Optional Noto/Cormorant subsetter
└── src/
    ├── App.jsx                    # Font loading, atlas, flower build & Canvas
    ├── main.jsx
    ├── styles.css
    ├── animations/
    │   └── growthTimeline.js      # 30s GSAP timeline
    ├── components/
    │   ├── CameraController.jsx   # Scripted camera → OrbitControls
    │   ├── Experience.jsx         # Lights, fog, Bloom, Vignette
    │   ├── ParticleSystem.jsx     # Floating dust motes
    │   ├── ReflectiveFloor.jsx    # Lacquer mirror & contact shadows
    │   └── TypographyFlower.jsx   # 2-pass instanced renderer
    ├── fonts/
    │   └── manifest.json
    ├── shaders/
    │   └── wordShaders.js         # Custom GLSL vertex & fragment shaders
    └── utils/
        ├── fonts.js
        ├── languageData.json      # "I love you" in 117 languages
        ├── petalCoordinates.js    # Parametric flower blueprint
        ├── textAtlas.js           # 2D canvas glyph atlas
        └── typographyPlacement.js # Line layout & GPU attribute packer
```

</details>

---

<div align="center">


*Made with Three.js, GLSL, and 117 ways to say I love you.*

</div>
