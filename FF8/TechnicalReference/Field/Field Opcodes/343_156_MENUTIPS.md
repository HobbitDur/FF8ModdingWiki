---
layout: default
parent: Field Opcodes
title: 156_MENUTIPS
nav_order: 343
permalink: /technical-reference/field/field-opcodes/156-menutips/
---

# MENUTIPS: unlock an information topic

Adds a topic to the Information page of the Tutorial menu.

| | |
|---|---|
| **Opcode** | `0x156` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 93 times in 60 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Topic** | Topic number, 0 to 127 | `0` to `70` |

## Example

From `cwwood1`:

```
PSHN_L 57  # Topic
MENUTIPS
```

## See also

[SHOWTUTORIAL](../177-showtutorial/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUTIPS` | 0x522070 | Opcode handler |
| `TutorialInfo_SetBit` | 0x4AD170 | Unlocks the topic |
