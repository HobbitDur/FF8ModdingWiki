---
layout: default
parent: Field Opcodes
title: 027_LADDERUP2
nav_order: 40
permalink: /technical-reference/field/field-opcodes/027-ladderup2/
---

# LADDERUP2: climb a ladder up, with getting on and off

Moves the entity up a ladder in three parts: getting on, climbing, getting off.

| | |
|---|---|
| **Opcode** | `0x027` |
| **Category** | Movement |
| **Inline argument** | Triangle |
| **Stack** | pops 9 |
| **Script flow** | Waits until the entity is off the ladder |
| **Used by the game** | 103 times in 34 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle where the entity gets off | `0` to `216` |
| Stack 1 (first pushed) | **X1** | Where the entity steps onto the ladder | `-2134` to `10348` |
| Stack 2 | **Y1** |  | `-29182` to `21038` |
| Stack 3 | **Z1** |  | `-6556` to `16248` |
| Stack 4 | **X2** | Other end of the ladder | `-2134` to `7300` |
| Stack 5 | **Y2** |  | `-29182` to `21182` |
| Stack 6 | **Z2** |  | `-6369` to `16332` |
| Stack 7 | **X3** | Where the entity steps off | `-2410` to `7300` |
| Stack 8 | **Y3** |  | `-29200` to `21182` |
| Stack 9 (top) | **Z3** |  | `-5884` to `16779` |

## Description

The animations are the three set by [LADDERANIME](../037-ladderanime/): the first at the bottom of the ladder, the second while climbing and the third at the top. The climbing speed is set by [LADDERSPEED](../174-ladderspeed/). The player controls the climb with the D-pad and can go back to where they started.

## Example

From `crtower2`:

```
PSHN_L 1429   # X1
PSHN_L 420    # Y1 (made negative below)
CAL NEG
PSHN_L 14240  # Z1
PSHN_L 1456   # X2
PSHN_L 414    # Y2 (made negative below)
CAL NEG
PSHN_L 14963  # Z2
PSHN_L 1536   # X3
PSHN_L 139    # Y3 (made negative below)
CAL NEG
PSHN_L 15039  # Z3
LADDERUP2 55  # Triangle
```

## See also

[LADDERANIME](../037-ladderanime/), [LADDERUP](../025-ladderup/), [LADDERDOWN](../026-ladderdown/), [LADDERSPEED](../174-ladderspeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERUP2` | 0x525B60 | Opcode handler |
| `Field_Chara_LadderThreePartStep` | 0x47C290 | Runs the three parts of the climb (motion state 4) |
| `FIELD_LADDER_CLIMB_SPEED` | 0x1CE490E | Climbing speed |
