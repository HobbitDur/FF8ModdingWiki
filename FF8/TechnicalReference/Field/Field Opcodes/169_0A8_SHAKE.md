---
layout: default
parent: Field Opcodes
title: 0A8_SHAKE
nav_order: 169
permalink: /technical-reference/field/field-opcodes/0a8-shake/
---

# SHAKE: shake the screen

Shakes the screen until [SHAKEOFF](../0a9-shakeoff/).

| | |
|---|---|
| **Opcode** | `0x0A8` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 206 times in 92 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X strength** | Size of the horizontal shake in pixels. 0 for none | `0` to `20`, mostly `0`, `4`, `1` |
| Stack 2 | **X period** | Frames for one swing | `0` to `120`, mostly `0`, `16`, `12` |
| Stack 3 | **Y strength** | Size of the vertical shake in pixels. 0 for none | `0` to `20`, mostly `2`, `3`, `4` |
| Stack 4 (top) | **Y period** | Frames for one swing | `0` to `30` |

## Description

Each swing has a different strength, up to the given one.

## Example

From `bvtr_1`:

```
PSHN_L 4   # X strength
PSHN_L 16  # X period
PSHN_L 2   # Y strength
PSHN_L 12  # Y period
SHAKE
```

## See also

[SHAKEOFF](../0a9-shakeoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHAKE` | 0x520BA0 | Opcode handler |
| `Field_ScreenShake_UpdateAxis` | 0x4765C0 | Computes the shake |
