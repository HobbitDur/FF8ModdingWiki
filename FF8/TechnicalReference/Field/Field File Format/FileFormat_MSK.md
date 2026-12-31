---
layout: default
parent: Field File Format
title: Mask files
permalink: /technical-reference/field/field-file-format/mask-files/
author: myst6re, HobbitDur
---

By myst6re.

A `.msk` file holds triangles placed in the field. They are invisible: while a movie plays, they hide the characters that walk behind something drawn in the movie.
Only 20 fields have one. The game uses it when [byte 14 of the .inf](../field-gateways/) is 1, and [SETDCAMERA](../../field-opcodes/134-setdcamera/) switches it on and off.

## File layout

| Offset | Size            | Data                |
|--------|-----------------|---------------------|
| 0      | 4               | Number of triangles |
| 4      | 24 per triangle | Triangles           |

## Triangle

Three points of 8 bytes. The coordinates are the ones of the [walkmesh](../field-walkmesh/).

| Offset | Size | Data                                                           |
|--------|------|----------------------------------------------------------------|
| 0      | 2    | X of point 1                                                   |
| 2      | 2    | Y of point 1                                                   |
| 4      | 2    | Z of point 1                                                   |
| 6      | 2    | Not read: a copy of the Z of point 1                           |
| 8      | 8    | Point 2, same layout (its last value is also the Z of point 1) |
| 16     | 8    | Point 3, same layout (its last value is also the Z of point 1) |

## Function addresses

| Function                   | Address  | Description                                            |
|----------------------------|----------|--------------------------------------------------------|
| `Field_Mask_DrawTriangles` | 0x475300 | Projects the triangles and marks their place on screen |

Addresses are for FF8_EN.exe (2013 Steam release), image base 0x400000.
