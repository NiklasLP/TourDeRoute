# Le Détour · TourDeRoute

Animated route exploration and travel planning for the 2027 Tour de France.

Le Détour is an interactive cycling and travel platform. Its eventual experience combines a stylised 3D landscape, animated cyclist, stage exploration and recommendations for spectators.

**Status:** project foundation. No confirmed stage routes or 3D scene have been implemented yet.

## Getting started

Install Git and Node.js 24 LTS (npm is included). Then:

```bash
git clone https://github.com/NiklasLP/TourDeRoute.git
cd TourDeRoute
npm ci
npm run dev
```

Open the local address printed by Vite (normally http://localhost:5173).

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run typecheck` | TypeScript checks |
| `npm run lint` | Static code checks |
| `npm run build` | Check types and create a production build |
| `npm run preview` | Preview the production build |
| `npm run check` | Lint and verify the production build |

Use `npm ci` for repeatable installs. When adding a dependency, run `npm install <package>` and commit both package files.

## Technology

- React and TypeScript — application and user interface
- Vite — development server and build tooling
- Three.js and React Three Fiber — browser-based 3D rendering
- Drei — reusable 3D controls and utilities
- GSAP — animation and cinematic sequencing

GeoJSON/GPX and optionally MapLibre will be introduced when geographic data and map integration are needed.

## Project structure

```text
src/          Application entry point and UI
docs/         Technical decisions and development roadmap
public/       Static assets when needed
.github/      Automated repository checks
```

See [Architecture](docs/architecture.md) and [Roadmap](docs/roadmap.md) for the next steps.

## Development workflow

Keep `main` working. Create a focused branch for each milestone or fix, run `npm run check`, then open a pull request.

```bash
git switch main
git pull --ff-only
git switch -c feature/first-3d-scene
```

Do not commit API keys, personal data or third-party assets without permission. The platform is an independent fan project and is not an official Tour de France product.
