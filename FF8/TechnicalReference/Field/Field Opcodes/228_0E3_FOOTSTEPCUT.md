---
layout: default
parent: Field Opcodes
title: 0E3_FOOTSTEPCUT
nav_order: 228
permalink: /technical-reference/field/field-opcodes/0e3-footstepcut/
---

# FOOTSTEPCUT: default footstep sound

Goes back to the default footstep sounds, after [FOOTSTEP](../022-footstep/).

| | |
|---|---|
| **Opcode** | `0x0E3` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 20 times in 5 fields |

## Example

From `bg2f_1a`:

```
FOOTSTEPCUT
```

## See also

[FOOTSTEP](../022-footstep/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOOTSTEPCUT` | 0x520550 | Opcode handler |
