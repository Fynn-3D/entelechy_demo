# Entelechy Demos (`entelechy_demo`)

Interactive showcase worlds, games, and real-time simulations built purely in **[Entelechy](https://github.com/Fynn-3D/entelechy)** — typed `.ent` Kernels, declarative `.esn` scene graphs, and deterministic `.replay` tests running live on CPU, JIT, and GPU (Hardware Ray Tracing + WebGPU) with zero native application code.

> **Host is the world. Kernel is the law. Graph is the structure. AI is the creator.**

---

## Showcase Index

| Demo | Highlights | Required `entpkg` Packages | Entry Scene |
| --- | --- | --- | --- |
| **[Eden](./eden/README.md)** | `260m × 260m` hardware-RT living woodland creek & wildflower valley (`530,720` procedural triangles, 4-mood Genesis Bloom wavefront, forked lightning & thunder, ONCE-cached 16× aniso PBR, 48 kHz procedural nature audio, ~260 KB total, zero external assets) | [`rt_cinema.entpkg`](https://github.com/entpkg/rt_cinema.entpkg), [`orbit_camera.entpkg`](https://github.com/entpkg/orbit_camera.entpkg) | [`eden/scene.esn`](./eden/scene.esn) |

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
```

### 4. Verify Deterministically

```sh
entelechy check eden/scene.esn
entelechy replay --backend gpu eden/tests/atlas.replay
```

---

## Links

- **Entelechy Engine**: https://github.com/Fynn-3D/entelechy
- **Official Capability Package Shelf (`.entpkg`)**: https://github.com/entpkg
- **Website & Docs**: https://entelechy.run · https://docs.entelechy.run

## License

MIT — see [LICENSE](LICENSE).
