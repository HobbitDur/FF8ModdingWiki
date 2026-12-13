---
layout: default
parent: Field Opcodes
title: 10C_FOOTSTEPCOPY
nav_order: 269
permalink: /technical-reference/field/field-opcodes/10c-footstepcopy/
---

# FOOTSTEPCOPY: copy the footstep sounds

Gives the footstep sounds of this entity ([FOOTSTEP](../022-footstep/)) to every entity.

| | |
|---|---|
| **Opcode** | `0x10C` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 13 times in 9 fields |

## Example

From `bvboat_2`:

```
FOOTSTEPCOPY
```

## Notes

-   The executable spells it `FOOSTEPCOPY`.

## See also

[FOOTSTEP](../022-footstep/), [FOOTSTEPCUT](../0e3-footstepcut/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOOSTEPCOPY` | 0x520490 | Opcode handler |
