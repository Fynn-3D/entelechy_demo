# Arcade 30 — 30-Universe Playable Mini-Game Multiverse (`arcade30`)

**30 distinct, zero-asset playable mini-games** authored purely in typed `.ent` Kernels and declarative `.esn` scene graphs — requiring **zero external packages**, running live side-by-side in Entelechy's paginated `3×3` Multiverse Stage on a single shared GPU device, and packaged into **30 ML-DSA-65 Post-Quantum signed `.entc` World Capsules** totaling **366.8 KB** (`375,634 B`, including full forkable source, compiled IR, and **148 embedded IR mathematical safety proofs**).

> **30 complete playable games in less space than a single NES cartridge.**

---

## Launch All 30 Worlds Simultaneously (4-Page Multiverse Stage)

Launch all 30 verified `.entc` capsules together on one shared GPU device and pipeline cache:

**Bash / Zsh (macOS / Linux):**
```sh
entelechy-player arcade30/capsules/*.entc
```

**PowerShell (Windows):**
```powershell
entelechy-player (Get-ChildItem arcade30/capsules/*.entc | Sort-Object Name | ForEach-Object FullName)
```

Or run any single game from its capsule or source scene:

```sh
entelechy-player arcade30/capsules/25_retro_racer.entc
entelechy-player arcade30/21_pacman/scene.esn
```

**Multiverse Stage Controls:**
- Click any tile (or `Ctrl+1..9` / `Cmd+1..9`) to route keyboard & pointer focus to that universe
- Double-click a tile or press `F2` to toggle fullscreen vs. `3×3` grid view
- `PageUp` / `PageDown` (or `Ctrl+[` / `Ctrl+]`) to flip across all 4 pages of 30 worlds
- `F3` to toggle live vs. frozen background tiles
- `F12` to toggle the Studio Inspector (inspect Graph, IR proofs, live parameters, or source)
- `R` inside any game resets that game immediately

---

## 30-Game Catalog

### Classic Arcade Legends (01–06)

| # | Game | Source | Signed Capsule | Size | IR Proofs | Controls (`R` resets) |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | **Neon Arcade Snake** | [`01_snake/scene.esn`](./01_snake/scene.esn) | [`01_snake.entc`](./capsules/01_snake.entc) | 11.7 KB | 5 | `WASD` / Arrows / click quadrants |
| 02 | **Breakout Arkanoid** | [`02_breakout/scene.esn`](./02_breakout/scene.esn) | [`02_breakout.entc`](./capsules/02_breakout.entc) | 11.0 KB | 5 | Mouse or `A/D` / Left-Right paddle |
| 03 | **Cyber Neon Pong** | [`03_pong/scene.esn`](./03_pong/scene.esn) | [`03_pong.entc`](./capsules/03_pong.entc) | 9.5 KB | 3 | Mouse or `W/S` vs. AI (first to 7) |
| 04 | **Flappy Pixel Bird** | [`04_flappy/scene.esn`](./04_flappy/scene.esn) | [`04_flappy.entc`](./capsules/04_flappy.entc) | 10.6 KB | 3 | `Space` / Left Click to flap |
| 05 | **Space Invaders** | [`05_invaders/scene.esn`](./05_invaders/scene.esn) | [`05_invaders.entc`](./capsules/05_invaders.entc) | 11.3 KB | 5 | `A/D` move, `Space` / Click fire |
| 06 | **Vector Asteroids** | [`06_asteroids/scene.esn`](./06_asteroids/scene.esn) | [`06_asteroids.entc`](./capsules/06_asteroids.entc) | 11.7 KB | 5 | `A/D` rotate, `W` thrust, `Space` / Click fire |

### Hyper-Casual & Mobile Hits (07–12)

