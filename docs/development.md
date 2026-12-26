# Developing the comparison

## Run locally

Requires Node.js 22 or newer.

```sh
npm ci
npm run build
python3 -m http.server 8080 --bind 127.0.0.1 --directory dist
```

Open `http://127.0.0.1:8080/`. A remote phone or headset needs an HTTPS URL for supported motion/WebXR features. GitHub Pages provides the public HTTPS build.

```sh
npm run check
npm test
```

## GitHub Pages

Pushes to `main` run the workflow in [`.github/workflows/pages.yml`](../.github/workflows/pages.yml). It checks the source, runs core tests, builds `dist-pages/` and publishes only the static runtime assets. Pages must use **GitHub Actions** as its publishing source.

To verify the same build locally:

```sh
npm run build:pages
npm run check:pages
```

This public project has **no diagnostic log panel, log upload code or backend service**. Adding `?log=1` does not enable logging. It requires no Docker container, tunnel or application credentials.

## Project layout

| Path | Purpose |
| --- | --- |
| `src/` | Three.js scenes, optics, input, language and device assumptions |
| `public/` | HTML, styles and runtime image assets |
| `tests/` | Core geometry, display, input and UI logic tests |
| `scripts/` | Source and static-release checks |
| `build.mjs` | Browser bundles and static release output |
| `.github/workflows/pages.yml` | Build and Pages deployment |

Historical versions, screenshots, debug pages, private runtime records, deployment secrets and generated build output are excluded from this repository.

Device values and sources are recorded in [`src/device-data.js`](../src/device-data.js). Downloadable `parameters.json` is generated with each build.
