---
layout: default
parent: Field Opcodes
title: 0B0_SHADEFORM
nav_order: 177
permalink: /technical-reference/field/field-opcodes/0b0-shadeform/
---

# SHADEFORM: set the shadow shape

Sets the shape of the shadow under the entity, with one radius for each of eight directions.

| | |
|---|---|
| **Opcode** | `0x0B0` |
| **Category** | Shadow |
| **Inline argument** | none |
| **Stack** | pops 8 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 15 times in 9 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Radius 1** | Radius in world units, towards -Y | `50`, `80`, `100`, `200`, `400` |
| Stack 2 | **Radius 2** | Towards -X -Y | `48`, `50`, `200`, `300` |
| Stack 3 | **Radius 3** | Towards -X | `30`, `48`, `50`, `200`, `400` |
| Stack 4 | **Radius 4** | Towards -X +Y | `50`, `128`, `200`, `300` |
| Stack 5 | **Radius 5** | Towards +Y | `50`, `100`, `128`, `200`, `300` |
| Stack 6 | **Radius 6** | Towards +X +Y | `48`, `50`, `100`, `200`, `300` |
| Stack 7 | **Radius 7** | Towards +X | `30`, `48`, `50`, `200`, `300` |
| Stack 8 (top) | **Radius 8** | Towards +X -Y | `50`, `80`, `200`, `300` |

## Description

Used for things whose shadow is not round. The directions are those of the field: the shadow does not turn with the entity.

## Example

From `ggroad1`:

```
PSHN_L 100  # Radius 1
PSHN_L 50   # Radius 2
PSHN_L 30   # Radius 3
PSHN_L 50   # Radius 4
PSHN_L 100  # Radius 5
PSHN_L 50   # Radius 6
PSHN_L 30   # Radius 7
PSHN_L 50   # Radius 8
SHADEFORM
```

## See also

[SHADESET](../0b3-shadeset/), [SHADELEVEL](../0af-shadelevel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHADEFORM` | 0x526D30 | Opcode handler |
| `Field_Chara_DrawCircleShadows` | 0x472F20 | Draws the shadows |
