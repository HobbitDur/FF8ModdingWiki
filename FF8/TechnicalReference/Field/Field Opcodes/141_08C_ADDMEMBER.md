---
layout: default
parent: Field Opcodes
title: 08C_ADDMEMBER
nav_order: 141
permalink: /technical-reference/field/field-opcodes/08c-addmember/
---

# ADDMEMBER: add to the group

Makes a character available. The party of three does not change.

| | |
|---|---|
| **Opcode** | `0x08C` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 500 times in 27 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0` to `10` |

## Description

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `bggate_1`:

```
PSHN_L 1   # Character
ADDMEMBER
```

## See also

[SUBMEMBER](../08d-submember/), [ADDPARTY](../086-addparty/), [PHSPOWER](../138-phspower/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ADDMEMBER` | 0x51E670 | Opcode handler |
