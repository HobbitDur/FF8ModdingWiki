---
layout: default
parent: Field Opcodes
title: 08A_SETPARTY
nav_order: 139
permalink: /technical-reference/field/field-opcodes/08a-setparty/
---

# SETPARTY: set the party

Chooses the three members of the party.

| | |
|---|---|
| **Opcode** | `0x08A` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 568 times in 98 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Member 1** | Character ID of the leader, or 255 for nobody. See [ADDPARTY](../086-addparty/) for the list | `0`, `1`, `2`, `3`, `4`, `5`, `8`, `255` |
| Stack 2 | **Member 2** | Character ID, or 255 | `1` to `255`, mostly `1`, `255`, `3` |
| Stack 3 (top) | **Member 3** | Character ID, or 255 | `1` to `255`, mostly `255`, `5`, `3` |

## Description

Party members with 0 HP get 1 HP back. In battle, the leader takes the middle place.

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `bgmast_6`:

```
PSHN_L 3  # Member 1
PSHN_L 1  # Member 2
PSHN_L 5  # Member 3
SETPARTY
```

## See also

[ADDPARTY](../086-addparty/), [REFRESHPARTY](../089-refreshparty/), [SETPARTY2](../163-setparty2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETPARTY` | 0x51E400 | Opcode handler |
| `SG_PARTY_FIELD1` | 0x1CFE990 | Party in the field |
| `Stat_RefreshPartyAndGFData` | 0x495EF0 | Updates the stats |
