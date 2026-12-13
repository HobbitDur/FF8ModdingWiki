---
layout: default
parent: Field Opcodes
title: 166_DISABLEANGELO
nav_order: 359
permalink: /technical-reference/field/field-opcodes/166-disableangelo/
---

# DISABLEANGELO: Angelo on or off

Prevents Angelo from taking part in battles, or allows it again.

| | |
|---|---|
| **Opcode** | `0x166` |
| **Category** | GF and story unlocks |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3 times in 3 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Disabled** | 1 disables Angelo, 0 enables it | `0`, `1` |

## Description

Used when Rinoa goes to space without her dog.

## Example

From `escouse1`:

```
PSHN_L 1       # Disabled
DISABLEANGELO
```

## Notes

-   Its original name is not in the executable: see [where the names come from](../#how-to-read-a-page). Deling calls it ANGELODISABLE and accepts both names.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DISABLE_ANGELO` | 0x529EB0 | Opcode handler |
| `disableAngelo` | 0x56DAC0 | Disables Angelo |
| `enableAngelo` | 0x56DAD0 | Enables Angelo |
