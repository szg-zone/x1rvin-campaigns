# x1rvin-campaigns

Standalone **Campaigns** showcase for **Sharvin Tejasvi**'s portfolio — a monumental stage cycling through 15 campaign pieces with kinetic background typography and crop-bleed readouts.

- **Live site:** https://szg-zone.github.io/x1rvin-campaigns/
- **Main portfolio:** https://szg-zone.github.io/x1rvin/

## Highlights

- **Monumental stage (`#stage-canvas`):** Full-viewport showcase frame with oversized background headline typography and smooth transitions.
- **Crop-bleed readout:** Live dimension/aspect indicator (`NATIVE`) with background bleed preview.
- **Playback controls:** `Prev` / `Next` buttons, arrow controls, `Auto` playback toggle, and `Open original` link per campaign.
- **Static fallback layer:** Image fallback renders cleanly if canvas/WebGL rendering is unavailable.

## Structure

```text
.
├── .nojekyll      # Serve static files directly on GitHub Pages
├── data.js        # Campaign dataset
├── index.html     # Complete page markup, styles, and stage logic
├── thumbs/        # Shared thumbnail assets (44 files)
└── vendor/        # Vendored Flip, GSAP, Observer, SplitText, and Three.js
```

## Local Preview

```bash
python -m http.server 4181
```

Open `http://127.0.0.1:4181` in your browser.

## Deployment

Hosted as a static GitHub Pages site from the `main` branch (`szg-zone/x1rvin-campaigns`).
