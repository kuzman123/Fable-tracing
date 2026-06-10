# Fluid Raytracing Sandbox — Design

**Date:** 2026-06-10
**Status:** Approved by Human Principal (chat, 2026-06-10); pending spec review
**Deliverable:** `fluid_sandbox.html` — one self-contained file in repo root

## 1. Goal

A locally hosted, visually stunning, deeply satisfying fluid-dynamics sandbox with raytraced rendering. Double-click the HTML file, it runs. Three switchable modes: **Ink**, **Fire**, **Water**.

## 2. Verified environment (evidence, 2026-06-10)

- GPU: NVIDIA GeForce RTX 3090 (driver 32.0.16.1047)
- Browsers: Chrome 149.0.7827.54, Firefox 150.0.1, Edge 149.0.4022.52 — all WebGPU-capable
- OS: Windows 10 (19045)

## 3. Constraints (governance)

- No package installs, no network access, no git commits, no file deletions without explicit Human Principal approval.
- `AGENTS.md`, `CLAUDE.md`, `memory.md` are never modified.
- No silent fallbacks: if WebGPU is unavailable, show a full-screen explanation card naming supported browsers. Do not degrade silently.

## 4. Architecture

**Single HTML file**, all CSS, JS, and WGSL inline (WGSL in template literals). Rationale: `file://` pages cannot load ES modules or fetch sibling files due to CORS, and zero-install is a hard requirement. Code organized with banner-comment sections: `CONFIG`, `GPU-INIT`, `MATH/CAMERA`, `UI`, `INK-SIM-WGSL`, `WATER-SIM-WGSL`, `RENDER-WGSL`, `PIPELINES`, `FRAME-LOOP`, `PRESETS`, `DEBUG`. Estimated 4–5k lines.

Technology: WebGPU only (compute + render). No libraries, no frameworks, vanilla DOM/CSS for UI.

### Components

1. **Shared core** — device init, swapchain, orbit camera, frame loop, HDR post chain, UI panel, preset system, debug hooks.
2. **Ink/Fire engine** — Eulerian grid simulation (compute shaders).
3. **Water engine** — FLIP/PIC particle simulation (compute shaders).
4. **Renderer** — one fullscreen raytracing pass per frame + post-processing.

Exactly one engine is active at a time; switching modes tears down/reinitializes engine resources but keeps the shared core.

## 5. Shared raytraced scene

Camera rays are generated per pixel and analytically intersected against:

- a **glass display cube** (slab test; subtle edge glints and Fresnel sheen on faces),
- a **glossy dark floor plane** beneath it — floor hits spawn a secondary reflection ray that re-marches the fluid volume at half step count (raytraced reflection of the fluid),
- a **procedural studio environment** (gradient dome + 2–3 soft rectangular light glows) for rays that miss.

Post chain: HDR `rgba16float` target → 5-mip bloom (downsample/upsample) → ACES tonemap → gamma → blue-noise dither. One movable key light (azimuth/elevation/intensity sliders) plus fixed ambient.

## 6. Ink/Fire engine (Eulerian)

- **Grid:** quality tiers 128³ / 176³ / 224³, default 176³.
- **Fields (3D textures):** velocity `rgba16float` ×2 (ping-pong); dye `rgba16float` ×2 (rgb = dye, a = temperature); pressure `r32float` ×2; divergence `r32float`; curl `rgba16float`.
- **Passes per step:** advect velocity (MacCormack) → curl → vorticity confinement + buoyancy + cooling → divergence → Jacobi pressure ×40 (slider 20–80) → gradient subtract → advect dye+temperature (MacCormack) → input splat.
- **Boundaries:** closed no-slip box (fluid stays inside the glass cube).
- **Fire mode** = same engine with buoyancy driven by temperature, faster cooling, and dye treated as soot. Rendering adds a blackbody emission ramp from temperature.

**Volumetric rendering:** march entry→exit through the cube (96–160 jittered steps by quality), accumulating single-scattered light and emission with Beer–Lambert transmittance; per-sample shadow march toward the key light (24–32 coarse steps, early-out on opacity) for self-shadowing and god rays.

## 7. Water engine (FLIP/PIC)

- **Particles:** tiers 130k / 260k / 520k, default 260k. Storage buffers: position `vec4f`, velocity `vec4f`.
- **MAC grid:** 96³ cells. Scatter via fixed-point `atomicAdd<i32>` (scale 2^16) into velocity + weight buffers, then normalize (WebGPU has no float atomics).
- **Steps per frame:** classify cells (solid/fluid/air) → P2G scatter → normalize → gravity → boundary enforcement → divergence → Jacobi pressure ×50 → gradient subtract → G2P with FLIP/PIC blend (default 0.97 FLIP, slider) → particle advection (RK2) → wall push-out → mouse forces.
- **Gravity tilt:** arrow keys (or on-screen widget) tilt the gravity vector for sloshing.

