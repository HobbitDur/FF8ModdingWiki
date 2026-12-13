---
layout: default
parent: Field Opcodes
title: 176_PREMAPJUMP2
nav_order: 375
permalink: /technical-reference/field/field-opcodes/176-premapjump2/
---

# PREMAPJUMP2: announce the next field

Does nothing on PC.

| | |
|---|---|
| **Opcode** | `0x176` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 534 times in 248 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Field** | Field ID, ignored on PC | `3` to `979` |

## Description

Scripts give it the field they are about to jump to. It was probably used to read that field from the disc ahead of time. Its original name is not in the executable: PREMAPJUMP2 is the name Deling gives it, after [PREMAPJUMP](../0e4-premapjump/). Older documentation calls it UNKNOWN17.

## Example

From `crtower1`:

```
PSHN_L 284  # Field
PREMAPJUMP2
```

## See also

[PREMAPJUMP](../0e4-premapjump/), [MAPJUMP3](../02a-mapjump3/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PREMAPJUMP2` | 0x5219F0 | Opcode handler |
