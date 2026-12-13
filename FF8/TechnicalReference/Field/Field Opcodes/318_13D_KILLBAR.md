---
layout: default
parent: Field Opcodes
title: 13D_KILLBAR
nav_order: 318
permalink: /technical-reference/field/field-opcodes/13d-killbar/
---

# KILLBAR: remove a gauge

Removes a gauge from the screen.

| | |
|---|---|
| **Opcode** | `0x13D` |
| **Category** | Gauges |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 61 times in 39 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Gauge** | 0 or 1 | `0`, `1`, `2` |

## Example

From `bg2f_31`:

```
PSHN_L 1  # Gauge
KILLBAR
```

## See also

[DISPBAR](../13c-dispbar/), [BROKEN](../165-broken/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_KILLBAR` | 0x529E70 | Opcode handler |
| `Gauge_Remove` | 0x4B7C70 | Removes the gauge |
