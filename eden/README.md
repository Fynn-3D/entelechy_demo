# Eden — Hardware-RT Living Woodland Creek & Wildflower Valley

A continuous, photorealistic real-time 3D living biosphere (`260m × 260m`, `530,720` procedural 3D triangles, `119` Kernels, `70` Graph Nodes, **~273 KB total project size**, **zero external meshes, textures, or audio files**) built in pure Entelechy (`.ent` Kernels + `.esn` Graph):

- **Multi-Mesh Instanced Hardware Ray Tracing (`raytrace.ent` via `native.trace@2`)**:
  - Shares ONE live 2-instance TLAS (`120 bytes/frame` in JIT) across ONCE-cached Mesh 0 (`69,120` tris static terrain, 240 granite boulders & leaning steel watchtower, `mask = 1`) and live-orbiting Mesh 1 (`96` tris crystalline Forest Spirit Lantern, `mask = 2`).
  - Runs 3 live Hardware RT passes with GPU indirect ray compaction: full-res soft sun shadows (`rt_sh_trace`), half-res creek & wet-boulder reflections including 1:1 Spirit Lantern reflections (`rt_refl_trace`), and a 4-ray live gaze probe (`rt_probe_trace`) anchoring interactive 3D waves to exact world geometry.
- **4-Mood Living Atmosphere & Interactive 3D Genesis Bloom Wave (`sky_weather.ent`, `world.ent`)**:
  - Press **`Space` / `G`** to fire a Hardware-RT gaze ray and expand a glowing 3D **Genesis Bloom / Season Morph Wavefront** (organic elevation contours, botanical light-spores, refractive shockwave halo, foliage parting, and synchronized sky-to-ground morphing) across 4 moods: **European Overcast**, **Molten Golden Hour Cathedral**, **Bioluminescent Firefly Twilight**, and **Electric Summer Thunderstorm**.
  - Press **`X`** to summon a live **Forked Valley Lightning Bolt + Rolling Thunderclap** illuminating the 6-layer volumetric cumulus sky dome, slanted rain streaks, and concentric physical creek raindrop splash ripples.
- **Zero-Asset Frame-0 ONCE-Cached GPU Procedural PBR Surfaces (`rt_cinema.entpkg`)**:
  - Six `1024×1024` seamless tileable PBR maps (`granite`, `bark`, `floor` `Grid<Vec4 as unorm8>` albedo+roughness + `Grid<Vec2 as unorm8>` tangent normal) synthesized ONCE on GPU Frame 0 (`0.000 ms/frame` runtime cost, `0 bytes` of texture assets on disk) and sampled with analytical ray-differential `at_repeat(..., ddx, ddy)` footprints combined with macro granite cleavage sculpting.
- **Living Wildlife & Reactive Foliage (`wildlife.ent`, `meadow.ent`, `tree_species.ent`)**:
  - Floating faceted Crystalline Forest Spirit Lantern with dynamic point lighting and water wakes, 24 animated 3D flapping swallows & valley hawks, 1,128 fine 3D diamond bioluminescent fireflies & golden motes, and real-time grass/reed/flower parting around Walker footsteps, the Spirit Orb, and expanding Genesis Waves.
- **Next-Gen Rendering & 48 kHz Dynamic Nature Audio (`lighting.ent`, `atmosphere.ent`, `shade.ent`, `post.ent`, `soundscape.ent`)**:
  - Camera-centered `1024×1024` alpha-cutout shadow map + Hardware RT shadows, 18-tap GTAO + contact shadows, half-res volumetric God-Rays & Spirit halo, Beer-Lambert stream optics with caustics & planar + RT reflections, Halton 8-sample TAA, bokeh DOF, AgX filmic grade, FXAA, and 48 kHz stereo spatial nature audio (creek, wind gusts, songbirds, storm rain, rolling thunder, night crickets, and Genesis pentatonic harp shimmer).

## Launch

Ensure [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg) and [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) are cloned in your `ENTELECHY_PACKAGES` shelf alongside the built-in engine packages, then run:

```sh
entelechy-player eden/scene.esn --backend gpu --window 1280x720
```

Verify deterministically:

```sh
entelechy check eden/scene.esn
entelechy replay --backend gpu eden/tests/atlas.replay
```

## Controls (`controls.entpkg` + `orbit_camera.entpkg` + `audio.entpkg`)

- **`Space` / `G`**: Launch expanding 3D **Hardware-RT Genesis Bloom Wave** from your gaze point (morphs mood)
- **`L`**: Instant 4-mood atmosphere cycle (`Overcast → Golden Hour → Firefly Twilight → Electric Storm`)
- **`X`**: Summon live **Forked Valley Lightning Bolt + Thunderclap**
- **Keys `1..5`**: Iconic Biome Viewpoints
  - `1`: Shaded Woodland Creek, *Typha* Cattails, Ferns & Volumetric Mist
  - `2`: Chiseled Wet Granite Boulder, Shoal Cobbles, Pale Reeds & Bokeh Bough
  - `3`: Sweeping Wildflower Valley, Drifting Cloud Shadows, Conical Peak & Leaning Tower
  - `4`: Steep Wildflower Meadow Crest, Forest Edge, Tower Spire & Conical Peak
  - `5`: Woodland Stream Mouth (emerging from shaded creek grove onto sunlit valley & tower)
- **Key `6` / `C`**: Toggle Continuous Creek-to-Hilltop Cinematic Walkthrough
- **Key `T`**: Toggle Halton 8-Sample TAA on/off
- **Key `M`**: Toggle Dynamic Spatial Nature Soundscape mute on/off
- **`WASD` / Arrows**: Terrain-following Walk (`Shift`: Fast walk, `Q` / `E`: Lower / Raise eye height)
- **Left-drag**: Orbit | **Right / Middle-drag**: Pan | **Scroll**: Zoom
