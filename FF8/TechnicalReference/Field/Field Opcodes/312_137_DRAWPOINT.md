---
layout: default
parent: Field Opcodes
title: 137_DRAWPOINT
nav_order: 312
permalink: /technical-reference/field/field-opcodes/137-drawpoint/
---

# DRAWPOINT: draw point

Runs a whole draw point: messages, choice of the character, and magic received.

| | |
|---|---|
| **Opcode** | `0x137` |
| **Category** | Draw points and magic |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until the player has finished |
| **Used by the game** | 130 times in 129 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Draw point** | Draw point ID, from 1. It gives the spell, see the [list of draw points]({{ site.baseurl }}/technical-reference/exedata/draw-point/) | `1` to `117` |

## Description

The number of spells received is random:

| Draw point | Full | Half refilled |
|---|---|---|
| Normal | 3 to 8 | 2 to 4 |
| Rich | 6 to 15 | 3 to 8 |

The draw point is empty afterwards. If it can refill, each empty or half empty draw point has one chance in two to gain a level every 10,240 steps. [SETDRAWPOINTID](../175-setdrawpointid/) must be given the same ID, or the swirl on the screen shows the state of another draw point.

## Example

From `edview1`:

```
PSHN_L 59  # Draw point
DRAWPOINT
```

## Notes

-   In Ultimecia's Castle, nothing can be drawn while drawing is sealed ([LASTIN](../157-lastin/)).

## See also

[SETDRAWPOINT](../155-setdrawpoint/), [SETDRAWPOINTID](../175-setdrawpointid/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DRAWPOINT` | 0x522770 | Opcode handler |
| `DRAW_MAGIC` | 0xB92328 | Spell of each draw point |
| `GetDrawMagic` | 0x52D1E0 | Reads the spell |
| `FieldDrawPoint_GetState` | 0x52D150 | Reads the state of a draw point |
| `FieldDrawPoint_SetState` | 0x52D190 | Writes the state of a draw point |
