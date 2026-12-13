---
layout: default
parent: Field Opcodes
title: 036_RCANIMELOOP
nav_order: 55
permalink: /technical-reference/field/field-opcodes/036-rcanimeloop/
---

# RCANIMELOOP: loop part of an animation

Plays the chosen frames of an animation, and repeats it. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x036` |
| **Category** | Animation |
| **Inline argument** | Animation |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 217 times in 90 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Animation** | Animation ID of the model | `1` to `56`, mostly `3`, `5`, `4` |
| Stack 1 (first pushed) | **Last frame** | Last frame to play, from 1 | `2` to `520` |
| Stack 2 (top) | **First frame** | First frame to play, from 1 | `1` to `400` |

## Description

| | Goes back to idle | Holds the last frame | Loops |
|---|---|---|---|
| Waits for the end | [ANIME](../02d-anime/) | [ANIMEKEEP](../02e-animekeep/) | |
| Waits, frame range | [CANIME](../02f-canime/) | [CANIMEKEEP](../030-canimekeep/) | |
| Does not wait | [RANIME](../031-ranime/) | [RANIMEKEEP](../032-ranimekeep/) | [RANIMELOOP](../035-ranimeloop/) |
| Does not wait, frame range | [RCANIME](../033-rcanime/) | [RCANIMEKEEP](../034-rcanimekeep/) | [RCANIMELOOP](../036-rcanimeloop/) |

Use [ANIMESYNC](../044-animesync/) later to wait for the end of the animation. The speed is set by [ANIMESPEED](../0e7-animespeed/).

## Example

From `escont1`:

```
PSHN_L 80      # Last frame
PSHN_L 21      # First frame
RCANIMELOOP 3  # Animation
```

## Notes

-   **A last frame beyond the end of the animation freezes the game**: the handler enters an endless loop.

## See also

[ANIMESYNC](../044-animesync/), [ANIMESPEED](../0e7-animespeed/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RCANIMELOOP` | 0x526AB0 | Opcode handler |
| `Field_Chara_SetAnimationRange` | 0x526750 | Starts an animation on a range of frames |
