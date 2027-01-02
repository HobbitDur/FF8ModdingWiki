---
layout: default
title: WorldMap terrain rendering and streaming
parent: WorldMap
permalink: /technical-reference/worldmap/terrain-streaming/
---

1. TOC
{:toc}

# WorldMap terrain rendering and streaming

How the engine streams `wmx.obj` around the player and turns it into triangles each frame. Complements the [wmx format]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmx-file-format/) and [texl]({{ site.baseurl }}/technical-reference/worldmap/worldmap-texl-file-format/) pages with the runtime view. Addresses for FF8_EN.exe, image base 0x400000.

## Map layout recap

The world is a 32×24 grid of **segments** (8192 units each); a segment holds 4×4 **squares** (2048 units). Segment id = col + 32×row, toroidally wrapped. In `wmx.obj` a segment is a fixed **0x9000-byte** record at offset `36864 × fileSegIdx` — no compression.

## Segment streaming (`Wmx_UpdateSegmentStreaming`)

* The **wanted set** is rebuilt every frame: all segments within ±12287 units (up to a 4×4 area) of the look-ahead streaming center — a point 6144 units ahead of the camera (`World_ComputeCameraLookAheadPoint`), not the player itself.
* Four linked lists of 12-byte nodes track state: *pending* → *loading* → *loaded*, plus a free list. One segment is read per frame (`Archive_IO_LoadFile`, 0x9000 bytes straight into a cache slot), and the game waits for the read to end.
* The cache has **16 slots**; a new segment takes the first free slot, or steals the slot of a loaded segment no longer in the wanted set.
* **Alternate world states** — story flags in `wm_worldStateFlags` (Fisherman's Horizon bridge, the Lunar Cry crater, the shield around it, …) remap `fileSegIdx` through internal tables (`Wmx_ApplyAlternateSegmentRemap`) before the read, which is how replacement segments stored later in wmx.obj appear transparently.
* The same pump streams **texl.obj detail pages**: each segment header names its detail page (byte 0, 0xFF = none); two pages stay resident (0x12800 bytes each, uploaded as 128×256 texture + CLUTs). Group g is pages 2g and 2g + 1; while Esthar is hidden, groups 2 and 3 become pages 16 to 19. Nothing draws these pages on PC.

## Runtime structures

**Segment header**: `+0` texl detail page id, `+4` int[16] block byte-offsets (one per square, index = x%4 + 4·(y%4), low 2 bits masked).

**Block (one square)**: `+0` u8 triangle count, `+1` u8 vertex count, `+2` u16 normal count, then 16-byte triangles, then 8-byte vertices (SVECTOR), then 8-byte normals.

**Triangle (16 bytes)**:

| Offset | Meaning |
|--------|---------|
| 0–2 | vertex indexes |
| 3–5 | normal indexes |
| 6–11 | three U,V pairs |
| 12 | texture info: default (land) = high nibble → texl page, low nibble → palette (CLUT row 224 + page, UVs halved); with flag bit 5 (road) = index into the road table, wmset section 6; with bit 6 only (sea) = palette row (CLUT row 192 + value) |
| 13 | terrain type (walkmesh material; also drives footstep/particle effects and script conditions) |
| 14 | flags: bits 0–1 shade level, bit 3 ground of a place (field entrances and station scripts only work there, tested by script condition FF32), bit 4 semi-transparent, bits 5-6 texture source (none = land, bit 6 = sea, both = road), bit 7 the Ragnarok can land |
| 15 | vehicle walkability mask (`World_IsTriangleWalkable`): bit 7 on foot, bit 6 car, bit 5 Balamb Garden (vehicle 48), bit 4 chocobo (vehicle 49). The Ragnarok (vehicle 50) ignores it |

## Per-frame rendering

`World_UpdateAndDrawTerrain_Fog` or `_NoFog` (selected once per frame by the `WORLDMAP_WITHOUT_FOG` registry bit) orchestrates:

1. **Ground probes** — 2 sets × 8 rows of 5 probes (44-byte records: world pos, segment-local pos, resolved triangle ptr, ground height, terrain type, state) are placed around the player/vehicles (`World_SetupGroundProbeRow`) and resolved against square blocks (`World_ResolveGroundProbes`, with an MRU triangle cache) using `World_PointInTriangleGetHeight` — an XZ point-in-triangle test with plane-interpolated height. This is the ground query every vehicle altitude/walkability check uses (`World_IsTriangleWalkable` tests the vehicle mask at tri+15).
2. **Visible square list** — frustum-culled (`World_CullVisibleSquareList`) around the camera.
3. **Near blocks** — full triangle emission per square (`World_DrawNearBlock_*`, with fog-overlay and Ragnarok-flight variants): vertices are camera-relativized and sunk by the horizon-curvature function (`World_PretransformBlockVertices`, curvature starts at `wm_curvatureStartDist`), projected (`World_ProjectTerrainVertices`), then emitted with per-triangle texture/CLUT selection and shade level. With the fog on, 19 small functions skip the triangles that `wmx.obj` holds twice: Esthar City (segment 375) and squares 3660, 3788 and 3916. They go by the square alone: as long as Esthar is hidden, they remove triangles of the ground that stands there instead, and black holes show in it from the Great Salt Lake (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#holes)). The renderers without fog do not skip anything.
4. **Blocks over 90 vertices** — they go to `World_DrawFarTerrainBlock`, which is not finished on PC: [the game freezes]({{site.baseurl}}/technical-reference/worldmap/worldmap-wmx-file-format/#limits). The distance plays no part, and no block of the original map has more than 90 vertices.
5. **Texture animation** — the sea and the beaches move in two ways: `World_UpdateTextureAnimations` copies the next picture of a texture (wmset section 16), `World_UpdatePaletteAnimations` the next palette (section 40).

## Function addresses

| Function | Address | Description |
|---|---|---|
| `Wmx_UpdateSegmentStreaming` | 0x5531F0 | Rebuilds the wanted segment set and drives loading |
| `Wmx_ApplyAlternateSegmentRemap` | 0x553980 | Remaps `fileSegIdx` for alternate world states |
| `Wmx_GetSquareBlockPtr` | 0x553E00 | Resolves a square's block pointer |
| `Wmx_FindSegmentNode` | 0x553960 | Looks up a segment's streaming node |
| `World_UpdateAndDrawTerrain_Fog` | 0x53BB90 | Per-frame terrain update/draw, fogged variant |
| `World_UpdateAndDrawTerrain_NoFog` | 0x53C750 | Per-frame terrain update/draw, fogless variant |
| `World_DrawNearBlock_Fog` / `_NoFog` | 0x552380 / 0x5543A0 | Near-square triangle emission |
| `World_DrawNearBlock_RagnarokFlight_Fog` / `_NoFog` | 0x5519B0 / 0x553FD0 | Near-square emission, Ragnarok-flight variant |
| `World_DrawFarTerrainBlock` | 0x5513A0 | Blocks over 90 vertices; endless loop on PC |
| `World_ResolveGroundProbes` | 0x53E2A0 | Resolves ground probes against square blocks |
| `World_PointInTriangleGetHeight` | 0x402620 | XZ point-in-triangle height test |
| `World_IsTriangleWalkable` | 0x53E6B0 | Tests the vehicle walkability mask of a triangle |
| `World_PretransformBlockVertices` | 0x4022D0 | Camera-relativizes and curvature-sinks vertices |
| `World_ProjectTerrainVertices` | 0x4023D0 | Projects terrain vertices to screen space |
| `World_SetupGroundProbeRow` | 0x53D8A0 | Places a row of ground probes |
| `World_CullVisibleSquareList` | 0x53D3C0 | Frustum-culls the visible square list |
| `wmx_segmentCache` (16 slots) | 0xC75D04 | Segment cache slots (global) |
| `wm_worldStateFlags` | 0x2036BB6 | Story/alternate-world-state flags (global) |

Addresses are for FF8_EN.exe (2000 PC release) as mapped in IDA (image base 0x400000).
