# TourDeRoute — contributor instructions

Le Détour is an independent interactive 3D cycling and travel experience, initially centred on the 2027 Tour de France.

- Build in small, independently testable milestones; prioritise the current milestone over speculative features.
- Prioritise visual quality, responsiveness and browser performance.
- Use React, TypeScript, Vite, Three.js, React Three Fiber and Drei. GSAP is available for cinematic motion. Reconsider dependencies when justified.
- Keep geographic and stage data separate from scene rendering and UI.
- Record data sources, asset licenses and assumptions. Distinguish confirmed routes from fictional or provisional data.
- Prefer small, composable modules. Do not introduce backend services or large dependencies without a concrete reason.
- Run `npm run check` before proposing changes and update relevant documentation when decisions change.
- Never commit secrets, generated build outputs, installed dependencies or unlicensed assets.
