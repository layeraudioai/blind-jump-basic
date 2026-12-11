# BLIND JUMP — SmileBASIC 4 port (Nintendo Switch / Switch 2)

A BASIC re-implementation of **Blind Jump** (the open-source GBA/PSP/desktop game by
**Evan Bowman**, MIT licence) for **SmileBASIC 4** on Nintendo Switch. Runs on Switch
Lite / Erista / Mariko / OLED and on Switch 2 through backwards compatibility —
SmileBASIC 4 itself is what runs the program, so the code is console-agnostic.

```
    B L I N D   J U M P
    a SmileBASIC 4 port
```

---

## 1. What you got

| File | Goes into | How |
|---|---|---|
| `MAIN.PRG` | program **slot 0** | type it, then `SAVE "MAIN"` |
| `ASSETS.TXT` | program **slot 1**, then exported as a text file | type it, then `SAVE "ASSETS",1` |
| `README.md` | your PC / phone | read me |
| `INSTALL.TXT` | your typing rig | one-screen cheat sheet + checksums |
| `LICENSE.txt` | — | MIT licence of the original game |
| `art_preview.png` | — | what the sprites in `ASSETS.TXT` look like |

**Only two files have to be typed.** The whole engine lives in `MAIN.PRG`
(about 1 800 lines); `ASSETS.TXT` is the asset file (palette, 30 sprites of
pixel art, 8 music tracks) in a plain-text, line-by-line format.

Why one program file and not ten? SmileBASIC 4 program slots **do not share
variables**. Splitting the engine across slots 1–3 would mean re-marshalling the
entire game state through files every frame. Everything therefore lives in slot 0;
the asset data is the separate, human-typeable text file. If `TXT:ASSETS` is
missing or corrupted the game still boots and draws placeholder art, so a typo in
the asset file can never brick the program.

---

## 2. Install (typing / USB injection)

1. On the Switch, start SmileBASIC 4 and open/create one **project**
   (e.g. `BLINDJUMP`). All files below must be in the *same* project.
2. Type (or inject) `MAIN.PRG` into **slot 0**, then in direct mode:
   ```
   SAVE "MAIN",0
   ```
3. Type `ASSETS.TXT` into **slot 1**, then in direct mode:
   ```
   SAVE "ASSETS",1
   ```
   `SAVE` writes the slot out as a **TXT** file, so you now have `TXT:ASSETS`.
   (No need to run slot 1 — it is only a carrier for the text.)
4. Select slot 0 and `RUN`.

Optional sanity check in direct mode:

```
FILES "TXT:"
```
should list `MAIN` and `ASSETS`. The title screen also prints
`NOTE: TXT:ASSETS NOT FOUND` if step 3 was skipped, which means the game is
running on placeholder art only.

If you prefer to keep the asset text as a program slot and generate the data
file from inside BASIC, run this once from slot 1 instead of step 3 — it is the
same thing:

```
SAVE "ASSETS",1
```

### Typing notes for your rig

* Pure 7-bit ASCII, LF line endings, **no tabs**, no trailing spaces.
* Longest line: 142 characters (`MAIN.PRG`), 63 characters (`ASSETS.TXT`).
* `MAIN.PRG` = 1 819 lines / 32 KB, `ASSETS.TXT` = 528 lines / 10 KB.
* SHA-256 checksums are in `INSTALL.TXT`.
* SmileBASIC 4's editor accepts the files verbatim; nothing needs re-indenting.

---

## 3. Controls

| Button | Action |
|---|---|
| D-Pad / left stick | move (8-way) |
| **B** or **X** | shoot the blaster (hold to auto-fire) |
| **A** | talk / activate the hyperspace gate |
| **A** while moving | dodge roll (fast, briefly invulnerable) |
| **L** | map screen |
| **R** | inventory |
| **Y** | pause |

---

## 4. What is actually in the port

The original is ~57 000 lines of C++ wrapped around GBA/PSP hardware DMA, a Lisp
VM, a sprite/palette pipeline, network peer play and a lot of authored content.
A 1:1 line-by-line translation is impossible (and pointless) in BASIC, so this is
a faithful re-implementation of the **core game loop**, with the mechanics and
data taken from the original source:

**Ported 1:1 from the original source**

