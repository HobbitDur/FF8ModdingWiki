---
layout: default
parent: Field Opcodes
title: 028_LADDERDOWN2
nav_order: 41
permalink: /technical-reference/field/field-opcodes/028-ladderdown2/
---

# LADDERDOWN2: climb a ladder down, with getting on and off

Moves the entity down a ladder in three parts: getting on, climbing, getting off.

| | |
|---|---|
| **Opcode** | `0x028` |
| **Category** | Movement |
| **Inline argument** | Triangle |
| **Stack** | pops 9 |
| **Script flow** | Waits until the entity is off the ladder |
| **Used by the game** | 119 times in 32 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle where the entity gets off | `0` to `209` |
| Stack 1 (first pushed) | **X1** | Where the entity steps onto the ladder | `-2134` to `3928` |
| Stack 2 | **Y1** |  | `-29182` to `4113` |
| Stack 3 | **Z1** |  | `-6369` to `16332` |
| Stack 4 | **X2** | Other end of the ladder | `-2134` to `3928` |
| Stack 5 | **Y2** |  | `-29182` to `4113` |
| Stack 6 | **Z2** |  | `-6556` to `16248` |
| Stack 7 | **X3** | Where the entity steps off | `-2134` to `3928` |
| Stack 8 | **Y3** |  | `-29182` to `4113` |
| Stack 9 (top) | **Z3** |  | `-6556` to `16248` |

## Description

The animations are the three set by [LADDERANIME](../037-ladderanime/): the first at the bottom of the ladder, the second while climbing and the third at the top. The climbing speed is set by [LADDERSPEED](../174-ladderspeed/). The player controls the climb with the D-pad and can go back to where they started.

## Example

From `ebroad7`:

```
PSHN_L 228      # X1 (made negative below)
CAL NEG
PSHN_L 806      # Y1 (made negative below)
CAL NEG
PSHN_L 1617     # Z1
PSHN_L 10       # X2 (made negative below)
CAL NEG
PSHN_L 253      # Y2 (made negative below)
CAL NEG
PSHN_L 246      # Z2
PSHN_L 22       # X3 (made negative below)
CAL NEG
PSHN_L 345      # Y3 (made negative below)
CAL NEG
PSHN_L 70       # Z3
LADDERDOWN2 44  # Triangle
```

## See also

[LADDERANIME](../037-ladderanime/), [LADDERUP](../025-ladderup/), [LADDERDOWN](../026-ladderdown/), [LADDERSPEED](../174-ladderspeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERDOWN2` | 0x525CA0 | Opcode handler |
| `Field_Chara_LadderThreePartStep` | 0x47C290 | Runs the three parts of the climb (motion state 4) |
| `FIELD_LADDER_CLIMB_SPEED` | 0x1CE490E | Climbing speed |
