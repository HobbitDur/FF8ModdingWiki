---
layout: default
parent: Field Opcodes
title: 0F8_MAPFADEOFF
nav_order: 249
permalink: /technical-reference/field/field-opcodes/0f8-mapfadeoff/
---

# MAPFADEOFF: no fade on exit

The screen does not fade to black the next time the player leaves the field.

| | |
|---|---|
| **Opcode** | `0x0F8` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 105 times in 86 fields |

## Description

Used when two fields must follow each other without a cut. The setting goes back to normal when the next field starts.

## Example

From `bccent_1`:

```
MAPFADEOFF
```

## See also

[MAPFADEON](../0f9-mapfadeon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPFADEOFF` | 0x521CD0 | Opcode handler |
| `FIELD_NO_FADE_ON_EXIT` | 0x1CE4905 | 1 when there is no fade |
