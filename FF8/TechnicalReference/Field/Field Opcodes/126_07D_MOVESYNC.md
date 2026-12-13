---
layout: default
parent: Field Opcodes
title: 07D_MOVESYNC
nav_order: 126
permalink: /technical-reference/field/field-opcodes/07d-movesync/
---

# MOVESYNC: wait for the movement

Waits until the entity arrives, after a movement that does not wait.

| | |
|---|---|
| **Opcode** | `0x07D` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the entity arrives |
| **Used by the game** | 368 times in 113 fields |

## Description

Used after [RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/) and [RFMOVE](../07c-rfmove/).

## Example

From `bccent1a`:

```
MOVESYNC
```

## Notes

-   If the entity has never moved in this field, it waits forever.

## See also

[RMOVE](../078-rmove/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVESYNC` | 0x524600 | Opcode handler |
