---
layout: default
parent: Field Opcodes
title: 133_SETPLACE
nav_order: 308
permalink: /technical-reference/field/field-opcodes/133-setplace/
---

# SETPLACE: set the place name

Sets the name of the place shown in the menu and on saved games.

| | |
|---|---|
| **Opcode** | `0x133` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 733 times in 717 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Place** | Place number | `64` to `249` |

## Description

Nearly every field sets it when it starts.

## Example

From `eccway11`:

```
PSHN_L 159  # Place
SETPLACE
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETPLACE` | 0x523200 | Opcode handler |
| `SG_PREVIEW_LOCATION_ID` | 0x1CFDC5C | Current place |
