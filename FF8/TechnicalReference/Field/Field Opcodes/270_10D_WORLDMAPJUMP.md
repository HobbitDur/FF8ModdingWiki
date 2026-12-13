---
layout: default
parent: Field Opcodes
title: 10D_WORLDMAPJUMP
nav_order: 270
permalink: /technical-reference/field/field-opcodes/10d-worldmapjump/
---

# WORLDMAPJUMP: go to the world map

Leaves the field and goes to the world map.

| | |
|---|---|
| **Opcode** | `0x10D` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Never continues: the script stays here until the field unloads |
| **Used by the game** | 144 times in 59 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Location or rail** | Place of arrival. On a ride, the track in [rail.obj]({{ site.baseurl }}/technical-reference/worldmap/worldmap-rail-train-movement/): the value modulo 14 is the track, and 14 or more runs it backwards | `0` to `67` |
| Stack 2 | **Vehicle** | Vehicle of the party on the world map: 16 to 22 train, 32 to 40 car, 64 to 66 boat | `0` to `66`, mostly `0`, `2`, `49` |
| Stack 3 (top) | **Arrival** | On a ride, the `wm2field.tbl` entrance the party enters at the end. -1 for none | `-1` to `61`, mostly `-1`, `36`, `55` |

## Description

The places of arrival are a fixed list: it is not possible to give coordinates.

## Example

From `edview1b`:

```
PSHN_L 28     # Location or rail
PSHN_L 2      # Vehicle
PSHN_L 1      # Arrival (made negative below)
CAL NEG
WORLDMAPJUMP
```

## Notes

-   If exits are disabled ([MAPJUMPOFF](../05e-mapjumpoff/)), nothing happens and the script is stuck here.

## See also

[MAPJUMP3](../02a-mapjump3/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_WORLDMAPJUMP` | 0x521820 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 7 asks for the world map |
