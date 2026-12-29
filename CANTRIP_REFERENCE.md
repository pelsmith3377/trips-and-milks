# Cantrip `.trip` Authoring Quick Reference (Agent-Optimized)
Source: `https://www.geisswerks.com/cantrip/docs/cantrip_preset_authoring_guide.html`

---

## 1. File Format & Header
Single text file (`<name>.trip`). Header accepts JSON with `//` comments and trailing commas.
```js
/* cantrip
// 1-2 line summary of visual effect and technique.
{
  "file_format_version": 1,     // REQUIRED, always 1
  "render_scale": 1.0,          // optional (0 < s <= 1); smaller of preset & player limit wins
  "run_at_30_hz": false,        // optional; true targets 30 Hz (default 60 Hz)
  "license": "CC0",             // optional
  "rating": 0,                  // integer 0..5
  "assets": []                  // auto-maintained for literal filenames; list dynamic filenames here
}
*/
```
- **Conventions**: Put main tuning knobs as `const kName = ...; // short comment` right after header and at top of each `wgsl` block. Share constants via `${kName}` in `wgsl` template literals (`wgsl` uses `String.raw`).
- **Limits**: Preset source <= 256 Ki chars / 1 MiB; <= 64 asset files / 16 MiB total; <= 128 GPU resources / 256 MiB / 8 ping-pong pairs / 1,152 commands per frame; `u` uniform block <= 16 KiB; WGSL shader <= 65,536 chars; texture axis <= 8,192 px (decoded image <= 4,096 px).

---

## 2. Lifecycle & 6-Stage Frame Pipeline
Top-level vars/helpers persist across frames (reset on preset restart/resize). Setup in `init()`, per-frame in `frame(f)`.
```
Stage 1: api.warp_prep()       -> calls warp_prep(f)         [offscreen: fluid, particles, noise, SDF, blur('warp')]
Stage 2: api.warp(pass?)       -> REQUIRED; reads warp(N-1)  [writes warp(N); no arg = passthrough]
Stage 3: api.draw('warp', ...) -> optional, repeatable       [feeds back into warp(N+1); CANNOT sample texture warp]
Stage 4: api.draw('display',..)-> optional, repeatable       [this frame only; copies warp(N) once on 1st draw]
Stage 5: api.display_prep()    -> calls display_prep(disp,f) [offscreen: blur('display'), SDF('display'), etc.]
Stage 6: api.display(pass?)    -> REQUIRED; reads display    [writes screen; no arg = passthrough]
```
- **Sampling rules**:
  - `texture warp;`: readable in stages 1–2 (prev frame) and 4–6 (finished current warp). **Forbidden in stage 3**.
  - `texture display;`: readable in stages 5–6 only. **Forbidden in stages 1–4**.
  - `'warp'` and `'display'` share the frame's depth buffer; call `api.clear_depth()` when switching cameras/layers.
  - First `draw('display', ...)` allocates an extra display copy; `api.display(pass)` alone does not.

---

## 3. Built-in Objects: `u`, `f`, `d`, `api`
### `u` (Uniforms)
- Declare all fields in `init()`; first assignment sets WGSL type (`number` -> `f32`, `api.u32(n)` -> `u32`, `api.vec4(x,y,z,w)` -> `vec4f`, `api.f32_array(count|values)` -> `array<f32, N>`).
- Each draw/dispatch **snapshots** `u` at call time (safe to mutate `u` between draws in one frame).
- `api.f32_array`: fixed positive length, finite `f32`, 4 bytes/elem, total `u` <= 16 KiB.

