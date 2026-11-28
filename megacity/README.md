# Megacity — Zero-Asset Pure-Code Hardware Ray-Traced Edition

A 100% pure-Entelechy real-time futuristic metropolis (`349,312` procedural raster triangles + `244,608` Multi-Mesh Hardware RT triangles, `129` Kernels, `69` graph nodes, **~366 KB total source, zero external textures, meshes, or audio files**), built on [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg) and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg):

- **Default Frame-1 Playable *Cyber-Beast v4* Flight (`controls.entpkg` + `orbit_camera.entpkg`)**: Immediate third-person aerial piloting through a 420m cyberpunk citadel with bank-turns, water wake ripples, and 8 glowing Holo-Boost Sky-Gates.
- **4 Shared Multi-Mesh Instanced Hardware Ray Tracing Passes (`native.trace@2`)**: Shares one 3-instance TLAS across the static city (`240,000` tris), live Hero *Cyber-Beast v4* (`4,096` tris), and 68m Sky-Barge (`512` tris) with GPU indirect ray compaction and capped half-res `rt_cinema.rt_dims@1` for live RT shadows, 1:1 mirror/glass reflections, 8-ray physics probes, and a 4th see-through breach portal pass.
- **Real-Time 3D Procedural Quantum Phase-Breach Wall Disintegration**: Fly straight through any skyscraper as brutalist concrete/glass locally decomposes into a 4-scale 3D voxel grain field, opens a Hardware-RT see-through portal into an internal Quantum Matrix, and erupts into 420+160 tumbling 3D micro-voxel cubes.
- **Zero-Asset 16× Anisotropic Auto-Mipmap Procedural PBR (`rt_cinema.entpkg`)**: Seven `1024×1024` seamless Board-Formed Concrete, Riveted Battleship Steel, Honed Dark Basalt, and Cold-Rolled Stainless maps generated ONCE on GPU Frame 0 (`0 bytes` of texture assets on disk).
- **Native `SHADER_F16` + HiDPI `scale()`-Adaptive Pipeline**: `rt_cinema.entpkg/graphs/gtao.esn`, zero-flicker `rt_cinema.taa_resolve@1` with instant lighting-cut history reset, capped `640×400` 18-step volumetric god rays & bloom, 6-layer volumetric storm clouds & forked lightning, twin-stage Mach shock-diamond Nitro plasma jets, anti-aliased Diegetic Aerospace Flight HUD, and a 48 kHz real-time procedural cinema synth score.

## Launch

Ensure [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg) and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) are cloned in your `ENTELECHY_PACKAGES` shelf alongside the built-in engine packages, then run:

```sh
entelechy-player megacity/scene.esn --backend gpu --window 1280x720
```

Verify deterministically:

```sh
entelechy check megacity/scene.esn
entelechy replay --backend gpu megacity/tests/megacity.replay
```

## Controls (Live Playable on Frame 1!)

- **Fly Straight Into ANY Building (`WASD` + `Shift`)**: **Quantum Phase-Breach Wall Disintegration** — slice right through the 420m Citadel or any skyscraper with local 3D voxel disintegration, a 4th Hardware-RT see-through portal, tumbling 3D cubes, and crystalline phase-shatter audio.
- **`WASD` / Arrows + `Q`/`E`**: Fly the Hero *Cyber-Beast v4* immediately on launch (bank-turns, throttle, dive/climb & live water wake ripples).
- **`Shift`**: **Supersonic Nitro Neon Boost** (twin-stage cyan + magenta Mach shock-diamond plasma jets, expanded Quantum Breach field, sonic shockwave ring, radial zoom-blur, FOV kick & 48 kHz sonic boom).
- **`Space` / Left-Click / `B`**: Fire **100%-Straight Hardware-RT Volumetric Tactical Railgun Laser** — carves a live glowing see-through **Quantum Voxel Ablation Crater** + 160 flying 3D micro-cubes into any distant skyscraper facade.
- **Holo-Boost Sky-Gates**: Fly through the glowing 16-sided cyan-gold active Sky-Gate for instant 1.4s Overdrive Nitro, shockwave ripple & harmonic arpeggio chime.
- **`X`**: Trigger **Live Forked Storm Lightning Strike** (illuminates 3D volumetric storm clouds, wet city & obsidian water pool + rolling 48 kHz thunderclap).
- **`L`**: Cycle live weather & time-of-day (**IMAX Daylight → Molten Golden Dusk → Electric Lightning Storm Night**).
- **`1`–`5` / `6`**: 6 Pure-Cinema Director Cameras & continuous flythrough (auto-hides HUD & Sky-Gates for architectural shots).
- **`F` / `H` / `R`**: Toggle Live Pilot Flight / Toggle Diegetic Flight HUD / Respawn at Gate-0 Opening Run.
- **`M` / `T`**: Mute 48 kHz Cinema Score / Toggle Halton 8-Sample TAA.
