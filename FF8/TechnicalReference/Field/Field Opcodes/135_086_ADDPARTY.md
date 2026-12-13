---
layout: default
parent: Field Opcodes
title: 086_ADDPARTY
nav_order: 135
permalink: /technical-reference/field/field-opcodes/086-addparty/
---

# ADDPARTY: add to the party

Puts a character in the first free place of the party.

| | |
|---|---|
| **Opcode** | `0x086` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 136 times in 24 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0` to `10` |

## Description

The character also becomes a member of the group, as with [ADDMEMBER](../08c-addmember/). If they are already in the party or the party is full, the party does not change.

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `bchtl_1`:

```
PSHN_L 1  # Character
ADDPARTY
```

## See also

[SUBPARTY](../087-subparty/), [SETPARTY](../08a-setparty/), [REFRESHPARTY](../089-refreshparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ADDPARTY` | 0x51E160 | Opcode handler |
| `SG_PARTY_FIELD1` | 0x1CFE990 | Party in the field |
| `Stat_RefreshPartyAndGFData` | 0x495EF0 | Updates the stats |
