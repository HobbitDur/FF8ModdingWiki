---
layout: default
parent: Field Opcodes
title: 150_KEYSIGNCHANGE
nav_order: 337
permalink: /technical-reference/field/field-opcodes/150-keysignchange/
---

# KEYSIGNCHANGE: change the key of the music

Does nothing on PC.

| | |
|---|---|
| **Opcode** | `0x150` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `test` |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Key** | Ignored | always `1` |

## Example

From `test`:

```
PSHN_L 1       # Key
KEYSIGNCHANGE
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_KEYSIGNCHANGE` | 0x51FBA0 | Opcode handler |
