---
layout: default
parent: Field Opcodes
title: 088_CHANGEPARTY
nav_order: 137
permalink: /technical-reference/field/field-opcodes/088-changeparty/
---

# CHANGEPARTY: replace a party member

Puts a character in a given place of the party, instead of whoever is there.

| | |
|---|---|
| **Opcode** | `0x088` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 32 times in 4 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Party slot** | 0, 1 or 2 | `0` (38% computed) |
| Stack 2 (top) | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0`, `1`, `2`, `3`, `4`, `5` |

## Description

Nothing happens if the character is already in the party.

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `gdtrain1`:

```
PSHN_L 0     # Party slot
PSHN_L 5     # Character
CHANGEPARTY
```

## See also

[SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CHANGEPARTY` | 0x51E350 | Opcode handler |
| `SG_PARTY_FIELD1` | 0x1CFE990 | Party in the field |
| `Stat_RefreshPartyAndGFData` | 0x495EF0 | Updates the stats |
