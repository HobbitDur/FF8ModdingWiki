---
layout: default
parent: WorldMap
title: WorldMap wmsetxx File Format
permalink: /technical-reference/worldmap/worldmap-wmsetxx-file-format/
---

## Info

`wmsetxx.obj` (where `xx` is `gr`, `us`, `it`, `fr`, or `sp`) is the world-map data bundle. A single file packs everything the world map needs: scripts, dialog text, location names, models, textures, palette/texture animations, AKAO audio, and various lookup tables. Localised builds differ only in their text sections; binary layouts and offsets above the first text section are identical.

`wmset.obj` (no language suffix) appears to be a leftover; it is not loaded in-game. `lang-en/wmset.obj` carries English text but its layout differs from `wmsetus.obj`.

This document reflects the format as parsed by our addon (`src/sections/section_*.py`) against `wmsetus.obj`. Where this disagrees with prior notes, our parser is the source of truth.

### Conventions

- **Endianness:** all multi-byte integers are little-endian.
- **Indexing:** sections are 0-indexed throughout this document, matching our source code (Section N is parsed by `section_N.py`). Older notes you may find online are 1-indexed — subtract 1 to translate.
- **Relative offsets:** "relative offset" always means "from the start of the section's bytes".
- **Offset lists:** many sections begin with a list of `uint32` offsets terminated by a sentinel `0x00000000`.

## General structure

`wmsetxx.obj` contains 48 sections, numbered 0 through 47. The file begins with a fixed-size header of 48 × 4-byte absolute offsets (192 bytes total), one offset per section, in order.

| Offset    | Length  | Description                              |
|-----------|---------|------------------------------------------|
| 0         | 4 bytes | Absolute offset to Section 0's data      |
| N × 4     | 4 bytes | Absolute offset to Section N's data      |
| 188       | 4 bytes | Absolute offset to Section 47's data     |

Each section's data runs from its offset up to the next section's offset (or end of file for Section 47).

---

## Section 0: Encounter ID supplier

Maps `(region_id, ground_id)` pairs to an `esi` multiplier used to look up encounters in Section 3.

| Offset             | Length  | Description                              |
|--------------------|---------|------------------------------------------|
| 0                  | 4 bytes | `entries_size` (total bytes of entries; entry count = `entries_size / 4`) |
| 4 + entryID × 4    | 4 bytes | `EncounterIdSupplierEntry`               |

**EncounterIdSupplierEntry** (4 bytes):

| Offset | Length  | Type   | Field      |
|--------|---------|--------|------------|
| 0      | 1 byte  | uint8  | `region_id` |
| 1      | 1 byte  | uint8  | `ground_id` |
| 2      | 2 bytes | uint16 | `esi`       |

`esi` is the row index Section 3 uses to find the matching encounter group. Stepping on a tile whose `(region, ground)` matches an entry selects that entry's `esi`.

---

## Section 1: World map regions grid

A 32 × 24 byte grid (768 bytes, no header). Each byte is the region ID at that grid cell. The grid is row-major: `region_id = grid[grid_y * 32 + grid_x]`. Dumping the section as a raw 32 × 24 grayscale image produces a recognisable minimap of regions.

---

## Section 2: World map encounter flags

One `uint8` per encounter group in Section 3. Common observed values:

| Value | Meaning (observed)                          |
|-------|---------------------------------------------|
| 0     | Roads, railways                             |
| 2     | Default                                     |
| 3     | Galbadia desert (day and night)             |
| 12    | Forests                                     |
| 128   | Island Closest to Heaven / Hell             |

The count of groups in Section 3 equals the byte count of Section 2.

---

## Section 3: World map encounters

Each encounter group is 16 bytes: eight `uint16` encounter (scene) IDs. The conventional split per group is:

- 4 common encounters (`uint16[4]`)
- 2 medium encounters (`uint16[2]`)
- 2 rare encounters (`uint16[2]`)

Group N occupies bytes `N × 16 .. N × 16 + 15`. The runtime looks up a group via `esi` from Section 0 and picks one encounter ID from the appropriate rarity slot.

---

## Section 4: Lunar Cry encounter flags

Same shape as Section 2 but for post-Lunar-Cry encounters. Always `0x08` in the original release.

---

## Section 5: Lunar Cry encounters

Same shape as Section 3 (16-byte groups of 8 × `uint16`), but for Lunar Cry encounters. To find the post-Lunar-Cry group at a given location, look up Section 0 with `region == 10` (Esthar) and subtract `80` from the resulting `esi` — that is the index into Section 5.