### `f` (Frame Inputs — available in JS `frame(f)`/`warp_prep(f)`/`display_prep(d,f)` AND WGSL)
| Field | Type | Meaning |
|---|---|---|
| `f.time`, `f.dt` | `f32` | **Smoothed** animation clock & step (`1 / f.fps`). Pair together for steady motion. |
| `f.time_raw`, `f.dt_raw` | `f32` | **Elapsed** animation clock & step since last submitted frame. Pair together. |
| `f.true_time`, `f.true_dt` | `f32` | Real wall-clock seconds since visit start (continues while frozen). |
| `f.fps`, `f.motion_pow` | `f32` | Smoothed solo FPS; `motion_pow = 60.0 / f.fps = 60.0 * f.dt`. |
| `f.frame` | `u32` | Preset update counter (starts at global frame % 15000). Don't test `== 0` for 1st frame; use a JS flag. |
| `f.width`, `f.height`, `f.aspect` | `f32` | Render pixel dims & `width / height`. In `init()`, use `api.width`, `api.height`. |
| `f.pixel` | `vec2f` | `1.0 / vec2f(f.width, f.height)` (texel size in UV). |
| `f.extent` | `vec2f` | `(width, height) / max(width, height)`. Visible Cantrip XY spans `[-f.extent, +f.extent]`. |
| `f.rms` | `f32` | Mono audio RMS. **Use `f.rms > 0.001` to gate silence** (bands default to `1` in silence!). |
| `f.bass`, `f.mid`, `f.treb` | `f32` | Immediate relative band levels (`1.0` = typical, `> 1.4` = hit). |
| `f.bass_att`, `f.mid_att`, `f.treb_att` | `f32` | Smoothed band levels (fast attack, slower release). |
| `f.sample_rate` | `f32` | Audio sample rate in Hz. |
| `f.wave_sample_count`, `f.wave_unaligned_sample_count` | `u32` | Samples/channel (640 aligned, 768 unaligned). Also on `api.*` in `init()`. |
| `f.spectrum_bin_count`, `f.spectrum_level_count` | `u32` | 512 bins, 10 mip levels. Also on `api.*` in `init()`. |

### `d` (Mesh Draw Values — in mesh material WGSL)
- `d.mvp` (`mat4x4f`), `d.view` (`mat4x4f`), `d.color` (`vec4f`).

### Coordinate Systems, Color & Samplers
- **Cantrip XY**: origin `(0,0)` center, `+X` right, `+Y` up; long side = 2 units (`[-1, 1]`), short side = `[-short/long, +short/long]` = `[-f.extent, +f.extent]`.
- **UV**: `(0,0)` top-left, `(1,1)` bottom-right.
  - XY -> UV: `cantrip_uv(xy)` (**grid/vertex shaders ONLY**) or `0.5 + vec2f(0.5, -0.5) * xy / f.extent` (**works in any shader, incl. particles/compute**)
  - XY -> clip: `cantrip_position(xy)` (**grid/vertex shaders ONLY**)
- **Color**: Linear HDR (`rgba16float`) everywhere by default. Built-in WGSL helpers (auto-injected, reserved names):
  - `linear_to_srgb(vec3f) -> vec3f`
  - `srgb_to_linear(vec3f) -> vec3f`
  - `quantize_unorm8(vec3f) -> vec3f`
- **Samplers** (built-in): `linear_clamp`, `linear_wrap`, `nearest_clamp`, `nearest_wrap`.
- **Framerate independence**: Multiply additive displacement by `f.motion_pow`; raise multiplicative zoom/decay to `pow(factor, f.motion_pow)` or use `exp(-rate * f.dt)`.

---

