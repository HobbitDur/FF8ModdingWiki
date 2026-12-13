---
layout: default
parent: Field Opcodes
title: 13B_SETBAR
nav_order: 316
permalink: /technical-reference/field/field-opcodes/13b-setbar/
---

# SETBAR: set a gauge

Changes the value shown by a gauge.

| | |
|---|---|
| **Opcode** | `0x13B` |
| **Category** | Gauges |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 145 times in 31 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Gauge** | 0 or 1 | `0`, `1` |
| Stack 2 (top) | **Value** | New value | `5` to `120` (22% computed) |

## Description

Show the gauge first with [DISPBAR](../13c-dispbar/) or [BROKEN](../165-broken/).

## Example

From `tvglen3`:

```
PSHN_L 1    # Gauge
PSHN_L 120  # Value
SETBAR
```

## See also

[DISPBAR](../13c-dispbar/), [KILLBAR](../13d-killbar/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETBAR` | 0x529BF0 | Opcode handler |
| `Gauge_SetValue` | 0x4B7C90 | Updates the gauge |
