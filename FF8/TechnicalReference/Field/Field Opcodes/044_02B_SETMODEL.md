---
layout: default
parent: Field Opcodes
title: 02B_SETMODEL
nav_order: 44
permalink: /technical-reference/field/field-opcodes/02b-setmodel/
---

# SETMODEL: set model

Chooses the 3D model of the entity.

| | |
|---|---|
| **Opcode** | `0x02B` |
| **Category** | Model |
| **Inline argument** | Model |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7,633 times in 881 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Model** | Index of the model in the `chara.one` of the field, from 0. -1 means no model | `0` to `24` |

## Description

Use it in the first script of the entity: models are loaded once, when the field starts.

## Example

From `bccent12`:

```
SETMODEL 0  # Model
```

## See also

[BASEANIME](../02c-baseanime/), [SETPC](../051-setpc/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETMODEL` | 0x51D8F0 | Opcode handler |
