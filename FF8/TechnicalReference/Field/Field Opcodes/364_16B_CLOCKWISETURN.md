---
layout: default
parent: Field Opcodes
title: 16B_CLOCKWISETURN
nav_order: 364
permalink: /technical-reference/field/field-opcodes/16b-clockwiseturn/
---

# CLOCKWISETURN: turn clockwise to an angle

Turns the entity clockwise to an angle, at constant speed.

| | |
|---|---|
| **Opcode** | `0x16B` |
| **Category** | Facing |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the turn ends |
| **Used by the game** | 6 times in 4 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Angle** | 256 is a full turn. 0 faces -Y, 64 +X, 128 +Y and 192 -X | `60`, `97`, `123`, `159`, `192`, `195` |
| Stack 2 (top) | **Duration** | Length of the turn in frames | `5`, `12`, `15`, `30` |

## Description

Unlike [LTURNR](../082-lturnr/) and [CTURNR](../084-cturnr/), which take the short way, it always turns on the same side, even for more than half a turn.

| | Constant speed | Starts and ends slowly |
|---|---|---|
| Clockwise, angle going down | [CLOCKWISETURN](../16b-clockwiseturn/) | [CLOCKWISETURN2](../16d-clockwiseturn2/) |
| Counterclockwise, angle going up | [COUNTERCLOCKWISETURN](../16c-counterclockwiseturn/) | [COUNTERCLOCKWISETURN2](../16e-counterclockwiseturn2/) |

## Example

From `ddtower1`:

```
PSHN_L 195     # Angle
PSHN_L 15      # Duration
CLOCKWISETURN
```

## See also

[CTURNR](../084-cturnr/), [LTURNR](../082-lturnr/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CLOCKWISETURN` | 0x526FD0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Turns the entities every frame |
