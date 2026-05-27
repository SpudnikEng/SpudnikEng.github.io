# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This repository contains static HTML/CSS/JS HMI (Human-Machine Interface) UI mockups for Spudnik agricultural harvester equipment. There is no backend, no database, and no build pipeline. The primary project is `HarvesterUI/` (model 7040); other directories (`Harvester6844UI/`, `BBL1000_UI/`, `6844/`) are additional mockup variants.

### Running the dev server

The main development server uses `http-server` on port 8080 from the `HarvesterUI/` directory:

```bash
cd HarvesterUI && npx http-server . -p 8080
```

Or equivalently: `npm start` from `HarvesterUI/`.

The app is then available at `http://localhost:8080/index.html`.

### Key notes

- There is no build step. All files are served as-is.
- There is no test suite or linter configured in this repository.
- The UI requires being served over HTTP (not file://), because it uses `fetch()` to load `config.json` at runtime.
- The viewport is fixed at 1280px width (designed for touchscreen operator panels).
- `config.json` in `HarvesterUI/` defines the engine-driven UI components; `engine.js` and `components.js` render them dynamically.
