# Entelechy Pocket · GBC — Pure Entelechy Game Boy / Game Boy Color Console + HD-2D Volumetric GI

A 100% pure `.ent` / `.esn` Game Boy / Game Boy Color hardware console with real-time GPU HD-2D volumetric global illumination — with **zero native emulator code** and **zero external package dependencies**.

---

## Hardware Architecture (Every Chip is a Live Node)

- **Unified Hardware Memory Bus, Cartridge Mappers & Battery SRAM (`kernels/bus.ent`)**:
  - Compact 82 KiB unified hardware bus (`Rows<Int as u8>`, 83,968 bytes): 16 KiB dual-bank VRAM, 32 KiB 8-bank WRAM, 160 B OAM, `$FF00–$FFFF` IO/HRAM/IE, 128 B GBC BG/OBJ CRAM, 32 KiB 4-bank Battery SRAM, and hardware state registers.
  - **Commercial Cartridge Mappers**: ROM-Only, **MBC1** (Mode 0/1 ROM & RAM banking), **MBC2** (512 × 4-bit built-in RAM), **MBC3** (128-bank ROM, 32 KiB SRAM, plus **Real-Time Clock** registers `$08–$0C` with `$6000` `0x00→0x01` latch), and **MBC5** (9-bit 8 MiB ROM banking).
  - **Hardware DMA**: `$FF46` 160-byte OAM DMA, GBC `$FF55` immediate GDMA, and scanline-stepped **Mode 0 HBlank HDMA** (16 bytes per visible scanline with cancellation support).
  - **Dual Entry Points**: zero-trust browser/capsule entry (`scene.esn`, zero filesystem capabilities) and persistent desktop disk-save entry (`scene_disk_save.esn`, auto-saving 32 KiB SRAM + MBC3 RTC to `saves/pocket.sav` with cartridge fingerprint validation).
- **Complete 512-Opcode Sharp SM83 CPU, Scanline Timing, Rewind & Fast-Forward (`kernels/cpu.ent`)**:
  - All 256 base + 256 `0xCB` extended SM83 opcodes, exact BCD `DAA`, GBC `KEY1`/`STOP` double-speed switching (`4.19 MHz / 8.38 MHz`), `DIV`/`TIMA`/`TMA`/`TAC` timers with timer-accurate `HALT` wake, and full 5-vector interrupt controller (`VBlank`, `STAT`, `Timer`, `Serial`, `Joypad`).
  - Single flat scanline loop tracking authentic **Mode 2 (OAM 80T) → Mode 3 (Draw 172T) → Mode 0 (HBlank 204T + HDMA)** transitions with hardware rising-edge `STAT/LYC` interrupt detection.
  - **60-Slot Zero-Copy Hardware Rewind (`REW`)**: 3.01 MiB ring buffer (60 × 49 KiB snapshots at 10 Hz = 6.0 s continuous reverse play) preserving mid-frame `STAT/LYC` raster effects.
  - **2× Fast-Forward (`2X`)**: 308-slot scanline schedule running a hidden hardware frame ahead of the visible pass with synchronized RTC ticks.
- **Scanline DMG + GBC Hardware PPU (`kernels/ppu.ent`)**:
  - Dual-bank VRAM tiles & CGB attributes (palette, X/Y flip, VRAM bank, BG-over-OBJ priority), hardware **Window internal line counter (`S_WIN_LINE`)**, **10-sprite-per-scanline OAM scan limit**, and authentic **DMG X-coordinate vs CGB OAM-index priority**.
  - Emits packed 15-bit RGB555 + semantic layer tags (`floor`, `wall`, `window HUD`, `sprite`, `emissive`) for real-time GPU post-processing on any `.gb`/`.gbc` cartridge.
- **GPU HD-2D Volumetric Radiance Cascades + Atomic Purple Shell (`kernels/render.ent`)**:
  - `40×36` **12-Ray × 7-Step Volumetric Radiance Cascades GI** (`gb.rc_emit@1` → `gb.rc_gi@1`) with diagonal cathedral god-ray occlusion marching.
  - `320×224` translucent Atomic Purple handheld shell with live 3-mode display toggle (**HD-2D Volumetric + Tilt-Shift DoF + Micro-Bloom**, **1998 GBC TFT LCD**, **1989 Classic DMG Olive Dot-Matrix LCD**), interactive touch D-Pad / A / B / Select / Start / `MODE` / `REW` / `2X` controls, rewind charge bar, and emerald Battery SRAM activity LED.
- **4-Channel 48 kHz Hardware GB APU (`kernels/audio.ent` → `to sound`)**:
  - Real-time stereo synthesis of Pulse 1 (frequency sweep + envelope), Pulse 2, 32-sample 4-bit Wave RAM (`$FF30–$FF3F`), and LFSR Noise with `NR50`/`NR51`/`NR52` master mixing and clean mute during rewind.

---

## Included Original SM83 Homebrew Cartridge (`cart.gbc`)

**`cart.gbc`** (*Pocket Dungeon DX*, 64 KiB, MIT-licensed original Sharp SM83 machine code, MBC3 + Timer + Battery `0x10`, dual CGB/DMG `$80`):
- Verifies MBC3 ROM Bank 2 switching at boot (`$4000` signature check).
- Renders a razor-sharp top HUD bar using the hardware Window (`$9C00`) split cleanly at scanline 8 via a real `STAT LYC=8` raster interrupt (`$0048`).
- Full playable action dungeon: animated braziers, patrolling enemies, sword slash (`A`), glowing fireball (`B`), collectible gems that persist high score to Battery SRAM (`$A000–$A004`), and live MBC3 RTC seconds latching.

> **Playing Your Own `.gb` / `.gbc` Cartridges**: Replace `cart.gbc` (or pass `--input rom=/path/to/game.gbc` to `entelechy-player`).

---

## Controls & Console Hotkeys

| Action | Keyboard | Gamepad | Handheld Touch Shell |
| --- | --- | --- | --- |
| D-Pad | Arrow Keys or `W A S D` | Left Stick / D-Pad | Left Bezel D-Pad |
| **A** / **B** | `Z`/`J`/`Space` · `X`/`K` | East · South / West | Right Bezel `A` / `B` |
| **Start** / **Select** | `Enter` · `Shift` / `C` | Start · Select | Bottom `START` / `SELECT` |
| **Display Mode (`HD2D / GBC / DMG`)** | `P` or `Tab` | `L1` / `R1` / North | Top-Left `HD2D` Pill |
| **Hardware Rewind (`REW`)** | Hold `Q` or `Backspace` | Hold `ZL` / `L2` | Top-Right `REW` Pill |
| **2× Fast-Forward (`2X`)** | Hold `E` or `F` | Hold `ZR` / `R2` | Top-Right `2X` Pill |

---

## Running & Verifying

```sh
# Launch live (zero-trust standalone entry)
entelechy-player gb_pocket/scene.esn --window 960x672

# Launch live with persistent disk Battery SRAM + MBC3 RTC saves
entelechy-player gb_pocket/scene_disk_save.esn \
  --allow file.write=gb_pocket/saves \
  --window 960x672

# Validate contracts and run deterministic hardware replay (109 frames, 17 checks)
entelechy check gb_pocket/scene.esn gb_pocket/scene_disk_save.esn
entelechy replay --backend jit gb_pocket/tests/gb_pocket.replay
```