## 4. Passes, Grids, Vertex Warping & Offscreen Resources
### `api.pass(opts)`
```js
const p = api.pass({
  name: 'optional label',
  shader: wgsl`...`,
  output: tex,                  // optional writable texture; omit for warp/display/draw
  load: false,                  // only with output; true preserves previous pixels for blending
  blend: 'opaque',              // 'opaque' | 'alpha' | 'add'
  grid: [cols, rows],           // optional fixed grid (each >= 2, cols*rows <= 65536)
  topology: 'line_strip',       // procedural: 'points' | 'lines' | 'line_strip' | 'triangle_list'
  vertices: count,              // procedural vertex count
});
```
- **Run offscreen**: `p.run()` or `p.run(count)` or `p.run(inputTex)` or `p.run(inputTex, count)` (if shader declares `texture input;`). Input and output must be distinct.
- **Draw to warp/display**: `api.draw('warp'|'display', passOrDrawable, opts?)`, `api.draw_instanced('warp'|'display', pass, instanceCount)`.
- **Vertex-shader warp rule (CRITICAL PERFORMANCE)**:
  - Default fragment-only pass = 1 fullscreen triangle (`1x1`).
  - Writing `@vertex fn vertex(@builtin(vertex_index) i: u32) -> CantripVertex { var v = grid_vertex(i); ... }` auto-enables an **adaptive ~6,400-vertex isotropic grid** (`107x60` at 16:9, `80x80` at 1:1).
  - Move all smooth low/medium-spatial-frequency UV warps into `@vertex` (`v.uv = cantrip_uv(v.xy + flow * f.motion_pow)`), keeping `v.xy` untouched for fragment masks/fine ripples. Move geometry with `v.position = cantrip_position(...)`. `grid_size` (`vec2u`) is available in WGSL.
- **2D procedural vertex**: return `Vertex2D` via `vertex2d(xy, rgba)` (Cantrip supplies default fragment shader).

### Textures, Images, Buffers, Ping-Pong
- `api.texture({name, size: [w,h] | scale: 0.5, format: 'rgba16float'|'rgba8unorm'|'rgba8unorm-srgb'|'r16float'|'r32float', storage: false, mipmaps: false, data?})`
  - `.width`, `.height` read-only. If `mipmaps: true`, call `tex.generate_mipmaps()` after last write and before sampling.
  - Note: `r32float` portable reads require `textureLoad` (not linear sampling).
- `api.ping_pong({name: 'ink', texture: {size, storage: true, ...}})`
  - Claims `ink`, `ink_read`, `ink_write`, `ink_a`, `ink_b` (base name <= 58 chars).
  - JS handles: `pair.read`, `pair.write`, `pair.swap()`. WGSL: `texture ink_read;`.
- `api.image('file.jpg', {name, color_space: 'srgb'|'linear', mipmaps: false})` -> `texture <name>;`.
- `api.buffer({name, byte_length})` -> JS `api.update(buf, typedArray)` -> WGSL `buffer <name>;` (defaults `array<f32>`) or `buffer <name>: array<vec4f>;`.

---

## 5. 3D Geometry, Cameras & Materials
- `api.camera({position: [0,0,3], target: [0,0,0], fov: 1.0, near: 0.05, far: 15})` (perspective or orthographic; mutate `.position`, `.target`, etc. before draw).
- `api.mesh({primitive: 'cube'|'sphere'|'dodecahedron'|..., normal_mode: 'auto'|'smooth'|'flat', ...})` (or custom vertices/normals).
- `api.obj('d8.obj', {normal_mode: 'auto'|'smooth'|'flat'})`.
- `api.random_primitive('lo'|'med'|'hi', {normal_mode})` — call only in `init()`; no `assets` entry needed (auto-reserves candidates).
- `api.material({shader: wgsl`@fragment fn main(input: CantripSurface) -> @location(0) vec4f { ... }`})` (omit `shader` for default lighting).
- `api.drawable({mesh, material})` -> `api.draw('display'|'warp', drawable, {camera, position, rotation, scale, color})`.

---

## 6. Audio: Waveforms & Spectrum
### Waveforms (floating-point, signed, oldest -> newest)
- **Aligned (`wave`)**: 640 samples/ch, independently phase-aligned per channel.
- **Unaligned (`wave_unaligned`)**: 768 samples/ch, simultaneous across channels (use for XY scopes).
- JS: `f.wave[0|1|2][i]` / `f.wave_unaligned[0|1|2][i]` (`0`=L, `1`=R, `2`=Mono).
- WGSL (auto-bound `rgba16float` 1-row textures, no `texture` decl needed): `textureLoad(wave, vec2i(i32(i), 0), 0)` (`.r`=L, `.g`=R, `.b`=Mono).

