---
layout: default
parent: Field Opcodes
title: 08B_ISPARTY
nav_order: 140
permalink: /technical-reference/field/field-opcodes/08b-isparty/
---

# ISPARTY: is in the party

Tests whether a character is in the party.

| | |
|---|---|
| **Opcode** | `0x08B` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: place in the party (0, 1 or 2), or -1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,864 times in 220 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0` to `10`, mostly `1`, `3`, `4` |

## Example

From `bccent_1`:

```
PSHN_L 1  # Character
ISPARTY
```

## Notes

-   The place of the leader is 0. To test presence, check that the result is 0 or more, not that it is different from 0.

## See also

[ISMEMBER](../08e-ismember/), [GETPARTY](../11d-getparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ISPARTY` | 0x51E5E0 | Opcode handler |
