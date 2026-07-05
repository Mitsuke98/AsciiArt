# ASCII Art Generator

A browser-based tool that converts an uploaded image into ASCII art. The user
adjusts image filters and ASCII parameters with live preview, then exports the
result three ways: copy as text, download as `.txt`, or download as `.png`.

This repository currently contains **planning and specification documents only**.
No application code has been written yet. The docs are designed to be handed to
a coding agent (e.g. Claude Code) one build-step at a time.

---

## What this tool does (one-paragraph summary)

Input an image → adjust parameters (brightness, contrast, dithering, character
ramp, etc.) with a live preview → export the ASCII result as clipboard text, a
text file, or a rendered PNG. All processing happens client-side in the browser
using `<canvas>`; there is no backend.

---

## Repository structure

```
ascii-art-tool/
├── README.md                      ← you are here
├── docs/
│   ├── PRD.md                     ← product requirements (what & why)
│   ├── FEATURE_SPEC.md            ← exhaustive control list + ranges
│   ├── ARCHITECTURE.md            ← technical pipeline & data flow
│   ├── DEVELOPMENT_GUIDELINES.md  ← coding standards & constraints
│   └── BUILD_PLAN.md              ← ordered build steps (→ agent prompts)
├── src/
│   └── .gitkeep                   ← final index.html goes here
└── assets/
    └── .gitkeep                   ← sample images, icons, etc.
```

## How to use this scaffold

1. Read `docs/PRD.md` to understand the goal.
2. `docs/FEATURE_SPEC.md` and `docs/ARCHITECTURE.md` are the source of truth for
   *what* to build and *how it's structured*.
3. `docs/BUILD_PLAN.md` breaks the work into ordered, self-contained steps.
4. Each step in the build plan can be turned into a single prompt for a coding
   agent. The final deliverable is one file: `src/index.html`.

## Tech decisions (locked)

- **Single HTML file**, vanilla JavaScript, no framework, no build step.
- All image processing via `<canvas>` 2D context.
- Host-anywhere: GitHub Pages, Netlify, Vercel, or open the file directly.
