# Architecture

Reviewed 29 November 2026 at `efcecd8eed87`.

A team presentation website for an agriculture and energy concept, with maps, visual pages, charts and 3D assets.

## Component and data flow

```mermaid
flowchart LR
  U["Browser"] --> R["React Router"] --> P["Concept pages"]
  P --> M["Map and chart components"]
  P --> A["Static assets and 3D model"]
```

- [src/App.jsx](../src/App.jsx) — Routes for concept pages.
- [src/pages](../src/pages) — Presentation content.
- [src/pages/Contact.jsx](../src/pages/Contact.jsx) — Local-only contact form.
- [src/three/MyModel.jsx](../src/three/MyModel.jsx) — 3D model component.
- [public/images](../public/images) — Presentation assets.
- [package.json](../package.json) — Build scripts and dependencies.

## Runtime and dependencies

React, Vite, JavaScript, React Router, Leaflet, Chart.js, Three.js.

Use the tracked npm lockfile. This is a browser frontend; no backend or database service is demonstrated by the inspected default-branch tree.

## Boundaries and limitations

- The contact form logs input and shows a success alert without sending a request.
- Rendered power/agriculture concepts are not proof of deployed infrastructure.
- Individual contribution and the relationship between master and dev need explicit attribution.

See [security](security.md) for trust boundaries and [design decisions](design-decisions.md) for trade-offs.
