---
layout: default
parent: Field Opcodes
title: 143_DOORLINEON
nav_order: 324
permalink: /technical-reference/field/field-opcodes/143-doorlineon/
---

# DOORLINEON: turn the door on

The door opens when the player comes close. Doors are on by default.

| | |
|---|---|
| **Opcode** | `0x143` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 167 times in 126 fields |

## Example

From `bccent1a`:

```
DOORLINEON
```

## See also

[DOORLINEOFF](../142-doorlineoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DOORLINEON` | 0x51DD20 | Opcode handler |
| `Field_Collision_CheckInfDoorTriggers` | 0x47B610 | Tests the door triggers |
