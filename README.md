# Geometry Visualizer

**Live App:** https://dboss212121.github.io/Geometry-Visualizer/

An interactive WebGL geometry & shader visualizer with **12 one-click scene presets**, **33 pure-shader visual themes**, collapsible category cycling, mobile GPU optimization, isotropic aspect-ratio rendering, HSV color spectrum controls, pointer/touch steering, and live Web Audio reactivity.

Migrated from Google Apps Script to standalone GitHub Pages hosting so browser Web Audio capture APIs (`getUserMedia` and `getDisplayMedia`) run directly without iframe sandbox restrictions.

## Features

- **12 One-Click Curated Presets (Presets Tab):** Instant full-scene modes (`Chill Galaxy`, `Hyper Flower`, `Rolling Waves`, `Pure Beat Pulse`, `Neon Warp Drive`, `Northern Dreams`, `Crystal Prism`, `Cyber Rave`, `Liquid Coral`, `Fractal Odyssey`, `Gothic Vault`, `Endless Journey`) that configure theme, color palette, symmetry, speed, morphing, and audio reactivity together.
- **33 Pure-Shader Visual Themes in 6 Collapsible Categories** (with per-category Cycle checkboxes & `‹` / `›` or Left/Right arrow navigation):
  - **Fractals & 3D (5):** `INSANE MODE`, `3D Mandelbox`, `Julia Orbit`, `3D Wire Torus`, `Hyper Tunnel`
  - **Geometric & Architecture (5):** `Hex Diamond Fold`, `Laser Cathedral`, `Möbius Matrix`, `Truchet Circuitry`, `Voronoi Mitosis`
  - **Kaleido & Crystal (5):** `Kaleido Melt`, `Starburst Rays`, `Sacred Rings`, `Pure Liquid Swirl`, `Crystal Palace`
  - **Organic & Plasma (5):** `Reaction Maze`, `Acid Lightning`, `Aurora Curtains`, `Ferrofluid Spikes`, `Neon Dunes`
  - **Cosmic & Waveforms (4):** `Supernova Quasar`, `Spirograph Laser`, `Firefly Swarm`, `Interference Moiré`
  - **Martin (9):** `Tunnel Race`, `Hardcore Mix`, `Massif Central`, `Pixies Party`, `Polar Lights`, `Purple Pulsator`, `Pimped Caleidoscope`, `Sphery Tales`, `Stratospheric`
- **Mobile & Aspect-Ratio Optimized:**
  - True isotropic circular coordinate space prevents stretching/oval shearing on portrait phones and ultrawide monitors.
  - Auto-detected **Mobile / Lite GPU Mode** (toggleable in the Controls tab) caps DPR at `1x`, caps internal FBO resolution, uses faster 4-tap blur & lighter raymarch/Sobel steps, caches WebGL uniform locations, skips inactive shader evaluation when not morphing, and pauses when hidden.
- **Smooth Morph / Evolve Mode:** Gradually evolves across Visuals, Speed, and Color within your checked theme categories (`0–0.50` rate).
- **Color Wheel & Spectrum Controls:** Interactive HSV color wheel, spectrum spread (single hue to full rainbow), and color cycle speed (`0–0.60x`).
- **Geometry & Performance Controls:** Mirror folds (`0–12`), geometry speed (`0–0.50x`), wire & fold gain, and dynamic render scale (`0.25x–0.70x`).
- **Mouse / Touch Steering:** Enable/disable steering, toggle X/Y axis inversion, and scale impact (`0.1x–10x`). Tap/click the canvas or press a key for a random shift, or use Left/Right arrows to step through themes.
- **Web Audio Reactivity (Output & Input Modes):** Switch via radio buttons between **Output (Listening)** (Tab / System Audio via browser picker, direct loopback devices like Stereo Mix / BlackHole / VB-Cable, or local MP3/WAV/M4A file playback) and **Input (Mic / Line)** (any microphone or line-in device). Both modes share identical controls: live audio energy meter, Audio Impact Amount (`0–2.50x`), and routing checkboxes for Warp & Zoom, Wires & Folds, Color Undulation, and Morph Drift.

## Running Locally

Browsers require a secure context (`https://` or `http://localhost`) for Web Audio capture (`getUserMedia` / `getDisplayMedia`). Serve the directory with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.
