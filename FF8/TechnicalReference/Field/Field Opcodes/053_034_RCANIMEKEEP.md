---
layout: default
parent: Field Opcodes
title: 034_RCANIMEKEEP
nav_order: 53
permalink: /technical-reference/field/field-opcodes/034-rcanimekeep/
---

# RCANIMEKEEP: start part of an animation and hold it

Plays the chosen frames of an animation, then stays on the last frame. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x034` |
| **Category** | Animation |
| **Inline argument** | Animation |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 2,327 times in 303 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Animation** | Animation ID of the model | `0` to `55` |
| Stack 1 (first pushed) | **Last frame** | Last frame to play, from 1 | `1` to `410` |
| Stack 2 (top) | **First frame** | First frame to play, from 1 | `1` to `250`, mostly `1`, `17`, `30` |

## Description

| | Goes back to idle | Holds the last frame | Loops |
|---|---|---|---|
| Waits for the end | [ANIME](../02d-anime/) | [ANIMEKEEP](../02e-animekeep/) | |
| Waits, frame range | [CANIME](../02f-canime/) | [CANIMEKEEP](../030-canimekeep/) | |
| Does not wait | [RANIME](../031-ranime/) | [RANIMEKEEP](../032-ranimekeep/) | [RANIMELOOP](../035-ranimeloop/) |
| Does not wait, frame range | [RCANIME](../033-rcanime/) | [RCANIMEKEEP](../034-rcanimekeep/) | [RCANIMELOOP](../036-rcanimeloop/) |

Use [ANIMESYNC](../044-animesync/) later to wait for the end of the animation. The speed is set by [ANIMESPEED](../0e7-animespeed/).

## Example

From `bcport_2`:

```
PSHN_L 60      # Last frame
PSHN_L 1       # First frame
RCANIMEKEEP 4  # Animation
```

## Notes

-   **A last frame beyond the end of the animation freezes the game**: the handler enters an endless loop.

## See also

[ANIMESYNC](../044-animesync/), [ANIMESPEED](../0e7-animespeed/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RCANIMEKEEP` | 0x5269E0 | Opcode handler |
| `Field_Chara_SetAnimationRange` | 0x526750 | Starts an animation on a range of frames |
