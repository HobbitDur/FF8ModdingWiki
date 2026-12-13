---
layout: default
parent: Field Opcodes
title: 114_COPYINFO
nav_order: 277
permalink: /technical-reference/field/field-opcodes/114-copyinfo/
---

# COPYINFO: copy the position of an entity

Moves this entity to the place of another one, with the same direction and speed.

| | |
|---|---|
| **Opcode** | `0x114` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 17 times in 5 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Entity** | ID of the entity to copy, pushed with [PSHAC](../013-pshac/) | entity IDs |

## Description

Used to replace one model with another during a scene.

## Example

From `efenter2`:

```
PSHAC 2   # Entity
COPYINFO
```

## See also

[PCOPYINFO](../115-pcopyinfo/), [GETINFO](../066-getinfo/), [SET3](../01e-set3/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_COPYINFO` | 0x51F0C0 | Opcode handler |
