---
layout: default
parent: Field Opcodes
title: 0AF_SHADELEVEL
nav_order: 176
permalink: /technical-reference/field/field-opcodes/0af-shadelevel/
---

# SHADELEVEL: set the shadow darkness

Sets how dark the round shadow under the entity is.

| | |
|---|---|
| **Opcode** | `0x0AF` |
| **Category** | Shadow |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2,230 times in 282 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Level** | 0 no shadow, 255 the darkest. 96 by default | `0` to `400`, mostly `0`, `96`, `1` |

## Description

It was described as the light on the model. It only changes the shadow on the floor: for the model, use [POLYCOLOR](../0b7-polycolor/).

## Example

From `bgbtl_1`:

```
PSHN_L 96   # Level
SHADELEVEL
```

## See also

[SHADESET](../0b3-shadeset/), [SHADEFORM](../0b0-shadeform/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHADELEVEL` | 0x526E30 | Opcode handler |
| `Field_Chara_DrawCircleShadows` | 0x472F20 | Draws the shadows |
