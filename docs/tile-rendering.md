# Tile Rendering System

This document describes the tile (character) rendering system used in NHL92Genesis, a Sega Genesis homebrew hockey game written in 68000 assembly.

## Overview

The rendering system follows the Genesis/Mega Drive hardware architecture: tile (character) graphics data lives in VRAM, and the VDP (Video Display Processor) renders sprites and playfields from that data each scanline. The CPU's job is to keep VRAM up to date. All VRAM writes happen via DMA during the VBlank interval to avoid graphical corruption during active display.

The pipeline has two stages:

1. **Main loop** — game logic updates object positions/animations, then `setvideo` builds a DMA queue and sprite attribute table.
2. **VBlank ISR** — `DumpSprites` executes every queued DMA transfer and uploads the sprite attribute table.

---

## Source Files

| File | Role |
|---|---|
| `src/video.asm` | Sprite rendering, sprite attribute table construction, coordinate transforms, per-frame DMA list building |
| `src/middle.asm` | Low-level DMA controller, VRAM addressing, tile/font loading helpers |
| `src/ram.asm` | Data structure definitions — sprite attribute table, DMA list, frame list, object records |
| `src/hockey.asm` | Game-side initialization, animation file wiring, per-frame rendering calls |

---

## Data Structures

### Sprite Attribute Table — `Satt`

A 720-byte RAM buffer (180 longwords) that mirrors the Genesis hardware sprite attribute table. It is bulk-DMA'd to VRAM each VBlank at the address stored in `VSPRITES`.

Each 8-byte entry:

| Offset | Size | Field |
|---|---|---|
| +0 | word | Y screen position |
| +2 | byte | H-size[7:6] \| V-size[5:4] \| reserved |
| +3 | byte | Link — index of next sprite in chain |
| +4 | word | Priority[15] \| Palette[14:13] \| VFlip[12] \| HFlip[11] \| Tile#[10:0] |
| +6 | word | X screen position |

### DMA List — `DMAList`

A 280-longword RAM queue populated during `setvideo`. Each entry is three words:

| Field | Description |
|---|---|
| Source address (longword) | ROM or RAM address of tile/graphics data |
| Word count (word) | Number of 16-bit words to transfer |
| VRAM destination (word) | Target VRAM byte address |

Entries are pushed onto the list during frame building and consumed in reverse order by `DumpSprites` during VBlank.

### Frame List — `FrameList`

A 550-longword RAM table populated by `Buildframelist`. Each slot holds a pointer into the animation ROM data for one animation frame. Animation objects index this table by their current `frame` value to find sprite layout data for that frame.

### Sprite Object / `SortCords`

16 sorted game objects, each occupying 128 bytes. Key fields:

| Field | Offset | Description |
|---|---|---|
| `Xpos` | 0 | World X position (word) |
| `Ypos` | 4 | World Y position (word) |
| `Zpos` | 8 | Height / depth (word) |
| `Xvel/Yvel/Zvel` | — | Velocity components |
| `frame` | — | Current animation frame index |
| `oldframe` | — | Frame index last rendered (tile-transfer cache key) |
| `VRchar` | — | Base VRAM character number allocated to this object |
| `VRoffs` | — | 6-byte array: per-sprite VRAM offset within the allocated block |
| `VRsize` | — | VRAM block size in characters |
| `attribute` | — | Flip bits and other per-object flags |

---

## VRAM Layout

```
Address range   Content
──────────────  ──────────────────────────────────────────
$0000–$07FF     Scroll parameter table (VScroll data)
$b400 / $dc00   Sprite attribute table (VSPRITES, mode-dependent)
$c000           Playfield 2 map (VmMap2)
$e000           Playfield 1 map (VmMap1)
$f800           Playfield 3 map (VmMap3)
```

Character (tile) data is allocated sequentially from character 0:

```
Chars 0–31      TeamBlocks (reserved)
Chars 32+       Ice rink tiles      (rinkvrcset)
  + X           Large font tiles    (BigFontchars)
  + Y           Small font tiles    (smallfontchars)
  + Z           Crowd animation     (crowdvrcset)
  + W           Face-off graphics   (faceoffvrcset)
  + Q           Extra sprites       (ExtraChars — zamboni, puck, …)
```

