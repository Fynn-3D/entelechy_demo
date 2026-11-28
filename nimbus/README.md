# Nimbus IMAX — 5-Pillar SOTA Closed-Loop Real-Time Volumetric Clouds

A 100% pure-Entelechy real-time Hollywood IMAX volumetric cloudscape & planetary atmosphere showcase (**zero external textures, VDBs, or meshes**), built on the reusable [`nimbus_clouds.entpkg`](https://github.com/entpkg/nimbus_clouds.entpkg), [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg), and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) packages:

## 5-Pillar SOTA Closed-Loop Architecture

1. **Nubis³ Live 3D Jump-Flood Exact Signed Distance Field (`nimbus_clouds.entpkg`)**:
   - Built live every frame on `64×64×24` `Volume<Float as f16>` across 5 JFA strides (`16 → 8 → 4 → 2 → 1`) + conservative `0.58 km` resolve for exact sphere-trace empty-space leaping in both primary rays and mirrored ocean reflections.
2. **Live 3D Multi-Bounce Volumetric Radiance GI (`nimbus_clouds.entpkg`)**:
   - Persistent (`<~`) `64×64×24` `Volume<Vec4 as f16>` running `times = 2` per frame with 14-neighbor 3D radiative diffusion (6 axial + 8 diagonal), propagating sunlit golden cloud-to-cloud bounce, sky inflow, fjord bounce, and 3D internal lightning around shadowed concave canyons.
3. **True Incompressible 3D Navier-Stokes + Vorticity Confinement + Multi-Phase Virga (`nimbus_clouds.entpkg`)**:
   - Live `64×64×24` 3D velocity solver (`vel_advect` with Fedkiw vorticity confinement & buoyancy → `vel_divergence` → `times = 4` Jacobi Poisson `pressure` projection → `vel_project`) driving cloud liquid/ice (`qc`), moisture vapor (`qv`), and Kessler auto-converted falling slanted rain/virga curtains (`qr`), plus interactive supersonic shockwave carving (`Space`/`G`) and convective thermal plumes (`V`).
4. **Sub-25m Flow-Advected 4-Scale Cauliflower Sculpting & Directional Micro-Sky Relief (`nimbus_clouds.entpkg`)**:
   - Frame-0 ONCE-cached periodic 3D Perlin-Worley (`128×128×130`) and Curl/Worley/Cirrus (`64×64×66`) volumes sculpted across 4 nested scales (`3.85 → 1.58 → 0.68 → 0.29 km`), organic undulating LCL base & lowered supercell wall cloud, micro-shadow steps, upward micro-sky AO relief on shadowed cloud walls, SIGGRAPH 2023 Draine+HG Mie phase, and physical water-droplet spectral **Glory (174–180°)** & **Cloudbow (142°)**.
5. **True Planar-Mirrored Volumetric Cloud & Lightning Ocean Reflections + `rt_cinema.entpkg` (`kernels/world_compose.ent`, `scene.esn`)**:
   - Dedicated `water_cloud_refl@1` marching reflected ocean rays via `sdf_vol` + `rad_vol` against a smooth planar mirror, distorted at full resolution by 4-octave anisotropic fjord wave slopes.
   - Paired with SIGGRAPH 2020 Hillaire planetary atmosphere LUTs, live `256×256` Deep Beer Shadow Map, 16-step diagonal crepuscular God-Rays, `rt_cinema.entpkg/graphs/cinema_finish.esn` (`SHADER_F16` Halton-8 TAA, bloom, AgX filmic grade, FXAA), and 48 kHz spatial wind/thunder audio (`kernels/soundscape.ent`).

## Launch

Ensure [`nimbus_clouds.entpkg`](https://github.com/entpkg/nimbus_clouds.entpkg), [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg), and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) are cloned in your `ENTELECHY_PACKAGES` shelf alongside the built-in engine packages, then run:

```sh
entelechy-player nimbus/scene.esn --backend gpu --window 1280x720 --memory 2048
```

Verify deterministically:

```sh
entelechy check nimbus/scene.esn
entelechy replay --backend gpu nimbus/tests/nimbus.replay
```

## Controls (`controls.entpkg` + `orbit_camera.entpkg`)

- **Left-drag / Right-drag / Wheel**: Orbit, Pan, Zoom (zoom straight inside cloud corridors or out to 48 km orbit)
- **`WASD` / Arrows + `Q`/`E`**: Free 3D flight (`Shift`: supersonic boost, `C`: orbit drift, `R`: reset)
- **Keys `1`–`6`**: Hollywood IMAX Perspectives
  - `1`: Golden Hour Supercell Cathedral, Diagonal God-Rays & Mirror Fjord
  - `2`: Inside the Sunlit Cloud Canyon (close-range silver lining & Draine halo)
  - `3`: 11.5 km Stratospheric Cloud Sea (endless non-repeating cumulus tops & anvil)
  - `4`: *Dune* / Alpenglow Low-Sun Horizon & Mirrored Fjord Reflections
  - `5`: Electric Supercell Hurricane Wall & 3D Internal Volumetric Lightning Core
  - `6`: 25 km Planetary Orbital Limb (satellite view over alpine fjord & cloud streets)
- **`Space` / `G`**: Fire Supersonic Shockwave Tunnel (injects 3D Navier-Stokes momentum & carves cloud volume)
- **`V`**: Seed a Live Rising Convective Thermal Plume
- **`X`**: Trigger 3D Internal Volumetric Supercell Lightning (propagates through 3D GI & ocean reflections + rolling thunder)
- **`L`**: Cycle 5 Regimes (`Golden Storm Cathedral → Interstellar Alabaster → Dune Crimson Firestorm → Electric Supercell Hurricane → Avatar Rose Twilight`)
- **`O`/`[` & `P`/`]`**: Smoothly sweep Sun Elevation down / up in real time
- **`B`**: Pause / Resume live 3D Navier-Stokes fluid & thermodynamics solver
- **`U`**: Cycle Scientific Diagnostic Views (Cinema → Live 3D Fluid & Virga PIP → Live 3D JFA SDF & Beer Shadow PIP → Live 3D Multi-Bounce GI Split-Screen)
- **`T` / `M`**: Toggle `rt_cinema` Halton 8-Sample TAA / Mute 48 kHz Spatial Soundscape
