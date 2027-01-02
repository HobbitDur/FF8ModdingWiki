---
layout: default
parent: WorldMap
title: WorldMap Rail (train movement)
permalink: /technical-reference/worldmap/worldmap-rail-train-movement/
---

By MaKiPL

## Info

Rail.obj is a file containing key locations of train movement. It stores location on world map, and the train automatically rotates, gives power and calculates needed info (like cargo rotation and etc.) This file **cannot be LZS compressed**. Doing so makes the game not recognize the file.

### Which rail a ride uses

File `rail.obj` holds 14 rails of 2048 bytes each. The first argument of the field opcode [WORLDMAPJUMP](../../field/field-opcodes/10d-worldmapjump/) picks one: the value modulo 14 is the rail, and 14 or more runs it backward. Rail 9, for example, leaves Balamb and stops at sea, where the first Timber train ride cuts to the SeeD cabin; rail 10 carries on to Timber; rail 6 backward is the whole line.

### File scheme

The file is built the similiar way as [World map WMX.obj]({{site.baseurl}}/technical-reference/worldmap/worldmap-wmx-file-format/).

  
  

| Offset             | Length            | Description                                                                 |
|--------------------|-------------------|-----------------------------------------------------------------------------|
| 0                  | Byte              | Count of points                                                             |
| 1                  | Byte              | Count of stops, 4 at most                                                   |
| 2                  | 2 bytes           | Padding                                                                     |
| 4                  | 4 × Byte          | Stops when the rail is run backward: the numbers of the points to stop at   |
| 8                  | 4 × Byte          | Stops when the rail is run forward                                          |
| 12                 | count \* 16 bytes | Points                                                                      |
| 12 + (count\*16)   | varies            | Padding / 00                                                                |

A train stops for 30 frames at each of them (in a tunnel, or at a station).

### Point

| Offset | Length         | Description                           |
|--------|----------------|---------------------------------------|
| 0      | 4 bytes signed | X                                     |
| 4      | 4 bytes signed | Altitude, up is negative              |
| 8      | 4 bytes signed | Y, with the opposite sign             |
| 12     | 4 bytes        | Never read                            |

The values are little-endian positions on the world map.

00 00 FE FF is far west. FF FF 01 00 is far east.