---

## Animation File Format

All animation data lives in ROM and shares a common binary layout:

```
Offset  Size    Field
──────  ──────  ─────────────────────────────────────────
+0      word    Padding / header
+2      word    Frame count (N)
+4      N×4     Per-frame data pointers (filled in by Buildframelist)

Each frame block:
+0      word    Sprite count (SprStrnum)
+8      N×8     Sprite records (SprStrdat)

Each sprite record (8 bytes):
+0      word    Y offset (signed)
+2      byte    Size/shape — encodes H-size and V-size
+3      byte    Reserved
+4      word    Tile index (bits 10:0) + attribute flags
+6      word    X offset (signed)
```

Named animation data sets:

| Variable | Content |
|---|---|
| `framelist` | Main game sprites (players, puck) |
| `FaceOffframelist` | Face-off graphics (10 frames) |
| `CrowdFrameList` | Crowd animation (from `crowd.anim`) |
| `ZamFrameList` | Zamboni (4 frames) |

---

## Initialization

During game startup (`hockey.asm`):

1. **`setVram`** — Clears VRAM, sets VDP plane addresses (`VmMap1/2/3`), configures `VSPRITES` and `VSCRLPM`.
2. **`Buildframelist`** (`middle.asm:1016`) — Walks the ROM animation file and fills `FrameList` with per-frame pointers. Returns a pointer to the raw tile bitmap data (`Spritetiles`) and palette data.
3. **DoDMA** — Bulk-transfers all sprite tile bitmaps to VRAM at their allocated character positions.
4. **`AddSmallFont`** / **`AddFramer`** — Transfer static font and border tiles to their fixed VRAM slots.
5. VBlank ISR is installed.

---

## Per-Frame Rendering Pipeline

### 1. Game Logic

Object `frame`, `Xpos`, `Ypos`, `Zpos` fields are updated by gameplay code.

### 2. `setvideo` (`video.asm:105`)

Called once per game tick after logic:

- Updates `Hscroll` / `Vscroll` scroll register shadow values.
- Calls `updatescroll` to enqueue map-scroll DMA entries.
- Invokes object-specific render helpers to populate `Satt` and `DMAList`:
  - `checkfo` — face-off sprites
  - `checksso` — screen-space objects (arrows, logos)
  - `setsortcords` — depth-sorted game objects
  - `setffo` — field-fixed objects (goal pads, center-ice logo)
  - `showclock` — scoreboard clock
  - `showzam` — zamboni
  - `showcrowd` — crowd animation
- Sets `dfok` flag to signal VBlank that data is ready.

### 3. `addframe` / `addframe2` (`video.asm:611, 628`)

Core per-object sprite assembly. For each animated game object:

1. Reads `frame(a3)` → looks up frame pointer in `FrameList`.
2. **Tile-transfer deduplication** — compares `frame` vs `oldframe`. If unchanged, skips DMA enqueue entirely and jumps to attribute writing.
3. If new frame:
   - Reads sprite tile indices from frame data.
   - Calculates VRAM destination = `VRchar(a3)` + `VRoffs` for each sprite.
   - Pushes (source, size, dest) entry onto `DMAList`.
   - Updates `VRoffs` array and `oldframe`.
4. Writes sprite attribute words into `Satt`:
   - Y/X = frame-relative offset + screen coordinate.
   - Size byte and link counter.
   - Tile word = tile index | `VRoffs` | `VRchar`.
5. Advances sprite pointer (`a6`) and link counter (`d6`).

### 4. VBlank ISR — `DumpSprites` (`video.asm:50`)

Executes when the display enters vertical blank:

1. Checks `dfok`; skips if `setvideo` hasn't completed yet.
2. **`DoScroller`** (`video.asm:71`) — DMA-transfers updated scroll-plane map rows to VRAM.
3. **Sprite attribute upload** — DMA-transfers the full `Satt` buffer to `VSPRITES` in VRAM.
4. **DMA list drain** — iterates `DMAList` in reverse, calling `DoDMA` for each entry.
5. **`cramfade`** (`middle.asm:58`) — interpolates palette colors for fade effects.
6. Updates game clock counter, calls music VBlank handler, returns (`rte`).

