---
layout: default
parent: Field Opcodes
title: 0F9_MAPFADEON
nav_order: 250
permalink: /technical-reference/field/field-opcodes/0f9-mapfadeon/
---

# MAPFADEON: fade on exit

The screen fades to black when the player leaves the field. This is the normal behaviour.

| | |
|---|---|
| **Opcode** | `0x0F9` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 13 times in 12 fields |

## Example

From `bcgate1a`:

```
MAPFADEON
```

## See also

[MAPFADEOFF](../0f8-mapfadeoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPFADEON` | 0x521CE0 | Opcode handler |
| `FIELD_NO_FADE_ON_EXIT` | 0x1CE4905 | 1 when there is no fade |
