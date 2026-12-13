---
layout: default
parent: Field Opcodes
title: 06A_BATTLERESULT
nav_order: 107
permalink: /technical-reference/field/field-opcodes/06a-battleresult/
---

# BATTLERESULT: get the battle result

Reads how the last battle ended.

| | |
|---|---|
| **Opcode** | `0x06A` |
| **Category** | Battle |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Result** | register 0: see below |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 31 times in 25 fields |

## Description

| Result | Meaning |
|---|---|
| 1 | The party was defeated |
| 2 | The party escaped |
| 3 | The countdown timer ran out |
| 4 | Victory |
| 5 | The battle was ended by a script |

## Example

From `crodin1`:

```
BATTLERESULT
```

## See also

[BATTLE](../069-battle/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BATTLERESULT` | 0x5232E0 | Opcode handler |
| `battle_result_byte_1CFF6E7` | 0x1CFF6E7 | Result of the last battle |
