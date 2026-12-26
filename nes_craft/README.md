# NES Craft — Pure Entelechy Modular Famicom / NES Hardware Console

A 100% pure `.ent` / `.esn` Famicom / NES console where every silicon chip on the motherboard is a live, inspectable, rewireable Entelechy node — with **zero native emulator code** and **zero external dependencies** beyond the official [`controls.entpkg`](https://github.com/Fynn-3D/entelechy) atom package.

---

## Hardware Architecture (Every Chip is a Live Node)

- **Cartridge Shelf, EverDrive Menu & Data-Driven Compatibility (`nes_bus.ent`, `nes_menu.ent`, `nes_game_genie.ent`)**:
  - Automatically scans `roms/` (up to 128 `.nes` cartridges) and slices **only the active cartridge** via dynamic `domain = value(rom_len)`.
  - Built-in visual **EverDrive Cartridge Shelf Menu (`Tab`)** with D-pad/page navigation, mapper/ROM size readout, and content-hash titles (`data/cart_titles.csv`).
  - Data-driven header repair (`data/cart_db.csv`) and optional Game Genie ROM patcher (`data/game_genie.csv`).
  - **43 Hardware Mappers** (~99% of the worldwide & Chinese Famicom library):
    - **Nintendo Core**: `0` NROM, `1` MMC1/SUROM 512 KB, `2` UxROM, `3` CNROM, `4` MMC3/TxROM (+ 2 KB `$5000-$57FF` ExRAM), `5` MMC5 (+ ExRAM, HW Multiplier & Scanline IRQ), `7` AxROM, `9` MMC2, `10` MMC4
    - **Konami VRC**: `21, 22, 23, 25` (VRC2/VRC4), `24, 26` (VRC6), `73` (VRC3), `75` (VRC1)
    - **Classic Japan**: `16, 159` (Bandai FCG), `18` (Jaleco SS88006), `19` (Namco 163), `33, 48` (Taito TC0190/690), `64` (RAMBO-1), `65` (Irem H3001), `68` (Sunsoft-4), `69` (Sunsoft FME-7/5B), `87` (Jaleco CHR), `206` (Namco 118/DxROM)
    - **Waixing / Nanjing & Discrete/Multicart**: `11` (Color Dreams), `15` (100-in-1), `34` (BNROM/NINA-001), `66` (GxROM), `71` (Codemasters), `74, 191, 192, 194, 195` (Waixing MMC3+CHR-RAM), `79, 113` (NINA/HES), `118` (TxSROM), `119` (TQROM), `162, 163, 164` (Nanjing FC-001), `165` (Hybrid `$FD/$FE` CHR-RAM/ROM), `176` (FK23C / Waixing FS005), `178`, `224` (Jncota KT-008), `225, 255` (64/110-in-1), `249` (Waixing T9552), `252, 253` (Waixing VRC4+CHR-RAM)
- **Dual 8-Button Famicom Controllers (`nes.joypad@1`)**:
  - Standard **P1 (`$4016`) + P2 (`$4017`)** controllers driven by `controls.entpkg`, zero A/B gamepad crosstalk, live `swap_ab` toggle, and **15 Hz Turbo A / Turbo B**.
- **Cycle-Scheduled MOS 6502 CPU Core (`nes_cpu_6502.ent`, `nes_cpu_alu.ent`)**:
  - Full 151 official opcodes (+ unofficial NOP/LAX/SAX/DCP/ISB/SLO/RLA/SRE/RRA) stepping all 262 NTSC scanlines/frame on a unified motherboard bus (`memory bus: Rows<Int>`), with Loopy scrolling, `$4014` OAM DMA, **pixel-accurate 2C02 Sprite-0 Hit**, **per-scanline 8×1 KB CHR bank snapshots**, **per-scanline 32-color palette snapshots**, **mid-scanline dot-split scroll/control**, and scanline/cycle Mapper IRQs.
- **Parallel GPU RP2C02 PPU & Trinitron CRT (`nes_ppu_2c02.ent`, `nes_osd.ent`)**:
  - 256×240 GPU rasterizer with 64-color NTSC palette, per-scanline scroll & mid-scanline dot splits, per-scanline palette & CHR swaps, attribute tables, all 64 OAM sprites, live CHR pattern table inspector, phosphor audio oscilloscope, procedural OSD top bar, and curved Sony Trinitron CRT / crisp LCD modes (`crt_mode = 0 / 1`).
- **48 kHz Phase-Continuous Ricoh 2A03 5-Channel APU (`nes_apu_2a03.ent` -> `to sound`)**:
  - Per-scanline **15.73 kHz** register ring buffer synthesized continuously at **48 kHz** across Pulse 1 & 2 (hardware envelopes, sweeps, phase resets), 32-step Triangle, 15-bit LFSR Noise (long & 93-step metallic), and 1-bit DPCM DMC, mixed through the authentic NES non-linear DAC + DC-blocking high-pass & low-pass filters.
- **Persistent Multi-Cart Battery SRAM Vault & Quick States (`nes_storage.ent`)**:
  - Up to **8 simultaneous 8 KiB RPG battery saves** (`saves/sram_vault.field`) keyed by cartridge hash, plus instant **Quick Save / Quick Load State** (`saves/quickstate.field`).

---

## Included Original 6502 Homebrew Cartridges (`roms/`)

All three bundled `.nes` cartridges are 100% original MIT-licensed 6502 homebrew works:

1. **`01_star_patrol.nes`** (`slot 0`): Classic Famicom vertical space shooter with hardware Sprite-0 Hit split-screen HUD, smooth starfield scrolling, twin plasma lasers, animated invaders, and 2A03 chiptune soundtrack.
2. **`02_brick_dash.nes`** (`slot 1`): Classic Famicom brick-breaker with 6 rows of destructible Nametable bricks updated live during VBlank NMI, paddle physics, and 2A03 arcade tones.
3. **`03_sunblade.nes`** (`slot 2`): Complete 3-stage + Dread Lord Boss 6502 action platformer (Title → Stage Intro → Courtyard / Catacombs / Demon Citadel → Final Boss → Victory / Game Over) with dual 2A03 soundtracks, compiled from scratch in pure Entelechy.

> **Playing Your Own `.nes` Cartridges**: Drop any standard iNES `.nes` ROM into `roms/`, launch `entelechy-player`, and press **`Tab`** to browse and switch cartridges live from the visual EverDrive Shelf Menu (or cycle with `[` / `]`).

---

## Controls & Console Hotkeys

| Action | Player 1 (`$4016`) | Player 2 (`$4017`) | Gamepad (P1) |
| --- | --- | --- | --- |
| D-Pad | Arrow Keys or `W A S D` | `T F G H` or Numpad `8 4 5 6` | Left Stick / D-Pad |
| **A** / **B** | `Z`/`J` · `X`/`K` | `V`/`Num1` · `B`/`Num2` | South · East / West |
| **Turbo A / B (15 Hz)** | `U` / `I` | `Y` / `C` | North |
| **Start** / **Select** | `Enter` / `Space` or `Shift` | `M`/`Num3` · `N`/`Num0` | Start / Select |
| **EverDrive Shelf Menu** | `Tab` | — | — |
| **Prev / Next Cartridge** | `[` / `]` or `PageUp` / `PageDown` | — | `L1` / `R1` |
| **Quick Save / Load State** | `1` / `2` | — | `L3` / `R3` |
| **Hard Reset** / **Pin OSD** | `R` / `O` | — | — |

---

## Running & Verifying

```sh
# Launch live with persistent SRAM & Quick State saves
entelechy-player nes_craft/scene.esn \
  --allow file.write=nes_craft/saves \
  --window 1280x760

# Validate contracts and run deterministic replay
entelechy check nes_craft/scene.esn
entelechy replay --backend jit nes_craft/tests/nes_smoke.replay
entelechy replay --backend gpu nes_craft/tests/nes_smoke.replay
```
