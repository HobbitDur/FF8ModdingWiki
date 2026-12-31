---
layout: default
parent: Field Opcodes
title: 0CC_BATTLEMODE
nav_order: 205
permalink: /technical-reference/field/field-opcodes/0cc-battlemode/
---

# BATTLEMODE: set random battle flags

Sets the flags of the random battles of the field.

| | |
|---|---|
| **Opcode** | `0x0CC` |
| **Category** | Battle |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 89 times in 52 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Flags** | See the table below | `0`, `4`, `18`, `22`, `128`, `256`, `260`, `262` |

## Description

| Value | Effect |
|---|---|
| 1 | The party cannot escape |
| 2 | No victory sequence: the battle ends at once and the music is left alone |
| 4 | The countdown timer ([DISPTIMER](../09d-disptimer/)) goes on during the battle |
| 8 | No experience |
| 16 | The music of the field goes on during the battle |
| 32 | The party strikes first |
| 64 | The enemies strike first |
| 128 | Neither side strikes first by chance |
| 256 | The game does not end when the countdown reaches 0 |
| 512 | The game does not end when the battle is lost |

Add the values to combine them.

## Example

From `doani1_1`:

```
PSHN_L 128  # Flags
BATTLEMODE
```

## See also

[BATTLE](../069-battle/), [BATTLEON](../06b-battleon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BATTLEMODE` | 0x523230 | Opcode handler |
| `Battle_InitSurpriseAttackAndAtb` | 0x48AFD0 | Reads 32, 64 and 128 |
| `checkVictory` | 0x486500 | Reads 2 |
| `computeEscape` | 0x486130 | Reads 1 |
| `Battle_ComputeExpDistribution` | 0x494D40 | Reads 8 |
| `SmBattleSound` | 0x52CE30 | Reads 16 |
| `ENCOUTER_BATTLE_FLAG` | 0x1CFF6E2 | Flags of the current battle |
