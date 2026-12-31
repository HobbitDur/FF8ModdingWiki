---
layout: default
parent: Field Opcodes
title: 0D6_DSCROLLA2
nav_order: 215
permalink: /technical-reference/field/field-opcodes/0d6-dscrolla2/
---

# DSCROLLA2: move a layer to an entity

Moves one background layer to an entity, at once.

| | |
|---|---|
| **Opcode** | `0x0D6` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | once, in `tgcourt3` |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | always `1` |
| Stack 2 (top) | **Entity** | ID of the entity to follow, pushed with [PSHAC](../013-pshac/) | entity IDs |

## Description

The layer then keeps following the target.

The target is read from the scroll layer of the current camera ([SETCAMERA](../10a-setcamera/), layer 0 by default), not from the layer given here.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `tgcourt3`:

```
PSHN_L 1   # Layer
PSHAC 6    # Entity
DSCROLLA2
```

## See also

[SCROLLSYNC2](../0dc-scrollsync2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DSCROLLA2` | 0x521110 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