| # | Game | Source | Signed Capsule | Size | IR Proofs | Controls (`R` resets) |
| --- | --- | --- | --- | --- | --- | --- |
| 07 | **Chrome Dino Runner** | [`07_dino_run/scene.esn`](./07_dino_run/scene.esn) | [`07_dino_run.entc`](./capsules/07_dino_run.entc) | 10.7 KB | 3 | `Space` / `W` / Click jump, `S` / Down duck |
| 08 | **Doodle Sky Jump** | [`08_doodle_jump/scene.esn`](./08_doodle_jump/scene.esn) | [`08_doodle_jump.entc`](./capsules/08_doodle_jump.entc) | 10.3 KB | 5 | `A/D` / Arrows or Mouse horizontal steer |
| 09 | **Fruit Ninja Slice** | [`09_fruit_slice/scene.esn`](./09_fruit_slice/scene.esn) | [`09_fruit_slice.entc`](./capsules/09_fruit_slice.entc) | 11.1 KB | 5 | Hold Left Click and slash fruit, dodge bombs |
| 10 | **Whack-a-Mole Meadow** | [`10_whack_mole/scene.esn`](./10_whack_mole/scene.esn) | [`10_whack_mole.entc`](./capsules/10_whack_mole.entc) | 9.7 KB | 3 | Click burrows or press keys `1`–`9` (30s timer) |
| 11 | **Stack Tower** | [`11_stack_tower/scene.esn`](./11_stack_tower/scene.esn) | [`11_stack_tower.entc`](./capsules/11_stack_tower.entc) | 10.0 KB | 5 | `Space` / Left Click to drop & trim slabs |
| 12 | **Knife Hit Timber** | [`12_knife_hit/scene.esn`](./12_knife_hit/scene.esn) | [`12_knife_hit.entc`](./capsules/12_knife_hit.entc) | 10.5 KB | 5 | `Space` / Left Click to throw into spinning log |

### Puzzle & Board Classics (13–18)

| # | Game | Source | Signed Capsule | Size | IR Proofs | Controls (`R` resets) |
| --- | --- | --- | --- | --- | --- | --- |
| 13 | **2048 Tile Merge** | [`13_2048/scene.esn`](./13_2048/scene.esn) | [`13_2048.entc`](./capsules/13_2048.entc) | 11.6 KB | 5 | `WASD` / Arrows slide & merge 4×4 tiles |
| 14 | **Classic Tetris** | [`14_tetris/scene.esn`](./14_tetris/scene.esn) | [`14_tetris.entc`](./capsules/14_tetris.entc) | 11.9 KB | 5 | `A/D` move, `W` rotate, `S` soft drop, `Space` hard drop |
| 15 | **Retro Minesweeper** | [`15_minesweeper/scene.esn`](./15_minesweeper/scene.esn) | [`15_minesweeper.entc`](./capsules/15_minesweeper.entc) | 11.0 KB | 5 | Left Click reveal (zero flood-fill), Right Click / `F` flag |
| 16 | **Gem Match-3** | [`16_match3/scene.esn`](./16_match3/scene.esn) | [`16_match3.entc`](./capsules/16_match3.entc) | 11.5 KB | 5 | Click two adjacent gems to swap & cascade |
| 17 | **Cyber Lights Out** | [`17_lights_out/scene.esn`](./17_lights_out/scene.esn) | [`17_lights_out.entc`](./capsules/17_lights_out.entc) | 9.3 KB | 5 | Click cells to toggle cross pattern, extinguish all |
| 18 | **Memory Card Flip** | [`18_memory_flip/scene.esn`](./18_memory_flip/scene.esn) | [`18_memory_flip.entc`](./capsules/18_memory_flip.entc) | 10.7 KB | 5 | Click cards to match all 8 pixel icon pairs |

### Action, Bullet-Hell, Strategy & Roguelike (19–24)

