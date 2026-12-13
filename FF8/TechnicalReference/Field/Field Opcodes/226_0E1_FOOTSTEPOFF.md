---
layout: default
parent: Field Opcodes
title: 0E1_FOOTSTEPOFF
nav_order: 226
permalink: /technical-reference/field/field-opcodes/0e1-footstepoff/
---

# FOOTSTEPOFF: footsteps off

Turns off the footstep sounds of the entity.

| | |
|---|---|
| **Opcode** | `0x0E1` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 35 times in 19 fields |

## Example

From `bccent_1`:

```
FOOTSTEPOFF
```

## See also

[FOOTSTEPON](../0e0-footstepon/), [FOOTSTEPOFFALL](../0e2-footstepoffall/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOOTSTEPOFF` | 0x520500 | Opcode handler |
