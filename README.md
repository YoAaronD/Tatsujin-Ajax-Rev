# Tatsujin Ajax Rev.

![Tatsujin Ajax Rev. title screens: Mega Drive, Arcade (MiSTer), PC Engine](docs/tatsujin_ajax_rev_titles.png)

## Patch it in your browser

- **Mega Drive / Genesis:** https://yoaarond.github.io/Tatsujin-Ajax-Rev/
- **PC Engine:** https://yoaarond.github.io/Tatsujin-Ajax-Rev/pce.html
- **Arcade (MiSTer / MAME):** see the [releases](https://gh.ali360.cloudns.ch/YoAaronD/Tatsujin-Ajax-Rev/releases)

Bring your own ROM: nothing is uploaded, and no ROM is included.

## Project Introduction

*Tatsujin* (*Truxton* in the West) is a landmark 1988 vertical shooting game from legendary STG house Toaplan.

The conventions are familiar for shooting games of the era: Your ship starts out positively crawling. Power-ups slowly trickle in and your ship becomes faster and gradually more powerful. When you die, it's all gone. This disheartening feeling of starting from zero late in the game is very, very real. Your hitbox is massive (you can take a death if a bullet goes too near the front of your wings in the arcade version, for example) and of course invisible. The only way to practice certain segments of the game is to get there and grind it out the old fashioned way. It's the toughest love there is in STGs. It's got a ton of charm, but it's a hard game to love today. If you didn't grow up on it, that ship may have already sailed. Until now... 

**Tatsujin Ajax Rev.** keeps everything there is to love about Tatsujin - the visuals, stages, enemies, bosses, and incredible music - but mixes in some modern shooting game conventions to make it just a touch more accessible. All while keeping an eye on maintaining a substantial challenge. The following features were implemented with these objectives in mind:

- **Focus and rapid shot:** Hold A/I for a more powerful(?) shot that slows the ship for threading bullets, or C/III for full movement speed rapid fire. 
- **Pick your speed:** Choose one of the original five ship speeds in Options. 
- **Faster power-ups:** 3 P chips per level instead of 5. Every chip carrier drops something useful.
- **A hitbox you can see:** Modernized hitbox with visual marker in your weapon's color.
- **Training mode:** Start at any stage, checkpoint or boss with any weapon and power level. Useful for practicing the original game as well.
- **Music player:** Listen to single tracks, or the soundtrack the whole way through. 
- **Pause menu:** Access options in game. Restart the level, return to title. Countdown upon returning to game.
- **Real time rank display:** Observe where the game ramps up in difficulty. MD and Arcade only. PC Engine sets rank statically per level.
- **Set RULES: ORIGINAL** in Options to turn every Ajax Rev. gameplay change off and go back to original mode. 
- **A handful of other gameplay tweaks and balances** 

Mega Drive Exclusive Features:
- **Music the way it was meant to be heard:** MD Tatsujin soundtrack was famously composed at 50hz. Thus, it sounds like it's on speed when you listen to it on an NTSC system. Choose 50hz or 60hz in the menu, even on the fly in game.  

PC Engine Exclusive Features:
- **Improved audio mix:** The soundtrack was hilariously and painfully broken in the PC Engine version of Tatsujin. In practice, the sound effects and music battle for airtime on the audio channels, with sound effects often winning. If you'll allow me to say so, it's unpleasant and obnoxious. I dare you to use green in this version at all. The music takes priority in Ajax Rev. 

<details>

## Controls

| Button | Action |
|---|---|
| 1/A/III | Focus shot (slow, precise movement) |
| 2/B/II | Bomb |
| 3/C/I | Rapid shot (full speed movement) |
| Start | Pause menu |

**All action buttons (1+2+3 arcade/A+B+C MD/III+II+I PCE) + Start for 2s to restart (Training mode only)**

### Shooting
- 1/A/III = Focus shot: auto fire at rapid's rate, but the ship moves at a fixed slow speed regardless of your speed setting. Not unlike DDP or Mushi or scores of other modernish STGs.
- 2/B/II = Bomb: Slightly more destructive than normal in all versions. 
- 3/C/I = Rapid shot: auto fire at full movement speed.
- Weapon damage bonuses? Some weapons are stronger when focused, others in full movement speed rapid. Keep experimenting to find out what works. 

### Ship and power-ups
- **SHIP SPEED** in Options: levels 1-5 (the original's five speeds, default 3). Speed chips become 5000-point items.
- 3 P chips per power level (was 5).
- Try to worry slightly less about enemies coming up from the bottom of the screen. 

### Hitbox
- 14 px disc (MD and Arcade)
- 10 px disc (PC Engine)
- Marker: a glowing core in your weapon's color which narrows as the ship banks. **HITBOX: HIDE** turns the marker off.

### Menus and modes
- Title menu: GAME START / TRAINING / MUSIC / OPTIONS.
- Options: RULES (AJAX REV. / ORIGINAL), HITBOX, SHIP SPEED, MUSIC TEMPO.
- Training: choose stage, checkpoint or boss, weapon, power and rules.
- Pause menu: resume with a countdown, music tempo, restart stage, back to title. Nothing can hit you while paused.
- HUD shows ROUND / STAGE / RANK, so you can see the game's hidden difficulty climb (01-24). (MD and Arcade)
- Music player with every track named, single or all.
- Music tempo: 50 Hz or 60 Hz. (MD only)

</details>

## Changelog

**Arcade v1.0** (2026-12-06): first arcade release, for MiSTer and MAME / RetroArch.
- A separate Ajax Rev. score table, so arrange scores can't be mixed up with the original's.
- MiSTer: runs on a fork of the Toaplan V1 core with room for the larger program. MAME / RetroArch: a plugin that patches your untouched `truxton.zip` as it starts.

**PC Engine v1.0** (2026-12-06): first PC Engine release.
- Reworked audio mix: explosions turned down slightly and weapon sounds mostly silenced, so the music comes through.
- On MiSTer, turn on the core's 6-button pad to enable button III.

**Mega Drive v1.1** (2026-12-06)
- Focus over rapid: holding A focuses even while C is held, as in modern shooters.
- Sega-standard menus: A, C or Start confirm and B goes back, from the title menu to the difficulty screen. In the pause menu, B resumes without firing a bomb.
- Training: new SPEED setting ("-" under ORIGINAL rules), and B backs out.
- Music player: official track names. Picking a track while another plays switches cleanly; changing MODE or TEMPO never restarts the track; switching ONE to ALL moves on when the current track ends.
- Start sound: the power-up sound plays as you pick your difficulty and start a game.
- The resume countdown uses the game's own digits.

**Mega Drive v1.0** (2026-12-01): first release.

## Credits

- Original game: *Tatsujin* / *Truxton*, Toaplan, 1988 (arcade, published by Taito). Main programmer, Masahiro Yuge. Music, Masahiro Yuge. 
- Mega Drive version: Toaplan, published by Sega, 1989.
- PC Engine version: Sting, published by Taito, 1992.
- Arcade version: runs on a fork of the Toaplan V1 MiSTer core by Erin Olafson, with atrac17 and blackwine ([va7deo/zerowing](https://gh.ali360.cloudns.ch/va7deo/zerowing)), and on MAME.
- Testing tools: [MAME](https://www.mamedev.org) by the MAME team, and [SDL](https://www.libsdl.org) to build it.
- kyledlester for beta testing, all the shmup labbing, and support :flex emoji:
- Andy at Mercy for the Tatsujin inspired work

## Note on AI usage

Many, many hours were spent on planning, sprite work, research, play testing, and poring over Assembly during this project. The majority of the work of reverse engineering the game and writing the 68000 patch code was done with the assistance of AI tooling. Every balance, tweak, and adjustment was informed by hundreds of hours of playing the various versions of Tatsujin (and countless other STGs) over decades, experience which no AI could ever reproduce. Further, every build of the game was play tested by me, often to completion, and every code change was made at my direction. Finally, if it matters, in real life, my career is in software engineering. :) 

## Building from source

The Mega Drive version lives in `md/`, the PC Engine version in `pce/`, the arcade version in `arcade/`. The shared design is `RULESET.md`; the browser patchers are in `docs/`. Each build script keeps its settings at the top, every hook lists the original bytes it expects, and each folder has a `NOTES.md` with the reverse-engineering notes.

### Mega Drive

`python3 md/build_patch.py "Truxton (World).md" out.bin md/patch/tatsujin_ajax_rev.ips` builds the ROM and the IPS.

- `md/tools/make_patcher.py` + `md/tools/patcher_template.html`: build `docs/index.html`, the in-browser patcher (`python3 md/tools/make_patcher.py "Truxton (World).md"`). It checks the input CRC, applies the embedded IPS, grows the ROM to 1 MB and verifies the output CRC; .zip input works.
- `md/tools/dis68k.py`: 68000 linear-sweep disassembler (`python3 md/tools/dis68k.py rom start end`)
- `md/tools/gg.py`: Genesis Game Genie decoder
- `md/tools/render_frames.py`: sprite renderer
- `md/tools/mdsim`: the Mega Drive simulator used for testing

### PC Engine

`python3 pce/build_patch.py "Tatsujin (Japan) (En).pce" out.pce pce/patch/tatsujin_ajax_rev.ips` builds the ROM and the IPS.

- `pce/tools/make_patcher.py`: builds `docs/pce.html`, the PC Engine patcher, from the MD patcher's template (`python3 pce/tools/make_patcher.py "Tatsujin (Japan) (En).pce"`).
- `pce/tools/asm6280.py` / `pce/tools/dis6280.py`: HuC6280 assembler helpers and disassembler (`--cov` uses pcesim coverage for a whole-ROM listing)
- `pce/tools/pcesim`: headless PC Engine simulator (C core + Python driver) used for testing

### Arcade

`python3 arcade/build_patch.py truxton.zip outdir` builds the patched program and sprite chips, the MiSTer `.mra` and the MAME plugin (`outdir/mame/ajaxrev`). `arcade/scripts/release.sh truxton.zip` writes the release files to `arcade/release/`.

- MiSTer core: [Toaplan1-AjaxRev_MiSTer](https://gh.ali360.cloudns.ch/YoAaronD/Toaplan1-AjaxRev_MiSTer), the Toaplan V1 core with a 512 KB program window (`arcade/mister/core_truxton_512k.diff`).
- `arcade/patches/mame_truxton_ajaxrev.diff`: the MAME driver used for testing (a `tatsujinar` set with the 512 KB program).
- `arcade/scripts/mame.sh` + `arcade/tools/mame/run.lua`: headless MAME runs with scripted inputs, RAM logs and snapshots.

### Outside tools and code

- [Toki-Going-Ape-Spit-Redux](https://github.com/YoAaronD/Toki-Going-Ape-Spit-Redux): `md/tools/dis68k.py`, `gg.py`, `render_frames.py`, and the browser patcher (`md/tools/make_patcher.py` + `patcher_template.html`, which the PC Engine patcher also builds from) carried over from it; `md/tools/toki_build_patch_reference.py` is its patch builder, kept for reference.
- [MAME](https://gh.ali360.cloudns.ch/mamedev/mame) (GPL-2.0+): arcade testing. `arcade/scripts/build_mame.sh` clones it and applies `arcade/patches/mame_truxton_ajaxrev.diff`.
- [SDL2](https://gh.ali360.cloudns.ch/libsdl-org/SDL) and [SDL2_ttf](https://gh.ali360.cloudns.ch/libsdl-org/SDL_ttf) (zlib licence): built from source by `build_mame.sh` for MAME.
- [va7deo/zerowing](https://gh.ali360.cloudns.ch/va7deo/zerowing) (GPLv2): the Toaplan V1 MiSTer core that [Toaplan1-AjaxRev_MiSTer](https://gh.ali360.cloudns.ch/YoAaronD/Toaplan1-AjaxRev_MiSTer) forks; `arcade/mister/template.mra` is based on its Truxton `.mra`.
- Python 3 with [Pillow](https://python-pillow.org) (art and screenshots), gcc (builds mdsim and pcesim), and ffmpeg (optional, mdsim video clips).

The simulators (`md/tools/mdsim`, `pce/tools/pcesim`) and the HuC6280 tools (`pce/tools/asm6280.py`, `dis6280.py`) were written for this project and contain no outside code.
