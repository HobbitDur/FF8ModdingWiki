---
layout: default
parent: Field Opcodes
title: 09F_SETGETA
nav_order: 160
permalink: /technical-reference/field/field-opcodes/09f-setgeta/
---

# SETGETA: set the model height

Stores a height offset for the model. No visible effect was found on PC.

| | |
|---|---|
| **Opcode** | `0x09F` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,875 times in 552 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Height** | 17 by default | `0` to `255` |

## Description

*Geta* are Japanese raised sandals: the value was probably meant to raise the model from the ground. The PC version writes it in the model data, but nothing that reads it was found in the model code. To move the model, use [DOFFSET](../0f0-doffset/).

## Example

From `bcform1a`:

```
PSHN_L 240  # Height
SETGETA
```

## See also

[SETROOTTRANS](../0a0-setroottrans/), [DOFFSET](../0f0-doffset/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETGETA` | 0x526C30 | Opcode handler |
