---
layout: default
parent: Field File Format
title: Field Scripts
permalink: /technical-reference/field/field-file-format/field-scripts/
---

By myst6re.

## Fields Scripts

| Offset           | Size                               | Data                                                                 |
|------------------|------------------------------------|----------------------------------------------------------------------|
| 0                | 1 byte                             | Count of door entity                                                 |
| 1                | 1 byte                             | Count of walkmesh line entity                                        |
| 2                | 1 byte                             | Count of background entity                                           |
| 3                | 1 byte                             | Count of other entity                                                |
| 4                | 2 bytes                            | Offset section 1                                                     |
| 6                | 2 bytes                            | Offset script data                                                   |
| 8                | offsetSection1 - 8 = nbEntity \* 2 | [Entry point of each entity](#entry-point-of-each-entity) |
| offsetSection1   | offsetScriptData - offsetSection1  | [Entry point of each script](#entry-point-of-each-script) |
| offsetScriptData | varies                             | [Script Data](#script-data)                               |

### Entry point of each entity

Each entry is 2 bytes with:

      scriptCount = entryPointEntity & 0x7F;
      label = entryPointEntity >> 7;

The entry points are sorted in order of execution (I guess), not in the order in which entities appear in the file.

When sorting entities, it will be always in that order:

1.  Lines
2.  Doors
3.  Backgrounds
4.  Other

To know what type of an entity, so we were just use their count.

### Entry point of each script

Each entry is 2 bytes with:

      position = (entryPointScript & 0x7FFF)*4;
      flag = entryPointScript >> 15;

The position is relative to *offsetScriptData*. The meaning of the flag is unknown, it appear always and only with door, location and background entities. Last entry point is relative EOF

### Script Data

Each opcode is 4 bytes.

[Opcode List](../../field-opcodes/)

## Older formats

The field archive has 16 script files that the PC game never loads: their fields are not in `maplist`. They come from builds made before the release, and their headers and opcode numbers differ from the final format. Instructions, the stack and the variables work as in the final format.

| Format | Files | Byte 0 | Byte 1 |
|---|---|---|---|
| Demo | `bccent12`, `bccent15`, `bg2f_1a`, `bgroom_2`, `doani2_1`, `doani2_2`, `glclock2`, `glsta3`, `glsta4`, `glstage2`, `glwitch2`, `glyagu2`, `test10`, `test11`, `test12` | `55` instead of the door count: no doors | Count of walkmesh line entities |
| Early demo | `logo` | `83` (`S`): no doors | `53` (`5`): no lines |

Bytes 2 and 3 count the background and other entities, as in the final format.

### Opcode numbers

Each format lacks opcodes that the final game has, so the opcodes after them have smaller numbers. To read a script, add 1 to the opcode for each missing opcode at or below it, in the order of the list.

| Format | Missing opcodes | Result |
|---|---|---|
| Demo | [LADDERANIME](../../field-opcodes/037-ladderanime/) `0x037`, [DISCJUMP](../../field-opcodes/038-discjump/) `0x038` | Same numbers up to `0x035` [RANIMELOOP](../../field-opcodes/035-ranimeloop/), then 2 lower |
| Early demo | [EFFECTPLAY2](../../field-opcodes/021-effectplay2/) `0x021`, [JUMP3](../../field-opcodes/024-jump3/) `0x024`, [LADDERUP2](../../field-opcodes/027-ladderup2/) `0x027`, [LADDERDOWN2](../../field-opcodes/028-ladderdown2/) `0x028`, LADDERANIME `0x037`, DISCJUMP `0x038` | 4 lower from `0x025` (MAPJUMP `0x029`), 6 lower after RANIMELOOP |

How these were found: the demo scripts use [CANIMEKEEP](../../field-opcodes/030-canimekeep/) with its two values and [RANIME](../../field-opcodes/031-ranime/) without any at their final numbers, and line entities start with [SETLINE](../../field-opcodes/039-setline/) as `0x037`. So two opcodes are missing between `0x035` and `0x039`. No demo script uses `0x036`, so which two is a guess: the ladder animation and the disc change, which a one-disc demo does not need. In `logo`, `0x025` is MAPJUMP, `0x027` SETMODEL and `0x05B` HIDE, so four opcodes are missing before MAPJUMP. `logo` uses none of them, so which four is a guess too: the longer versions of opcodes that exist.

One opcode takes fewer arguments: in demo files, [MOVIEREADY](../../field-opcodes/0a3-movieready/) only takes the movie number.

### Entry point of each entity (older layout)

`bccent12`, `bccent15`, `glsta3`, `glsta4`, `logo`, `test10`, `test11` and `test12` use another layout for this table:

      scriptCount = entryPointEntity >> 8;
      label = entryPointEntity & 0xFF;

With the final layout, these files point past their last script, which is how tools tell the two layouts apart. The other demo files use the final layout.
