# Hackatom — Agriculture and energy concept website

A team presentation website for an agriculture and energy concept, with maps, visual pages, charts and 3D assets.

**Status:** Prototype or proof of concept. Source reviewed on 29 November 2026 at `efcecd8eed87`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md) · [Earlier project reference](docs/project-reference.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [src/App.jsx](src/App.jsx) | Routes for concept pages |
| [src/pages](src/pages) | Presentation content |
| [src/pages/Contact.jsx](src/pages/Contact.jsx) | Local-only contact form |
| [src/three/MyModel.jsx](src/three/MyModel.jsx) | 3D model component |
| [public/images](public/images) | Presentation assets |
| [package.json](package.json) | Build scripts and dependencies |

**Stack:** React, Vite, JavaScript, React Router, Leaflet, Chart.js, Three.js.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

Use the tracked npm lockfile. This is a browser frontend; no backend or database service is demonstrated by the inspected default-branch tree.

```powershell
npm.cmd ci
npm.cmd run build
npm.cmd run dev
```

## Verification

Build and lint scripts exist; no automated test script is defined. Check routing, map loading, responsive pages and asset behavior manually.

Runtime tests were not rerun for this repository during the documentation audit. Commands and source paths were checked against the snapshot; environment-dependent behavior remains unverified.

## Known limitations

- The contact form logs input and shows a success alert without sending a request.
- Rendered power/agriculture concepts are not proof of deployed infrastructure.
- Individual contribution and the relationship between master and dev need explicit attribution.

## Proposed next step

Add a precise contribution statement and a short walkthrough; no backend is necessary just to improve this case study.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.
