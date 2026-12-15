---
layout: default
parent: WorldMap
title: WorldMap wmx file Format
permalink: /technical-reference/worldmap/worldmap-wmx-file-format/
---

By MaKiPL, Updated 27.5.2016 by Halfer. All thanks goes to Halfer, for rich research progress on world map file. This wiki page is also based on Blue's wmx2obj source code.

## General

Wmx.obj is world map geometry model only. Contains 835 segments, does not contain textures nor additional info like general header or pointers. Collision is calculated directly from faces. Towns and places on map are part of world map and are created the same way as mountains, ground etc. File size is 0x9000\*835. Every 0x9000 a next segments starts.

Segment = contains 16 blocks

Block = contains geometry

One segment is 0x9000 or 36864 bytes long. There are 16 blocks in a segment. In theory, a segment can hold 16 blocks which each hold 0x900 bytes of data.

1-768 segments are final world map. 769-835 are story based segments like Balamb garden stationary, no Esthar, No cities in DISC4.

The game picks them from the world state flags: each flag covers a rectangle of map cells, listed as a pair of first and last cell (cell = row × 32 + column) in a table at 0xC763D0 in FF8_EN.exe, and a second table at 0xC763F0 gives each cell's replacement segment.

| Flag | Cells   | Replacement segments | With the flag on                                                                 |
|------|---------|----------------------|----------------------------------------------------------------------------------|
| 0x01 | 373-572 | 768-823              | Esthar hidden: 48 of the 56 segments differ and the city's detail is gone        |
| 0x02 | 149-150 | 824-825              | Nothing: Trabia Garden's cells, the segments are byte-identical                  |
| 0x04 | 267     | 826                  | Galbadia Garden stands. Without it, its grounds are empty                        |
| 0x08 | 274-275 | 827-828              | Balamb Garden stands. Without it, a crater                                       |
| 0x10 | 327     | 829                  | Missile Base stands. Without it, rubble                                          |
| 0x20 | 214-247 | 830-833              | Nothing: the segments are byte-identical                                         |
| 0x40 | 361     | 834                  | D-District Prison at full height. Without it, only its tower tops show           |

Field variable 266, the story phase, gives the flags, and field variable 264 bit 8 adds 0x40. The masks also set 0x80 and 0x100, which select no cell.

| Phase | Mask  | Set by                                | What changes                           |
|-------|-------|---------------------------------------|----------------------------------------|
| 0     | 0x11D | Start of the game                     | Everything stands, Esthar hidden       |
| 1     | 0x10D | `gmpark2`, story 482                  | Missile Base destroyed                 |
| 2     | 0x101 | `bgsido_8`, story 570                 | Both Gardens leave their sites         |
| 3     | 0x100 | `ewbrdg1`, story 1750                 | Esthar appears                         |
| 4     | 0x180 | `ssspace2`, `eaplane1`                | No cell changes                        |

Places were matched through the field entrances in wmset section 7: cell 267 leads to `ggview1`, 274-275 to `bggate_1`, 327 to `gmout1`, 361 to `gppark1`, and 149-150 to `tgview1`.


## Segment

Segment starts with a header (consist offsets for every block). After segment's header blocks data appears.

  

| Offset | Length   | Description |
|--------|----------|-------------|
| 0      | 68 bytes | Header data |
| 68     | varies   | Block data  |

  

### Header data

| Offset | Length            | Description                                       |
|--------|-------------------|---------------------------------------------------|
| 0      | 4 bytes           | group ID                                          |
| 4      | 64 (16 \* uint32) | Offsets to blocks position. 4 bytes every offset! |

Group ID can be one of theses values:

`0: Trabia`  
`1: Balamb + Fisherman's Horizon`  
`2: Esthar West`  
`3: Esthar South East + Laboratory`  
`4: Mordor + Esthar North`  
`5: Centra`  
`6: Galbadia borders (Deling City, Timber, Dollet, Winhill...)`  
`7: Galbadia middle (GGU, Prison, highlands...)`  
`255: Seas`

## Block

### Block data

General structure of a block

| Offset                                 | Length                                       | Description |
|----------------------------------------|----------------------------------------------|-------------|
| 0                                      | 4 Bytes                                      | Header      |
| 4                                      | Polygon count \* polygon length (see header) | Polygons    |
| Header + Polygons                      | Vertice count \* vertice length (see header) | Vertices    |
| Header + Polygons + Vertices           | Normal count \* normal length (see header)   | Normals     |
| Header + Polygons + Vertices + Normals | 4 Bytes                                      | Padding     |

**Header** (4 Bytes):

| Offset | Length | Description    |
|--------|--------|----------------|
| 0      | Byte   | Polygon count  |
| 1      | Byte   | Vertices count |
| 2      | Byte   | Normals count  |
| 3      | Byte   | (Padding)      |

**Polygon** (16 bytes):

