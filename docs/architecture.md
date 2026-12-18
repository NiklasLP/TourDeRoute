# Architecture

## Initial decisions

Use a single React + TypeScript frontend, bundled with Vite. Three.js is the rendering engine; React Three Fiber integrates its scene graph with React; Drei supplies reusable scene functionality. GSAP is available for cinematic sequencing.

Start as a client-side app. Do not introduce a backend, database, mapping service, state-management framework or authentication system until a milestone demonstrates a need.

## Intended boundaries

Introduce these modules only as their functionality is implemented:

| Module | Responsibility |
| --- | --- |
| `src/scene/` | 3D canvas, terrain, routes, cyclist, cameras and lighting |
| `src/data/` | Typed geographic inputs, route metadata, attribution and provenance |
| `src/features/` | Stage exploration, spectator content and future itinerary state |
| `src/components/` | Reusable accessible interface components |

Keep source geography independent of the stylised visual representation. Geographic inputs should retain longitude, latitude, source, status and elevation where available. Projection into local scene coordinates belongs in a dedicated transformation layer. Do not invent 2027 route details.

## Performance

Start with a small scene and a simple camera. Reuse geometries/materials, load assets on demand, use instancing or level of detail when profiling justifies it, and establish an asset budget before scaling to France.

## Assets and data

Track licenses and attribution for every third-party dataset, model, font and image. Add a dedicated source registry when real assets arrive. Do not commit credentials; client-side environment variables are not suitable for secrets.
