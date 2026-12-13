---
layout: default
parent: Field Opcodes
title: 074_DSCROLLA
nav_order: 117
permalink: /technical-reference/field/field-opcodes/074-dscrolla/
---

# DSCROLLA: move the camera to an entity

Moves the camera to an entity, at once.

| | |
|---|---|
| **Opcode** | `0x074` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 41 times in 29 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Entity** | ID of the entity to follow, pushed with [PSHAC](../013-pshac/) | entity IDs |

## Description

The camera then keeps following the target.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `bghall_3`:

```
PSHAC 0   # Entity
DSCROLLA
```

## See also

[SCROLLSYNC](../077-scrollsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DSCROLLA` | 0x520D50 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
