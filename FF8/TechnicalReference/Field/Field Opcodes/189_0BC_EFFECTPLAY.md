---
layout: default
parent: Field Opcodes
title: 0BC_EFFECTPLAY
nav_order: 189
permalink: /technical-reference/field/field-opcodes/0bc-effectplay/
---

# EFFECTPLAY: play a sound

Plays a sound effect of the game, even if it is not in the sound list of the field.

| | |
|---|---|
| **Opcode** | `0x0BC` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 861 times in 295 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Sound** | Sound number | `1` to `146` |
| Stack 2 | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | `1` to `524288`, mostly `1`, `2`, `512` |
| Stack 3 | **Pan** | 0 left, 128 centre, 255 right | `0` to `196`, mostly `128`, `127`, `64` |
| Stack 4 (top) | **Volume** | 0 to 127 | `0` to `127`, mostly `127`, `80`, `64` |

## Example

From `crtower3`:

```
PSHN_L 16   # Sound
PSHN_L 1    # Channel
PSHN_L 128  # Pan
PSHN_L 127  # Volume
EFFECTPLAY
```

## See also

[EFFECTPLAY2](../021-effectplay2/), [SESTOP](../0cd-sestop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_EFFECTPLAY` | 0x51FEA0 | Opcode handler |
| `PlayWorldSound` | 0x46B2A0 | Plays the sound |
