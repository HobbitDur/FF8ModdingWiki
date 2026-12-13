---
layout: default
parent: Field Opcodes
title: 0F5_OFFSETSYNC
nav_order: 246
permalink: /technical-reference/field/field-opcodes/0f5-offsetsync/
---

# OFFSETSYNC: wait for the model offset

Waits until the model offset has finished moving.

| | |
|---|---|
| **Opcode** | `0x0F5` |
| **Category** | Model offset |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the movement ends |
| **Used by the game** | 5,336 times in 143 fields |

## Example

From `bcform1a`:

```
OFFSETSYNC
```

## Notes

-   After [DOFFSET](../0f0-doffset/), it waits forever.

## See also

[LOFFSET](../0f3-loffset/), [COFFSET](../0f4-coffset/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_OFFSETSYNC` | 0x526150 | Opcode handler |
