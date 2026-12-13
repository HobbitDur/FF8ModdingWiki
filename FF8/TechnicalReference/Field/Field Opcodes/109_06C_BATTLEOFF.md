---
layout: default
parent: Field Opcodes
title: 06C_BATTLEOFF
nav_order: 109
permalink: /technical-reference/field/field-opcodes/06c-battleoff/
---

# BATTLEOFF: random battles off

Disables random battles. [BATTLE](../069-battle/) still works.

| | |
|---|---|
| **Opcode** | `0x06C` |
| **Category** | Battle |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 385 times in 330 fields |

## Description

Random battles are enabled again when a field loads.

## Example

From `bcgate_1`:

```
BATTLEOFF
```

## See also

[BATTLEON](../06b-battleon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BATTLEOFF` | 0x523330 | Opcode handler |
| `Field_RandomEncounterStep` | 0x47CA90 | Starts the random battles |