### Spectrum (10-level log-frequency mip chain, 30 Hz – 12,000 Hz)
- Levels 0..9 have widths `512, 256, 128, 64, 32, 16, 8, 4, 2, 1`. Bin `i` at level 0 = `30 * 400 ** (i / 511)` Hz.
- 3 temporal responses (fast attack, slower decay):
  - Regular (`~38ms` atk / `115ms` dec): JS `f.spectrum[lvl][i]`, WGSL `.r`
  - Slow (`~76ms` / `227ms`): JS `f.spectrum_slow[lvl][i]`, WGSL `.g`
  - Slowest (`~2.9s` / `8.7s`): JS `f.spectrum_slowest[lvl][i]`, WGSL `.b`
- WGSL (auto-bound `rgba16float`): `textureLoad(spectrum, vec2i(i, 0), lvl).rgb` or continuous `textureSampleLevel(spectrum, linear_clamp, vec2f(x, 0.5), 3.5).r`.
- Freq `hz` -> normalized `t = log(hz / 30) / log(400)`; exact level-0 texel center `x = (0.5 + 511.0 * t) / 512.0`.

---

## 7. Procedural 3D Noise & Curl Noise
```js
const n = api.noise3({
  name: 'clouds',                // default 'noise3'
  type: 'perlin',                // 'perlin' | 'value'
  interpolation: '30_quintic',   // '10_linear' (C0) | '20_cubic' (C1) | '30_quintic' (C2)
  seed: 0,                       // uint32 (same type+seed shares 1-2 MiB lattice)
  octaves: 'auto',               // 'auto' (up to 16, Nyquist-filtered) | 1..16
  lacunarity: 2,                 // (1, 4]
  gain: 0.5,                     // [0, 1]; use 0.35..0.42 for lit surfaces (slope scales by gain*lacunarity)
});
```
- **WGSL functions** (auto-injected for `name: 'clouds'`, `p: vec3f`, period 64 cells/axis):
  - `clouds(p) -> f32`, `clouds_grad(p) -> vec4f` (`.x`=height, `.yzw`=d/dxyz; fragment only, uniform control flow)
  - `clouds_lod(p, s) -> f32`, `clouds_grad_lod(p, s) -> vec4f` (any shader; explicit footprint `s` in 1st-octave cells/sample)
  - `clouds_single(p) -> f32`, `clouds_single_grad(p) -> vec4f` (1 unfiltered octave, any shader)
- **Baked 2D slice**: `const slice = n.texture({name, scale: 1 | size: [w,h], frequency: 4, gradient: false})`
  - Run in prep: `slice.run(z = 0, offset = [0, 0])`. `slice.output` is read-only handle (`.r` height, `.gba` grad if `gradient: true`).
- **2D Curl map**: `const wind = n.curl2({name, long_side: 320, frequency: 4, padding: 0})`
  - Run in prep: `wind.run(z = 0, offset = [0, 0])`. Pass `wind` to `api.particles({velocity: wind})`, or `wind.output` (with `padding: 0`) to `api.advection()`.
- **3D Curl (analytical)**: `const flow3 = n.curl3({scale: 1, rate: 0.1})`
  - **Set explicit `octaves` (e.g. `3`)** on `api.noise3` (zero footprint means `'auto'` would run 16 octaves!). Pass to `api.particles({space: 'world', velocity: flow3})`. No `.run()` needed.
- **WGSL deterministic hash** (PCG-style, fast):
  ```wgsl
  fn unit_hash(key: u32) -> f32 {
    var x = key * 747796405u + 2891336453u;
    x = ((x >> ((x >> 28u) + 4u)) ^ x) * 277803737u;
    x = (x >> 22u) ^ x;
    return f32(x & 0x00ffffffu) / 16777216.0;
  }
  ```

---

