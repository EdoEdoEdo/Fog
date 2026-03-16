# Fog

A WebGL fragment shader experiment — animated fog reacting to the cursor as a light source.

**[Live demo →](https://www.edoedoedo.it/experiments/fog/)**

![Fog](preview.png)

---

## What it is

A fullscreen fog simulation rendered entirely in a GLSL fragment shader. The cursor acts as a point light moving through the mist — illuminating nearby particles and pushing the fog slightly. The *FOG* title dims and brightens as the light passes over it.

---

## How it works

**Fog** — Fractional Brownian Motion (FBM, 6 octaves) generates a volumetric noise field that drifts horizontally and slightly upward over time. Three independent fbm layers at different speeds create organic, non-repeating movement.

**Light** — The cursor position is passed as a uniform to the fragment shader. A radial falloff function computes brightness per-pixel, compositing a near-white lit layer over the dim ambient fog.

**FOG text** — Rendered via an SVG `feTurbulence` + `feDisplacementMap` filter applied to a DOM element. The displacement scale and animation speed react to cursor proximity — the closer the light, the more the letters waver.

**Touch** — `touchmove` maps directly to the same mouse uniforms, so the full interaction works on mobile.

---

## Tech

- **WebGL** — fragment shader, fullscreen quad, no library
- **GLSL FBM** — 6-octave value noise with rotation matrix
- **SVG filters** — `feTurbulence` + `feDisplacementMap` for text distortion
- **Vanilla JS** — zero dependencies, zero build step
- **Single file** — everything in `index.html`

---

## Run locally

```bash
python -m http.server 8080
# then open http://localhost:8080
```

Or just drag `index.html` into a browser — no server needed since there are no external asset fetches.

---

## Part of

More experiments at [edoedoedo.it](https://www.edoedoedo.it)
