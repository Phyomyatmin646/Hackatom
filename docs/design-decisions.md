# Design decisions

## Evidence and interpretation

Observed design uses a static frontend for communicating a concept. Retrospective trade-off: simple hosting, but presentation should be distinguished from implemented operational systems.

## Source anchors

- [src/App.jsx](../src/App.jsx) — Routes for concept pages.
- [src/pages](../src/pages) — Presentation content.
- [src/pages/Contact.jsx](../src/pages/Contact.jsx) — Local-only contact form.
- [src/three/MyModel.jsx](../src/three/MyModel.jsx) — 3D model component.
- [public/images](../public/images) — Presentation assets.
- [package.json](../package.json) — Build scripts and dependencies.

## Trade-offs visible in the implementation

- The contact form logs input and shows a success alert without sending a request.
- Rendered power/agriculture concepts are not proof of deployed infrastructure.
- Individual contribution and the relationship between master and dev need explicit attribution.

## Proposed improvement

Add a precise contribution statement and a short walkthrough; no backend is necessary just to improve this case study.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
