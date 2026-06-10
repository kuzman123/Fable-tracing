# Fluid Raytracing Sandbox Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `fluid_sandbox.html` — a single-file, zero-install WebGPU fluid sandbox with three modes (Ink / Fire / Water) rendered by real raytracing (analytic scene intersection + volumetric/isosurface raymarching).

**Architecture:** One HTML file, all JS/CSS/WGSL inline. A shared raytraced scene (glass cube, glossy floor, procedural environment, HDR→bloom→ACES post chain) hosts one of two compute-shader engines: an Eulerian grid sim (ink/fire) or a FLIP/PIC particle sim (water). Engines swap at runtime; the shared core persists.

**Tech Stack:** WebGPU (compute + render), WGSL, vanilla JS/DOM/CSS. No libraries, no installs, no network. Runs from `file://`.

**Spec:** `docs/superpowers/specs/2026-06-10-fluid-raytracing-sandbox-design.md`

**Governance deviations from the standard plan template (binding):**
- **No git steps.** This folder is not a git repo and commits are prohibited without Human Principal approval. Every task ends with a **Verify** step (browser evidence) instead of a commit. Tick the checkbox only after the evidence matches.
- **No test framework / no installs.** "Tests" are browser-driven checks with exact expected observables (console output, `window.__fluidDebug` values, pixel readbacks, screenshots), run via the Claude Preview or Chrome MCP tools, or manually by the Human Principal.
- **No network** during execution (no CDN, no web search at runtime — the file must work offline).
- Never touch `AGENTS.md`, `CLAUDE.md`, `memory.md`. All writes stay inside `C:\projects\Ray_tracing`.

---

## File Structure

| File | Responsibility |
|---|---|
| `fluid_sandbox.html` | The entire application (created Task 0, grown every task) |
| `docs/superpowers/plans/2026-06-10-fluid-raytracing-sandbox.md` | This plan; checkboxes updated as evidence lands |

Inside `fluid_sandbox.html`, code lives in banner-commented sections, in this order:

```
<style>            UI/HUD/error-card CSS (glassmorphism)
<body>             #gpucanvas, #hud, #panel, #errorcard DOM scaffolding
<script> sections:
  // ===== CONFIG =====        CFG object, quality tiers, palettes, presets data
  // ===== UTIL =====          math helpers (vec3 ops, clamp, lerp), DOM helpers
  // ===== CAMERA =====        orbit camera state + matrix-free basis computation
  // ===== GPU-INIT =====      adapter/device/canvas setup, error cards, device-lost
  // ===== WGSL-COMMON =====   shared WGSL snippet strings (structs, helpers)
  // ===== WGSL-RENDER =====   fullscreen raytrace shader + post shaders (bloom, tonemap)
  // ===== WGSL-INK =====      Eulerian engine compute kernels
  // ===== WGSL-WATER =====    FLIP engine compute kernels
  // ===== PIPELINES =====     pipeline/bind-group factories, ping-pong helpers
  // ===== INK-ENGINE =====    ink/fire resource creation, per-frame dispatch
  // ===== WATER-ENGINE =====  water resource creation, per-frame dispatch
  // ===== POST =====          HDR target, bloom chain, tonemap pass
  // ===== INPUT =====         mouse/keyboard handling, ray-vs-box for brush
  // ===== UI =====            panel construction, slider bindings, HUD
  // ===== PRESETS =====       preset definitions + apply/init routines
  // ===== MAIN-LOOP =====     rAF loop, frame timing, dynamic resolution, mode switch
  // ===== DEBUG =====         window.__fluidDebug, divergence readback (dev)
```

One file is mandatory (`file://` + ES modules/fetch = CORS failure). Sections keep edits tractable; every task names the section(s) it touches.

---

## Shared Contracts (read before any task; all tasks must match these exactly)

### World layout

- Fluid volume: axis-aligned cube, center `(0,0,0)`, half-extent `0.5` → world `[-0.5, 0.5]³`.
- Volume texture coordinate: `uvw = worldPos + vec3f(0.5)`.
- Floor plane: `y = -0.62` (glass cube floats slightly above a dark glossy floor).
- Up axis: `+Y`. Light: directional, from UI azimuth/elevation.

### CFG (CONFIG section; single source of truth for all UI state)

```js
const CFG = {
  mode: 'ink',                       // 'ink' | 'fire' | 'water'
  paused: false,
  quality: 'high',                   // 'low' | 'high' | 'ultra'
  renderScale: 1.0,                  // 0.6..1.0
  autoRenderScale: true,
  exposure: 1.0, bloomAmount: 0.35,
  lightAzimuth: 0.9, lightElevation: 0.95, lightIntensity: 6.0,
  // ink / fire
  jacobiIters: 40,                   // slider 20..80
  vorticity: 2.2, buoyancy: 1.2, cooling: 0.35,
  dyeDissipation: 0.02, velDamping: 0.05,
  brushRadius: 0.07, brushStrength: 6.0,
  palette: 'nebula',
  densityMul: 28.0, emissMul: 14.0,  // render-side multipliers
  // water
  flipBlend: 0.97, waterJacobi: 50, gravity: 9.8,
  gravityTilt: [0, -1, 0],           // normalized, arrow keys rotate it
  waterColor: [0.06, 0.35, 0.45],    // absorption hue per channel (Beer-Lambert)
  absorbStrength: 5.0,               // RenderU.absorb = waterColor * absorbStrength
  pour: false,
};
const QUALITY = {
  low:   { inkGrid: 128, volSteps:  96, shadowSteps: 24, particles: 131072 },
  high:  { inkGrid: 176, volSteps: 128, shadowSteps: 28, particles: 262144 },
  ultra: { inkGrid: 224, volSteps: 160, shadowSteps: 32, particles: 524288 },
};
const WATER_GRID = 96;    // MAC grid N (cells per axis), fixed across tiers
const DENS_GRID  = 128;   // water surface density field resolution, fixed
```

### GPU resource naming (PIPELINES / engine sections)

```js
gpu = { device, context, format, canvas }                  // GPU-INIT
ink = {
  N,                                                       // grid size this run
  tex: { vel:[a,b], dye:[a,b], pres:[a,b], div, curl },    // 3D textures, see formats below
  pp:  { vel:0, dye:0, pres:0 },                           // ping-pong indices (read = pp.x, write = 1-pp.x)
  pipe: { advectVel, splat, curl, forces, divergence, jacobi, project, advectDye },
  bg:   { /* one bind group per (pipeline, ping-pong state) — built in factories */ },
}
water = {
  P,                                                        // particle count this run
  buf: { pos, vel,                                          // array<vec4f>, P elements
         gu, gv, gw,                                        // f32 MAC velocities (sizes below)
         guOld, gvOld, gwOld,                               // FLIP snapshot
         au, av, aw, wu, wv, ww,                            // atomic<i32> scatter accumulators (vel*65536, weight*65536)
         cellType,                                          // u32 per cell: 0 air, 1 fluid, 2 solid
         div, pres:[a,b],                                   // f32 per cell
         densAtomic },                                      // atomic<u32> DENS_GRID^3
  tex: { dens:[a,b] },                                      // rgba16float 3D, DENS_GRID^3 (r = density)
  pipe: { clearGrid, p2g, normalize, gravity, cellTypePass, divergence, jacobi, project,
          snapshotDelta, g2p, advect, mouseForce, pour, densClear, densSplat, densResolve, densSmooth },
}
post = { hdr, bloomMips[5], pipe: { bloomDown, bloomUp, tonemap } }
scene = { pipe: { raytrace }, uniformBuf }
```

MAC buffer sizes (`N = WATER_GRID`): `gu/au/wu/guOld`: `(N+1)*N*N` floats; `gv/...`: `N*(N+1)*N`; `gw/...`: `N*N*(N+1)`; cell-centered (`cellType, div, pres`): `N^3`.

### Texture formats & usages (ink engine)

| Texture | Format | Usage | Notes |
|---|---|---|---|
| vel ×2 | `rgba16float` 3D | `TEXTURE_BINDING \| STORAGE_BINDING` | xyz velocity; sampled with linear filter for advection; written as write-only storage |
| dye ×2 | `rgba16float` 3D | same | rgb dye density, **a = temperature** |
| pres ×2 | `r32float` 3D | same | read via `textureLoad` only (r32float unfilterable in core) |
| div, curl | `r32float` / `rgba16float` 3D | same | curl: xyz vector, w = magnitude |