* World geometry: **32 × 24 px tiles**, **16 × 20 tile levels** (`tileMap.hpp`,
  `to_world_coord`), so a level is 512 × 480 px with a scrolling camera.
* **Procedural level generation** — the exact cellular automaton from
  `Game::seed_map()` / `cell_automata_advance()` in `blind_jump/game.cpp`:
  random 0/1 seeding, two iterations with the `cell-thresh (4 . 5)`
  parameters from `scripts/init.lisp` (empty cell is filled if it has < 5 empty
  neighbours, filled cell becomes empty if it has > 4), border clearing, then the
  flood-fill that keeps only the connected component, plus the original's
  "unacceptably tiny map → generate again" retry (`small_map` behaviour for the
  early levels).
* **Fixed maps**: level 0 is a scripted starting area, level 9 is the memorial
  area that follows the first boss (`boss_0_level + 1`), boss levels are arenas.
* **Boss schedule** at levels **8, 16, 23, 29** (`boss_0..boss_3_level`).
* **Player**: 8-way movement, 4-directional blaster, dodge roll, 3 hit points,
  invulnerability frames after a hit — same feel as `entity/player.cpp`
  (constants you can tweak are at the top of `MAIN.PRG`).
* **Enemies**: drone (chases/weaves, 2 hp), turret (tracks and snipes, 3 hp),
  golem (slow heavy chaser, 5 hp), snake (charges along the floor, 2 hp),
  scavenger (bolts away, drops credits, 2 hp).
* **Items**: heart, credit, energon (+1 max hp), key, map data (reveals the
  whole minimap), notebook page — with the original item names.
* **Hyperspace gates**: one per level, placed at the tile furthest from your
  spawn; step on it and press **A** to jump to the next waypoint. The guardian
  seals the gate until it is destroyed.
* **Zones and titles**: `part I: the arrival`, `part II: the descent`,
  `part III: into the waste`, `part IV: by moonlight` — each with its own
  palette (`ZoneInfo` colours from `game.cpp`) and its own MML track.
* **Ending**: the hyperspace network is destroyed after the fourth guardian,
  as in the original.

**Deliberately not ported**

* Peer-to-peer multiplayer (`peerPlayer.cpp`, network events).
* The Lisp script console / modding hooks and the `config.ini` system.
* Authored cutscenes, the intro text crawl, shops, the old posters, the
  waypoint save system and the high-score table.
* The four hand-made bosses are replaced by one reusable "guardian" that scales
  with the level, and all non-English localisations.
* The original's sprite sheets (GBA 4bpp assets): the art here is new 16-colour
  pixel art in the same style, stored as text so it can be typed.

---

## 5. Tinkering

Everything is plain BASIC with a flat, readable structure:

```
boot ......... arrays, sprite table, asset parser, atlas builder
@TITLE ....... title screen
@LOOP ........ state machine (play / pause / map / inventory / death / ending)
@FPLAY ....... a frame of gameplay
@GENMAP ...... level generation (@MAPGEN cellular automaton, @CONNECT flood fill)
@DRAWLEVEL ... renders the level into GRP1 once per level
@DRAW ........ camera + all sprites for the frame
@AI_* ........ one routine per enemy
@HUD ......... text HUD
DEF ... ...... TOK$, HEXV, FINDSPR, DIST, ENFREE, BOXOK, ISBOSS, PDEF
DATA ......... palette defaults + the 30-entry sprite table
```

Tuning knobs (top of `MAIN.PRG`): `SPD#` player speed, `BSP#` bullet speed,
`ESP#` enemy speed base, `MW/MH` level size, `TW/TH` tile size. Sprite art is
`ASSETS.TXT`: `.` is transparent, `0`–`F` index the 16-colour palette
(`PAL n rrggbb` lines). Music is MML in the `MML name <mml>` lines and is played
with `BGMPLAY`.

---

## 6. Credits / licence

* Original game, engine and design: **Evan Bowman** —
  <https://github.com/evanbowman/blind-jump-portable> (MIT, see `LICENSE.txt`).
  Ported from commit `60f5728`.
* This SmileBASIC 4 port: written from scratch for this project, MIT as well —
  keep both copyright notices if you redistribute.
* SmileBASIC 4 © SmileBoom Co., Ltd.

Not affiliated with or endorsed by Evan Bowman or SmileBoom. Have fun.
