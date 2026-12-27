# Entelechy Demos (`entelechy_demo`)

Interactive showcase worlds, games, and real-time simulations built purely in **[Entelechy](https://github.com/Fynn-3D/entelechy)** — typed `.ent` Kernels, declarative `.esn` scene graphs, and deterministic `.replay` tests running live on CPU, JIT, and GPU (Hardware Ray Tracing + WebGPU) with zero native application code.

> **Host is the world. Kernel is the law. Graph is the structure. AI is the creator.**

---

## Showcase Index

| Demo | Highlights | Required `entpkg` Packages | Entry Scene |
| --- | --- | --- | --- |
| **[Eden](./eden/README.md)** | `260m × 260m` hardware-RT living woodland creek & wildflower valley (`530,720` procedural triangles, 4-mood Genesis Bloom wavefront, forked lightning & thunder, ONCE-cached 16× aniso PBR, 48 kHz procedural nature audio, ~260 KB total, zero external assets) | [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg), [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) | [`eden/scene.esn`](./eden/scene.esn) |
| **[Nimbus](./nimbus/README.md)** | 5-Pillar SOTA closed-loop real-time volumetric cloudscape & alpine fjord (`64×64×24` live 3D JFA SDF + 3D multi-bounce radiance GI + incompressible 3D Navier-Stokes with rain/virga & shockwave carving, planar-mirrored ocean cloud reflections, Hillaire planetary atmosphere LUTs, 48 kHz spatial wind & thunder audio, zero external assets) | [`nimbus_clouds.entpkg`](https://github.com/entpkg/nimbus_clouds.entpkg), [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg), [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) | [`nimbus/scene.esn`](./nimbus/scene.esn) |
| **[Megacity](./megacity/README.md)** | Playable zero-asset hardware-RT aerial cyberpunk street-racing metropolis (**Megacity Overdrive**: complete Title/Options/Countdown/Pause/Results loop, aerial 3D Need-for-Speed drift flight with 6-speed gearbox & NOS, 32 destructible floating targets + 512 ballistic shards, native GPU Differentiable World IR `node tune_grads: grad` + `neural.adam_step@1` + 30-step BPTT probe, 4 shared RT passes with Quantum Phase-Breach wall disintegration, zero-loop WebGPU UI, 48 kHz procedural synth audio) | [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg), [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) | [`megacity/scene.esn`](./megacity/scene.esn) |
| **[Arcade 30](./arcade30/README.md)** | **30-Universe playable mini-game multiverse** across 5 genres (Snake, Breakout, Pong, Flappy, Invaders, Asteroids, Dino Run, Doodle Jump, Fruit Slice, Whack-a-Mole, Stack Tower, Knife Hit, 2048, Tetris, Minesweeper, Match-3, Lights Out, Memory Flip, Vampire Survivors, Danmaku Bullet Hell, Pac-Man, Tower Defense, Tank Battle, Roguelike Dungeon, OutRun Racer, Mini-Golf, Rhythm Beat, Gomoku AI, Stardew Fishing, Geometry Dash) — zero external assets, verified across JIT & Vulkan GPU, shipped with **30 ML-DSA-65 signed `.entc` capsules (366.8 KB total, 148 IR proofs)** | None (pure standalone `.ent`/`.esn`) | [`arcade30/capsules/`](./arcade30/capsules/) |
| **[NES Craft](./nes_craft/README.md)** | **Modular Famicom / NES hardware console built purely in `.ent`/`.esn`** — cycle-scheduled 151-opcode MOS 6502 CPU, **43 Mappers** (Nintendo Core, MMC5, Konami VRC, Namco 163, Sunsoft, Waixing/Nanjing), parallel GPU RP2C02 PPU with mid-scanline dot splits & per-scanline palettes, **48 kHz phase-continuous 5-channel Ricoh 2A03 APU**, dual P1+P2 controllers, visual **EverDrive Cartridge Shelf Menu (`Tab`)**, 8-slot Battery SRAM vault + Quick Save/Load, and **3 original MIT-licensed 6502 homebrew `.nes` cartridges** (`Star Patrol`, `Brick Dash`, `Sunblade`) | Built-in `controls.entpkg` only | [`nes_craft/scene.esn`](./nes_craft/scene.esn) |
| **[Entelechy Pocket · GBC](./gb_pocket/README.md)** | **Pure `.ent`/`.esn` Game Boy & Game Boy Color hardware console + GPU HD-2D Volumetric GI** — full 512-opcode Sharp SM83 CPU, **MBC1 / MBC2 / MBC3 (+ Real-Time Clock) / MBC5**, 32 KiB Battery SRAM, OAM DMA & scanline **HBlank HDMA**, 3-phase Mode 2/3/0 timing with rising-edge `STAT/LYC` interrupts, scanline DMG+GBC PPU with hardware Window line counter & 10-sprite OAM scan, **60-slot zero-copy hardware rewind (`REW`) & 2× fast-forward (`2X`)**, 4-channel 48 kHz APU, live 3-mode **HD-2D Volumetric Radiance Cascades + Tilt-Shift DoF / GBC TFT LCD / 1989 DMG LCD** Atomic Purple shell, and an original MIT-licensed 64 KiB MBC3 SM83 homebrew cartridge (`cart.gbc`) | None (pure standalone `.ent`/`.esn`) | [`gb_pocket/scene.esn`](./gb_pocket/scene.esn) |

---

## Quick Start

### 1. Build or Install Entelechy

Build the runtime and player from [`Fynn-3D/entelechy`](https://github.com/Fynn-3D/entelechy):

```sh
git clone https://github.com/Fynn-3D/entelechy
cd entelechy
cargo build --release -p entelechy -p entelechy-player
```

### 2. Clone Required Packages from [`github.com/entpkg`](https://github.com/entpkg)

Place composed packages side-by-side in a local package shelf directory:

```sh
mkdir -p entelechy-shelf && cd entelechy-shelf
git clone https://github.com/entpkg/rt_cinema.entpkg
git clone https://github.com/entpkg/orbit_camera.entpkg
git clone https://github.com/entpkg/nimbus_clouds.entpkg
```

Point `ENTELECHY_PACKAGES` at both the engine's built-in atom packages and your shelf:

**PowerShell (Windows):**
```powershell
$env:ENTELECHY_PACKAGES = "<path-to-entelechy>/packages;<path-to-entelechy-shelf>"
```

**Bash / Zsh (macOS / Linux):**
```sh
export ENTELECHY_PACKAGES="<path-to-entelechy>/packages:<path-to-entelechy-shelf>"
```

### 3. Run Any Demo Live

```sh
entelechy-player eden/scene.esn --backend gpu --window 1280x720
entelechy-player nimbus/scene.esn --backend gpu --window 1280x720 --memory 2048
entelechy-player megacity/scene.esn --backend gpu --window 1280x720
entelechy-player arcade30/capsules/*.entc
entelechy-player nes_craft/scene.esn --allow file.write=nes_craft/saves --window 1280x760
entelechy-player gb_pocket/scene.esn --window 960x672
```

### 4. Verify Deterministically

```sh
entelechy check eden/scene.esn nimbus/scene.esn megacity/scene.esn arcade30/*/scene.esn nes_craft/scene.esn gb_pocket/scene.esn
entelechy replay --backend gpu eden/tests/atlas.replay nimbus/tests/nimbus.replay megacity/tests/megacity.replay nes_craft/tests/nes_smoke.replay
entelechy replay --backend jit gb_pocket/tests/gb_pocket.replay
```

---

## Links

- **Entelechy Engine**: https://github.com/Fynn-3D/entelechy
- **Official Capability Package Shelf (`.entpkg`)**: https://github.com/entpkg
- **Website & Docs**: https://entelechy.run · https://docs.entelechy.run

## License

MIT — see [LICENSE](LICENSE).
