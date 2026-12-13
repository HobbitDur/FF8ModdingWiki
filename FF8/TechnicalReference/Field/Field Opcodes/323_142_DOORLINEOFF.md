---
layout: default
parent: Field Opcodes
title: 142_DOORLINEOFF
nav_order: 323
permalink: /technical-reference/field/field-opcodes/142-doorlineoff/
---

# DOORLINEOFF: turn the door off

The door no longer opens when the player comes close.

| | |
|---|---|
| **Opcode** | `0x142` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 168 times in 126 fields |

## Description

For door entities only, the ones linked to the door triggers of the [.inf file]({{ site.baseurl }}/technical-reference/field/field-file-format/field-gateways/). Used for locked doors.

## Example

From `bccent1a`:

```
DOORLINEOFF
```

## See also

[DOORLINEON](../143-doorlineon/), [IDLOCK](../01f-idlock/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DOORLINEOFF` | 0x51DD40 | Opcode handler |
| `Field_Collision_CheckInfDoorTriggers` | 0x47B610 | Tests the door triggers |
