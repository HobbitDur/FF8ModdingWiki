---
layout: default
parent: Field Opcodes
title: 0B3_SHADESET
nav_order: 180
permalink: /technical-reference/field/field-opcodes/0b3-shadeset/
---

# SHADESET: set the shadow size

Sets the size of the round shadow under the entity.

| | |
|---|---|
| **Opcode** | `0x0B3` |
| **Category** | Shadow |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 79 times in 33 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Size** | Radius of the shadow in world units. 48 by default | `0` to `450` |

## Example

From `bcmin2_1`:

```
PSHN_L 1  # Size
SHADESET
```

## See also

[SHADEFORM](../0b0-shadeform/), [SHADELEVEL](../0af-shadelevel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHADESET` | 0x526CD0 | Opcode handler |
| `Field_Chara_DrawCircleShadows` | 0x472F20 | Draws the shadows |