| # | Game | Source | Signed Capsule | Size | IR Proofs | Controls (`R` resets) |
| --- | --- | --- | --- | --- | --- | --- |
| 19 | **Vampire Survivors Mini** | [`19_survivors/scene.esn`](./19_survivors/scene.esn) | [`19_survivors.entc`](./capsules/19_survivors.entc) | 17.6 KB | 9 | `WASD` / Arrows / hold Mouse to kite horde & level up |
| 20 | **Danmaku Bullet Hell** | [`20_bullet_hell/scene.esn`](./20_bullet_hell/scene.esn) | [`20_bullet_hell.entc`](./capsules/20_bullet_hell.entc) | 13.9 KB | 5 | `WASD` / Mouse weave 3 boss phases, hold `Space` slow focus |
| 21 | **Dot Chomp Maze** | [`21_pacman/scene.esn`](./21_pacman/scene.esn) | [`21_pacman.entc`](./capsules/21_pacman.entc) | 15.8 KB | 5 | `WASD` / Arrows buffered corner turns, grab power pellets |
| 22 | **Mini Tower Defense** | [`22_tower_def/scene.esn`](./22_tower_def/scene.esn) | [`22_tower_def.entc`](./capsules/22_tower_def.entc) | 15.4 KB | 7 | Click `+` pads to build turrets (30G) or upgrade up to Lv 3 (40G) |
| 23 | **Top-Down Tank Battle** | [`23_tank_arena/scene.esn`](./23_tank_arena/scene.esn) | [`23_tank_arena.entc`](./capsules/23_tank_arena.entc) | 17.3 KB | 9 | `WASD` / Arrows drive, `Space` / Click fire & blast bricks |
| 24 | **Roguelike Dungeon Escape** | [`24_dungeon_crawl/scene.esn`](./24_dungeon_crawl/scene.esn) | [`24_dungeon_crawl.entc`](./capsules/24_dungeon_crawl.entc) | 16.0 KB | 7 | `WASD` / Arrows crawl & bump-attack, collect key for stairs |

### Racing, Physics, Rhythm, Board & Skill (25–30)

| # | Game | Source | Signed Capsule | Size | IR Proofs | Controls (`R` resets) |
| --- | --- | --- | --- | --- | --- | --- |
| 25 | **OutRun Synthwave Racer** | [`25_retro_racer/scene.esn`](./25_retro_racer/scene.esn) | [`25_retro_racer.entc`](./capsules/25_retro_racer.entc) | 13.1 KB | 5 | `A/D` or drag Mouse to steer highway, `W` / `Space` boost |
| 26 | **Mini-Golf Putting** | [`26_mini_golf/scene.esn`](./26_mini_golf/scene.esn) | [`26_mini_golf.entc`](./capsules/26_mini_golf.entc) | 12.9 KB | 3 | Drag back & release to putt across 5 bumper courses (`A/D`+`Space` fallback) |
| 27 | **4-Lane Rhythm Beat** | [`27_rhythm_beat/scene.esn`](./27_rhythm_beat/scene.esn) | [`27_rhythm_beat.entc`](./capsules/27_rhythm_beat.entc) | 12.7 KB | 5 | `D / F / J / K`, `1 / 2 / 3 / 4`, or click lanes on beat |
| 28 | **Gomoku 5-in-a-Row** | [`28_gomoku/scene.esn`](./28_gomoku/scene.esn) | [`28_gomoku.entc`](./capsules/28_gomoku.entc) | 13.0 KB | 5 | Left Click intersection to play Black vs. tactical White AI |
| 29 | **Stardew Fishing Bar** | [`29_fishing/scene.esn`](./29_fishing/scene.esn) | [`29_fishing.entc`](./capsules/29_fishing.entc) | 12.5 KB | 3 | Hold `Space` / `W` / Left Click to lift green bar over darting fish |
| 30 | **Geometry Dash Pulse** | [`30_brick_dodge/scene.esn`](./30_brick_dodge/scene.esn) | [`30_brick_dodge.entc`](./capsules/30_brick_dodge.entc) | 12.6 KB | 3 | `Space` / `W` / Left Click to jump & spin over spikes and blocks |

---

## Deterministic & Zero-Trust Verification

Compile-check all 30 source scenes and cryptographically verify all 30 ML-DSA-65 `.entc` capsules:

**Bash / Zsh:**
```sh
entelechy check arcade30/*/scene.esn
for c in arcade30/capsules/*.entc; do entelechy verify "$c"; done
```

**PowerShell:**
```powershell
entelechy check (Get-ChildItem arcade30\*\scene.esn | ForEach-Object FullName)
Get-ChildItem arcade30\capsules\*.entc | ForEach-Object { entelechy verify $_.FullName }
```