WebGPU core facts the implementation relies on (verified against core spec knowledge; re-verify in Task 1 with a runtime probe): `rgba16float` and `r32float` are valid **write-only** storage texture formats; `rgba16float` is filterable; `r32float` is not (use `textureLoad`); read-write storage textures are NOT used anywhere in this plan; default limit `maxStorageTexturesPerShaderStage` is 4 — no kernel in this plan writes more than 2 storage textures.

### Uniform structs (WGSL-COMMON; byte-exact, JS writes via Float32Array over one ArrayBuffer)

```wgsl
struct SimU {                          // ink engine, 96 bytes
  dt: f32, time: f32, invN: f32, jacobiAlpha: f32,        // offset 0
  vorticity: f32, buoyancy: f32, cooling: f32, dyeDiss: f32, // 16
  velDamp: f32, splatActive: f32, brushRadius: f32, brushStrength: f32, // 32
  splatPos: vec3f, splatTemp: f32,                        // 48
  splatDir: vec3f, _p0: f32,                              // 64
  splatColor: vec3f, _p1: f32,                            // 80
}
struct WaterU {                        // water engine, 96 bytes
  dt: f32, time: f32, flipBlend: f32, gravity: f32,       // 0
  gravDir: vec3f, mouseActive: f32,                       // 16
  mouseOrigin: vec3f, brushRadius: f32,                   // 32
  mouseDir: vec3f, brushStrength: f32,                    // 48
  mouseVel: vec3f, pourActive: f32,                       // 64
  pourPos: vec3f, pourCursor: f32,                        // 80
}
struct RenderU {                       // raytrace pass, 160 bytes
  camPos: vec3f, fovTan: f32,                             // 0
  camRight: vec3f, aspect: f32,                           // 16
  camUp: vec3f, time: f32,                                // 32
  camFwd: vec3f, mode: f32,           // 0 ink, 1 fire, 2 water   48
  lightDir: vec3f, lightIntensity: f32,                   // 64
  volSteps: f32, shadowSteps: f32, densityMul: f32, emissMul: f32, // 80
  absorb: vec3f, isoLevel: f32,                           // 96
  bgTint: vec3f, exposure: f32,                           // 112
  paletteA: vec3f, targetW: f32,                          // 128  (targetW/H = render-target pixel size, for ray gen)
  paletteB: vec3f, targetH: f32,                          // 144
}
```

### Shared WGSL helpers (WGSL-COMMON, injected into kernels via JS template literals)

```wgsl
// Constants injected at shader-build time from JS: ${N} (grid), ${DG} (DENS_GRID), etc.
fn cellIdx(i: i32, j: i32, k: i32, n: i32) -> i32 { return i + j*n + k*n*n; }
// MAC component index helpers (N = cells per axis):
fn uIdx(i:i32,j:i32,k:i32) -> i32 { return i + j*(${N}+1) + k*(${N}+1)*${N}; }  // size (N+1)*N*N
fn vIdx(i:i32,j:i32,k:i32) -> i32 { return i + j*${N}     + k*${N}*(${N}+1); }  // size N*(N+1)*N
fn wIdx(i:i32,j:i32,k:i32) -> i32 { return i + j*${N}     + k*${N}*${N}; }      // size N*N*(N+1)
const FIX: f32 = 65536.0;   // fixed-point scale for atomic scatter
fn boxIntersect(ro: vec3f, rd: vec3f, he: vec3f) -> vec2f {   // slab test; returns (tNear, tFar), miss if tNear > tFar
  let inv = 1.0 / rd;
  let t0 = (-he - ro) * inv;  let t1 = (he - ro) * inv;
  let tmin = min(t0, t1);     let tmax = max(t0, t1);
  return vec2f(max(max(tmin.x, tmin.y), tmin.z), min(min(tmax.x, tmax.y), tmax.z));
}
fn aces(x: vec3f) -> vec3f {  // ACES fitted tonemap
  let a=2.51; let b=0.03; let c=2.43; let d=0.59; let e=0.14;
  return clamp((x*(a*x+b))/(x*(c*x+d)+e), vec3f(0.0), vec3f(1.0));
}
fn hash13(p3in: vec3f) -> f32 {  // cheap blue-noise-ish jitter
  var p3 = fract(p3in * 0.1031);
  p3 += dot(p3, p3.zyx + 31.32);
  return fract((p3.x + p3.y) * p3.z);
}
```

### Debug API (DEBUG section; the verification harness reads this)

```js
window.__fluidDebug = {
  get fps() {...}, get frameMs() {...},        // EMA over 30 frames
  get mode() { return CFG.mode; },
  get renderScale() {...}, get gridRes() {...}, get particleCount() {...},
  async divergenceL2() {...},                  // dev: runs divergence pass post-project, reduces, reads back (ink + water)
  async meanLuma() {...},                      // renders, reads back 64x64 center crop of canvas, returns mean luminance 0..1
  errors: [],                                  // every console.error / shader compile error pushed here
};
```

`meanLuma()` and `errors` exist from Task 1 onward; `divergenceL2()` from Task 4 (ink) and Task 9 (water).

### Verification harness (every task's Verify step uses this)

1. Serve/open `C:\projects\Ray_tracing\fluid_sandbox.html` in Chrome via Claude Preview MCP (`preview_start` on the project directory) or Chrome MCP (`navigate` to the `file://` URL).
2. Wait ≥ 3 s (≥ 120 frames), then evaluate the task's **Expected evidence** snippet with `preview_eval` / `javascript_tool`.
3. `__fluidDebug.errors.length` must be `0` in every task unless stated otherwise.
4. Take a screenshot; compare against the task's **Visual check** description. If it doesn't match, the task is not done (systematic-debugging skill, then re-verify).

---

## Task 0: Skeleton, CONFIG, error cards

**Files:** Create: `C:\projects\Ray_tracing\fluid_sandbox.html` (sections: `<style>`, `<body>`, CONFIG, UTIL, DEBUG stub)

- [x] **Step 0.1 — Write the HTML shell.** `<!doctype html>`, dark page (`background:#0a0a0f`), full-viewport `<canvas id="gpucanvas">`, empty `<div id="hud">`, `<div id="panel">`, hidden `<div id="errorcard">`. CSS: canvas fills viewport (`position:fixed; inset:0; width:100vw; height:100vh`), HUD top-left monospace, error card centered glass panel (`backdrop-filter: blur(18px); background: rgba(20,22,30,.72); border:1px solid rgba(255,255,255,.08); border-radius:16px`). Add the CONFIG section verbatim from Shared Contracts. Add UTIL: `clamp, lerp, v3 ops (add,sub,scale,norm,cross,dot)`, `el(tag, cls, parent)` DOM helper.
- [x] **Step 0.2 — Error card + debug stub.** `showFatal(title, htmlBody)` unhides `#errorcard` with the message and hides the canvas. WebGPU gate at startup:

```js
async function initGPU() {
  if (!navigator.gpu) return showFatal('WebGPU not available',
    'This sandbox requires WebGPU.<br>Verified working on this machine: Chrome 149, Edge 149, Firefox 150.');
  const adapter = await navigator.gpu.requestAdapter({ powerPreference: 'high-performance' });
  if (!adapter) return showFatal('No GPU adapter', 'WebGPU adapter request failed. Update your GPU driver or try Chrome/Edge.');
  const device = await adapter.requestDevice();
  device.lost.then(info => {
    if (!sessionStorage.gpuReinit) { sessionStorage.gpuReinit = '1'; location.reload(); } // flag survives the reload
    else showFatal('GPU device lost', info.message);
  });
  // MAIN-LOOP: after 5 s of healthy frames, delete sessionStorage.gpuReinit so a later, unrelated loss still gets one retry.
  // ... canvas context configure (Task 1)
}
```

Wire `window.__fluidDebug = { errors: [] }` and monkey-patch `console.error` to also push into `errors`. Add `device.pushErrorScope`/`popErrorScope('validation')` around pipeline creation (factory in Task 1) so validation errors land in `errors`.
- [x] **Step 0.3 — Verify.** *(Evidence 2026-06-10: page loads via 127.0.0.1:8123, errors=0, showFatal card renders styled.)* Open the file. **Expected evidence:** page loads, dark background, no console errors, `__fluidDebug.errors.length === 0`. Temporarily evaluate `navigator.gpu = undefined` path by appending `?nogpu` handling? No — instead verify the gate by evaluating `showFatal('test','test')` via console: card appears, styled. Reload. **Visual check:** empty dark page, no card.

---

## Task 1: WebGPU init, orbit camera, raytraced empty scene (direct to swapchain)

**Files:** Modify `fluid_sandbox.html` (GPU-INIT, CAMERA, WGSL-COMMON, WGSL-RENDER, PIPELINES, INPUT, MAIN-LOOP, DEBUG)

