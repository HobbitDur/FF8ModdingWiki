---
layout: default
parent: Field Opcodes
title: 12D_ACTORMODE
nav_order: 302
permalink: /technical-reference/field/field-opcodes/12d-actormode/
---

# ACTORMODE: set the model mode

Changes how the model of this entity is drawn.

| | |
|---|---|
| **Opcode** | `0x12D` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 103 times in 36 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Mode** | See the table below | `0`, `1`, `2`, `3` |

## Description

| Mode | Effect |
|---|---|
| 0 | Makes the model semi-transparent |
| 1 | Makes the model opaque |
| 2 | Turns mode 3 off |
| 3 | Sets a drawing flag of the model (`0x20`). Its exact effect has not been identified |

## Example

From `bg2f_2`:

```
PSHN_L 3   # Mode
ACTORMODE
```

## See also

[POLYCOLOR](../0b7-polycolor/), [HIDE](../061-hide/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ACTORMODE` | 0x51F1F0 | Opcode handler |
| `field_copy_texture_sub_531CF0` | 0x532340 | Changes the model (commands 15, 33 and 34) |
