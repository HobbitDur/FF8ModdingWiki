---
layout: default
parent: Field Opcodes
title: 0E2_FOOTSTEPOFFALL
nav_order: 227
permalink: /technical-reference/field/field-opcodes/0e2-footstepoffall/
---

# FOOTSTEPOFFALL: all footsteps off

Turns off the footstep sounds of every entity.

| | |
|---|---|
| **Opcode** | `0x0E2` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 19 times in 17 fields |

## Example

From `doani3_1`:

```
FOOTSTEPOFFALL
```

## Notes

-   The executable spells it `FOOSTEPOFFALL`.

## See also

[FOOTSTEPON](../0e0-footstepon/), [FOOTSTEPOFF](../0e1-footstepoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOOSTEPOFFALL` | 0x520520 | Opcode handler |
