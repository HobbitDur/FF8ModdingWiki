---
layout: default
parent: Field Opcodes
title: 026_LADDERDOWN
nav_order: 39
permalink: /technical-reference/field/field-opcodes/026-ladderdown/
---

# LADDERDOWN: climb a ladder down

Moves the entity down a ladder in a straight line, with an animation.

| | |
|---|---|
| **Opcode** | `0x026` |
| **Category** | Movement |
| **Inline argument** | Triangle |
| **Stack** | pops 4 |
| **Script flow** | Waits until the climb ends |
| **Used by the game** | 22 times in 2 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle at the end of the ladder | `0` to `101` |
| Stack 1 (first pushed) | **X** | World X coordinate | `-342`, `-292`, `-242`, `224`, `274`, `324`, `661` |
| Stack 2 | **Y** | World Y coordinate | `-622`, `658`, `677`, `688`, `707`, `718`, `737` |
| Stack 3 | **Z** | World Z coordinate (height) | `0`, `763`, `19296` |
| Stack 4 (top) | **Animation** | Animation played while climbing | `0`, `5` |

## Description

If the entity is the player, the climb is controlled with the D-pad: down moves on, and up goes back. Going all the way back ends the opcode too, at the starting point. During a scene ([UCOFF](../04e-ucoff/)) the climb is automatic. The speed is set by [LADDERSPEED](../174-ladderspeed/).

## Example

From `crroof1`:

```
PSHN_L 661    # X
PSHN_L 622    # Y (made negative below)
CAL NEG
PSHN_L 19296  # Z
PSHN_L 5      # Animation
LADDERDOWN 0  # Triangle
```

## See also

[LADDERUP2](../027-ladderup2/), [LADDERDOWN2](../028-ladderdown2/), [LADDERSPEED](../174-ladderspeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERDOWN` | 0x525A30 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Runs the climb (motion state 3) |
| `FIELD_LADDER_CLIMB_SPEED` | 0x1CE490E | Climbing speed |
