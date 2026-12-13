---
layout: default
parent: Field Opcodes
title: 175_SETDRAWPOINTID
nav_order: 374
permalink: /technical-reference/field/field-opcodes/175-setdrawpointid/
---

# SETDRAWPOINTID: set the ID of the draw point

Tells which draw point is in this field, so that the swirl shows its state.

| | |
|---|---|
| **Opcode** | `0x175` |
| **Category** | Draw points and magic |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 130 times in 128 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Draw point** | Draw point ID, from 1. Same value as for [DRAWPOINT](../137-drawpoint/) | `1` to `117` |

## Description

Two draw points with the same ID share the same state: emptying one empties the other.

## Example

From `edview1`:

```
PSHN_L 59       # Draw point
SETDRAWPOINTID
```

## See also

[SETDRAWPOINT](../155-setdrawpoint/), [DRAWPOINT](../137-drawpoint/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETDRAWPOINTID` | 0x5230A0 | Opcode handler |