## 8. Blur & Bloom
```js
const bloom = api.blur({
  wgsl_function_prefix: 'glow',  // generates glow1..N(uv), glow(level, uv), glow_raw
  source_image: 'display',       // 'warp' | 'display' | 2D texture handle | otherBlur.level(k)
  source_channels: 'rgba',       // 1..4 chars from 'rgba' (e.g. 'a'->f32, 'br'->vec2f, 'rgb'->vec3f)
  levels: 3,                     // 1..8 (level 1 = 1/4 res, each next halves)
  precision: 'f16',              // 'f16' (HDR) | 'u8'
});
```
- Call `bloom.run()` in `warp_prep()` (for `'warp'` prev frame or offscreen tex) or `display_prep()` (for `'display'` or current `'warp'`).
- WGSL: `glow1(uv)`..`glowN(uv)`, continuous `glow(2.5, uv)`, or `texture glow_raw; textureSampleLevel(glow_raw, linear_clamp, uv, level - 1.0)`.

---

## 9. Signed Distance Fields
```js
const sdf = api.distance_field({
  source_image: mask,            // REQUIRED: 2D tex handle | 'warp' | 'display'
  source_channel: 'r',           // 'r'|'g'|'b'|'a'
  threshold: 0.5,                // >= inside (d < 0), < outside (d > 0)
  max_distance: 1.0,             // (0, 1] fraction of source's longer side; keep small for speed!
  scale: 1.0,                    // (0, 1] resolution scale
  channels_out: 1,               // 1 (r16float: signed dist) | 3 (rgba16float: .r=dist, .gb=nearest UV)
  name: 'distance_field',        // WGSL texture binding
});
```
- Call `sdf.run()` in `warp_prep()` or `display_prep()` (skip when mask is static). Output handle: `sdf.output`.
- **Sampling rule with `channels_out: 3`**: Sample `.r` with `linear_clamp`, sample `.gb` with **`nearest_clamp`**! Missing point within `max_distance` = `(-1, -1)`.
- Uses 1 ping-pong pair when propagation passes > 0 (`ceil(log2(max(1, max_distance * max(W, H))))` JFA passes).

---

## 10. Fluid Simulation & Advection
```js
const fluid = api.fluid({
  wgsl_function_prefix: 'flow',  // reserves 8 WGSL fns
  size: 'auto',                  // geometric mean of grid dims (default 80 -> ~6400 cells)
  aspect: 'auto',                // cols / rows (default display aspect)
  max_substeps: 3,               // 1..1152
  time_scale: 1,                 // >= 0 (0 pauses)
  advection: '20_maccormack',    // '10_semi_lagrangian' | '20_maccormack' | '30_bfecc'
  backtrace: 'midpoint',         // 'midpoint' | 'euler'
  pressure_iterations: 16,       // 1..1152
  velocity_decay: 0.15,          // drag/sec
  viscosity: 0,                  // XY^2/s
  vorticity_confinement: 0,
  noise_strength: 0, noise_size: 0.15, noise_rate: 0.5, noise_seed: 0,
  boundary: 'block',             // 'block' | 'wrap' | {x: 'wrap'|'block', y: 'wrap'|'block'}
  slip: 1,                       // 0 (no-slip) .. 1 (free-slip)
  obstacles: null, obstacle_channel: 'r', obstacle_cutoff: 0.5, obstacle_velocity: null,
  force_image: null,             // RG = accel in XY/s^2
  force_shader: null,            // wgsl`fn force(xy: vec2f, velocity: vec2f) -> vec2f { ... }`
});
```
- **Forces** (queue before `fluid.run()`, up to 256/frame; `falloff`: `'gaussian'|'smooth'|'constant'`):
  - `fluid.jet({xy, radius, acceleration: [ax, ay], falloff?})` (XY/s²)
  - `fluid.vortex({xy, radius, strength, falloff?})` (+CCW, -CW)
  - `fluid.impulse({xy, radius, velocity: [vx, vy] | radial: s, falloff?})` (one-shot XY/s, consumed once)