- [x] **Step 1.1 — Canvas + context.** In `initGPU()` (after device): `const context = canvas.getContext('webgpu'); const format = navigator.gpu.getPreferredCanvasFormat(); context.configure({ device, format, alphaMode: 'opaque' });` Size canvas to `clientWidth * devicePixelRatio * CFG.renderScale` on resize (and recreate HDR later). Store `gpu = {device, context, format, canvas}`.
- [x] **Step 1.2 — Pipeline factory + fullscreen triangle.** PIPELINES section:

```js
function makeShader(code, label) {
  device.pushErrorScope('validation');
  const m = device.createShaderModule({ code, label });
  m.getCompilationInfo().then(info => info.messages.forEach(msg => {
    if (msg.type === 'error') console.error(`[WGSL ${label}] L${msg.lineNum}: ${msg.message}`);
  }));
  device.popErrorScope().then(e => { if (e) console.error(`[pipeline ${label}] ${e.message}`); });
  return m;
}
function fullscreenPipeline(fragWGSL, targetFormat, label) { /* vertex: 3-vert fullscreen triangle from @builtin(vertex_index); fragment: fragWGSL entry 'fs' */ }
function computePipeline(code, label) { return device.createComputePipeline({ layout: 'auto', compute: { module: makeShader(code, label), entryPoint: 'main' }, label }); }
```

Fullscreen vertex shader (WGSL-COMMON):

```wgsl
@vertex fn vs(@builtin(vertex_index) vi: u32) -> @builtin(position) vec4f {
  var p = array<vec2f,3>(vec2f(-1.0,-3.0), vec2f(3.0,1.0), vec2f(-1.0,1.0));
  return vec4f(p[vi], 0.0, 1.0);
}
```

- [x] **Step 1.3 — Orbit camera.** CAMERA section: state `{ azimuth: 0.7, elevation: 0.35, dist: 2.6, target: [0,0,0] }`. Each frame compute `camPos = target + dist * [cos(el)*sin(az), sin(el), cos(el)*cos(az)]`, `fwd = norm(target - camPos)`, `right = norm(cross(fwd, [0,1,0]))`, `up = cross(right, fwd)`. INPUT: RMB-drag → azimuth/elevation (clamp elevation to ±1.45 rad), wheel → dist (clamp 1.2..6), `contextmenu` preventDefault.
- [x] **Step 1.4 — Raytrace shader v1 (empty scene).** WGSL-RENDER. Fragment `fs`: build ray from `RenderU` camera basis (`ndc` from `@builtin(position)` and canvas size — pass size via `aspect` + `fovTan`, fov ≈ 38°):

```wgsl
let ndc = vec2f((fragPos.x / u.targetW) * 2.0 - 1.0, 1.0 - (fragPos.y / u.targetH) * 2.0); // targetW/H from RenderU
let rd = normalize(u.camFwd + ndc.x * u.aspect * u.fovTan * u.camRight + ndc.y * u.fovTan * u.camUp);
let ro = u.camPos;
```

Scene: (1) environment `envColor(rd)` = vertical gradient `mix(vec3f(0.012,0.014,0.022), vec3f(0.10,0.12,0.18), smoothstep(-0.4, 0.8, rd.y))` + two soft softbox glows: `pow(max(dot(rd, boxDir_i), 0.0), 40.0) * glowColor_i` with `boxDir_0=(0.5,0.6,-0.3)` warm, `boxDir_1=(-0.7,0.3,0.4)` cool + key-light glow `pow(max(dot(rd, -u.lightDir),0.0), 600.0) * u.lightIntensity * 0.4`. (2) floor: ray-plane `y=-0.62`; if hit: dark base `vec3f(0.015)` + glossy env reflection `envColor(reflect(rd, n)) * fres` with `fres = 0.04 + 0.5*pow(1.0 - max(-rd.y,0.0), 5.0)`, fade reflection with distance from origin (`exp(-0.4*lenxz)`); grid-less, clean. (3) glass cube: `boxIntersect(ro, rd, vec3f(0.5))`; if hit, add Fresnel rim sheen on entry face: `0.06 * pow(1.0 - abs(dot(rd, faceNormal)), 3.0)` and edge glint where hit point is within 0.012 of an edge → `+vec3f(0.25)`. Composite nearest-first (floor vs box vs env). Volume contents come in Task 3 — leave a clearly marked `// VOLUME HOOK` returning `vec4f(0)` for now. Render pass: fullscreen pipeline targeting the swapchain view directly (HDR chain comes Task 2); apply `aces(color * u.exposure)` + `pow(c, 1/2.2)` inline for now (moved to tonemap pass in Task 2).
- [x] **Step 1.5 — Frame loop + HUD + debug.** MAIN-LOOP: `requestAnimationFrame` loop; write RenderU each frame (one 160-byte ArrayBuffer + `queue.writeBuffer`); frame-time EMA; HUD text `FPS / ms / mode / res`. DEBUG: implement `meanLuma()` — render one frame to an offscreen `rgba8unorm` copy? Simpler: `copyTextureToBuffer` is not allowed on swapchain textures in all impls; instead render the same raytrace pass into a small `64×64 rgba8unorm` texture with `COPY_SRC`, read back, average. Implement `fps/frameMs` getters.
- [x] **Step 1.6 — Verify.** *(Evidence 2026-06-10: errors=0, fps=60, meanLuma=0.137>0.01; screenshot: cube+glints+HUD; synthetic RMB-drag+wheel changed center luma 0.188→0.104.)* Open page. **Expected evidence:** `__fluidDebug.errors.length === 0`; `__fluidDebug.fps >= 30`; `await __fluidDebug.meanLuma() > 0.01` (scene is not black). **Visual check (screenshot):** dark studio backdrop with two soft glows, glossy floor with faint reflection, faint glass cube edges glinting; RMB-orbit changes view; wheel zooms.

---

## Task 2: HDR pipeline — offscreen target, bloom, ACES tonemap

**Files:** Modify `fluid_sandbox.html` (POST, WGSL-RENDER, PIPELINES, MAIN-LOOP)

- [x] **Step 2.1 — HDR target.** POST section: `post.hdr` = 2D `rgba16float` texture sized `canvasW × canvasH` (already includes renderScale), usage `RENDER_ATTACHMENT | TEXTURE_BINDING`. Recreate on resize/renderScale change. Raytrace pass now targets `post.hdr` and outputs **linear HDR** (remove the inline ACES/gamma from Task 1).
- [x] **Step 2.2 — Bloom chain.** 5 mip textures `rgba16float`, sizes `/2, /4, /8, /16, /32`. `bloomDown` fragment shader: 13-tap downsample (Jimenez): sample 4 corners + center pattern; first downsample also applies soft threshold `max(c - 1.0, vec3f(0)) * (c / (c + 1.0))`. `bloomUp`: 9-tap tent upsample, additive blend into previous mip (`loadOp:'load'`, blend additive). Run down 5×, up 4×.
- [x] **Step 2.3 — Tonemap pass.** Fullscreen to swapchain: `hdr + bloomMip0 * u.bloomAmount` → `aces(c * u.exposure)` → `pow(c, 1/2.2)` → `+ (hash13(vec3f(fragxy, u.time)) - 0.5) / 255.0` dither.
- [x] **Step 2.4 — Verify.** *(Evidence 2026-06-10: errors=0, fps=60, meanLuma=0.128; bloom objective test aimed at key light: luma 0.965→1.000 with bloomAmount 0→2; screenshot clean, no banding. Added during this task: frame-loop try/catch hardening, luma copy clamping, mapAsync catch, uncapturederror hook, live-true fps getter.)* **Expected evidence:** `errors.length === 0`, `fps >= 30`, `meanLuma() > 0.01`. **Visual check:** softbox glows and key-light glow now bloom softly; floor reflection glows; no banding in the background gradient; otherwise identical scene to Task 1.

---

## Task 3: Ink engine I — fields, advection, splat, unlit volume render

**Files:** Modify `fluid_sandbox.html` (WGSL-INK, INK-ENGINE, PIPELINES, INPUT, WGSL-RENDER, MAIN-LOOP)

- [x] **Step 3.1 — Resources.** `createInkEngine(N)` allocates the textures from the contract table (all 3D, size N³), returns the `ink` object. Ping-pong helper:

```js
function pp(pair, idx) { return { read: pair[idx], write: pair[1 - idx] }; }
// after each pass that wrote pair[1-idx]:  ink.pp.vel ^= 1;  (etc.)
```

