---
layout: default
parent: Field Opcodes
title: 05E_MAPJUMPOFF
nav_order: 95
permalink: /technical-reference/field/field-opcodes/05e-mapjumpoff/
---

# MAPJUMPOFF: disable exits

Prevents the player from leaving the field by walking through its exits.

| | |
|---|---|
| **Opcode** | `0x05E` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 28 times in 26 fields |

## Description

Only the [gateways]({{ site.baseurl }}/technical-reference/field/field-file-format/field-gateways/) of the field are disabled. Map jump opcodes still work. Exits are enabled again when a field loads.

## Example

From `bg2f_21`:

```
MAPJUMPOFF
```

## See also

[MAPJUMPON](../05d-mapjumpon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPJUMPOFF` | 0x521CC0 | Opcode handler |
| `FIELD_EXITS_DISABLED` | 0x1CE4902 | 1 when the exits are disabled |
| `Field_Walkmesh_MoveEntityStep` | 0x479C60 | Checks the exits when the player moves |
