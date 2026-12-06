# Geometry Visualizer

**Live App:** https://dboss212121.github.io/Geometry-Visualizer/

An interactive WebGL MilkDrop-inspired geometry & shader visualizer with real-time feedback warping, smooth preset morphing, HSV color spectrum controls, pointer steering, and live Web Audio reactivity.

Migrated from Google Apps Script to standalone GitHub Pages hosting so browser Web Audio capture APIs (`getUserMedia` and `getDisplayMedia`) run directly without iframe sandbox restrictions.

## Features

- **6 Pure-Shader Visual Themes:**
  - **INSANE MODE** — Hyperbolic spiral folds, rose interference & multi-warp
  - **Kaleido Melt** — Mirror fold + MD3 wires
  - **Hex Diamond Fold** — Honeycomb warp + burn
  - **Starburst Rays** — Sharp radial beams + wires
  - **Sacred Rings** — Concentric harmonic waves
  - **Pure MD3 Swirl** — No mirror, raw feedback
- **Smooth Morph / Evolve Mode:** Toggle gradual evolution across Visuals, Speed, and Color with an adjustable morph rate (`0–0.50`).
- **Color Wheel & Spectrum Controls:** Interactive HSV color wheel, spectrum spread (single hue to full rainbow), and color cycle speed (`0–0.60x`).
- **Geometry & Performance Controls:** Mirror folds (`0–12`), geometry speed (`0–0.50x`), wire & fold gain, and dynamic render scale (`0.30x–0.70x`).
- **Mouse / Touch Steering:** Enable or disable pointer warping, toggle X/Y axis inversion, and adjust impact (`0.1x–10x`). Click/tap the canvas or press any key (except `Esc`) to trigger a random shift.
- **Web Audio Reactivity:** Capture a microphone/virtual audio cable (`getUserMedia`) or browser tab/screen audio (`getDisplayMedia`), select a specific input device, adjust audio impact, and route energy to Warp & Zoom, Wires & Folds, Color Undulation, or Morph Drift.

## Running Locally

Browsers require a secure context (`https://` or `http://localhost`) for Web Audio capture (`getUserMedia` / `getDisplayMedia`). Serve the directory with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.
