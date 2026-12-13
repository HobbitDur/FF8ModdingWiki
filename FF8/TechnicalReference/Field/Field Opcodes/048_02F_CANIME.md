---
layout: default
parent: Field Opcodes
title: 02F_CANIME
nav_order: 48
permalink: /technical-reference/field/field-opcodes/02f-canime/
---

# CANIME: play part of an animation

Plays the chosen frames of an animation, then goes back to its idle animation. The script waits for the end.

| | |
|---|---|
| **Opcode** | `0x02F` |
| **Category** | Animation |
| **Inline argument** | Animation |
| **Stack** | pops 2 |
| **Script flow** | Waits until the animation ends, then continues on the next frame |
| **Used by the game** | 159 times in 58 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Animation** | Animation ID of the model | `1` to `55`, mostly `4`, `3`, `5` |
| Stack 1 (first pushed) | **Last frame** | Last frame to play, from 1 | `20` to `218` |
| Stack 2 (top) | **First frame** | First frame to play, from 1 | `1` to `173` |

## Description

| | Goes back to idle | Holds the last frame | Loops |
|---|---|---|---|
| Waits for the end | [ANIME](../02d-anime/) | [ANIMEKEEP](../02e-animekeep/) | |
| Waits, frame range | [CANIME](../02f-canime/) | [CANIMEKEEP](../030-canimekeep/) | |
| Does not wait | [RANIME](../031-ranime/) | [RANIMEKEEP](../032-ranimekeep/) | [RANIMELOOP](../035-ranimeloop/) |
| Does not wait, frame range | [RCANIME](../033-rcanime/) | [RCANIMEKEEP](../034-rcanimekeep/) | [RCANIMELOOP](../036-rcanimeloop/) |

The speed is set by [ANIMESPEED](../0e7-animespeed/).

## Example

From `bgeat_1`:

```
PSHN_L 60  # Last frame
PSHN_L 31  # First frame
CANIME 11  # Animation
```

## Notes

-   **A last frame beyond the end of the animation freezes the game**: the handler enters an endless loop.

## See also

[ANIMESYNC](../044-animesync/), [ANIMESPEED](../0e7-animespeed/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CANIME` | 0x5266D0 | Opcode handler |
| `Field_Chara_SetAnimationRange` | 0x526750 | Starts an animation on a range of frames |
