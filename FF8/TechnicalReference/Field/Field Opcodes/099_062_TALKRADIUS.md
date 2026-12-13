---
layout: default
parent: Field Opcodes
title: 062_TALKRADIUS
nav_order: 99
permalink: /technical-reference/field/field-opcodes/062-talkradius/
---

# TALKRADIUS: set talk distance

Sets how close the player must be to talk to this entity.

| | |
|---|---|
| **Opcode** | `0x062` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 303 times in 154 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Distance** | World units, measured from the edge of the player's push radius. 128 by default | `1` to `4000` |

## Example

From `bghall_6`:

```
PSHN_L 1    # Distance
TALKRADIUS
```

## See also

[TALKON](../057-talkon/), [ISTOUCH](../05b-istouch/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_TALKRADIUS` | 0x51EDD0 | Opcode handler |