---

## Low-Level DMA — `DoDMA` (`middle.asm:381`)

Performs a single 68000→VRAM DMA transfer via VDP registers:

1. Detects whether the source buffer crosses a 64K address boundary (a 68000 hardware limitation) and splits the transfer if needed.
2. Programs VDP registers `$93`–`$97` with word count and source address (right-shifted by 1 for word-addressed space).
3. Writes the VRAM destination command word to the VDP control port with the DMA-write flag set (`$00804000` OR'd in).
4. Calls `WaitDMA` to spin until the VDP's DMA-busy flag clears.
5. Disables DMA mode in VDP register `$81`.

```
VDP DMA register map:
  $93 — Transfer length low byte
  $94 — Transfer length high byte
  $95 — Source address bits 1–8  (source >> 1)
  $96 — Source address bits 9–16
  $97 — Source address bits 17–23
```

`DoFill` (`middle.asm:443`) is a companion routine that fills a VRAM region with a constant word value using the VDP's built-in fill DMA mode.

---

## Coordinate Transform — `find3d` (`video.asm:752`)

Converts 3D world coordinates to 2D screen coordinates for sprite placement.

**Inputs:** `d0` = world X, `d1` = world Y, `d2` = height (Z)

**Normal (vertical rink) mode:**

```
screen_x = world_x - Hpos + 256
screen_y = -(world_y - Vpos + height + height/2) + 240
```

Height is added twice (full + half) to produce an isometric drop-shadow effect for elevated objects (puck in the air, etc.).

**Horizontal rink mode** (flag `sfhor`): X and Y are swapped and negated before the same math applies, with an offset constant `horoff = 197`.

Off-screen objects (outside ±144 X or ±144 Y in screen space) return the sentinel value `osflag` (20000) in `d1`, which `addframe` checks to skip attribute table writes entirely.

---

## Tile-Transfer Optimization

The most expensive part of sprite rendering is copying tile bitmaps from ROM to VRAM. The system avoids redundant transfers with two mechanisms:

**Per-frame deduplication** — `addframe2` compares `frame` with `oldframe`. If the animation frame hasn't changed, the tile DMA entries are omitted; only the sprite attributes (position, flip) are rewritten. This is the common case for stationary objects and saves roughly 32 bytes × sprite count × 60 Hz per object.

**Per-object VRAM allocation** — Each `SortCords` object owns a fixed VRAM character block (`VRchar`, `VRsize`). Sprites within the object map to offsets within that block (`VRoffs`). This means multiple objects can have their tiles resident in VRAM simultaneously without evicting each other, and a change to one object's animation doesn't touch another object's VRAM region.

---

## Key Function Reference

| Function | File:Line | Description |
|---|---|---|
| `setvideo` | video.asm:105 | Build DMA list and sprite attribute table for current frame |
| `DumpSprites` | video.asm:50 | VBlank: execute all queued DMA transfers |
| `DoScroller` | video.asm:71 | DMA updated scroll-plane map data |
| `SetScroll2` | video.asm:86 | Write horizontal scroll register |
| `addframe` | video.asm:611 | Per-object render entry point (checks off-screen) |
| `addframe2` | video.asm:628 | Core tile-queue + attribute-write loop |
| `find3d` | video.asm:752 | 3D → 2D isometric projection |
| `checkfo` | video.asm:172 | Face-off sprite rendering |
| `showcrowd` | video.asm:270 | Crowd animation rendering |
| `showzam` | video.asm:225 | Zamboni sprite rendering |
| `DoDMA` | middle.asm:381 | Low-level VDP DMA transfer |
| `DoFill` | middle.asm:443 | VRAM fill via VDP fill DMA |
| `Vmaddr` | middle.asm:544 | Set VDP VRAM read/write address |
| `Buildframelist` | middle.asm:1016 | Parse ROM animation file into frame pointer table |
| `AddSmallFont` | middle.asm:1043 | Transfer small font tiles to VRAM |
| `AddFramer` | middle.asm:1057 | Transfer border frame tiles to VRAM |
| `cramfade` | middle.asm:58 | Per-VBlank palette interpolation (fade in/out) |
