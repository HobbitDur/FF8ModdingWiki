---
layout: default
parent: Field Opcodes
title: 0D8_CSCROLLA2
nav_order: 217
permalink: /technical-reference/field/field-opcodes/0d8-cscrolla2/
---

# CSCROLLA2: move a layer to an entity

Moves one background layer to an entity, starting and ending slowly.

| | |
|---|---|
| **Opcode** | `0x0D8` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `tgcourt3` |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | always `1` |
| Stack 2 | **Entity** | ID of the entity to follow, pushed with [PSHAC](../013-pshac/) | entity IDs |
| Stack 3 (top) | **Duration** | Number of frames | always `80` |

## Description

The layer stops at the end of the duration: it does not follow the target afterwards. The script does not wait: use [SCROLLSYNC2](../0dc-scrollsync2/) for that.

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
PSHAC 1    # Entity
PSHN_L 80  # Duration
CSCROLLA2
```

## See also

[SCROLLSYNC2](../0dc-scrollsync2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CSCROLLA2` | 0x5211F0 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
