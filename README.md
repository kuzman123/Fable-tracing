# Fluid Raytracing Sandbox

A single-file, zero-install GPU fluid sandbox: real 3D fluid simulation with raytraced rendering, running entirely in the browser via WebGPU.

## Run it

Open `fluid_sandbox.html` in Chrome, Edge, or Firefox (any WebGPU-capable browser). No server, no install, no network — double-click and play.

## Modes

- **Ink** — colored dye in a 3D Eulerian simulation (MacCormack advection, vorticity confinement, Jacobi pressure solve), rendered with volumetric raymarching: single scattering, self-shadowing, colored shadows, 8 palettes.
- **Fire** — temperature-driven buoyant flame with blackbody emission and a persistent emitter.
- **Water** — FLIP/PIC particle simulation (~600k particles, red-black SOR pressure solve, density-drift correction), rendered as a raytraced isosurface: Fresnel reflection, refraction with depth-tinted absorption, and light-space **caustics** projected on the floor.

## Controls

| Input | Action |
|---|---|
| Left-drag | Stir / inject (pour stream in water mode with Pour on) |
| Right-drag | Orbit camera |
| Wheel | Zoom |
| Arrow keys | Tilt gravity (water sloshes, eases back upright) |
| Panel | Mode, brush, physics sliders, light/exposure/bloom, palettes, presets, quality tier, pause/step/reset |

## Tech

One HTML file, all WGSL/JS/CSS inline. WebGPU compute for both engines; HDR pipeline with bloom and ACES tonemapping; dynamic resolution scaling; deterministic `window.__fluidDebug.tick(n)` harness for automated verification.

Design spec and the fully-evidenced implementation plan live in [docs/superpowers/](docs/superpowers/).
