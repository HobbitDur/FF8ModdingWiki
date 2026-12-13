---
layout: default
parent: Field Opcodes
title: 0D3_DSCROLL2
nav_order: 212
permalink: /technical-reference/field/field-opcodes/0d3-dscroll2/
---

# DSCROLL2: move a layer to a position

Moves one background layer to a position, at once.

| | |
|---|---|
| **Opcode** | `0x0D3` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 399 times in 44 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | `0`, `1`, `2`, `3`, `4`, `6` |
| Stack 2 | **X** | Horizontal position in pixels | `-250` to `800` |
| Stack 3 (top) | **Y** | Vertical position in pixels | `-448` to `224`, mostly `1`, `0`, `-15` |

## Description

The layer stays there until another scroll opcode is used.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `gnroad1`:

```
PSHN_L 1   # Layer
PSHN_L 19  # X (made negative below)
CAL NEG
PSHN_L 20  # Y
DSCROLL2
```

## See also

[SCROLLSYNC2](../0dc-scrollsync2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DSCROLL2` | 0x520FA0 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
