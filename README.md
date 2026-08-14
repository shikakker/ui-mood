# UI Mood — custom scrollbar experiment

A small historical HTML/CSS experiment exploring a custom vertical scrollbar for a fixed-height content panel.

The original artifact is preserved as `scroll UI.html`. It contains a 200×200 px scrollable block and WebKit scrollbar pseudo-element styling.

## Modern demo

`index.html` turns the isolated snippet into a reviewable UI micro-interaction case with:

- semantic document structure;
- responsive layout;
- a realistic content sample;
- visible keyboard focus;
- standards-based `scrollbar-color` / `scrollbar-width` fallback;
- WebKit scrollbar styling;
- light/dark theme support;
- a compact comparison between native and custom scrolling.

Open `index.html` directly in a browser or serve the directory with any static HTTP server.

## Scope

This is intentionally a **UI/CSS experiment**, not a full application. No backend, framework, authentication or data layer is required to complete its purpose.

## Validation

Run:

```bash
npm test
```

The dependency-free Node check verifies required demo files and the accessibility/cross-browser markers used by the modern example. GitHub Actions runs the same check.

## Historical source

`scroll UI.html` remains unchanged for provenance.
