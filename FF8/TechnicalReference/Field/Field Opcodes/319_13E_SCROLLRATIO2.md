---
layout: default
parent: Field Opcodes
title: 13E_SCROLLRATIO2
nav_order: 319
permalink: /technical-reference/field/field-opcodes/13e-scrollratio2/
---

# SCROLLRATIO2: set the parallax of a layer

Sets how much a background layer follows the camera.

| | |
|---|---|
| **Opcode** | `0x13E` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 9 times in 8 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | `0`, `1`, `2` |
| Stack 2 | **X ratio** | Part of the horizontal camera movement the layer follows. 256 is all of it, 128 half, 0 none | `0`, `256` |
| Stack 3 (top) | **Y ratio** | Same for the vertical movement | always `0` |

## Description

[SCROLLMODE2](../0dd-scrollmode2/) sets the same values, with an offset.

## Example

From `feopen2`:

```
PSHN_L 1      # Layer
PSHN_L 256    # X ratio
PSHN_L 0      # Y ratio
SCROLLRATIO2
```

## Notes

-   The executable spells it `SCROLLRAIO2`.

## See also

[SCROLLMODE2](../0dd-scrollmode2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SCROLLRAIO2` | 0x521460 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
