---
layout: default
parent: Field Opcodes
title: 063_PUSHRADIUS
nav_order: 100
permalink: /technical-reference/field/field-opcodes/063-pushradius/
---

# PUSHRADIUS: set push distance

Sets the size of the entity for collisions and for its push script.

| | |
|---|---|
| **Opcode** | `0x063` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,301 times in 275 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Radius** | World units. 48 by default | `0` to `4000`, mostly `1`, `48`, `150` |

## Description

It is the collision radius: it also keeps other entities away, and is added to the distances of [MOVE](../03e-move/), [TALKRADIUS](../062-talkradius/) and [ISTOUCH](../05b-istouch/).

## Example

From `bccent_1`:

```
PSHN_L 1    # Radius
PUSHRADIUS
```

## See also

[PUSHON](../059-pushon/), [THROUGHON](../067-throughon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PUSHRADIUS` | 0x51EE00 | Opcode handler |
