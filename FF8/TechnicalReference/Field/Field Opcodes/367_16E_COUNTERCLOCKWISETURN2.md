---
layout: default
parent: Field Opcodes
title: 16E_COUNTERCLOCKWISETURN2
nav_order: 367
permalink: /technical-reference/field/field-opcodes/16e-counterclockwiseturn2/
---

# COUNTERCLOCKWISETURN2: turn counterclockwise to an angle

Turns the entity counterclockwise to an angle, starting and ending slowly.

| | |
|---|---|
| **Opcode** | `0x16E` |
| **Category** | Facing |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the turn ends |
| **Used by the game** | 17 times in 11 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Angle** | 256 is a full turn. 0 faces -Y, 64 +X, 128 +Y and 192 -X | `0` to `227` |
| Stack 2 (top) | **Duration** | Length of the turn in frames | `15`, `20`, `28`, `30`, `35`, `70` |

## Description

Unlike [LTURNR](../082-lturnr/) and [CTURNR](../084-cturnr/), which take the short way, it always turns on the same side, even for more than half a turn.

| | Constant speed | Starts and ends slowly |
|---|---|---|
| Clockwise, angle going down | [CLOCKWISETURN](../16b-clockwiseturn/) | [CLOCKWISETURN2](../16d-clockwiseturn2/) |
| Counterclockwise, angle going up | [COUNTERCLOCKWISETURN](../16c-counterclockwiseturn/) | [COUNTERCLOCKWISETURN2](../16e-counterclockwiseturn2/) |

## Example

From `rghang2`:

```
PSHN_L 128             # Angle
PSHN_L 30              # Duration
COUNTERCLOCKWISETURN2
```

## See also

[CTURNR](../084-cturnr/), [LTURNR](../082-lturnr/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_COUNTERCLOCKWISETURN2` | 0x5271B0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Turns the entities every frame |