- **Run** (in `warp_prep(f)`): `fluid.run({time_scale?, pressure_iterations?, velocity_decay?, viscosity?, vorticity_confinement?, noise_strength?, noise_size?, noise_rate?, slip?, obstacle_cutoff?, advect?: [transport, ...]})`.
  - Read-only properties: `fluid.width`, `fluid.height`, `fluid.frame_dt` (simulated seconds advanced).
- **8 WGSL functions** (default prefix `flow`, take `uv: vec2f`):
  - `flow_velocity(uv) -> vec2f` (XY/s, +Y up), `flow_speed(uv) -> f32`, `flow_curl(uv) -> f32`, `flow_pressure(uv) -> f32`, `flow_divergence(uv) -> f32`, `flow_solid(uv) -> bool`, `flow_backtrace(uv) -> vec2f`, `flow_advect(tex, uv) -> vec4f`.
- **Image Advection**:
  ```js
  const tr = api.advection({
    image: pingPongPair,         // OR explicit: source_image: a, output: b (both storage: true)
    velocity: fluid,             // fluid handle OR 2D RG velocity texture
    advection: '20_maccormack', backtrace: 'midpoint', decay: 0,
    boundary: 'block', obstacles: null, obstacle_channel: 'r', obstacle_cutoff: 0.5, // raw vel tex only
  });
  ```
  - Run once/frame after `fluid.run()` via `tr.run({decay?})`, OR every substep via `fluid.run({advect: [tr]})`.

---

## 11. Particle Systems & Renderers
### System: `api.particles(opts)`
```js
const sys = api.particles({
  count: 16384,                  // REQUIRED, 1..1,000,000
  space: 'screen',               // 'screen' (Cantrip XY, Y-up) | 'world' (3D XYZ + camera)
  mode: 'continuous',            // 'continuous' | 'emitter'
  lifetime: 4,                   // >0 seconds (incl. fades) | negative = infinite
  fade: 0,                       // seconds at each end (<= lifetime/2)
  stagger: true,                 // randomize initial ages (continuous + finite lifetime)
  seed: 0,                       // uint32
  velocity: null,                // fluid | 2D RG tex | curl2() | curl3()
  integration: 'midpoint',       // 'midpoint' | 'euler'
  data: null,                    // 'f32' | 'vec2f' | 'vec3f' | 'vec4f' (persistent per-particle)
  shader: motion_wgsl,           // optional WGSL hooks
});
```
- **Advance** (in `warp_prep(f)`): `sys.run({dt?, speed?, time?})` (`dt` defaults to `fluid.frame_dt` or `f.dt`; `speed: 0` skips auto-advection).
- **Emitter bursts** (before `sys.run()`, up to 64/run): `sys.emit({count, position?: [x,y,z?], data?: [a,b,c,d]})`.
- **Optional WGSL hooks** in system `shader`:
  - `fn recycle(p: Particle) -> bool` (respawn in continuous, retire in emitter; works with `lifetime: -1`)
  - `fn spawn(p: Particle) -> Particle` (on birth)
  - `fn velocity(pos: vec3f, t: f32) -> vec3f` (custom auto-integrated field; omit JS `velocity`)
  - `fn update(p: Particle, dt: f32) -> Particle` (runs every live step incl. birth; copy `var q = p; ... return q;`)
  - Built-in helper when JS `velocity` is set: `particle_velocity(pos: vec3f, t: f32) -> vec3f`.
- **`Particle` fields**: `id: u32`, `age: f32`, `born: bool`, `first: bool`, `seed: f32`, `random: vec4f`, `index: u32`, `count: u32`, `burst: vec4f`, `pos: vec3f`, `prev: vec3f`, `reset: bool` (set `true` on teleport to break streak/ribbon!), `rgb: vec3f` (linear HDR, default white), `radius: f32` (default `0.003`), `data` (chosen type, zeroed on birth), `rotation: vec3f` (XYZ radians, billboards use `.z`).

