---
layout: default
parent: Field Opcodes
title: 087_SUBPARTY
nav_order: 136
permalink: /technical-reference/field/field-opcodes/087-subparty/
---

# SUBPARTY: remove from the party

Takes a character out of the party.

| | |
|---|---|
| **Opcode** | `0x087` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 93 times in 20 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7` |

## Description

Party members with 0 HP get 1 HP back.

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `bccent1a`:

```
PSHN_L 5  # Character
SUBPARTY
```

## See also

[ADDPARTY](../086-addparty/), [SUBMEMBER](../08d-submember/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SUBPARTY` | 0x51E270 | Opcode handler |
| `SG_PARTY_FIELD1` | 0x1CFE990 | Party in the field |
| `Stat_RefreshPartyAndGFData` | 0x495EF0 | Updates the stats |
