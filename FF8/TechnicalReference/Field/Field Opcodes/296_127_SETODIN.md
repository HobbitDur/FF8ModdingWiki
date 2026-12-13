---
layout: default
parent: Field Opcodes
title: 127_SETODIN
nav_order: 296
permalink: /technical-reference/field/field-opcodes/127-setodin/
---

# SETODIN: unlock Odin

Unlocks Odin, as if the player had beaten him.

| | |
|---|---|
| **Opcode** | `0x127` |
| **Category** | GF and story unlocks |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `testbl6` |

## Example

From `testbl6`:

```
SETODIN
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETODIN` | 0x5231C0 | Opcode handler |
| `seetOdinPossessed` | 0x56DAE0 | Sets the flag |
