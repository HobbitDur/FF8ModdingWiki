---
layout: default
parent: Field Opcodes
title: 159_SEALEDOFF
nav_order: 346
permalink: /technical-reference/field/field-opcodes/159-sealedoff/
---

# SEALEDOFF: unseal a function

Gives back one or more sealed functions in Ultimecia's Castle.

| | |
|---|---|
| **Opcode** | `0x159` |
| **Category** | GF and story unlocks |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 8 times in 1 field |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Functions** | Sum of the values below | `1`, `2`, `4`, `8`, `16`, `32`, `64`, `128` |

## Description

| Value | Function |
|---|---|
| 1 | Items |
| 2 | Magic |
| 4 | GF |
| 8 | Draw |
| 16 | Command abilities |
| 32 | Limit breaks |
| 64 | Resurrection |
| 128 | Save |

The current state is in variable 243: a bit set to 1 is sealed. The scripts of the castle also note the released functions in variable 334, where a bit set to 1 is released.

## Example

From `testbl9`:

```
PSHN_L 1   # Functions
SEALEDOFF
```

## See also

[LASTIN](../157-lastin/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SEALEDOFF` | 0x51E9C0 | Opcode handler |
| `MAP_SEAL` | 0x1CFF6E8 | Sealed functions |
