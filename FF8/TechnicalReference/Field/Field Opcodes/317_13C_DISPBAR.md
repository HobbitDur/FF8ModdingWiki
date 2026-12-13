---
layout: default
parent: Field Opcodes
title: 13C_DISPBAR
nav_order: 317
permalink: /technical-reference/field/field-opcodes/13c-dispbar/
---

# DISPBAR: show a gauge

Shows a gauge, for example the health of the two fighters in Balamb Garden.

| | |
|---|---|
| **Opcode** | `0x13C` |
| **Category** | Gauges |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 1 field |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Gauge** | 0 or 1 | `0`, `1` |
| Stack 2 | **X** | Left of the gauge on the screen | `20`, `190` |
| Stack 3 | **Y** | Top of the gauge | always `200` |
| Stack 4 | **Style** | Drawing options. 2 shows changes at once instead of moving the gauge little by little | always `1` |
| Stack 5 | **Minimum** | Value of an empty gauge | always `0` |
| Stack 6 | **Maximum** | Value of a full gauge | always computed |
| Stack 7 (top) | **Value** | Value at the start | always `0` |

## Description

The gauge is 96 pixels wide. Use [BROKEN](../165-broken/) to choose the width.

## Example

From `bg2f_31`:

```
PSHN_L 1    # Gauge
PSHN_L 190  # X
PSHN_L 200  # Y
PSHN_L 1    # Style
PSHN_L 0    # Minimum
PSHM 356    # Maximum (read from variable 356)
PSHN_L 0    # Value
DISPBAR
```

## See also

[BROKEN](../165-broken/), [SETBAR](../13b-setbar/), [KILLBAR](../13d-killbar/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DISPBAR` | 0x529C40 | Opcode handler |
| `Gauge_Show` | 0x4B7D00 | Creates the gauge |