### 5 Renderers (created in `init()`, drawn via `view.draw('warp'|'display', {gain?, camera?})`)
- **Shared options**: `count`, `size: 1`, `radius` (overrides `p.radius`), `gain: 1`, `blend` (`'add'` lights/billboards, `'opaque'` meshes, `'alpha'`), `depth` (`'none'` lights/billboards, `'auto'|'read'|'write'|'none'` meshes), `shader`.
1. `sys.dots({min_radius_px: 1, falloff: 2, ...})`
2. `sys.streaks({min_radius_px: 1, falloff: 3, shutter: 'frame'|seconds, max_length?, ...})`
3. `sys.ribbons({min_radius_px: 1, falloff: 2, seconds: 0.2, segments: 3, ...})` (`segments` 1..32; all ribbon views on a system must share `seconds` & `segments`)
   - Light renderer WGSL hooks: `fn haze(z: f32) -> f32`, `fn blur_radius(z: f32) -> f32`, `fn dot_alpha(k: f32) -> f32` (dots), `fn stroke(p: Particle, corner: vec2f) -> Stroke` (streaks; call `project_streak(p, corner, shutter, reach)`), `fn stroke_color(v: Stroke) -> vec4f`. `Stroke`: `clip: vec4f, shape: vec3f, rgb: vec3f, extra: f32`.
4. `sys.billboards({texture?, uv: [0,0,1,1], aspect: 1, angle: 0, ...})`
   - WGSL hooks: `fn sprite_uv(p: Particle, uv: vec2f) -> vec2f`, `fn sprite_color(v: Sprite, texel: vec4f) -> vec4f`. `Sprite`: `clip, uv, corner (-1..1), rgb, id`. `load_particle(v.id)` available.
5. `sys.meshes({mesh: shape | [s1, s2, ...], cull: 'none'|'front'|'back', ...})` (1..128 meshes; each slot picks once)
   - WGSL hook: `fn mesh_color(v: ParticleSurface) -> vec4f`. `ParticleSurface`: `clip, uv, world_position, normal, rgb, id`. `load_particle(v.id)` available.

---

## 12. Text & Labels
```js
const text = api.text({size: 0.04, style: 'font-weight: bold', background: [0,0,0,0.6]});
text.draw('display'|'warp'|offscreenTex, 'Line 1<br><span style="color:#7ce6da">Val</span>', {
  ss_pos: [x, y],               // screen square coords (overrides ws_pos)
  ws_pos: [x, y, z], camera,    // 3D world-attached label
  ws_zbuf_mode: 'write',        // 'write' | 'read' | 'none'
  anchor: 'center',             // {top|center|bottom}-{left|center|right} (or 'center')
  offset: [0, 0], angle: 0, size: 0.04, scale: 1,
  style: '', color: [1,1,1,1], background: [0,0,0,0], blend: 'alpha'|'add',
});
```
- Span CSS allowed: `color`, `opacity`, `font-family`, `font-size` (`em`/`%`), `letter-spacing` (`em`/`px`), `font-weight`, `font-style`, `text-decoration`. Escape `&lt;`, `&gt;`, `&amp;`.
- Bitmap is cached while string+style+size stay identical; animate `scale`/`color`/`ss_pos`/`ws_pos`/`angle` cheaply.

---

## 13. Reserved Names & Gotchas
- **Identifier rules**: `[A-Za-z][A-Za-z0-9_]*`, max 64 chars, case-sensitive.
- **Frequent WGSL reserved-word traps** (NEVER use for `u.*`, resources, WGSL local `let`/`var` names, fns, struct fields):
  `active`, `filter`, `pass`, `smooth`, `target`, `type`, `self`, `Self`, `set`, `get`, `mod`, `match`, `move`, `ref`, `std`, `super`, `use`, `where`, `yield`, `abstract`, `final`, `override`, `shared`, `static`, `inline`, `layout`, `precision`, `precise`, `common`, `patch`, `partition`, `resource`.
