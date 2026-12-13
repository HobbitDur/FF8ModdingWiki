---
layout: default
parent: Field Opcodes
title: 022_FOOTSTEP
nav_order: 35
permalink: /technical-reference/field/field-opcodes/022-footstep/
---

# FOOTSTEP: set the footstep sounds

Chooses the footstep sounds of the entity, for example for grass or metal.

| | |
|---|---|
| **Opcode** | `0x022` |
| **Category** | Sound effects |
| **Inline argument** | Second foot |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 29 times in 14 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Second foot** | Index in the [.sfx list]({{ site.baseurl }}/technical-reference/field/field-file-format/sound-ids/) of the field | `0` to `11`, mostly `1`, `3`, `2` |
| Stack | **First foot** | Index in the same list | `0` to `10`, mostly `0`, `2`, `1` |

## Description

Without it, the entity uses the default sounds of the game, which are not the same for Quistis, Rinoa, Selphie and Edea. [FOOTSTEPCUT](../0e3-footstepcut/) goes back to them.

## Example

From `doani1_1`:

```
PSHN_L 2    # First foot
FOOTSTEP 3  # Second foot
```

## See also

[FOOTSTEPCUT](../0e3-footstepcut/), [FOOTSTEPON](../0e0-footstepon/), [FOOTSTEPCOPY](../10c-footstepcopy/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOOTSTEP` | 0x520460 | Opcode handler |
| `Field_PlayFootstepSoundPanned` | 0x520260 | Plays a footstep |
| `SFX_DATA` | 0x1CE4BFC | Sound list of the field |
