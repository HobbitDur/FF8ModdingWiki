---
layout: default
parent: Field Opcodes
title: 158_LASTOUT
nav_order: 345
permalink: /technical-reference/field/field-opcodes/158-lastout/
---

# LASTOUT: leave Ultimecia's Castle

Ends the rules of Ultimecia's Castle: all functions are available again.

| | |
|---|---|
| **Opcode** | `0x158` |
| **Category** | GF and story unlocks |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 1 field |

## Description

The unsealed functions are remembered, for the next [LASTIN](../157-lastin/) with 0.

## Example

From `fehall1`:

```
LASTOUT
```

## See also

[LASTIN](../157-lastin/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LASTOUT` | 0x51E990 | Opcode handler |
| `MAP_SEAL` | 0x1CFF6E8 | Sealed functions |
