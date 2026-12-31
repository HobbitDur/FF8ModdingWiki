---
layout: default
parent: Field Opcodes
title: 077_SCROLLSYNC
nav_order: 120
permalink: /technical-reference/field/field-opcodes/077-scrollsync/
---

# SCROLLSYNC: wait for the camera

Waits until the camera has finished moving.

| | |
|---|---|
| **Opcode** | `0x077` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the movement ends |
| **Used by the game** | 215 times in 87 fields |

## Example

From `bchtl_1`:

```
SCROLLSYNC
```

## Notes

-   After [DSCROLLA](../074-dscrolla/) or [DSCROLLP](../07f-dscrollp/) it waits forever: the camera follows its target, so its movement never ends. After [DSCROLL](../071-dscroll/) it does not wait.

## See also

[LSCROLL](../072-lscroll/), [CSCROLL](../073-cscroll/), [SCROLLSYNC2](../0dc-scrollsync2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SCROLLSYNC` | 0x520F50 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