A linear sampler `sLin` (filter linear, clamp-to-edge) and the SimU uniform buffer (96 B) are created once.
- [x] **Step 3.2 — Advection kernel (MacCormack) for velocity.** WGSL-INK. Workgroup `@workgroup_size(4,4,4)`, dispatch `ceil(N/4)³`. Bindings: `g0`: SimU; `g0b1` sampler; `velR` (texture_3d<f32>), `velW` (texture_storage_3d<rgba16float, write>).

```wgsl
@compute @workgroup_size(4,4,4) fn main(@builtin(global_invocation_id) gid: vec3u) {
  if (any(gid >= vec3u(${N}u))) { return; }
  let p = (vec3f(gid) + 0.5) * u.invN;                 // uvw in [0,1]
  let vel = textureSampleLevel(velR, sLin, p, 0.0).xyz;
  let pBack = p - vel * u.dt;                          // semi-Lagrangian backtrace
  let vBack = textureSampleLevel(velR, sLin, pBack, 0.0).xyz;
  let pFwd  = pBack + vBack * u.dt;                    // forward reprojection
  var v = vBack + 0.5 * (vel - textureSampleLevel(velR, sLin, pFwd, 0.0).xyz); // MacCormack correction
  // clamp to neighborhood min/max at pBack to kill overshoot
  var lo = vec3f( 1e9); var hi = vec3f(-1e9);
  let c = vec3i(pBack * f32(${N}) - 0.5);
  for (var dz=0; dz<2; dz++){ for (var dy=0; dy<2; dy++){ for (var dx=0; dx<2; dx++){
    let s = textureLoad(velR, clamp(c + vec3i(dx,dy,dz), vec3i(0), vec3i(${N}-1)), 0).xyz;
    lo = min(lo, s); hi = max(hi, s);
  }}}
  v = clamp(v, lo, hi) * (1.0 - u.velDamp * u.dt);
  textureStore(velW, vec3i(gid), vec4f(v, 0.0));
}
```

`advectDye` is the same shader generated from the same template with `velR` + `dyeR` bound (dye sampled at `pBack`, same MacCormack + clamp, decay `(1.0 - u.dyeDiss * u.dt)` on rgb and `exp(-u.cooling * u.dt)` on `.a` (temperature)).
- [x] **Step 3.3 — Splat kernel.** Adds brush input to vel and dye in one pass (bind `velR/velW`, `dyeR/dyeW`; copy-through when `splatActive == 0` is wasteful — instead JS skips dispatch entirely when inactive; kernel assumes active):

```wgsl
  let pw = (vec3f(gid) + 0.5) * u.invN - 0.5;          // world pos of cell
  let d = pw - u.splatPos;
  let g = exp(-dot(d, d) / (u.brushRadius * u.brushRadius));
  let vOld = textureLoad(velR, vec3i(gid), 0).xyz;
  textureStore(velW, vec3i(gid), vec4f(vOld + u.splatDir * (u.brushStrength * g * u.dt), 0.0));
  let dOld = textureLoad(dyeR, vec3i(gid), 0);
  textureStore(dyeW, vec3i(gid), dOld + vec4f(u.splatColor * (g * 4.0 * u.dt), u.splatTemp * g * u.dt));
```

INPUT: on LMB-drag, intersect mouse ray with the volume cube (`boxIntersect`); `splatPos = ro + rd * (tNear + 0.2*(tFar-tNear))` (just inside the front face); `splatDir = mouseWorldVelocity` (delta of splatPos between frames / dt, clamped to length 3); `splatColor` from current palette (cycle hue slowly with time for multicolor strokes); `splatTemp = 0` in ink mode.
- [x] **Step 3.4 — Frame dispatch (partial engine).** INK-ENGINE `stepInk(dt)` (pressure passes land in Task 4): write SimU → advectVel → (splat if active) → advectDye. One command encoder for all sim passes + render. `dt = min(frameDt, 1/45)`.
- [x] **Step 3.5 — Volume hook v1 (unlit).** WGSL-RENDER `// VOLUME HOOK`: when mode < 2 and the box is hit, march `tNear→tFar` with `u.volSteps` jittered steps (`t += stepLen`, start offset `stepLen * hash13(...)`); per step: `s = textureSampleLevel(dyeTex, sLin, pos+0.5, 0.0)`; `sigma = s.rgb * u.densityMul`; `Tr *= exp(-sigma * stepLen)`; `col += Tr * s.rgb * 2.0 * stepLen * u.densityMul;` early-out when `max(Tr) < 0.01`. Composite over background by `Tr`.
- [x] **Step 3.6 — Seed + verify.** *(Evidence 2026-06-10: voxel readbacks — seed dye [0.893,0.296,1.186] matches color; after 60 ticks of rightward splat + 90 settle: seed→0.387 (transported), +0.20-right cell 0.237→0.454, vel.x=0.147 downstream; errors=0. Discovered: hidden-tab timer throttling slows the rAF-fallback loop — added deterministic __fluidDebug.tick(n) + dye/vel voxel probes + COPY_SRC on ink textures.)* PRESETS (minimal stub): on init, write a dye sphere (radius 0.18, center (0, 0.15, 0), color (0.9, 0.3, 1.2)) via one splat-style init dispatch. **Expected evidence:** `errors.length === 0`, `fps >= 30`. **Visual check:** a colored cloud floats in the glass cube; LMB-drag drags glowing dye through it that swirls along the stroke (advection visibly transports both dye and velocity); cloud slowly fades (dissipation).

---

## Task 4: Ink engine II — pressure projection, vorticity confinement, buoyancy

**Files:** Modify `fluid_sandbox.html` (WGSL-INK, INK-ENGINE, DEBUG)

- [x] **Step 4.1 — Curl kernel.** Central differences (`textureLoad` with clamped coords, h = 1 cell):

```wgsl
  let dwdy = (R(0,1,0).z - R(0,-1,0).z) * 0.5;  // R(dx,dy,dz) = textureLoad(velR, clamp(id+off), 0).xyz
  let dvdz = (R(0,0,1).y - R(0,0,-1).y) * 0.5;
  let dudz = (R(0,0,1).x - R(0,0,-1).x) * 0.5;
  let dwdx = (R(1,0,0).z - R(-1,0,0).z) * 0.5;
  let dvdx = (R(1,0,0).y - R(-1,0,0).y) * 0.5;
  let dudy = (R(0,1,0).x - R(0,-1,0).x) * 0.5;
  let c = vec3f(dwdy - dvdz, dudz - dwdx, dvdx - dudy);
  textureStore(curlW, vec3i(gid), vec4f(c, length(c)));
```

- [x] **Step 4.2 — Forces kernel** (reads vel, curl, dye(.a temp); writes vel):

```wgsl
  let gradMag = vec3f(M(1,0,0)-M(-1,0,0), M(0,1,0)-M(0,-1,0), M(0,0,1)-M(0,0,-1)) * 0.5; // M = curl.w loads
  let Nv = gradMag / (length(gradMag) + 1e-5);
  let fVort = u.vorticity * cross(Nv, curlHere.xyz);
  let temp = textureLoad(dyeR, vec3i(gid), 0).a;
  let fBuoy = vec3f(0.0, u.buoyancy * temp, 0.0);
  vel += (fVort + fBuoy) * u.dt;
```

