---
layout: default
parent: Field Opcodes
title: 0E0_FOOTSTEPON
nav_order: 225
permalink: /technical-reference/field/field-opcodes/0e0-footstepon/
---

# FOOTSTEPON: footsteps on

Turns on the footstep sounds of the entity.

| | |
|---|---|
| **Opcode** | `0x0E0` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 228 times in 102 fields |

## Description

They are on by default for playable characters ([SETPC](../051-setpc/)) and off for the others. They play while the entity moves, in time with its animation.

## Example

From `bcform1a`:

```
FOOTSTEPON
```

## See also

[FOOTSTEPOFF](../0e1-footstepoff/), [FOOTSTEP](../022-footstep/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOOTSTEPON` | 0x5204E0 | Opcode handler |
| `Field_PlayFootstepSoundPanned` | 0x520260 | Plays a footstep |
