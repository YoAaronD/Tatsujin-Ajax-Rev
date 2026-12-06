# Tatsujin Ajax Rev. (PC Engine)

An arrange of Toaplan's *Tatsujin* for the PC Engine HuCard.

## How to play

1. Open the **[PC Engine patcher](https://yoaarond.github.io/Tatsujin-Ajax-Rev/pce.html)**.
2. Choose your ROM (see below). A `.zip` works too, and a 512-byte copier header is removed automatically.
3. Save `tatsujin ajax rev.pce` and play it on hardware (flash cart), MiSTer or an emulator.

Patching happens in your browser. Nothing is uploaded.

You can also apply `pce/patch/tatsujin_ajax_rev.ips` with any IPS patcher. The result is a 1 MB (8 Mbit) image, CRC32 `E4CB9FB5`.

On MiSTer, set the core's controller type to 6-button to enable button III.

## Supported ROM

| Release | File | CRC32 |
|---|---|---|
| Japan (HuCard, HC92052) | Tatsujin (Japan) (En).pce | `A6088275` |

No ROM is included in this repo.

## Building

`python3 pce/build_patch.py "Tatsujin (Japan) (En).pce" out.pce [patch.ips]` builds the ROM (and an IPS). The shared design is in `../RULESET.md`; reverse-engineering notes are in `NOTES.md`.

- `tools/make_patcher.py`: builds `docs/pce.html`, the browser patcher.
- `tools/asm6280.py` / `tools/dis6280.py`: HuC6280 assembler helpers and disassembler (`--cov` uses pcesim coverage for a whole-ROM listing).
- `tools/pcesim/`: headless PC Engine simulator (C core + Python driver) used for testing.