**Surface rendering:** splat particle density into a 128³ `r32float` field (atomic fixed-point scatter to a storage buffer, resolved to the texture) → 2 smoothing passes → raymarch isosurface (fixed threshold), central-difference normals. Shading: Schlick Fresnel; reflection ray → environment/floor; refraction ray (η = 1/1.33) marched through the volume with Beer–Lambert absorption (water color + absorption sliders), exiting to environment; key-light specular.

**Caustics (risk-flagged):** light-space pass renders surface normals, computes refracted rays' floor intersections, splats intensity into a caustics texture, blurs, multiplies into floor shading. **Fallback (explicit decision point in the plan):** procedural animated caustic pattern (warped layered noise) modulated by mean surface motion. Acceptance bar: whichever ships must look convincing at 60 fps.

Out of v1, stretch only: foam tinting from velocity divergence.

## 8. Interaction & UI

- **Mouse:** LMB-drag stirs and injects (ink: dye + force along the mouse ray with mouse-derived velocity; fire: heat + fuel; water: push particles). RMB-drag orbits, wheel zooms. Water mode has a **Pour** toggle: stream of particles spawning above the cursor.
- **UI panel** (top-right, dark glass-morphism, collapsible groups): Mode (Ink/Fire/Water), Brush (radius, strength), Physics (per-mode sliders: viscosity-like damping, vorticity, buoyancy, cooling, FLIP blend, gravity), Look (palette picker, light azimuth/elevation/intensity, bloom amount, exposure, water color/absorption), Presets, Performance (quality tier, render-scale override, pause/step/reset).
- **HUD** (top-left): FPS, frame ms, sim resolution.
- **Palettes (ink):** ~8 curated (Nebula, Sunset, Electric, Oil-slick, Mono Ink, Toxic, Ocean, Candy). Fire uses a fixed blackbody ramp + intensity. Water uses color picker + absorption.
- **Presets (8):** Ink Drop, Nebula Drift, Smoke Column (ink); Campfire, Inferno (fire); Calm Pool, Stormy Tank, Waterfall (water). Each preset = parameter set + scripted initial state.

## 9. Performance

Target: 60 fps at 1440p, render scale 1.0, default tiers, on the RTX 3090. Dynamic render scale 0.6–1.0 adjusts on a 30-frame EMA to hold < 16.7 ms; manual override in Performance group. Mode switches must not leak GPU resources (explicit destroy of engine-owned buffers/textures).

## 10. Error handling

- No `navigator.gpu` or adapter/device request fails → full-screen card: what's needed, which local browsers were verified to work. No fallback renderer.
- `device.lost` → one automatic reinit attempt, then error card.
- Shader compilation: check `getCompilationInfo()`; on error show an on-screen toast + `console.error` with line numbers.
- Watchdog: sustained frames > 250 ms → auto-pause simulation with a toast.

## 11. Verification

- `window.__fluidDebug` exposes `{ fps, frameMs, mode, renderScale, divergenceL2 }` (divergence via dev-only readback after pressure solve).
- Per-milestone browser checks: zero console errors on load; after 120 frames, mean canvas luminance above a non-black threshold; FPS ≥ 30 in the test harness; all three modes switch without errors.
- Final acceptance: every preset runs 10 s error-free; screenshots of each mode/preset reviewed for visual quality.

## 12. Milestones

1. **Scaffold:** HTML shell, WebGPU init + error cards, camera, raytraced empty glass box + floor + environment + bloom/tonemap.
2. **Ink sim:** fields, advection/forces/pressure compute passes, mouse splat, volumetric raymarch with shadow march.
3. **Fire mode:** temperature dynamics + blackbody emission.
4. **Polish I:** UI panel, palettes, ink/fire presets, dynamic resolution.
5. **Water sim:** FLIP pipeline through G2P, debug particle rendering.
6. **Water rendering:** density field, isosurface raymarch, Fresnel/refraction/absorption, caustics (with fallback decision).
7. **Polish II:** water presets, perf tuning, full verification pass.

## 13. Out of scope (v1)

Obstacles, vortex tools, screenshot button, recording, audio, touch/mobile, WebGL2 fallback, multiple lights, VR, foam (stretch).
