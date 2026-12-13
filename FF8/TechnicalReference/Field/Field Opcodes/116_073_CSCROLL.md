---
layout: default
parent: Field Opcodes
title: 073_CSCROLL
nav_order: 116
permalink: /technical-reference/field/field-opcodes/073-cscroll/
---

# CSCROLL: move the camera to a position

Moves the camera to a position, starting and ending slowly.

| | |
|---|---|
| **Opcode** | `0x073` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 48 times in 25 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | Horizontal position in pixels | `-40` to `224`, mostly `0`, `-8`, `-19` |
| Stack 2 | **Y** | Vertical position in pixels | `-220` to `128` |
| Stack 3 (top) | **Duration** | Number of frames | `5` to `240` |

## Description

The camera stays there until another scroll opcode is used. The script does not wait: use [SCROLLSYNC](../077-scrollsync/) for that.

| Movement | To a position | To an entity | To a party member |
|---|---|---|---|
| **D**: at once | [DSCROLL](../071-dscroll/) | [DSCROLLA](../074-dscrolla/) | [DSCROLLP](../07f-dscrollp/) |
| **L**: constant speed | [LSCROLL](../072-lscroll/) | [LSCROLLA](../075-lscrolla/) | [LSCROLLP](../080-lscrollp/) |
| **C**: starts and ends slowly | [CSCROLL](../073-cscroll/) | [CSCROLLA](../076-cscrolla/) | [CSCROLLP](../081-cscrollp/) |

The same opcodes ending with **2** act on one background layer: [DSCROLL2](../0d3-dscroll2/), [LSCROLL2](../0d4-lscroll2/), [CSCROLL2](../0d5-cscroll2/), [DSCROLLA2](../0d6-dscrolla2/), [LSCROLLA2](../0d7-lscrolla2/), [CSCROLLA2](../0d8-cscrolla2/), [DSCROLLP2](../0d9-dscrollp2/), [LSCROLLP2](../0da-lscrollp2/), [CSCROLLP2](../0db-cscrollp2/). Those ending with **3** are [DSCROLL3](../120-dscroll3/), [LSCROLL3](../121-lscroll3/) and [CSCROLL3](../122-cscroll3/).

## Example

From `gpcell1`:

```
PSHN_L 8   # X (made negative below)
CAL NEG
PSHN_L 10  # Y (made negative below)
CAL NEG
PSHN_L 8   # Duration
CSCROLL
```

## Notes

-   The executable spells it `SCSROLL`, probably a typing mistake by the developers.

## See also

[SCROLLSYNC](../077-scrollsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SCSROLL` | 0x520CF0 | Opcode handler |
| `Field_Scroll_UpdateLayers` | 0x475E60 | Moves the layers every frame |
| `FIELD_SCROLL_MODE` | 0x1CE4780 | Scroll data, one record for each layer |
