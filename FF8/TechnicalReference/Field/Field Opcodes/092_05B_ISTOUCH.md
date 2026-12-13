---
layout: default
parent: Field Opcodes
title: 05B_ISTOUCH
nav_order: 92
permalink: /technical-reference/field/field-opcodes/05b-istouch/
---

# ISTOUCH: is another entity close

Tests whether another entity is close to this one.

| | |
|---|---|
| **Opcode** | `0x05B` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 1 if close, 0 if not |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 370 times in 49 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Entity** | ID of the other entity, pushed with [PSHAC](../013-pshac/) | entity IDs |

## Description

The two are close when the distance between them is less than the **talk radius of this entity** plus the push radius of the other one, with less than 128 units of height difference. If the other entity is not in the field, the result is 0.

## Example

From `cwwood1`:

```
PSHN_L 0  # Entity
ISTOUCH
```

## See also

[TALKRADIUS](../062-talkradius/), [PUSHRADIUS](../063-pushradius/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ISTOUCH` | 0x51ED80 | Opcode handler |
| `Field_Collision_IsEntityInTalkRange` | 0x47B460 | Compares the distance |