| Offset | Length      | Description               |
|--------|-------------|---------------------------|
| 0      | Byte        | F1 (Triangle 1)           |
| 1      | Byte        | F2 (Triangle 1)           |
| 2      | Byte        | F3 (Triangle 1)           |
| 3      | Byte        | N1 (Normal Indice for F1) |
| 4      | Byte        | N2 (Normal Indice for F2) |
| 5      | Byte        | N3 (Normal Indice for F3) |
| 6      | Byte        | U1                        |
| 7      | Byte        | V1                        |
| 8      | Byte        | U2                        |
| 9      | Byte        | V2                        |
| 10     | Byte        | U3                        |
| 11     | Byte        | V3                        |
| 12     | Byte        | Texture (see below)       |
| 13     | Byte        | Ground type               |
| 14     | Byte        | Display flags (see below) |
| 15     | Byte        | Vehicle mask (see below)  |

Byte 14, display flags:

| Bits | Description                                                                     |
|------|---------------------------------------------------------------------------------|
| 0x03 | Shade, the grey the light is multiplied by: 0 = 128, 1 = 100, 2 = 90, 3 = 80    |
| 0x08 | Read by the script condition `0xFF32` ([wmsetxx]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmsetxx-file-format/)) |
| 0x10 | Semi-transparent                                                                |
| 0x60 | Texture source: 0x00 = land, 0x40 = sea, 0x60 = road, railway or bridge         |
| 0x80 | The Ragnarok can land here                                                      |

The engine tests 0x20 first, then 0x40. In the original file 0x20 is never set without 0x40, and 0x04 is never set.

Byte 12, texture. Its meaning depends on the texture source:

| Source | Byte 12                                                                                                        | UVs                                                                     |
|--------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| Land   | High nibble: page of [texl.obj]({{ site.baseurl }}/technical-reference/worldmap/worldmap-texl-file-format/), counted from 0. Low nibble: palette of that page                | In the 256x256 page. Halved for the low resolution pages of wmset section 37 |
| Sea    | Palette row, 0 to 7: the palette is at x = 768, y = 192 + row in VRAM (TIMs 16 to 23 of wmset section 37)       | In the 256x128 image made of these 8 TIMs                               |
| Road   | Entry of wmset section 6, which gives the palette and page. Entry N is TIM N of wmset section 38 (0 to 12)      | In the 192x64 image made of the TIMs of section 38                      |

Section numbers count from 0, like in the [wmsetxx]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmsetxx-file-format/) page.

Byte 15, vehicle mask. The high bits tell who can cross the face (`World_IsTriangleWalkable`), the low bits which vehicle can be left on it (`World_FindDismountPosition`):

| Cross | Leave | Vehicle                           |
|-------|-------|-----------------------------------|
| 0x80  |       | On foot                           |
| 0x40  | 0x04  | Cars (32 to 40, 132)              |
| 0x20  | 0x02  | Mobile Balamb Garden (48)         |
| 0x10  | 0x01  | Chocobo (49)                      |

To get off, the face under the vehicle and the faces where the party steps down all need the "Leave" bit, and the latter need 0x80 too. The Ragnarok (50), trains and boats ignore the high bits. Bit 0x08 is never set in the original file.

In the original file, the open sea (ground type 34) has no bit but 0x20, Balamb Garden. Nearly all of the shallow water along the coasts (33, name inferred from its textures and place) has the chocobo bit and none has the foot bit. All the forests (0 to 5) have both.

**Vertex and Normal** (8 bytes):

| Offset | Length | Description |
|--------|--------|-------------|
| 0      | short  | X           |
| 2      | short  | -Z          |
| 4      | short  | Y           |
| 6      | short  | (Padding)   |

Normals are stored with 4096 = 1.0. They are used to light the face.

The order of F1, F2, F3 decides which side of the face exists. Seen from above, the ground is wound clockwise. A face seen from its back is not drawn, and `World_PointInTriangleGetHeight` does not find the ground on a face wound the other way.

### Limits

| Limit                | Maximum                     | Original maximum |
|----------------------|-----------------------------|------------------|
| Polygons per block   | 255 (one byte)              | 173              |
| Vertices per block   | 255 (one byte), see below   | 90               |
| Normals per block    | 255 (one byte)              | 106              |
| Bytes per segment    | 36864                       | 36076            |

The engine transforms the vertices of a block in one go, in a buffer of 90 entries. A block with more than 90 vertices is drawn by another routine, `World_DrawFarTerrainBlock`, which transforms the vertices again for every polygon and does not draw the fog. No block of the original file is over 90, so the original game never uses this routine.

## Block explained

Final Fantasy 8's world map is pretty much sea all around. One sea block or as I like to call it water block is made of 32 polygons, which are always triangles. The data is pretty straight forward to read with the above information. One thing to note is, that there is only 1 normal which points upwards in water block.

In FF8's world data, a segment location is predefined in currently unknown place (in engine or wmset.obj) and there are horizontally 32 and vertically 24 segments to form the world map. Each block in segments follows to same logic with 4x4 grid instead of 32x24. The first block starts from the upper left corner of the segment.

Each block have their own local bounding box, which the vertice values follow. A blocks origin is always predefined to start from upper left corner of its bounding box. This bounding box is always a size of 2048x2048 units (up and down limit is not known). This means that 2048 units or 0x800 is the local max for vertices coordinate before it overlaps with next blocks bounding box. There are no limitation to overlapping, you can extend a blocks geometry out of its bounding box and even out of the local segment. However, the collision is always calculated from the block which bounding box you are in, so extending a blocks geometry out of its bounding box doesn't make it collidable in overlapping block.
