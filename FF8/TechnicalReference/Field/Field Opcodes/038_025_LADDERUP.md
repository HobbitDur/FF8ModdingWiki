---
layout: default
parent: Field Opcodes
title: 025_LADDERUP
nav_order: 38
permalink: /technical-reference/field/field-opcodes/025-ladderup/
---

# LADDERUP: climb a ladder up

Moves the entity up a ladder in a straight line, with an animation.

| | |
|---|---|
| **Opcode** | `0x025` |
| **Category** | Movement |
| **Inline argument** | Triangle |
| **Stack** | pops 4 |
| **Script flow** | Waits until the climb ends |
| **Used by the game** | 38 times in 4 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle at the end of the ladder | `5` to `143` |
| Stack 1 (first pushed) | **X** | World X coordinate | `-5930` to `324` |
| Stack 2 | **Y** | World Y coordinate | `-31250` to `737` |
| Stack 3 | **Z** | World Z coordinate (height) | `0` to `2021` |
| Stack 4 (top) | **Animation** | Animation played while climbing | `0`, `3`, `4`, `5`, `6`, `7` |

## Description

If the entity is the player, the climb is controlled with the D-pad: up moves on, and down goes back. Going all the way back ends the opcode too, at the starting point. During a scene ([UCOFF](../04e-ucoff/)) the climb is automatic. The speed is set by [LADDERSPEED](../174-ladderspeed/).

## Example

From `glpreo1`:

```
PSHN_L 5930   # X (made negative below)
CAL NEG
PSHN_L 30494  # Y (made negative below)
CAL NEG
PSHN_L 176    # Z
PSHN_L 4      # Animation
LADDERUP 60   # Triangle
```

## See also

[LADDERUP2](../027-ladderup2/), [LADDERDOWN2](../028-ladderdown2/), [LADDERSPEED](../174-ladderspeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERUP` | 0x525900 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Runs the climb (motion state 3) |
| `FIELD_LADDER_CLIMB_SPEED` | 0x1CE490E | Climbing speed |
