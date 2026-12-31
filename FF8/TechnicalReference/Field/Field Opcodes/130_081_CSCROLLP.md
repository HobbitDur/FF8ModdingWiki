---
layout: default
parent: Field Opcodes
title: 081_CSCROLLP
nav_order: 130
permalink: /technical-reference/field/field-opcodes/081-cscrollp/
---

# CSCROLLP: move the camera to a party member

Moves the camera to a party member, starting and ending slowly.

| | |
|---|---|
| **Opcode** | `0x081` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 10 times in 8 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Party slot** | 0, 1 or 2 | `0`, `2` |
| Stack 2 (top) | **Duration** | Number of frames | `10`, `15`, `20`, `30`, `50`, `90` |

## Description

The camera stops at the end of the duration: it does not follow the target afterwards. The script does not wait: use [SCROLLSYNC](../077-scrollsync/) for that.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `bcmin22a`:

```
PSHN_L 2   # Party slot
PSHN_L 20  # Duration
CSCROLLP
```

## See also

[SCROLLSYNC](../077-scrollsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CSCROLLP` | 0x520EF0 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
