---
layout: default
parent: Field Opcodes
title: 0DD_SCROLLMODE2
nav_order: 222
permalink: /technical-reference/field/field-opcodes/0dd-scrollmode2/
---

# SCROLLMODE2: link a layer to the camera

Sets how a background layer follows the camera: this is the parallax effect.

| | |
|---|---|
| **Opcode** | `0x0DD` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 5 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 183 times in 74 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | `1`, `2`, `3`, `4`, `5`, `6`, `7` |
| Stack 2 | **X offset** | Pixels added to the horizontal position | `-19`, `-12`, `0`, `8`, `32`, `34`, `100`, `440` |
| Stack 3 | **Y offset** | Pixels added to the vertical position | `-64`, `-48`, `-5`, `0`, `15`, `16`, `56`, `120` |
| Stack 4 | **X ratio** | Part of the horizontal camera movement the layer follows. 256 is all of it, 128 half, 0 none | `0` to `256`, mostly `0`, `224`, `128` |
| Stack 5 (top) | **Y ratio** | Same for the vertical movement | `-40` to `256`, mostly `0`, `256`, `224` |

## Example

From `domt3_1`:

```
PSHN_L 1     # Layer
PSHN_L 32    # X offset
PSHN_L 16    # Y offset
PSHN_L 128   # X ratio
PSHN_L 128   # Y ratio
SCROLLMODE2
```

## See also

[SCROLLRATIO2](../13e-scrollratio2/), [LSCROLL2](../0d4-lscroll2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SCROLLMODE2` | 0x5213D0 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
