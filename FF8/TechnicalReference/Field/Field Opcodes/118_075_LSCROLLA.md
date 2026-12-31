---
layout: default
parent: Field Opcodes
title: 075_LSCROLLA
nav_order: 118
permalink: /technical-reference/field/field-opcodes/075-lscrolla/
---

# LSCROLLA: move the camera to an entity

Moves the camera to an entity, at constant speed.

| | |
|---|---|
| **Opcode** | `0x075` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 44 times in 25 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Entity** | ID of the entity to follow, pushed with [PSHAC](../013-pshac/) | entity IDs |
| Stack 2 (top) | **Duration** | Number of frames | `1` to `120`, mostly `40`, `60`, `30` |

## Description

The camera stops at the end of the duration: it does not follow the target afterwards. The script does not wait: use [SCROLLSYNC](../077-scrollsync/) for that.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `ddtower2`:

```
PSHN_L 0   # Entity
PSHN_L 50  # Duration
LSCROLLA
```

## See also

[SCROLLSYNC](../077-scrollsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LSCROLLA` | 0x520D90 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
