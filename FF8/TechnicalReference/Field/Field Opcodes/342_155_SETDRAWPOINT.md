---
layout: default
parent: Field Opcodes
title: 155_SETDRAWPOINT
nav_order: 342
permalink: /technical-reference/field/field-opcodes/155-setdrawpoint/
---

# SETDRAWPOINT: place the draw point

Shows the swirl of the draw point of the field, at the position of this entity.

| | |
|---|---|
| **Opcode** | `0x155` |
| **Category** | Draw points and magic |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 130 times in 128 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Visible** | 1 always visible, 0 only visible with the Move-Find ability | `0`, `1` |

## Description

Call it after [SET3](../01e-set3/). A field can only have one.

## Example

From `bccent1a`:

```
PSHN_L 1      # Visible
SETDRAWPOINT
```

## Notes

-   This value was documented the other way round, as a "hidden" flag. The swirl is drawn when this value or the Move-Find flag is 1.

## See also

[SETDRAWPOINTID](../175-setdrawpointid/), [DRAWPOINT](../137-drawpoint/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETDRAWPOINT` | 0x523030 | Opcode handler |
| `Script_SetDrawPoint` | 0x4747A0 | Turns the swirl on or off |
| `Field_FX_UpdateSaveDrawPointPulses` | 0x475170 | Draws the swirl |
