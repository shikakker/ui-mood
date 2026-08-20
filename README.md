# UI Mood — Custom Scrollbar Experiment

Historical single-file HTML/CSS experiment for a vertically scrollable content block with a custom WebKit scrollbar.

This repository is a small UI implementation artifact, not a complete application or product.

## Source

The repository contains one original demo file:

```text
scroll UI.html
```

The file defines a `.myBox` element with:

- a fixed `200px × 200px` viewport;
- vertical overflow scrolling;
- hidden horizontal overflow;
- a `10px` custom scrollbar;
- light scrollbar track;
- rounded scrollbar thumb;
- darker thumb state on hover.

All styling is embedded directly in the HTML document. There is no JavaScript, framework, package manager, backend, API, database, or build step in the preserved source.

## Preview

Because the demo is self-contained, you can open `scroll UI.html` directly in a browser.

For a local HTTP preview you can also run:

```bash
python -m http.server 8000
```

and open the encoded file path from the local server.

## Browser compatibility

The custom scrollbar styling uses the historical `::-webkit-scrollbar`, `::-webkit-scrollbar-track`, and `::-webkit-scrollbar-thumb` pseudo-elements.

Those selectors are browser-engine-specific and should not be treated as a cross-browser scrollbar design system. A modern implementation should test current browser support and provide acceptable fallback behavior when custom scrollbar selectors are unavailable.

## Portfolio boundary

What this repository demonstrates:

- basic HTML/CSS implementation;
- overflow behavior;
- custom scrollbar styling;
- hover-state styling;
- a compact historical UI experiment.

What it does **not** demonstrate:

- a complete product;
- application architecture;
- JavaScript interaction logic;
- React or another frontend framework;
- backend engineering;
- AI functionality.

For portfolio use, classify it as an **early UI/CSS experiment** rather than a standalone product case.

## Current status

**Preserved historical UI experiment.** The source is intentionally minimal and can be previewed without installing dependencies.

## License

No repository-wide license is assumed. Reuse should account for any third-party material that may be introduced if this experiment is incorporated into a larger project.