The battle rates of Section 4 are read one row too late for group 80, the plateaus of Esthar (ground 14): the game only takes the new rate from group 81 on. The plateaus keep their rate of 2 from Section 2, with the new battles of Section 5 (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#plateaus)).

---

## Section 6: Road texture lookup

Gives the texture page and palette of the road, railway and bridge polygons of `wmx.obj` (the ones with bits `0x60` set in byte 14). Their byte 12 is the entry number. Land and sea polygons do not use this table.

| Offset      | Length  | Description     |
|-------------|---------|-----------------|
| entryID × 4 | 4 bytes | `TextureLookup` |

There is no header. `wmsetus.obj` has 13 entries, then 4 zero bytes. Entry N points to the palette of TIM N of Section 38.

**TextureLookup** (4 bytes):

| Offset | Length  | Type   | Field   |
|--------|---------|--------|---------|
| 0      | 2 bytes | uint16 | `tpage` |
| 2      | 2 bytes | uint16 | `clut`  |

Both are in PSX format: `tpage` is `0x1D` (x = 832, y = 256) for every entry, and `clut` is `y << 6 | x >> 4`.

`FFWorldInit` stores the address of this section in `wm_roadTextures`, and the block drawing functions read it as `table + 4 × byte 12`.

---

## Section 7: Player-location scripts

Generic script section (see "Script format" below). One script per offset entry. These scripts run when the player crosses into a new region or tile and decide things like text triggers and event activations. They also hold most field entrances, through `FF08`: Shumi Village, for one, is region 49 from story 750, on foot or by chocobo.

---

## Section 8: Field landing positions

Where Squall (and his vehicle, if any) spawns when transitioning from a field map back to the world map. No header: entry N is at N × 12. `wmsetus.obj` has 64 entries, then 4 zero bytes. Entry 62 is not read as a position: it puts the party back where it was.

**FieldLandingPosition** (12 bytes):

| Offset | Length  | Type  | Field        |
|--------|---------|-------|--------------|
| 0      | 4 bytes | int32 | `x`          |
| 4      | 4 bytes | int32 | `y`          |
| 8      | 2 bytes | int16 | `z`          |
| 10     | 1 byte  | uint8 | `camera_yaw` |
| 11     | 1 byte  | uint8 | `party_yaw`  |

`camera_yaw` and `party_yaw` are 0–255 (full turn = 256).

---

## Section 9: Entity-spawn scripts

Generic script section. Each script controls the spawn / despawn of one or more entities (party characters, NPCs, vehicles, landmarks). The script's `ADD_ENTITY` (`0xFF13`) and `ADD_ENTITY_ALT` (`0xFF14`) opcodes register entities into the active list for the current world-map state.

---

## Section 10: Entity-spawn positions

Starting positions and orientation for the entities that the Section 9 scripts spawn. No header — records pack back-to-back at 16 bytes each.

**EntityPosition** (16 bytes):

| Offset | Length  | Type  | Field   |
|--------|---------|-------|---------|
| 0      | 4 bytes | int32 | `x`     |
| 4      | 4 bytes | int32 | `y`     |
| 8      | 4 bytes | int32 | `z`     |
| 12     | 2 bytes | int16 | `yaw`   |
| 14     | 2 bytes | int16 | `pitch` |

Entry count = `section_size / 16`.

---

## Section 11: Train station scripts

Generic script section, run while the party rides a train or stands at a station. The scripts use `SET_RETURN_VALUE` (`0xFF15`) to say which station it is: 0 East Academy, 1 Dollet, 2 Desert Prison, 3 Esthar Airstation with the Ragnarok there.

---

## Section 12: Train exit positions

Where the party stands when it gets off a train on the world map, one entry for each of the first three stations of Section 11. No header: entry N is at N × 12. The 3 entries are followed by 4 zero bytes.

**TrainExitPosition** (12 bytes):

| Offset | Length  | Type  | Field        |
|--------|---------|-------|--------------|
| 0      | 4 bytes | int32 | `x`          |
| 4      | 4 bytes | int32 | `y`          |
| 8      | 2 bytes | int16 | `z`          |
| 10     | 1 byte  | uint8 | `camera_yaw` |
| 11     | 1 byte  | uint8 | `party_yaw`  |

---

## Section 13: Dialog texts (side quests)

World-map dialog strings used by side-quest scripts.

| Offset           | Length  | Description                                    |
|------------------|---------|------------------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to a string (terminator: `0x00000000`) |
| (after sentinel) | varies  | Concatenated FF8-encoded string data           |

Each string spans from its offset up to the next string's offset (or end of section). Decoding uses the FF8 character table (see `utils/char_table.py`): single-byte glyph codes plus multi-byte control codes (`0x00` end, `0x01` new page, `0x02` newline, `0x03 N` character name, `0x04 N` variable, `0x06 N` colour, `0x09 N` wait, `0x0E N` location name, `0x19–0x1C` Japanese tables).

Strings here are referenced by ID from the script opcodes `SHOW_TEXT_BOX` (`0xFF1F`) and `SHOW_CHOICE_BOX` (`0xFF23`).

---

## Section 14: Unused

Present in the file but unused by the runtime. Our parser keeps the raw bytes for round-tripping.

---

## Section 15: World-map object models

3D polygon data for world-map objects (Balamb Garden, Galbadia Garden, Ragnarok, Lunatic Pandora, cactuar statue, halo ring, etc.). Researched by Vehek ([qhimm.com forum](http://forums.qhimm.com/index.php?topic=13799.msg193791#msg193791)).

| Offset           | Length  | Description                                      |
|------------------|---------|--------------------------------------------------|
| 0 + N × 4        | 4 bytes | Per-model entry: `uint16 offset`, `uint16 padding` |
| (after sentinel) | varies  | Model data, packed back-to-back                  |

Each entry pairs a `uint16` relative offset with a `uint16` padding word. Padding is normally `0`; a padding value of `0x000F` flags a legacy/non-parseable model and is skipped by our parser. The list ends when `offset == 0`.

**Model header** (8 bytes):

| Offset | Length  | Type   | Field            |
|--------|---------|--------|------------------|
| 0      | 2 bytes | uint16 | `triangle_count` |
| 2      | 2 bytes | uint16 | `quad_count`     |
| 4      | 2 bytes | uint16 | `texture_page`   |
| 6      | 2 bytes | uint16 | `vertex_count`   |

Followed by `triangle_count` triangles (12 bytes each), then `quad_count` quads (16 bytes each), then `vertex_count` vertices (8 bytes each).

**Triangle** (12 bytes):

| Offset | Length  | Type    | Field                       |
|--------|---------|---------|-----------------------------|
| 0      | 3 bytes | uint8×3 | `vertex_indices[0..2]`      |
| 3      | 1 byte  | uint8   | `semitransp` (bit `0x01` = semi-transparent) |
| 4      | 2 bytes | uint8×2 | `uv0` (u, v for vertex 0)   |
| 6      | 2 bytes | uint8×2 | `uv1` (u, v for vertex 1)   |
| 8      | 2 bytes | uint8×2 | `uv2` (u, v for vertex 2)   |
| 10     | 2 bytes | uint16  | `clut_id`                   |

**Quad** (16 bytes):

| Offset | Length  | Type    | Field                       |
|--------|---------|---------|-----------------------------|
| 0      | 4 bytes | uint8×4 | `vertex_indices[0..3]`      |
| 4      | 2 bytes | uint8×2 | `uv0`                       |
| 6      | 2 bytes | uint8×2 | `uv1`                       |
| 8      | 2 bytes | uint8×2 | `uv2`                       |
| 10     | 2 bytes | uint8×2 | `uv3`                       |
| 12     | 2 bytes | uint16  | `clut_id`                   |
| 14     | 1 byte  | uint8   | `semitransp` (bit `0x01`)   |
| 15     | 1 byte  | uint8   | unknown                     |

**Vertex** (8 bytes):

| Offset | Length  | Type   | Field      |
|--------|---------|--------|------------|
| 0      | 2 bytes | int16  | `x`        |
| 2      | 2 bytes | int16  | `y`        |
| 4      | 2 bytes | int16  | `z`        |
| 6      | 2 bytes | uint16 | unknown (likely padding) |

Texturing uses the model's `texture_page` together with the per-polygon `clut_id`. Quad winding on PSX is `0, 1, 3, 2` (the third and fourth indices swap relative to standard OBJ winding).

---

## Section 16: Animated texture descriptors (image-frame animations)

Drives per-frame indexed-pixel swaps for VRAM-resident world textures (the moving parts of the sea/water, primarily). Each descriptor describes one animated rectangle in VRAM and lists the offsets of its frame payloads. Payloads live inside the same section, after the descriptor block.

| Offset           | Length  | Description                              |
|------------------|---------|------------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to descriptor (sentinel: `0x00000000`) |
| (after sentinel) | varies  | Descriptor records, then frame payloads  |

**Descriptor** (8 bytes + 4 × frame count):

| Offset | Length  | Type   | Field              |
|--------|---------|--------|--------------------|
| 0      | 1 byte  | uint8  | `phase_offset`     |
| 1      | 1 byte  | uint8  | `period`           |
| 2      | 1 byte  | uint8  | `half_frame_count` |
| 3      | 1 byte  | uint8  | `flags`            |
| 4      | 2 bytes | uint16 | `tex_page`         |
| 6      | 2 bytes | uint16 | `v_coord`          |
| 8      | 4 × F   | uint32 | `frame_offsets[F]` |

`F = half_frame_count` (or `1` when `half_frame_count == 0`). `(tex_page, v_coord)` is a VRAM destination: `tex_page` is in 16-bit word columns (same unit as TIM `img_x`); `v_coord` is in pixel rows.

**Frame payload** (at `descriptor_offset + 8 + frame_offset`): a small VRAM-transfer block. Layout (observed):

| Offset | Length  | Type   | Field                                |
|--------|---------|--------|--------------------------------------|
| 0      | 4 bytes | uint32 | marker `0x12` (decimal 18)           |
| 4      | 4 bytes | uint32 | marker `0x01`                        |
| 8      | 4 bytes | uint32 | `size` (includes 12-byte rect header) |
| 12     | 2 bytes | uint16 | `dest_x`                             |
| 14     | 2 bytes | uint16 | `dest_y`                             |
| 16     | 2 bytes | uint16 | `width_words`                        |
| 18     | 2 bytes | uint16 | `height`                             |
| 20     | size−12 | bytes  | 8-bit palette indices (paste at dest) |

In `wmsetus.obj` this section animates the sea: world TIM 21 (full 64×64) and world TIM 22 (two independent 64×32 halves). Each has four frames played ping-pong (`0, 1, 2, 3, 2, 1` — six display slots per cycle).

---

## Section 17: Camera paths of the rides

What the camera does while the party rides a train, a boat or the Ragnarok on a rail of `rail.obj`. There are 28 lists: lists 0 to 13 for the 14 rails forward, lists 14 to 27 for the same rails backward. When a list has several paths, the game draws one of them.

| Offset   | Length | Description                                                             |
|----------|--------|-------------------------------------------------------------------------|
| 0        | 28 × 4 | `uint32` offset of each list                                            |
| (list)   | varies | `uint32` offsets of its paths, from the start of the section, 0 at the end |
| (path)   | varies | `CameraKey` records, the last one with frame −1                         |

**CameraKey** (32 bytes):

| Offset | Length   | Type    | Field           | Description                                                                     |
|--------|----------|---------|-----------------|---------------------------------------------------------------------------------|
| 0      | 2 bytes  | int16   | `frame`         | Length of the key. −1: end of the path. −2: wait for the next station            |
| 2      | 1 byte   | uint8   | `eye_mode`      | What the eye position is measured from (below)                                  |
| 3      | 1 byte   | uint8   | `target_mode`   | Same for the point looked at                                                    |
| 4      | 1 byte   | uint8   | `interpolation` | 1: move to the next key. 2: stay. 3: move from the last position of the camera |
| 5      | 3 bytes  |         | zero            |                                                                                 |
| 8      | 12 bytes | int32×3 | `eye`           | Position of the eye                                                             |
| 20     | 12 bytes | int32×3 | `target`        | Position of the point looked at                                                 |

| Mode  | The position is measured from                                         |
|-------|-----------------------------------------------------------------------|
| 0–4   | Car 0 to 4 of the train, turned with it                               |
| 5     | Nothing: it is a point of the world map                               |
| 6     | The other point (eye or target)                                       |
| 7–11  | Car 0 to 4, not turned                                                |
| 12–16 | Car 0 to 4, turned with it, but the height is a height of the world map |

---

## Section 18: Region location IDs

Raw `uint8` array of length = section size. Each byte assigns a location ID to a region cell (parallel to the region grid in Section 1). It is the place name shown for a save made on the world map.

---

## Section 19: Vehicle sounds

Seven AKAO sounds packed back-to-back, with a small index header.

| Offset | Length  | Type   | Field                                       |
|--------|---------|--------|---------------------------------------------|
| 0      | 4 bytes | uint32 | count (7)                                   |
| 4      | 7 × 4   | uint32 | `offsets[0..6]` (relative to section start) |
| 32+    | varies  | bytes  | Concatenated AKAO blocks                    |

Each block starts with the magic `"AKAO"` (`0x4F414B41`).

| Sound | Used for                   |
|-------|----------------------------|
| 0     | No vehicle                 |
| 1     | Cars                       |
| 2     | Ragnarok                   |
| 3     | Trains                     |
| 4     | Balamb Garden              |
| 5     | Balamb Garden over the sea |
| 6     | Cars 39 and 40             |

---

## Section 20: Boat sound

A single AKAO stream, the sound of the boats. The section starts with the magic `"AKAO"` and contains the full block to the end of the section.

---

## Sections 21 – 27: Unused (null padding)

Each is a 4-byte null section, present for header alignment. Our parser reads and discards them.

---

## Section 28: World-map "water block"

A duplicate of one water-mesh segment from `wmx.obj`. Used as a fallback when the engine cannot load the real `wmx.obj` segments fast enough to fill the frame — for example during a Ragnarok landing transition where the camera rotates and reveals areas before their segments have streamed in. Visible as a uniform sea fill in those moments.

The section is opaque to our parser; we keep the raw bytes.

---

## Section 29: Vibrations of the pad

Vibration patterns of the vehicles, in the format of the battle and field ones. The section is empty (4 zero bytes) in the PC version. The game still asks for pattern 1 when a car starts, and reads it in Section 30.

---

## Section 30: Places of the full map

The places shown on the full-screen map, 12 bytes each, after an initial total-size word. They are also the places the Ragnarok can fly to by itself.

| Offset           | Length   | Description                              |
|------------------|----------|------------------------------------------|
| 0                | 4 bytes  | `end_offset` (record count = `(end_offset − 4) / 12`) |
| 4 + N × 12       | 12 bytes | `LocationRecord`                         |

**LocationRecord** (12 bytes):

| Offset | Length  | Type  | Field         |
|--------|---------|-------|---------------|
| 0      | 1 byte  | uint8 | `x` on the map picture |
| 1      | 1 byte  | uint8 | `y` on the map picture |
| 2      | 1 byte  | uint8 | `location_id`, its name in Section 31 |
| 3      | 1 byte  | uint8 | 0             |
| 4      | 4 bytes | int32 | world X where the Ragnarok goes |
| 8      | 4 bytes | int32 | world Y where the Ragnarok goes, with the opposite sign |

---

## Section 31: Location names

Text strings for world-map location names (Garden buildings, towns, special places like "Sorceress Memorial" and "Tears' Point"). Same layout as Section 13: offset list ending in `0x00000000`, followed by FF8-encoded string data. Referenced from scripts and from the Ragnarok landing UI.

---

## Section 32: Sky and light zones

The light and the colours of the sky in each part of the world. The colours are those of the zone at its centre and change evenly up to its edge, where they become those of zone 0.

| Offset           | Length  | Description                          |
|------------------|---------|--------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to zone (sentinel: `0x00000000`) |
| (after sentinel) | 52 each | `SkyColorZone` records               |

**SkyColorZone** (52 bytes):

| Offset | Length   | Type    | Field                                                     |
|--------|----------|---------|-----------------------------------------------------------|
| 0      | 4 bytes  | int32   | `x` of the centre                                         |
| 4      | 4 bytes  | int32   | `y` of the centre                                         |
| 8      | 4 bytes  | int32   | `radius`                                                  |
| 12     | 4 bytes  | RGB+pad | Ambient light                                             |
| 16     | 4 bytes  | RGB+pad | Colour of the models                                      |
| 20     | 4 bytes  | RGB+pad | Sky, top of the screen                                    |
| 24     | 4 bytes  | RGB+pad | Sky, 80 pixels above the horizon                          |
| 28     | 4 bytes  | RGB+pad | Sky at the horizon, also the colour of the fog            |
| 32     | 18 bytes | int16×9 | Colours of the three lights, 3 × 3 matrix (4096 = 1)      |
| 50     | 2 bytes  |         | Zero                                                      |

Each `RGB+pad` is `uint8 r, g, b` followed by 1 byte of padding.

| Zone | Where                                                                 |
|------|-----------------------------------------------------------------------|
| 0    | Everywhere else                                                       |
| 1    | Red sky around Esthar, only after the Lunar Cry                       |
| 2    | Dollet                                                                |
| 3    | Deling City, always at night with stars                               |
| 4    | Probably Centra                                                       |
| 5    | Trabia                                                                |
| 6    | Balamb                                                                |
| 7    | North-east of the map                                                 |

---

## Section 33: Text templates (dialog composer)

Compact token streams used to assemble dynamic dialog. Each template is a sequence of bytes terminated by the two-byte sequence `0x0A 0xFF`.

| Offset           | Length  | Description                          |
|------------------|---------|--------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to template (sentinel: `0x00000000`) |
| (after sentinel) | varies  | Template token streams               |

**Token rules**:

- `0x0A` then a byte `≥ 0x20`: argument substitution. `arg_index = byte − 0x20`.
- `0x0A 0xFF`: end of template.
- Any other byte `B`: dictionary word at index `B`.

---

## Section 34: World-map draw points (positions / trigger table)

The world-map draw-point table. It holds the **trigger position** of each world draw point — **not** its magic. When the player presses the action button near a draw point, the world map uses this section to work out *which* draw-point index the player is standing on, then reads that index's magic / refill / high-yield byte from the EXE `DrawPointData` table (see [Draw point]({{site.baseurl}}/technical-reference/exedata/draw-point/)). So this section answers "*where* is world draw point N", while the EXE answers "*what* does it give".

> Byte 2 of each record is the number of a triangle, not a `magic_id`: the magic of a world draw point is stored in the EXE.

### Layout

| Offset       | Length   | Description                    |
|--------------|----------|--------------------------------|
| 0x00         | 40 bytes | Block table: 5 × `BlockRange`  |
| 0x28         | 4 bytes  | `records_base` (always `0x2C`) |
| 0x2C + N × 4 | 4 bytes  | `DrawPoint` record (128 total) |

The section is `0x2C` (44) bytes of header followed by exactly **128** four-byte records (index `N = 0..127`). The record count is fixed; records are stored in draw-ID order.

**BlockRange** (8 bytes) — one per world-map draw-point block:

| Offset | Length  | Type   | Field        |
|--------|---------|--------|--------------|
| 0      | 4 bytes | uint32 | `start_off`  |
| 4      | 4 bytes | uint32 | `end_off`    |

`start_off` / `end_off` are byte offsets (relative to the section start) delimiting that block's slice of the record array. In `wmsetus.obj` the five blocks are `[0x2C,0x200)`, `[0x200,0x204)`, `[0x204,0x208)`, `[0x208,0x210)`, `[0x210,0x228)` — i.e. record ranges `0..116`, `117`, `118`, `119..120`, `121..126`. The runtime picks the blocks to scan from the story phase (field variable 266, `& 0x1F`), through a small EXE table of 5 rows of 4 signed bytes at 0xC76770. They are scanned in order, the first matching record wins, and `0xFF` ends the row. Because records never move, the block table stays valid when records are edited in place.

| Phase | Blocks scanned |
|-------|----------------|
| 0     | 0, 1           |
| 1     | 0, 2           |
| 2     | 0, 2, 3        |
| 3     | 0, 2, 3, 4     |
| 4     | 0, 2, 3, 4     |

**DrawPoint** (4 bytes):

| Offset | Length  | Type   | Field    |
|--------|---------|--------|----------|
| 0      | 1 byte  | uint8  | `x`      |
| 1      | 1 byte  | uint8  | `y`      |
| 2      | 1 byte  | uint8  | `sub_id` |
| 3      | 1 byte  | uint8  | padding (always `0`) |

- `x`, `y` together form the 16-bit world-map **block id** (`x | y << 8`) that the draw point is anchored to. `x` is the block column, `y` the block row. (Per legacy notes, `x` spans `0x00..0xFF` with the high bit selecting the lower of two stacked rows within a segment; `y` is the segment/row index.)
- `sub_id` is the **number of the triangle** in the block the party has to stand on: several draw points can share the same `(x, y)` block, and `sub_id` tells them apart. On the islands (Closest to Heaven / Hell) many records share a block and differ only by `sub_id` — e.g. block `(113, 10)` carries three draw points with `sub_id` `15`, `27`, `33`.

### How a draw is resolved (runtime)

`WorldMap_DrawPointsParsing_wmset35` scans the block for the record whose `(x,y)` equals the current block id **and** whose `sub_id` equals the triangle under the party, and returns the **record index** `N` (0..127). `World_UpdateDrawPoint` then:

1. adds `128` → EXE `DrawPointData` index (`128..255`);
2. calls `GetDrawMagic` → reads the magic / refill / high-yield byte from the EXE `DrawPointData` table;
3. decodes it exactly like a field draw point (`magic = byte & 0x3F`, `refill = byte & 0x40`, `high_yield = byte & 0x80`).

### Mapping to the EXE draw table

Record index `N` (0..127) is world draw point `N`; its magic/refill/high-yield lives at EXE `DrawPointData[128 + N]`, i.e. **Draw ID `129 + N`** in the 1-based numbering used by [Draw point]({{site.baseurl}}/technical-reference/exedata/draw-point/). Record 86 (draw point 215) is on the sea and cannot be reached (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#flare)). Record 127 is the unused final entry (`x=y=sub_id=0`, Draw ID 256). The section is parsed by `Wmset_ParseSections` into the global `dword_2040124`.

---

## Section 35: Vehicle placements

Fixed spots where a story event puts Balamb Garden or the Ragnarok. Field variables 269 and 270 hold a one-time request: the row to apply the next time the world map starts, 0 for none. `World_ApplyVehiclePlacementRequests` moves the vehicle there and clears the variable. No header; records pack back-to-back at 12 bytes each, and row 0 is empty.

**VehiclePlacement** (12 bytes):

| Offset | Length  | Type   | Field     |
|--------|---------|--------|-----------|
| 0      | 4 bytes | int32  | `x`       |
| 4      | 4 bytes | int32  | `y`       |
| 8      | 2 bytes | int16  | `height`  |
| 10     | 1 byte  | uint8  | `vehicle` |
| 11     | 1 byte  | int8   | `angle`   |

Here `y` is the object's value, which is the opposite sign of the `y` stored in the save.

| Row | Vehicle       | Place                            | Requested by        |
|-----|---------------|----------------------------------|---------------------|
| 1   | Balamb Garden | Balamb island                    | `bgsido_7`          |
| 2   | Balamb Garden | North Galbadia coast             | nothing             |
| 3   | Balamb Garden | South Galbadia coast             | nothing             |
| 4   | Ragnarok      | Centra                           | `eaplane1`, `ebadele5` |
| 5   | Ragnarok      | Over the Horizon Bridge          | `fhparar1`          |
| 6   | Ragnarok      | Esthar City                      | `ecpview2`          |
| 7   | Balamb Garden | Sea at Fisherman's Horizon       | `bghoke_2`          |

---

## Section 36: Event scripts

Generic script section. Top-level event scripts that run while the world map is active. Only one acts in a frame: the game goes through them in order and stops at the first one that reaches its actions. Drives world-map state transitions (`SET_WORLD_MAP_STATE`, `0xFF26`), global event triggers (`SET_GLOBAL_EVENT_TRIGGERED`, `0xFF36`) and per-region UI.

---

## Section 37: World-map textures (TIM archive)

The main texture archive for terrain. Contains the world tileset, beach/coast tiles, sky/cloud strip, and special-effect textures. Around 36 entries in the original release (with some entries unused / replaced by `texl.obj`).

| Offset           | Length  | Description                              |
|------------------|---------|------------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to TIM (sentinel: `0x00000000`) |
| (after sentinel) | varies  | TIM textures (`10 00 00 00 ..`)          |

See the **TIM texture format** appendix below for the per-TIM layout.

**Atlas conventions** (from our renderer):

- The land tileset is rendered as a 4 × 5 atlas of 256 × 256 tiles (1024 × 1280 px). TIM index `i` is placed at column `i // 5`, row `i % 5`.
- Each land TIM has 16 CLUTs; rendered as a 4 × 4 grid of 64 × 64 sub-tiles where sub-tile `(col, row)` uses palette `row × 4 + col` (this mirrors Deling's `TextureFile::gridImage(4, 4)`).
- Sea, beach, road and similar composites are built like Deling's `Map::composeTextureImage`: each TIM is pasted at its VRAM pixel position relative to the union's top-left. Sea composite is 256 × 128 (world TIMs 16..23); road composite is 192 × 64 (full road archive).

**FF8 transparency rule** (important): a texel is transparent if and only if the entire 16-bit colour word is `0x0000`. The PSX STP bit (bit 15) is **not** alpha — palettes with STP set on every entry still render opaque. Stock `TIM.save_png` uses STP as alpha, which is wrong for FF8 content; our renderer applies the FF8 rule, mirroring `FF8Color::fromPsColor` in [Deling](https://github.com/myst6re/deling).

---

## Section 38: Road / train track / bridge textures (TIM archive)

Same layout as Section 37 (offset list ending in `0x00000000`, then TIM data). Holds road tiles, train track tiles, and the bridge segment near Fisherman's Horizon (13 entries in `wmsetus.obj`).

---

## Section 39: Ground texture without Esthar

A single TIM, archive-style (one offset followed by `0x00000000`, then the TIM blob). It replaces land texture 2 as long as Esthar is hidden.

| Offset    | Length  | Description                          |
|-----------|---------|--------------------------------------|
| 0         | 4 bytes | Relative offset to TIM               |
| 4         | 4 bytes | `0x00000000`                         |
| 8         | varies  | TIM texture                          |

---

## Section 40: Palette (CLUT) animations

Animated palettes. The TIM's indexed pixel data stays put; only the 256-colour CLUT is rewritten per frame. In `wmsetus.obj` this section animates world TIMs 16, 17, 18, 19 (six frames each, forward loop) — driving the rippling sea/coastal hues. The game has room for 4 palette animations, and for 8 texture animations of Section 16; one more writes over other data.

| Offset           | Length  | Description                              |
|------------------|---------|------------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to animation (sentinel: `0x00000000`) |
| (after sentinel) | varies  | Animation records                        |

**PaletteAnimation** (12-byte header + 4 × frame_count):

| Offset | Length  | Type   | Field         |
|--------|---------|--------|---------------|
| 0      | 1 byte  | uint8  | `phase`, where the animation starts |
| 1      | 1 byte  | uint8  | `ticks` per frame |
| 2      | 1 byte  | uint8  | `frame_count` |
| 3      | 1 byte  | uint8  | `ping_pong`, 1 = forward then backward |
| 4      | 2 bytes | uint16 | `value_a`, VRAM x of the palette in use |
| 6      | 2 bytes | uint16 | `value_b`, VRAM y of the palette in use |
| 8      | 2 bytes | uint16 | `vram_x`, free place where the frames are kept |
| 10     | 2 bytes | uint16 | `vram_y`, same |
| 12     | 4 × F   | uint32 | `frame_rel_offsets[F]` (relative to `record_offset + 12`) |

Each frame occupies `20 + 512` bytes at `record_offset + 12 + frame_rel_offset`:

| Offset | Length    | Field                                |
|--------|-----------|--------------------------------------|
| 0      | 20 bytes  | Frame header (purpose not fully decoded) |
| 20     | 512 bytes | Palette data (256 × `uint16` BGR555+STP) |

`(value_a, value_b)` is the destination palette position in VRAM and is the easiest way to match an animation to its target TIM (the rectangle that contains `(value_a, value_b)` in `pal_x..pal_x+pal_w, pal_y..pal_y+pal_h` is the target).

---

## Section 41: Vehicle and object textures (TIM archive)

Same layout as Section 37. Holds textures for world-map objects — Balamb Garden, Galbadia Garden ("Galbadia mobile"), Balamb halo ring, cactuar statue, Lunatic Pandora, etc. 33 entries in `wmsetus.obj`.

---

## Sections 42 – 47: AKAO music and sound

Six adjacent AKAO sections. Each begins with the magic `"AKAO"` and contains one music or sound stream to the end of the section.

| Section | Notes                                |
|---------|--------------------------------------|
| 42      | Music "Blue Fields"                  |
| 43      | Instruments of "Blue Fields"         |
| 44      | Music "SeeD"                         |
| 45      | Instruments of "SeeD"                |
| 46 – 47 | Sound samples, never read on PC      |

---

## Appendix A — Script format

Sections 7, 9, 11 and 36 share a "generic script" container.

### Container

| Offset           | Length  | Description                              |
|------------------|---------|------------------------------------------|
| 0 + N × 4        | 4 bytes | Relative offset to a script (sentinel: `0x00000000`) |
| (after sentinel) | varies  | Script bytecode for each entry           |

A script runs from its offset up to its own `RETURN` (`0xFF16`, code id `−234`) — not up to the next entry in the table. The interpreter walks instructions until it meets `RETURN`, then takes the next table offset, so nothing forces the scripts to be stored in table order. In `wmsetus.obj` section 36 two scripts (entries 45 and 53) sit *earlier* in the section than the entry listed before them, and reading "up to the next offset" gives them a negative length.

Section 9 is the exception: its spawn lists end on `END` (`0xFF05`), never on `RETURN`, because they are run as a plain action list rather than through the interpreter. There each script does run up to the next offset.

### Opcode

Each opcode is exactly 4 bytes:

| Offset | Length  | Type   | Field          |
|--------|---------|--------|----------------|
| 0      | 2 bytes | int16  | `code_id`      |
| 2      | 1 byte  | uint8  | `param1`       |
| 3      | 1 byte  | uint8  | `param2`       |

A 16-bit parameter is recovered as `param1 + param2 × 256`.

### Control flow

| ID   | Hex     | Name                | Notes |
|------|---------|---------------------|-------|
| −255 | `0xFF01` | `IF`                | Begin the script's own condition list (interpreter state v6 = 1). **It has no ELSE**: the moment one of its conditions fails, `Wm_Script_FindActions` abandons the whole script and moves to the next offset-table entry — unlike `IFBLOCK`, where a failure only hands over to the `NESTEDIF` / `NESTEDELSE` chain. |
| −252 | `0xFF04` | `EXEC`              | Close the `IF` list and begin the action block (v6 = 2, v4 = 3). Reaching it means every condition of the list passed, so the script is committed — it is not an "always run" marker: in all 154 scripts of `wmsetus.obj` it follows an `IF` list, never stands alone. |
| −251 | `0xFF05` | `ENDIF`             | End of IF/EXEC/ELSE; in exec mode this terminates the script (`Wm_Script_RunGlobalEvents` returns 0). |
| −246 | `0xFF0A` | `IFBLOCK`           | Explicitly begin an IF structure (v4 = 1). |
| −245 | `0xFF0B` | `ELSE`              | ELSE clause; from IF-true (v4 = 1) → exec-true (v4 = 2); from nested-true (v4 = 4) → nested exec (v4 = 3). |
| −244 | `0xFF0C` | `NESTEDIF`          | Nested IF inside an ELSE (valid from v4 = 2 or v4 = 5; sets v4 = 4). |
| −243 | `0xFF0D` | `NESTEDELSE`        | Nested ELSE inside an ELSE (valid from v4 = 2 or v4 = 5; sets v4 = 6). |
| −242 | `0xFF0E` | `GOTO`              | Unconditional jump to byte offset `param1 + param2 × 256` counted **from the start of the section** — the same origin the offset table uses, not the start of the current script. `Wm_Script_FindActions` computes the target as `section_base + arg`. A jump may therefore leave the script it is written in. |
| −234 | `0xFF16` | `RETURN`            | End the script entry-point. |
| −235 | `0xFF15` | `SET_RETURN_VALUE`  | Set output value without stopping; used in Section 11 to return a station. |
| −248 | `0xFF08` | `RETURN_WITH_VALUE` | Terminate the script and return code `1` with `param` as output. |
| −213 | `0xFF2B` | `RETURN_WITH_CODE_3`| Terminate the script and return code `3` with `param` as output. |

### Conditions (used inside IF / IFBLOCK / NESTEDIF)

All return `1` (pass) or `−1` (fail). On fail the interpreter skips to the matching ELSE / ENDIF.

| ID   | Hex     | Name                          | Notes |
|------|---------|-------------------------------|-------|
| −254 | `0xFF02` | `LTEQ_THAN`                   | `param ≤ word_2036BDE` (persistent scenario phase, save-game offset 0x100, `SavemapVariables.unk5[12:13]`). |
| −253 | `0xFF03` | `GREATER_THAN`                | `param > word_2036BDE`. |
| −250 | `0xFF06` | `CHECK_REGION_NUMBER`         | `param == wm_GetRegionNumber(WORLD_MAP_COORD_X, Y)` (or tile-grid region in tile mode). |
| −249 | `0xFF07` | `CHECK_TILE_POSITION`         | `param == tile_x + 128 × tile_y` (wrapping). |
| −247 | `0xFF09` | `CHECK_VEHICLE_TYPE`          | Current vehicle equals `param`. Known values: 33 = the yellow car with tail fins, **48 = the mobile Balamb Garden**, **49 = the chocobo**, **50 = the Ragnarok**, 128 = on foot, 129 = the walking party, 130 = people on foot, 131 = trains, 132/133 = cars. Fails if `dword_2040A2C` (override) is set. |

> **48 is the Garden, 50 the Ragnarok.** The scripts show it with `wm2field.tbl`: in `wmsetus.obj`, section 36 script 7 checks vehicle **48** and warps to entrance 64, whose `wm2field` record names field `bgsido_4` — inside Balamb Garden; script 11 checks vehicle **50** and warps to entrance 66 = `rgcock4`, the Ragnarok cockpit; script 10 boards on `FF18 50` and warps to `rgcock2`. So `Wm_ModelIdToVehicleCode` maps world model 1 to the **Ragnarok's** code and models 64/65 to **Balamb Garden's**. It follows that `g_World` 5/6 are the Ragnarok active/approaching and 8/9 are the Garden's, as documented for `CHECK_WORLD_MAP_STATE`.
| −241 | `0xFF0F` | `X_GREATER_THAN`              | `param > (WORLD_MAP_COORD_X & 0x1FFF)`; tile mode uses the square under the cursor of the full map. |
| −240 | `0xFF10` | `Y_GREATER_THAN`              | `param > (WORLD_MAP_COORD_Y & 0x1FFF)`; tile mode similar. |
| −239 | `0xFF11` | `X_LESS_THAN`                 | `param < (WORLD_MAP_COORD_X & 0x1FFF)`. |
| −238 | `0xFF12` | `Y_LESS_THAN`                 | `param < (WORLD_MAP_COORD_Y & 0x1FFF)`. |
| −233 | `0xFF17` | `CHECK_ENTITY_PROXIMITY`      | An object of model `param` is on the screen and less than 3000 units away. Object 0, the leader of the party, is never looked at. |
| −232 | `0xFF18` | `CHECK_VEHICLE_ENTERING`      | The party is going aboard vehicle `param`: the Ragnarok (50) is taking off. For Balamb Garden (48) it waits for state 9, which the game never sets, so it always fails. Every other `param` fails. |
| −231 | `0xFF19` | `CHECK_VEHICLE_BOARDED`       | Vehicle `param` is coming down to let the party off: the Ragnarok (50, state 5) or Balamb Garden (48, state 8). Every other `param` fails. |
| −230 | `0xFF1A` | `CHECK_CHARACTER_LOCATION`    | The object the party touches has model `param`. |
| −229 | `0xFF1B` | `CHECK_CHARACTER_LOCATION_EX` | As above but excludes the 7 party/vehicle entity slots. |
| −228 | `0xFF1C` | `CHECK_CHARACTER_LOCATION_2`  | The object the party touches has model `param`, and the party looks at it (45° at most). On one side the test passes up to half a turn away. |
| −227 | `0xFF1D` | `CHECK_CHARACTER_DISTANCE`    | Same, without the 7 slots of the party and vehicles. |
| −226 | `0xFF1E` | `FAIL`                        | Always fails — placeholder / force-ELSE. |
| −224 | `0xFF20` | `CHECK_BUTTON_INPUT`          | Button / stick edge detection. `param = 0xFFFF` checks any analogue dead-zone edge; otherwise `param` is a button bitmask. Fails if `dword_2040A38` (battle/cutscene lock) is set. |
| −223 | `0xFF21` | `CHECK_BATTLE_STATE`          | `param` equals 1 when the party already stood on the ground of a place (triangle flag `0x08`) in the frame before. With `0`, it passes when the party has just walked onto an entrance. |
| −222 | `0xFF22` | `CHECK_LOCATION_DRAW_REGISTER`| Which location-block is currently rendered (computed from `wm_playerGroundTriangle`). |
| −219 | `0xFF25` | `CHECK_WORLD_MAP_STATE`       | What the world map is doing equals `param`. See the table below. |
| −217 | `0xFF27` | `CHECK_BIT_FLAG`              | Save-game bit `param1` (0..63) equals `param2` (0 or 1). They are at 0x74 to 0x7B of the world map part of the [save](../../miscellaneous/game-save-format/). |
| −215 | `0xFF29` | `CHECK_DIALOG_STATE`          | Evaluates dialog slot `param`; keeps the chosen answer for `COMPARE_DIALOG_RESPONSE`. Passes if state ≥ 0. |
| −214 | `0xFF2A` | `COMPARE_DIALOG_RESPONSE`     | The answer kept by `CHECK_DIALOG_STATE` equals `param`. |
| −212 | `0xFF2C` | `CHECK_DIALOG_CONFIRMED`      | Whether the text of slot `param1` is open and fully written equals `param2`. |
| −211 | `0xFF2D` | `COMPARE_SCRIPT_VAR`          | Script byte `[param1] == param2` (`param1` ∈ {0, 1}). They are at 0x7C and 0x7D of the world map part of the save. |
| −209 | `0xFF2F` | `CHECK_RANDOM_NUMBER`         | Random uint16 < `param`, drawn again each frame it is tested. 0 = never, 65535 = always. 2800, used for the UFO and PuPu, is 4.3%. |
| −208 | `0xFF30` | `COMPARE_SCRIPT_VAR_GT`       | `param2 > script_byte[param1]`. |
| −207 | `0xFF31` | `COMPARE_SCRIPT_VAR_LT`       | `param2 < script_byte[param1]`. |
| −206 | `0xFF32` | `CHECK_LOCATION_FLAG`         | Inverted bit-3 check on location-block flags byte (offset +14). |
| −205 | `0xFF33` | `COMPARE_LOCATION_BYTE`       | Per-location byte at offset +13 equals `param1`. |
| −204 | `0xFF34` | `CHECK_COMBAT_SCENE_ID`       | `param == COMBAT_SCENE_ID`. |
| −203 | `0xFF35` | `CHECK_BATTLE_RESULT`         | Whether the last battle was won equals `param`. |
| −200 | `0xFF38` | `CHECK_MOVEMENT`              | `(world_lastMoveDistance != 0) == param` (1 = moving, 0 = standing still). |
| −199 | `0xFF39` | `CHECK_BATTLEVAR`             | `param` equals battle variable 83, set to 1 when the UFO is defeated. |

### World map states

Values of `CHECK_WORLD_MAP_STATE` and `SET_WORLD_MAP_STATE`:

| State | What happens                                   |
|-------|------------------------------------------------|
| 0     | Nothing special: the player moves              |
| 1     | Ride on a rail, by car or boat                 |
| 2     | Ride on a train of the story                   |
| 3, 4  | Ride on a train taken at a station             |
| 5     | The Ragnarok lands                             |
| 6     | The Ragnarok takes off                         |
| 7     | The party gets off a chocobo                   |
| 8     | Balamb Garden stops to let the party off       |
| 10    | A draw point is being used                     |
| 12    | Full-screen map                                |
| 13    | The Ragnarok flies to a place by itself        |
| 14    | A message is shown                             |

### Actions (used inside EXEC blocks)

| ID   | Hex     | Name                       | Notes |
|------|---------|----------------------------|-------|
| −237 | `0xFF13` | `ADD_ENTITY`               | Register entity. `param1` = **world model class**, `param2` = **index into the Section 10 position records** (`World_BuildObjectInstanceList` at 0x544860 reads `spawn_positions + 16 × param2`); `0xFF` means the object places itself. Model classes are their own numbering, *not* the vehicle codes `CHECK_VEHICLE_TYPE` uses — `Wm_ModelIdToVehicleCode` (0x546F90) converts between them. Known: 0 = Squall, **1 = the Ragnarok**, 2 = the chocobo, 3 = the chicobo that runs behind it (spawned or not from the Chocobo World flags of the save), **64/65 = the mobile Balamb Garden**, 70 = a train, 73–75 and 81–87 = cars, 76 = a propeller, 77/78 = the two ships, 79/80 = Galbadia Garden and its ring, 94 = the Jumbo Cactuar (spawned only while GF 13, Cactuar, is not owned). Classes 1 and 64/65 ignore `param2` and read their saved position instead. Note the cross-over with the `CHECK_VEHICLE_TYPE` codes: vehicle 50 (Ragnarok) is model 1, vehicle 48 (Garden) is model 64. Used only in Section 9. |
| −236 | `0xFF14` | `ADD_ENTITY_ALT`           | Same layout as `ADD_ENTITY`; handled the same way. |
| −225 | `0xFF1F` | `SHOW_TEXT_BOX`            | Open text dialog (no choices) in slot `param1`. `param2` = string ID in Section 13. |
| −221 | `0xFF23` | `SHOW_CHOICE_BOX`          | Open choice dialog. `param1` = slot, `param2` = string ID. Choice-option IDs are hard-coded per call site. |
| −220 | `0xFF24` | `CLOSE_TEXT_BOX`           | Close dialog slot `param` (sets state −1, calls `sub_4A0660`). |
| −218 | `0xFF26` | `SET_WORLD_MAP_STATE`      | What the world map does becomes `param1`. See the table above. |
| −216 | `0xFF28` | `SET_BIT_FLAG`             | Save-game bit `param1` set to `param2` (0 / 1). |
| −210 | `0xFF2E` | `SET_SCRIPT_VAR`           | `script_byte[param1] = param2` (`param1` ∈ {0, 1}). |
| −202 | `0xFF36` | `SET_GLOBAL_EVENT_TRIGGERED`| The button press is used up: no other script of this frame sees it (params ignored). |
| −201 | `0xFF37` | `ADD_ITEM`                 | `AddItemToInventory(param1, param2)` (item id, quantity). |

(Opcodes documented here are the ones implemented in `src/sections/opcodes.py`. Anything not listed is currently unrecognised in this build.)

---

## Appendix B — TIM texture format

Each texture entry in Sections 37, 38, 39 and 41 is a PSX TIM blob.

**Header** (8 bytes minimum):

| Offset | Length  | Field                                |
|--------|---------|--------------------------------------|
| 0      | 4 bytes | Magic `10 00 00 00`                  |
| 4      | 1 byte  | Flags (bits 0–1 = BPP, bit 3 = has palette) |
| 5      | 3 bytes | Padding                              |

**BPP values**: `0` = 4-bit indexed (16 colours), `1` = 8-bit indexed (256 colours), `2`/`3` = 16-bit direct. Indexed BPP requires a CLUT block; direct BPP must not.

**If indexed**, a CLUT block follows immediately:

| Offset | Length  | Type   | Field                |
|--------|---------|--------|----------------------|
| 0      | 4 bytes | uint32 | `pal_size` (includes the 12-byte header that follows) |
| 4      | 2 bytes | uint16 | `pal_x` (VRAM word column) |
| 6      | 2 bytes | uint16 | `pal_y` (VRAM row)   |
| 8      | 2 bytes | uint16 | `pal_w` (colours per CLUT) |
| 10     | 2 bytes | uint16 | `pal_h` (number of CLUTs) |
| 12     | `pal_size − 12` | uint16 | Palette entries (BGR555 + STP) |

Number of CLUTs in this TIM:

```
one_pal_size = 16 if BPP == 0 else 256
nb_pal = (pal_size − 12) / (one_pal_size × 2)
```

**Image block** (always present, follows the CLUT):

| Offset | Length  | Type   | Field                |
|--------|---------|--------|----------------------|
| 0      | 4 bytes | uint32 | `img_size` (includes the 12-byte header that follows) |
| 4      | 2 bytes | uint16 | `img_x` (VRAM word column) |
| 6      | 2 bytes | uint16 | `img_y` (VRAM row)   |
| 8      | 2 bytes | uint16 | `img_w` (in 16-bit words) |
| 10     | 2 bytes | uint16 | `img_h` (in pixels)  |
| 12     | `img_size − 12` | bytes | Pixel data |

**Pixel-width conversion** (logical width in pixels):

- BPP 0 (4 bpp): `pixels_w = img_w × 4`
- BPP 1 (8 bpp): `pixels_w = img_w × 2`
- BPP 2/3 (16 bpp): `pixels_w = img_w`

**Pixel encoding**:

- BPP 0: two 4-bit CLUT indices per byte (low nibble = first pixel, high nibble = second).
- BPP 1: one 8-bit CLUT index per byte.
- BPP 2/3: one 16-bit BGR555 + STP colour per pixel.

**Colour word** (16-bit, little-endian):

| Bits  | Field |
|-------|-------|
| 0–4   | R (5-bit) |
| 5–9   | G (5-bit) |
| 10–14 | B (5-bit) |
| 15    | STP (PSX semi-transparency) |

**FF8 alpha rule**: a texel is transparent iff the 16-bit colour word is exactly `0x0000`. The STP bit alone is not alpha — many FF8 palettes have STP set on every entry yet render opaque. See `wmx/atlas.py:_palette_rgba` and Deling's `FF8Color::fromPsColor` for the reference implementation.

**VRAM positioning**: `img_x` is in 16-bit-word columns, so the pixel column of the TIM's top-left corner is `img_x × 4` (4 bpp), `img_x × 2` (8 bpp), or `img_x × 1` (16 bpp). `img_y` is already in pixel rows. This is what our composite builders use to lay sea / road / beach tiles out exactly as the original artwork dictates.

---

## Appendix C — Related files

- `wmx.obj` — the world-map geometry stream (segment grid). Section 28 in `wmsetxx.obj` is a duplicate of one of its water segments. See addon source `src/wmx/` for parsing details (32 × 24 segments, 16 blocks per segment, polygons reference `wmsetxx.obj` textures via `(tex_page, clut_id)`).
- `texl.obj` — paged world textures. 20 slots of `0x12800` bytes each; each slot is a TIM identical in layout to the ones in Section 37.

## Function addresses

Reverse-engineering addresses for the runtime functions/globals referenced above (not to be confused with the in-file section offsets documented throughout this page).

| Function | Address | Description |
|---|---|---|
| `World_RollEncounter` | 0x541C80 | Encounter roll/selection |
| `WM_LAST_FORMATION_ID` | 0x20400A0 | Global variable/data, not a function |
| `WorldMap_DrawPointsParsing_wmset35` | 0x54F920 | Verified IDA function |
| `World_UpdateDrawPoint` | 0x54E9B0 | Verified IDA function |
| `GetDrawMagic` | 0x52D1E0 | Verified IDA function |
| `DrawPointData` | 0xB92328 | Global variable/data, not a function |
| `Wmset_ParseSections` | 0x542DA0 | Verified IDA function |
| Story phase to block lookup table | 0xC76770 | Global variable/data, not a function |
