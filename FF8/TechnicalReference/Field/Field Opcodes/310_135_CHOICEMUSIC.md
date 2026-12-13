---
layout: default
parent: Field Opcodes
title: 135_CHOICEMUSIC
nav_order: 310
permalink: /technical-reference/field/field-opcodes/135-choicemusic/
---

# CHOICEMUSIC: play the concert

Plays the concert of Fisherman's Horizon, with the chosen instruments.

| | |
|---|---|
| **Opcode** | `0x135` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 42 times in 8 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Instruments** | One bit for each part of the music. Variable 360 holds the value made from the four choices of the player | `2` to `8384513` |
| Stack 2 (top) | **Unused** | The handler ignores it | `0`, `2`, `4`, `6` |

## Description

The music must be loaded first with [MUSICLOAD](../0b5-musicload/). On PC a few exact values play a single instrument, which is what the player hears while choosing.

## Example

From `fhwise12`:

```
PSHN_L 8     # Instruments
PSHN_L 6     # Unused
CHOICEMUSIC
```

## See also

[MUSICLOAD](../0b5-musicload/), [MUSICCHANGE](../0b4-musicchange/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CHOICEMUSIC` | 0x51F9A0 | Opcode handler |
| `Music_ChoiceMusic_Concert` | 0x46B990 | Plays the concert |
