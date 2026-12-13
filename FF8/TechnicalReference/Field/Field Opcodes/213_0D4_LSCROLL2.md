---
layout: default
parent: Field Opcodes
title: 0D4_LSCROLL2
nav_order: 213
permalink: /technical-reference/field/field-opcodes/0d4-lscroll2/
---

# LSCROLL2: move a layer to a position

Moves one background layer to a position, at constant speed.

| | |
|---|---|
| **Opcode** | `0x0D4` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 192 times in 32 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Layer** | Scroll layer, 0 to 7. Layer 0 is the normal camera | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7` |
| Stack 2 | **X** | Horizontal position in pixels | `-800` to `368`, mostly `0`, `2`, `-300` |
| Stack 3 | **Y** | Vertical position in pixels | `-224` to `114`, mostly `0`, `57`, `25` |
| Stack 4 (top) | **Duration** | Number of frames | `1` to `3080` |

## Description

The layer stays there until another scroll opcode is used. The script does not wait: use [SCROLLSYNC2](../0dc-scrollsync2/) for that.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `bgroom_5`:

```
PSHN_L 1   # Layer
PSHN_L 23  # X (made negative below)
CAL NEG
PSHN_L 9   # Y
PSHN_L 5   # Duration
LSCROLL2
```

## See also

[SCROLLSYNC2](../0dc-scrollsync2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LSCROLL2` | 0x521010 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
