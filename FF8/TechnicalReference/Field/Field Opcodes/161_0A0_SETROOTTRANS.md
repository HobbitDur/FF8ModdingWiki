---
layout: default
parent: Field Opcodes
title: 0A0_SETROOTTRANS
nav_order: 161
permalink: /technical-reference/field/field-opcodes/0a0-setroottrans/
---

# SETROOTTRANS: move the model root

Shifts the root of the model along its vertical axis, under its animations.

| | |
|---|---|
| **Opcode** | `0x0A0` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 24 times in 18 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Offset** | Added to the position of the root bone. 0 by default | `-68` to `100` |

## Example

From `fhdeck4`:

```
PSHN_L 20     # Offset
SETROOTTRANS
```

## See also

[DOFFSET](../0f0-doffset/), [SETGETA](../09f-setgeta/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETROOTTRANS` | 0x526C80 | Opcode handler |
| `Field_CharaAnimateAndBuildSkeletons` | 0x533CD0 | Applies the offset |