- **Complete 172 WGSL keywords & reserved words**:
  `NULL Self abstract active alias alignas alignof as asm asm_fragment async attribute auto await become break case cast catch class co_await co_return co_yield coherent column_major common compile compile_fragment concept const const_assert const_cast consteval constexpr constinit continue continuing crate debugger decltype default delete demote demote_to_helper diagnostic discard do dynamic_cast else enable enum explicit export extends extern external fallthrough false filter final finally fn for friend from fxgroup get goto groupshared highp if impl implements import inline instanceof interface layout let loop lowp macro macro_rules match mediump meta mod module move mut mutable namespace new nil noexcept noinline nointerpolation non_coherent noncoherent noperspective null nullptr of operator override package packoffset partition pass patch pixelfragment precise precision premerge priv protected pub public readonly ref regardless register reinterpret_cast require requires resource restrict return self set shared sizeof smooth snorm static static_assert static_cast std struct subroutine super switch target template this thread_local throw trait true try type typedef typeid typename typeof union unless unorm unsafe unsized use using var varying virtual volatile wgsl where while with writeonly yield`
- **Also forbidden on `u` & resources**: `constructor`, `prototype`, `then`.
- **Also forbidden on resources (allowed on `u.*`)**:
  `CantripDraw`, `CantripFrame`, `CantripMeshInput`, `CantripSurface`, `CantripUniforms`, `CantripVertex`, `Vertex2D`, `array`, `cantrip_mesh_vertex`, `cantrip_position`, `cantrip_surface`, `cantrip_uv`, `cantrip_vertex`, `d`, `display`, `f`, `f32`, `grid_size`, `grid_vertex`, `i32`, `input`, `linear_clamp`, `linear_to_srgb`, `linear_wrap`, `main`, `mat3x3`, `mat4x4`, `nearest_clamp`, `nearest_wrap`, `quantize_unorm8`, `sampler`, `spectrum`, `srgb_to_linear`, `texture_2d`, `texture_3d`, `texture_storage_2d`, `u`, `u32`, `vec2`, `vec2f`, `vec2u`, `vec3`, `vec4`, `vec4f`, `vertex`, `vertex2d`, `warp`, `wave`, `wave_unaligned`.
- **Auto-claimed prefixes**:
  - Particles: `ct_particle*`, `ct_*`, `Particle*`, `particle_velocity`, `load_particle`, `particle_knot`, `Stroke`, `Sprite`, `ParticleSurface`, `project_streak`.
  - Fluid: `cantrip_flow*`, `cantrip_ink*`, `ct_*`, `<prefix>_{velocity,speed,curl,pressure,divergence,solid,backtrace,advect}`.
  - Noise: `<name>`, `<name>_{grad,lod,grad_lod,single,single_grad}`, `<name>_curl`, `<name>_texture`.
  - Blur: `<prefix>`, `<prefix>1..N`, `<prefix>_raw`.
  - Ping-pong: `<name>`, `<name>_{read,write,a,b}` (base <= 58 chars).
  - SDF: `distance_field` (default).

---

## 14. Legacy MilkDrop Helpers (Conversions Only — Avoid in New `.trip`)
- `api.legacy_mesh_warp({shader, layout, per_vertex, polar, zoom_mode, from_buffer, mesh})`
- `api.legacy_composite_shader({shader, inputs, tint})` (`DisplayVertex`: `radius`, `angle`, `hue`, `shade`)
- `api.legacy_wave_data()`, `api.legacy_wave(...)`, `api.legacy_custom_wave(...)`, `api.legacy_shape(...)`, `api.legacy_strokes(...)`
- `api.legacy_motion_vectors(...)`, `api.legacy_darken_center(...)`, `api.legacy_borders(...)`
- `api.legacy_blur(...)`, `api.legacy_noise(...)`, `api.legacy_rand(n)`, `api.legacy_shader_rand()`, `api.legacy_shader_rand4()`
