---
layout: default
parent: Field Opcodes
title: 071_DSCROLL
nav_order: 114
permalink: /technical-reference/field/field-opcodes/071-dscroll/
---

# DSCROLL: move the camera to a position

Moves the camera to a position, at once.

| | |
|---|---|
| **Opcode** | `0x071` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 96 times in 66 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | Horizontal position in pixels | `-320` to `400`, mostly `0`, `-32`, `-120` |
| Stack 2 (top) | **Y** | Vertical position in pixels | `-120` to `126`, mostly `0`, `126`, `-8` |

## Description

The camera stays there until another scroll opcode is used.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `tilink1`:

```
PSHN_L 160  # X
PSHN_L 8    # Y (made negative below)
CAL NEG
DSCROLL
```

## See also

[SCROLLSYNC](../077-scrollsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DSCROLL` | 0x520C40 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
