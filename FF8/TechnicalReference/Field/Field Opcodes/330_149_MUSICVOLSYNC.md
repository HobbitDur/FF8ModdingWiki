---
layout: default
parent: Field Opcodes
title: 149_MUSICVOLSYNC
nav_order: 330
permalink: /technical-reference/field/field-opcodes/149-musicvolsync/
---

# MUSICVOLSYNC: wait for the music volume

Does not wait on PC. It was meant to wait for the end of [MUSICVOLTRANS](../0c1-musicvoltrans/).

| | |
|---|---|
| **Opcode** | `0x149` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 89 times in 68 fields |

## Description

It waits while an engine function returns something other than 0. On PC this function always returns 0.

## Example

From `bchtl1a`:

```
MUSICVOLSYNC
```

## See also

[MUSICVOLTRANS](../0c1-musicvoltrans/), [MUSICVOLFADE](../0c2-musicvolfade/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICVOLSYNC` | 0x51FDC0 | Opcode handler |
| `return_0` | 0x46C040 | Empty function on PC |
