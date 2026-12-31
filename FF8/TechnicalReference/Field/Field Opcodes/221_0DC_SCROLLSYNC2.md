---
layout: default
parent: Field Opcodes
title: 0DC_SCROLLSYNC2
nav_order: 221
permalink: /technical-reference/field/field-opcodes/0dc-scrollsync2/
---

# SCROLLSYNC2: wait for a layer

Waits until a background layer has finished moving.

| | |
|---|---|
| **Opcode** | `0x0DC` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until the movement ends |
| **Used by the game** | 312 times in 73 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7` |

## Example

From `bdifrit1`:

```
PSHN_L 1     # Layer
SCROLLSYNC2
```

## Notes

-   After [DSCROLLA2](../0d6-dscrolla2/) or [DSCROLLP2](../0d9-dscrollp2/) it waits forever: the layer follows its target, so its movement never ends. After [DSCROLL2](../0d3-dscroll2/) it does not wait.

## See also

[LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [SCROLLSYNC](../077-scrollsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SCROLLSYNC2` | 0x520F60 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