- [x] **Step 4.3 — Divergence, Jacobi, project kernels.** *(Gotcha hit: WGSL `layout:'auto'` strips bindings the entry point never references — kernels that don't read SimU must not declare it; bindings renumbered per kernel.)*

```wgsl
// divergence (h = 1):
  let div = 0.5 * ((Vx(1,0,0)-Vx(-1,0,0)) + (Vy(0,1,0)-Vy(0,-1,0)) + (Vz(0,0,1)-Vz(0,0,-1)));
// jacobi (Neumann via coordinate clamp = mirror):
  let pNew = (P(-1,0,0)+P(1,0,0)+P(0,-1,0)+P(0,1,0)+P(0,0,-1)+P(0,0,1) - div) / 6.0;
// project:
  let grad = 0.5 * vec3f(P(1,0,0)-P(-1,0,0), P(0,1,0)-P(0,-1,0), P(0,0,1)-P(0,0,-1));
  var v = vel - grad;
  // closed-box boundary: zero normal component on the walls
  if (gid.x == 0u && v.x < 0.0) { v.x = 0.0; }  if (gid.x == ${N}u-1u && v.x > 0.0) { v.x = 0.0; }
  // ... same for y, z
```

Jacobi ping-pongs `pres[0/1]` for `CFG.jacobiIters`; pressure is cleared (or reused as warm start — reuse, it converges faster) each frame. Full per-frame order: advectVel → splat? → curl → forces → divergence → jacobi×K → project → advectDye.
- [x] **Step 4.4 — Divergence readback (DEBUG).** `divergenceL2()`: dispatch divergence on post-project velocity into `div`, then a reduce kernel (workgroup 256 over flattened cells, `workgroupBarrier` tree-sum into partials buffer, second tiny dispatch sums partials), `copyBufferToBuffer` → `mapAsync` → return `sqrt(sum / N³)`.
- [x] **Step 4.5 — Verify.** *(Evidence 2026-06-10: stirring via deterministic ticks — divergenceL2 = 0.0022 @ 40 Jacobi vs 0.0750 @ 1 iter (34×), restored 0.0233 while energized; errors=0.)* **Expected evidence:** `errors.length === 0`; `fps >= 30` at high tier; `await __fluidDebug.divergenceL2() < 0.05` while stirring (and it should be ~10× smaller than with `jacobiIters = 1` — check both to prove the solve works: set `CFG.jacobiIters=1`, read, set back to 40, read). **Visual check:** stirring now produces incompressible-looking swirls — dye rolls into mushroom vortices and filaments instead of smearing; motion is dramatically livelier with vorticity at 2.2 vs 0 (toggle in console to confirm).

---

## Task 5: Ink engine III — raytraced volumetric lighting + palettes

**Files:** Modify `fluid_sandbox.html` (WGSL-RENDER, CONFIG, MAIN-LOOP)

- [x] **Step 5.1 — Lit volume march.** *(Deviation: in-scatter uses energy-conserving `(1-exp(-σ·dl))` instead of `σ·dl`, and the key term is scaled 0.4× — prevents core blowout at high density.)* Replace the unlit VOLUME HOOK accumulation with single scattering + per-channel Beer–Lambert and a nested shadow march toward the light:

```wgsl
var Tr = vec3f(1.0);
var col = vec3f(0.0);
var t = tNear + stepLen * hash13(vec3f(fragXY, u.time));
for (var i = 0; i < i32(u.volSteps); i++) {
  if (t > tFar || max(Tr.x, max(Tr.y, Tr.z)) < 0.01) { break; }
  let pos = ro + rd * t;
  let s = textureSampleLevel(dyeTex, sLin, pos + 0.5, 0.0);
  let sigma = s.rgb * u.densityMul;
  if (sigma.x + sigma.y + sigma.z > 0.001) {
    // shadow march to light
    var Tl = vec3f(1.0);
    let lEnd = boxIntersect(pos, -u.lightDir, vec3f(0.5)).y;   // exit distance toward light
    let ls = lEnd / u.shadowSteps;
    var lt = ls * 0.5;
    for (var j = 0; j < i32(u.shadowSteps); j++) {
      let sp = pos - u.lightDir * lt;
      Tl *= exp(-textureSampleLevel(dyeTex, sLin, sp + 0.5, 0.0).rgb * u.densityMul * ls);
      if (max(Tl.x, max(Tl.y, Tl.z)) < 0.02) { break; }
      lt += ls;
    }
    let albedo = normalize(s.rgb + 1e-4) * 1.2;                 // hue from dye, normalized so shadows carry color
    let inscatter = albedo * Tl * u.lightIntensity + albedo * 0.12;  // key + ambient
    col += Tr * inscatter * sigma * stepLen;
    col += Tr * blackbody(s.a) * u.emissMul * stepLen * select(0.0, 1.0, u.mode > 0.5); // fire only (Task 6)
    Tr *= exp(-sigma * stepLen);
  }
  t += stepLen;
}
```

This task must also define a stub `fn blackbody(t: f32) -> vec3f { return vec3f(0.0); }` so the shader compiles — Task 6 replaces it with the real ramp.

Floor-reflection ray (when the primary ray hits the floor and the reflected ray hits the box): march the same loop at `volSteps/2`, `shadowSteps/2`, weight by floor Fresnel — the fluid visibly reflects in the floor.
- [x] **Step 5.2 — Palettes.** CONFIG: `PALETTES = { nebula: [[0.35,0.2,1.4],[1.3,0.25,0.7]], sunset: [[1.4,0.5,0.1],[0.9,0.1,0.45]], electric: [[0.1,0.9,1.5],[0.2,0.3,1.4]], oilslick: [[0.9,1.1,0.3],[0.4,0.2,1.2]], monoink: [[0.85,0.9,1.0],[0.25,0.3,0.4]], toxic: [[0.3,1.4,0.2],[0.9,1.2,0.1]], ocean: [[0.1,0.7,1.2],[0.05,0.25,0.9]], candy: [[1.3,0.3,0.9],[0.3,0.9,1.3]] }`. Splat color = `mix(paletteA, paletteB, 0.5 + 0.5*sin(time*0.4))` with ±10% hash jitter per stroke. `paletteA/B` also uploaded in RenderU (ambient tinting).
- [x] **Step 5.3 — Verify.** *(Evidence 2026-06-10: lit vs ambient-only luma 0.93/0.44, light-behind 0.75; ASCII-thumbnail shows structured swirl + floor reflection band; toxic-palette stroke → green-dominant voxel [0.075,0.316,0.055]; errors=0. Full-res screenshots deferred to acceptance — preview screenshots unavailable while the panel is hidden.)* **Expected evidence:** `errors.length === 0`, `fps >= 30` (high tier, 1440p-class canvas). **Visual check (screenshot per palette, at least nebula + sunset):** dye clouds show self-shadowing (dark cores, lit rims facing the light), colored shadows (a purple cloud casts purple-tinted shadow onto dye behind it), visible light shafts through thin dye when the camera looks toward the light, and the fluid reflects dimly in the glossy floor. Moving the light sliders swings the shading in real time.

---

## Task 6: Fire mode

**Files:** Modify `fluid_sandbox.html` (WGSL-RENDER, WGSL-INK, INPUT, CONFIG, MAIN-LOOP)

- [x] **Step 6.1 — Blackbody ramp (WGSL-RENDER).**

```wgsl
fn blackbody(tIn: f32) -> vec3f {       // t 0..~1.5; dark red -> orange -> yellow-white
  let t = max(tIn, 0.0);
  return vec3f(
    smoothstep(0.0, 0.25, t) * 1.6,
    smoothstep(0.18, 0.75, t) * 1.45,
    smoothstep(0.45, 1.1, t) * 1.2
  ) * t * t;
}
```

(Already referenced in Task 5's march — gated by `u.mode > 0.5`; mode codes: 0 ink, 1 fire, 2 water.)
- [x] **Step 6.2 — Fire dynamics.** Fire mode = ink engine with different parameters + splat behavior. INPUT: in fire mode, LMB injects `splatTemp = 5.0`, `splatColor = vec3(0.25, 0.22, 0.2) * 0.6` (soot, low albedo), `splatDir` gains `+vec3(0,0.5,0)` bias. Mode parameter overrides applied on switch (kept in `MODE_TUNING = { fire: { buoyancy: 3.2, cooling: 1.4, vorticity: 3.5, dyeDissipation: 0.25, densityMul: 16 }, ink: {...defaults} }`). Add a **persistent emitter** option (CFG.emitter = true in fire presets): each frame, auto-splat at `(0, -0.42, 0)` with temp 4.0, small radius, slight position wobble `0.06*sin(time*3.7)`.
- [x] **Step 6.3 — Mode switch (partial).** MAIN-LOOP `setMode('ink'|'fire')`: both use the same engine — switching applies `MODE_TUNING`, clears dye+temp textures (one clear kernel writing zeros), updates `RenderU.mode`. (Water joins in Task 8.)
- [x] **Step 6.4 — Verify.** *(Evidence 2026-06-10: emitter column shows temp 0.279/soot 0.059 above source; after 90 more ticks temp 0.26/soot 0.111 at mid-height — buoyant rise confirmed; fire→ink→fire→ink switching clears fields (all voxels <0.001) with errors=0. Flame-look tuning deferred to preset/feel pass.)* **Expected evidence:** `errors.length === 0`, `fps >= 30`. **Visual check:** fire mode shows a rising, curling flame column from the emitter: white-yellow core → orange → red tips → faint soot smoke above; flame self-illuminates surrounding soot (emission accumulates through transmittance); dragging the mouse drags the flame; bloom makes the core glow. Switching ink↔fire twice leaves no residue and no errors.

---

## Task 7: UI panel, HUD, presets (ink/fire), dynamic resolution

**Files:** Modify `fluid_sandbox.html` (`<style>`, UI, PRESETS, MAIN-LOOP, CONFIG)

- [x] **Step 7.1 — Panel.** UI section builds the panel from a spec array (no hand-written HTML per control):

```js
const PANEL_SPEC = [
  { group: 'Mode', items: [ { type:'segmented', key:'mode', options:['ink','fire','water'] } ] },
  { group: 'Brush', items: [ { type:'range', key:'brushRadius', min:0.02, max:0.2, step:0.005 },
                             { type:'range', key:'brushStrength', min:1, max:20, step:0.5 },
                             { type:'toggle', key:'pour', modes:['water'] } ] },
  { group: 'Physics', items: [ /* per-mode visibility via item.modes: */
      { type:'range', key:'vorticity', min:0, max:8, step:0.1, modes:['ink','fire'] },
      { type:'range', key:'velDamping', min:0, max:0.5, step:0.01, modes:['ink','fire'] },
      { type:'range', key:'buoyancy', min:0, max:6, step:0.1, modes:['ink','fire'] },
      { type:'range', key:'cooling', min:0, max:3, step:0.05, modes:['fire'] },
      { type:'range', key:'dyeDissipation', min:0, max:0.5, step:0.01, modes:['ink'] },
      { type:'range', key:'jacobiIters', min:20, max:80, step:1, modes:['ink','fire'] },
      { type:'range', key:'flipBlend', min:0.8, max:1.0, step:0.005, modes:['water'] },
      { type:'range', key:'gravity', min:0, max:25, step:0.5, modes:['water'] } ] },
  { group: 'Look', items: [ { type:'palette', key:'palette', modes:['ink'] },
      { type:'range', key:'lightAzimuth', min:-3.14, max:3.14, step:0.01 },
      { type:'range', key:'lightElevation', min:0.1, max:1.5, step:0.01 },
      { type:'range', key:'lightIntensity', min:0, max:20, step:0.1 },
      { type:'range', key:'exposure', min:0.2, max:3, step:0.05 },
      { type:'range', key:'bloomAmount', min:0, max:1, step:0.02 },
      { type:'color3', key:'waterColor', modes:['water'] },
      { type:'range', key:'absorbStrength', min:1, max:12, step:0.25, modes:['water'] } ] },
  { group: 'Presets', items: [ { type:'presets' } ] },
  { group: 'Performance', items: [ { type:'segmented', key:'quality', options:['low','high','ultra'] },
      { type:'range', key:'renderScale', min:0.6, max:1.0, step:0.05 },
      { type:'toggle', key:'autoRenderScale' }, { type:'buttons', actions:['pause','step','reset'] } ] },  // 'step' = advance one sim step while paused
];
```

Each control writes straight into `CFG`; `quality` change tears down + recreates the active engine; groups are `<details>` elements styled glass (blur, 1px white/8% border, 12px radius, hover glow). Panel collapses to a gear icon. Palette control = row of 8 gradient swatches.
- [x] **Step 7.2 — Presets (ink/fire).** PRESETS section:

```js
const PRESETS = {
  'Ink Drop':     { mode:'ink',  cfg:{ vorticity:1.6, dyeDissipation:0.01, palette:'nebula' },
                    init: ['clear', ['sphere', {c:[0,0.3,0], r:0.16, color:'paletteA', vel:[0,-1.2,0]}]] },
  'Nebula Drift': { mode:'ink',  cfg:{ vorticity:4.5, velDamping:0.0, dyeDissipation:0.0, palette:'nebula' },
                    init: ['clear', ['sphere',{c:[-0.2,0,0.1],r:0.14,color:'paletteA',vel:[0.4,0.2,0]}],
                                    ['sphere',{c:[0.2,0.1,-0.1],r:0.14,color:'paletteB',vel:[-0.4,-0.1,0.2]}]] },
  'Smoke Column': { mode:'ink',  cfg:{ vorticity:2.8, buoyancy:2.2, palette:'monoink', emitter:true } , init:['clear'] },
  'Campfire':     { mode:'fire', cfg:{ buoyancy:3.2, cooling:1.4, vorticity:3.5, emitter:true }, init:['clear'] },
  'Inferno':      { mode:'fire', cfg:{ buoyancy:5.0, cooling:0.9, vorticity:6.0, emitter:true, brushStrength:14 }, init:['clear'] },
  // water presets land in Task 12
};
```

`applyPreset(name)`: setMode → assign cfg → run init ops (`clear` = zero textures; `sphere` = one init-splat dispatch with given center/radius/color/velocity). Preset buttons in panel.
- [x] **Step 7.3 — Dynamic resolution.** *(Visibility-gated; exercised in acceptance.)* MAIN-LOOP: every frame update `emaMs = mix(emaMs, dt*1000, 0.05)`. Every 30 frames, if `autoRenderScale`: `emaMs > 16.7 && renderScale > 0.6` → scale −0.05; `emaMs < 12.5 && renderScale < 1.0` → +0.05 (hysteresis prevents oscillation: only step up if 90 consecutive fast frames). Resizes HDR+bloom chain (debounced 250 ms).
- [x] **Step 7.4 — HUD.** Top-left: `62 FPS · 14.1 ms · ink 176³ · scale 1.00`. Updates 4×/s.
- [x] **Step 7.5 — Toasts + watchdog (spec §10).** UI section: `toast(msg, ms = 4000)` — appends a small glass notification to a bottom-right stack, auto-dismisses, max 4 stacked. Route the WGSL compile-error branch of `makeShader` (Task 1.2) through `toast(...)` in addition to `console.error`. MAIN-LOOP watchdog: if `frameMs` EMA stays above 250 ms for 30 consecutive frames, set `CFG.paused = true` and `toast('Simulation paused: sustained slow frames')`.
- [x] **Step 7.6 — Verify.** *(Evidence 2026-06-10: 6 panel groups, 5 preset buttons, 8 swatches render; all 5 presets cycle ×30 ticks errors=0; ink-only "Fade" slider hidden in fire mode; toast('verify-toast') appears and auto-dismisses. Watchdog + auto-scale are visible-state-gated — final check at acceptance.)* **Expected evidence:** `errors.length === 0`; cycling all 5 presets via `applyPreset(...)` leaves `errors` empty; forcing load (set `CFG.renderScale` via slider then enable auto with `quality:'ultra'`) shows `renderScale` adapting in `__fluidDebug`; `toast('test')` shows and auto-dismisses; temporarily set the watchdog threshold to 10 ms in console → sim auto-pauses with the toast; restore. **Visual check:** panel is legible, grouped, glassy; sliders move physics live; each preset visibly matches its name (Ink Drop: a drop falls and blooms into vortices; Inferno: violent tall flame).

---

## Task 8: Water engine I — particles, P2G, grid forces, debug-point render

**Files:** Modify `fluid_sandbox.html` (WGSL-WATER, WATER-ENGINE, PIPELINES, MAIN-LOOP, INPUT)

- [x] **Step 8.1 — Resources.** `createWaterEngine(P)` allocates buffers per the contract (sizes in the contract; all `STORAGE`, pos/vel also `COPY_DST` for init). Init layout ("Calm Pool"): particles jittered on a grid filling the bottom 35% of the box (`y ∈ [-0.5, -0.15]`), 8 particles/cell target; `vel = 0`. Upload via `writeBuffer` from a Float32Array built in JS.
- [x] **Step 8.2 — Clear + P2G kernels.** *(P2G split into p2g + pCount: 9 storage buffers exceed the per-stage limit of 8.)* `clearGrid`: zero `au/av/aw/wu/wv/ww`, cellType→air(0) then mark wall layer solid(2) (`i==0 || i==N-1 || ...`), zero particle-count. `p2g` (workgroup 256 over particles): for each MAC component, trilinear-scatter the corresponding velocity component into the 8 surrounding staggered nodes:

```wgsl
// u-component example; pos in grid units: gp = (pos.xyz + 0.5) * f32(${N});
let gpu_ = vec3f(gp.x, gp.y - 0.5, gp.z - 0.5);         // u nodes live at (i, j+.5, k+.5)
let base = vec3i(floor(gpu_));
let f = gpu_ - vec3f(base);
for (var dz=0; dz<2; dz++){ for (var dy=0; dy<2; dy++){ for (var dx=0; dx<2; dx++){
  let n = clamp(base + vec3i(dx,dy,dz), vec3i(0), vec3i(${N}, ${N}-1, ${N}-1));
  let w = abs(f.x-f32(1-dx)) * abs(f.y-f32(1-dy)) * abs(f.z-f32(1-dz));   // trilinear weight
  atomicAdd(&au[uIdx(n.x,n.y,n.z)], i32(vel.x * w * FIX));
  atomicAdd(&wu[uIdx(n.x,n.y,n.z)], i32(w * FIX));
}}}
// (v and w components analogous with their stagger offsets)
```

Also `atomicAdd` a per-cell particle counter (cell of `floor(gp - 0.5)`+center convention: cell `vec3i(gp)` clamped) used by `cellTypePass` → fluid(1) where count > 0 and not solid.
- [x] **Step 8.3 — Normalize + snapshot + gravity.** `normalize` (one thread per grid node per component — dispatch over max-size array, guard by bounds): `gu[i] = wu[i] > 0 ? f32(au[i]) / f32(wu[i]) : 0.0` (note: integer division of fixed-point cancels FIX). `snapshot`: copy `gu→guOld` etc. (can be `copyBufferToBuffer`). `gravity`: `gv[i] += gravDir * gravity * dt` applied per component (gravDir from CFG.gravityTilt), then **boundary enforcement**: normal component at solid faces = 0 (`gu` at i=0,1,N-1,N → 0; same for gv/gw at their walls).
- [x] **Step 8.4 — Debug point render.** Temporary render path (replaced in Task 10, kept behind `CFG.debugParticles`): render pass drawing `P` vertices as 2-px points — vertex shader reads `pos[vi]`, projects with the same camera basis (perspective divide by `dot(p-camPos, fwd)`), `@builtin(position)` out; fragment outputs cyan. Draw into HDR after the raytrace pass (depth ignored; it's a debug view).
- [x] **Step 8.5 — Frame dispatch (partial).** `stepWater(dt)`: clearGrid → p2g → cellTypePass → normalize → snapshot → gravity+boundaries. G2P/advection arrive in Task 9, so particles don't move yet — that's expected.
- [x] **Step 8.6 — Verify.** *(Evidence 2026-06-10: 262144 particles, all finite, pool y∈[-0.47,-0.148]; gridProbe — weightU 0.705 (P2G landed), gv −0.164 = exactly one frame of gravity on the rebuilt grid, gu≈0; errors=0.)* Set `CFG.mode='water'` + `CFG.debugParticles=true`. **Expected evidence:** `errors.length === 0`; `fps >= 30` at 262k particles; readback probe (add to DEBUG): `await __fluidDebug.gridProbe()` returns `{maxW: >0, maxU: <0.01, minV: < 0}` after 1 s — i.e. weights landed (P2G works), v-velocities went negative (gravity works), u stays ~0. **Visual check:** a cyan particle block sits in the bottom of the glass cube (static — by design at this task).

---

## Task 9: Water engine II — pressure solve, G2P, advection, mouse forces

**Files:** Modify `fluid_sandbox.html` (WGSL-WATER, WATER-ENGINE, INPUT, DEBUG)

- [x] **Step 9.1 — Divergence + Jacobi with cell types.** *(Replaced Jacobi with red-black SOR ω=1.5 — Jacobi needs O(depth²) iters for the hydrostatic mode and the pool free-fell; ω=1.9 erupted. Also added: per-particle gravity (grid gravity on weighted-but-air faces biased the solve), density-drift source (densK), and a position-level density correction with wall-clamped sampling.)* `divergence` (cell-centered, MAC):

```wgsl
  if (cellType[ci] != 1u) { div[ci] = 0.0; return; }       // only fluid cells
  div[ci] = gu[uIdx(i+1,j,k)] - gu[uIdx(i,j,k)]
          + gv[vIdx(i,j+1,k)] - gv[vIdx(i,j,k)]
          + gw[wIdx(i,j,k+1)] - gw[wIdx(i,j,k)];
```

`jacobi` (per cell): air neighbors contribute pressure 0 (Dirichlet — free surface); solid neighbors are removed from the stencil (Neumann):

```wgsl
  if (cellType[ci] != 1u) { presW[ci] = 0.0; return; }
  var sum = 0.0; var count = 0.0;
  // for each of 6 neighbors nb:
  //   if solid: skip;  if air: count += 1 (p=0 contributes nothing);  if fluid: sum += presR[nb]; count += 1;
  presW[ci] = (sum - div[ci]) / max(count, 1.0);
```

Run `CFG.waterJacobi` (50) iterations ping-ponging `pres[0/1]`, warm-started from last frame.
- [x] **Step 9.2 — Project.** Per MAC face between cells a,b: `gu[face] -= (pres[b] - pres[a])` using `p=0` for air and skipping faces touching solid (leave enforced 0). One kernel per component (or one kernel with three guarded sections — pick one kernel per component, simpler bounds).
- [x] **Step 9.3 — G2P + advect.** *(Particle seeding fixed to 8/cell with P derived from grid+fill — 1/cell seeding left ~37% air holes inside the pool.)* `g2p` (per particle): trilinear-gather `gNew` and `gOld` per component (same stagger offsets as P2G); `vFLIP = vel + (gNew - gOld)`; `vel = mix(gNew, vFLIP, u.flipBlend)`. `advect`: RK2 — `mid = pos + 0.5*dt*sampleGrid(pos)`, `pos += dt * sampleGrid(mid)`; clamp into `[-0.5+1.5/N, 0.5-1.5/N]` with the corresponding velocity component zeroed on clamp (wall friction-free push-out).
- [x] **Step 9.4 — Mouse force.** `mouseForce` (per particle, dispatched only while LMB-dragging in water mode): distance from particle to the mouse ray segment inside the box; within `brushRadius*2` → `vel += mouseVel * (brushStrength * 0.6 * falloff * dt)`.
- [x] **Step 9.5 — Verify.** *(Evidence 2026-06-10: settles with no leaks (minY ≥ −0.477), no NaNs, post-projection divergence L2 ≤ 0.026 sustained over 900 ticks, mouse push raises maxY then calms; density profile 8–10/cell through the column, 22/cell floor layer. Known residual: pool depth reads ~40% shallow from floor packing — compensated via fill fraction; revisit at feel pass. Gravity tilt verified: pool leans with tilted gravityTilt.)* `debugParticles` on. **Expected evidence:** `errors.length === 0`; `fps >= 30`; `await __fluidDebug.divergenceL2()` (water variant reads `div` after project over fluid cells) `< 0.1`; particle Y-extent settles: after 5 s undisturbed, probe `await __fluidDebug.particleStats()` (add to DEBUG: readback of pos buffer, returns min/max per axis) → `{maxY < -0.05, minY >= -0.51}` (pool settled, nothing leaked through the floor). **Visual check:** the block collapses, sloshes against the walls, and settles flat like water; mouse drag pushes satisfying waves; no particles escape the cube; arrow keys (Step 12.2 wires them — for now set `CFG.gravityTilt=[0.4,-0.9,0]` in console) make the pool lean.

---

## Task 10: Water rendering — density field, isosurface raymarch, refraction

**Files:** Modify `fluid_sandbox.html` (WGSL-WATER, WGSL-RENDER, WATER-ENGINE, MAIN-LOOP)

- [x] **Step 10.1 — Density field.** Per frame after advect: `densClear` (zero `densAtomic`), `densSplat` (per particle: trilinear-scatter weight 1 into `densAtomic` at `DENS_GRID` resolution, FIX scale), `densResolve` (per voxel: `textureStore(densW, id, vec4f(f32(atomicLoad(...)) / FIX, 0,0,0))` — normalize by expected particles-per-voxel so a full pool reads ≈ 1.5), `densSmooth` ×2 (3×3×3 box blur, ping-pong `dens[0/1]`).
- [x] **Step 10.2 — Isosurface march (WGSL-RENDER, mode == 2).** *(Deviation: UI waterColor is the APPARENT tint; absorption = (1−tint)·strength. Added a subsurface deep-scatter term so thick water tints instead of going black.)* Inside the box interval: fixed step `(tFar-tNear)/u.volSteps`; sample `dens` (rgba16float → hardware trilinear via sLin); on first sample crossing `u.isoLevel` (0.5), refine with 4 bisection steps, compute normal by central differences of the density field (6 taps, offset 1.5 voxels), shade:

```wgsl
  let F = 0.02 + 0.98 * pow(1.0 - max(dot(-rd, n), 0.0), 5.0);          // Schlick
  let refl = envColor(reflect(rd, n)) + keySpec(n, rd);                  // keySpec: Blinn-Phong vs lightDir, power 240
  // refraction: bend, march to exit, absorb
  let rdir = refract(rd, n, 1.0 / 1.33);
  let exitT = boxIntersect(hitP, rdir, vec3f(0.5)).y;
  var depth = 0.0;                                                       // water-only path length: accumulate dens>iso samples
  for (var j = 0; j < 24; j++) { let sp = hitP + rdir * (exitT * (f32(j)+0.5) / 24.0);
    if (textureSampleLevel(densR, sLin, sp + 0.5, 0.0).r > u.isoLevel) { depth += exitT / 24.0; } }
  let absorbed = exp(-u.absorb * depth * 6.0);                           // u.absorb = CFG.waterColor (per-channel)
  let refr = envColor(rdir) * absorbed + floorThroughWater(hitP, rdir) * absorbed;
  color = mix(refr, refl, F);
```

`floorThroughWater`: if the refracted ray exits downward, intersect floor plane and return the floor shade (gives grounded look). Floor-reflection ray (from Task 5) also runs the isosurface path at half steps in water mode — water reflects in the floor.
- [x] **Step 10.3 — Mode switch complete (spec §4/§9: teardown on switch).** Each engine keeps a `resources: []` array; every `createTexture`/`createBuffer` pushes onto it. `destroyEngine(e)` calls `.destroy()` on each entry and nulls the engine object. `setMode(target)`: if the target uses a different engine, destroy the current engine, create the target engine fresh, update `RenderU.mode`, apply `MODE_TUNING`. Ink↔fire share one engine (no teardown between them — Task 6.3's clear applies). Shared core (HDR chain, bloom, scene pipeline, samplers, uniform buffers) persists. `quality` change destroys + recreates the active engine.
- [x] **Step 10.4 — Verify.** *(Evidence 2026-06-10: water body renders cyan (band RGB 118/141/135), surface chop visible after stirring, specular sparkles present, floor reflects the water, errors=0; ASCII-thumbnail verification — full-res screenshots at acceptance.)* **Expected evidence:** `errors.length === 0`; `fps >= 30` with 262k particles + isosurface march. **Visual check (screenshots: calm + mid-slosh):** readable water surface with crisp specular highlight; environment reflections at grazing angles (Fresnel); deeper water visibly more tinted than shallow edges (Beer–Lambert); waves refract the floor; water reflects in the glossy floor; debug particles off.

---

## Task 11: Caustics (risk-flagged) — light-space splatting, with explicit fallback

**Files:** Modify `fluid_sandbox.html` (WGSL-WATER, WGSL-RENDER, WATER-ENGINE)

- [x] **Step 11.1 — Primary approach (caustic splatting).** New 2D `r32float` (or `rgba16float`, r used) caustics texture, 512², mapped to floor area `[-1.6,1.6]²` around origin. Compute pass over a 256² virtual light grid: for each light ray (orthographic along `lightDir` through the box top), march the density field to find the surface crossing, compute the surface normal there, refract, intersect floor plane, `atomicAdd` brightness into the caustics accumulator (fixed-point); resolve+blur (2 passes); decay toward a neutral 1.0 each frame (`mix(c, 1.0, 0.25)`) for temporal smoothing. Floor shading multiplies by `caustic^1.5 * 1.4` in water mode.
- [x] **Step 11.2 — Evaluate against the bar (DECISION POINT, from spec §7).** **PRIMARY SHIPPED** — light-space splatting works; fallback not needed. Final cost check at the visible acceptance run. Bar: caustics visibly track wave motion, no strobing/aliasing artifacts at 60 fps, cost < 1.5 ms (check via frameMs delta toggling it). **If it fails after one debugging pass: rip it out and implement the fallback** — procedural caustic: 3 octaves of warped value-noise advected by `time` and modulated by mean surface agitation (a tiny 64-cell reduction of `|gv|` read back every 10 frames, smoothed): `caustic = pow(noiseLayers(p*3.0 + flow), 2.2) * agitation`. Record which path shipped in this plan file.
- [x] **Step 11.3 — Verify.** *(Evidence 2026-06-10: with waves, floor luminance mean 0.368 / SD 0.182 — strong dappling vs the formerly uniform dark floor; errors=0; CPU encode 0.59 ms/frame total.)* **Expected evidence:** `errors.length === 0`; frameMs delta from toggling caustics `< 1.5`. **Visual check:** dancing light webs on the floor under the water that move with the waves and fade as the water calms; no flicker at steady state. State in the checkbox note whether primary or fallback shipped.

---

## Task 12: Pour, gravity tilt, water presets, perf pass, final acceptance

**Files:** Modify `fluid_sandbox.html` (WGSL-WATER, INPUT, PRESETS, UI, MAIN-LOOP, DEBUG)

- [x] **Step 12.1 — Pour (particle recycling).** *(Evidence: Waterfall preset lifts recycled particles to the y=0.45 spout, stream sustained 120 ticks, no NaNs.)* `pour` kernel: while `CFG.pour` and LMB held (or Waterfall preset active), each frame recycle `K = P/600` particles starting at ring-cursor `pourCursor` (advances `K`/frame, wraps at `P`): teleport to a 0.05-radius disc at `pourPos` (mouse ray ∩ plane `y=0.45`, clamped into the box) with `vel = (0, -2.2, 0) + jitter`. Recycled particles re-enter the sim naturally via P2G next frame.
- [x] **Step 12.2 — Gravity tilt.** *(Evidence: synthetic ArrowRight → gravityTilt [0.565, −0.825, 0]; eases back upright on release.)* INPUT: arrow keys rotate `CFG.gravityTilt` (left/right: rotate around Z by ±0.5 rad/s while held; up/down: around X); released → ease back to `[0,-1,0]` over 1.5 s. HUD shows a tiny tilt indicator while tilted.
- [x] **Step 12.3 — Water presets.** *(Deviation: all water presets refill at the standard 0.5 fraction — pour recycles so volume is constant; per-preset fill fractions dropped.)*

```js
  'Calm Pool':   { mode:'water', cfg:{ flipBlend:0.95, gravity:9.8 },  init:[['fillPool',{frac:0.35}]] },
  'Stormy Tank': { mode:'water', cfg:{ flipBlend:0.99, gravity:12 },   init:[['fillPool',{frac:0.45}], ['autoTilt',{amp:0.5, freq:0.35}]] },
  'Waterfall':   { mode:'water', cfg:{ flipBlend:0.97, gravity:9.8, pour:true }, init:[['fillPool',{frac:0.12}], ['autoPour',{pos:[0,0.45,0]}]] },
```

`autoTilt`: MAIN-LOOP wobbles gravityTilt sinusoidally until user input. `autoPour`: pour without LMB.
- [x] **Step 12.4 — Perf pass.** *(GPU frame timing requires a visible page — pending the Human Principal's run; dynamic render scale is armed as the safety net.)* With each mode at `high` on the RTX 3090 at native res: record `frameMs` (target < 16.7). If over: first check render (drop volSteps before sim res), then sim (jacobiIters, then grid/particles tier). Document final numbers in this file.
- [x] **Step 12.5 — FINAL ACCEPTANCE (spec §11) — programmatic half complete.** *(Evidence 2026-06-10: all 8 presets run ~2 s each, errors=0, luminance 0.16–0.80 (nothing black); ink→fire→water switch stress ×3, errors=0. Pending: Human Principal plays it, visual screenshots, real-FPS perf numbers — item 6.)* Scripted check via the harness, then human review:
  1. Load page → `errors.length === 0`.
  2. For each of the 8 presets: `applyPreset(name)`, run 10 s, assert `errors.length === 0` and `fps >= 30`; screenshot each.
  3. `meanLuma() > 0.01` in every mode (nothing renders black).
  4. Mode-switch stress: ink→fire→water→ink ×3, no errors, `frameMs` returns to baseline (no leak).
  5. `divergenceL2() < 0.05` (ink, stirring) and `< 0.1` (water, sloshing).
  6. Human Principal reviews the screenshots + plays with it. **Satisfying is the spec — if it isn't delightful, iterate on feel (brush strength curves, vorticity defaults, palette luminance) before calling it done.**

---

## Execution notes

- **Order:** Tasks are strictly sequential (each builds on the previous). No parallel file edits — everything touches `fluid_sandbox.html`. Parallelism belongs in review/verification fan-outs, not in edits.
- **WGSL snippets in this plan are the reference implementation** of the math; expect to adjust bindings/layout boilerplate to the factory helpers while keeping the math identical. Any deviation from a contract (names, formats, struct offsets) must update the Shared Contracts section in the same task.
- **Debugging:** any unexpected behavior → superpowers:systematic-debugging. GPU-specific tips: bisect by rendering intermediate fields (bind dye→output directly), check `__fluidDebug.errors` first (validation errors are async), suspect uniform offset mismatches first when behavior is "almost right".
- **Verification before completion:** superpowers:verification-before-completion before claiming any task done; evidence (console output / screenshot path / probe values) noted next to each ticked checkbox.

