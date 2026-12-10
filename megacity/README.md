# Megacity Overdrive — Zero-Asset Pure-Code Hardware Ray-Traced Aerial NFS Edition

A 100% pure-Entelechy real-time cyberpunk **aerial street-racing & quantum-breach** metropolis (`349,312` procedural raster triangles + `244,608` Multi-Mesh Hardware RT triangles, `201` Kernels, `97` graph nodes, **zero external textures, meshes, or audio files**), built on [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg) and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg):

- **Complete Arcade Game Loop & Zero-Loop WebGPU UI (`kernels/game_loop.ent`, `kernels/ui_menu.ent`, `kernels/font_atlas.ent`)**:
  - **TITLE Menu** over the high-altitude hovering *Cyber-Beast v4* overlooking the 420m Citadel & Mirror Basin (`SKY CIRCUIT (2 LAPS)`, `DESTRUCTION RUSH (60S)`, `FREE FLIGHT`, `OPTIONS`)
  - **Live OPTIONS Menu** with 7 real-time settings: Handling (`NFS DRIFT` / `GRIP PRO` / `AD-TUNED (IR)`), Flight (`AERO NFS DRIFT` / `AERO CRUISE`), Weather (`IMAX DAYLIGHT` / `GOLDEN DUSK` / `STORM NIGHT`), Camera (`DYNAMIC NFS` / `CLOSE` / `WIDE`), Destruction FX (`NORMAL` / `HIGH` / `EXTREME`), Audio (`FULL` / `SFX ONLY` / `LOW` / `MUTED`), and `AD LIVE TUNE (ON / OFF)`
  - **3-2-1-GO! Launch Countdown**, **PAUSED Menu (`Esc` / `P`)**, **RESULTS Grade Screen (`S / A / B / C` + Best Records)**, and an O(1) zero-loop single-lookup UI shader for fast WebGPU startup
- **True Need-for-Speed Aerial 3D Drift Flight (`kernels/hero_flight.ent`, `kernels/camera.ent`)**:
  - Decoupled 3D nose orientation and world velocity vector for high-altitude inertia slip-angle drifting (`Space` aerial drift thruster or brake-tap turn entry + Drift-Exit Turbo Surge)
  - Smooth `Q`/`E` dive & climb, 6-speed pulse gearbox with live RPM redline tachometer & upshift backfire plumes, and a NOS tank recharged by drifting, smashing aerial targets, clearing Holo-Boost Sky-Gates, and Quantum Wall-Breaches
  - Dynamic velocity-blended 3D NFS chase camera with lateral drift swing-out, NOS FOV stretch, damped impact shake, and 3 presets (`C`)
- **3D Aerial Physical Destruction System (`kernels/destruction.ent`)**:
  - 32 floating destructible targets along the 3D Sky-Gate circuit (`y = 16m..52m`): Aerial Laser Roadblocks, Floating Cyber Energy Cores, Hovering Aero Buoy Arrays, Giant Sky Holo-Billboards, and 8 flying Sky-Patrol Interceptor Cruisers for **TAKEDOWN!** bonuses
  - 512 ballistic tumbling 3D debris shards raining down the skyline canyon, 128 rear-pod aerial drift sparks, and 4 shared Multi-Mesh Hardware RT passes (`native.trace@2`) with **Quantum Phase-Breach** skyscraper wall disintegration & Tactical Railgun Laser crater ablation
- **Native Differentiable World IR (`kernels/nfs_tuning.ent`)**:
  - Live GPU reverse-mode `node tune_grads: grad` + `neural.adam_step@1` auto-tuning 6 NFS handling physics parameters at 60+ FPS with zero hand-written derivatives (plus a live 48-frame `AD-IR LOSS` HUD sparkline)
  - Dedicated `bptt_car` `<~` trajectory probe supporting Creation Protocol `op: "grad"` and $O(\sqrt{T})$ checkpointed multi-frame BPTT `op: "solve"`
- **Zero-Asset 16× Anisotropic Procedural PBR & 48 kHz Audio**:
  - Seven `1024×1024` seamless procedural PBR maps generated once on GPU Frame 0 (`rt_cinema.entpkg`), Halton 8-sample TAA, GTAO, volumetric storm clouds & forked lightning, and a 48 kHz real-time procedural NFS turbine/drift/smash/cinema audio synth

## Launch

Ensure [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg) and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) are cloned in your `ENTELECHY_PACKAGES` shelf alongside the built-in engine packages, then run:

```sh
entelechy-player megacity/scene.esn --backend gpu --window 1280x720
```

Export a self-contained single-file WebGPU HTML5 build:

```sh
entelechy-export megacity/scene.esn --out megacity.html --name "Megacity Overdrive"
```

## Controls

- **Menus**: `W/S` or `Up/Down` navigate · `A/D` or `Left/Right` change option · `Enter` / `Space` / **Mouse Click** confirm · `Esc` / `P` back or pause
- **Aerial Flight (`AERO NFS DRIFT` default)**:
  - `W/S` or `Up/Down`: Throttle / Air-Brake & Reverse (rev during `3-2-1` countdown for Launch Boost)
  - `A/D` or `Left/Right`: Speed-sensitive banked yaw steering
  - `Q/E`: Dive / Climb through high-altitude sky corridors
  - `Space`: **Need-for-Speed Aerial Drift Thruster** (3D slip-angle slide, sparks, combo multiplier & NOS recharge)
  - `Shift`: **Supersonic NOS Boost** (380+ KM/H + Mach shock-diamond plumes + Quantum Wall-Breach through any skyscraper)
  - `Left-Click` / `B`: **Hardware-RT Volumetric Tactical Railgun Laser** (blasts aerial targets, Patrol Interceptors & carves glowing craters into skyscrapers)
  - `V`: Toggle between **Aero NFS Drift** and **Aero Cruise**
  - `C` / `L` / `X` / `H` / `M` / `R`: Cycle Chase Camera / Weather & Time-of-Day / Forked Lightning Strike / Toggle HUD / Mute 48 kHz Audio / Restart Run
  - `1`–`5` / `6` / `F`: 6 Pure-Cinema Director Cameras & return to flight

## Verification & Differentiable IR Protocol Probe

Verify deterministically on GPU:

```sh
entelechy check megacity/scene.esn
entelechy replay --backend gpu megacity/tests/megacity.replay
```

Multi-frame $O(\sqrt{T})$ checkpointed BPTT trajectory solve over the Creation Protocol (`entelechy serve megacity/scene.esn`):

```json
{"op":"solve","constraints":["output(bptt_car.x) == -54.0","output(bptt_car.z) == 48.0"],"free":["bptt_steer","bptt_throttle"],"bounds":{"bptt_steer":[-1.0,1.0],"bptt_throttle":[0.0,1.0]},"steps":30,"from_initial":true,"max_iters":25,"tolerance":0.001}
```
