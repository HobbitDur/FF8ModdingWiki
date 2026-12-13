---
layout: default
parent: Field Opcodes
title: 06B_BATTLEON
nav_order: 108
permalink: /technical-reference/field/field-opcodes/06b-battleon/
---

# BATTLEON: random battles on

Enables random battles.

| | |
|---|---|
| **Opcode** | `0x06B` |
| **Category** | Battle |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 311 times in 255 fields |

## Description

If a music is being loaded ([MUSICLOAD](../0b5-musicload/)), they are enabled when it starts.

## Example

From `bchtl1a`:

```
BATTLEON
```

## Notes

-   Does nothing when battles are turned off ([BATTLECUT](../10b-battlecut/)).

## See also

[BATTLEOFF](../06c-battleoff/), [BATTLEMODE](../0cc-battlemode/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BATTLEON` | 0x523300 | Opcode handler |
| `Field_RandomEncounterStep` | 0x47CA90 | Starts the random battles |
