---
layout: default
parent: Field Opcodes
title: 08D_SUBMEMBER
nav_order: 142
permalink: /technical-reference/field/field-opcodes/08d-submember/
---

# SUBMEMBER: remove from the group

Makes a character unavailable and takes off what they have junctioned.

| | |
|---|---|
| **Opcode** | `0x08D` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 57 times in 11 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0` to `10`, mostly `5`, `2`, `3` |

## Description

The character is not taken out of the party of three: use [SUBPARTY](../087-subparty/) or [SETPARTY](../08a-setparty/) too.

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `test1`:

```
PSHN_L 5   # Character
SUBMEMBER
```

## See also

[ADDMEMBER](../08c-addmember/), [SUBPARTY](../087-subparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SUBMEMBER` | 0x51E710 | Opcode handler |
