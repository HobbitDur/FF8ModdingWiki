---
layout: default
parent: Field Opcodes
title: 129_MENUNAME
nav_order: 298
permalink: /technical-reference/field/field-opcodes/129-menuname/
---

# MENUNAME: name a character or a GF

Opens the screen where the player chooses a name. For a GF, the party also receives it.

| | |
|---|---|
| **Opcode** | `0x129` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 257 times in 22 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Name** | See the table below | `0` to `20`, mostly `3`, `4`, `5` |

## Description

| Value | Name | Value | Name | Value | Name |
|---|---|---|---|---|---|
| 0 | Squall | 7 | Brothers | 14 | Bahamut |
| 1 | Rinoa | 8 | Carbuncle | 15 | Doomtrain |
| 2 | Angelo | 9 | Diablos | 16 | Cactuar |
| 3 | Quezacotl | 10 | Leviathan | 17 | Tonberry |
| 4 | Shiva | 11 | Pandemona | 18 | Eden |
| 5 | Ifrit | 12 | Cerberus | 19 | Boko |
| 6 | Siren | 13 | Alexander | 20 | Griever |

The script goes on when the player leaves the menu.

## Example

From `bggate_1`:

```
PSHN_L 3  # Name
MENUNAME
```

## Notes

-   8 and 9, then 14 and 15, are in a different order from the [GF list]({{ site.baseurl }}/technical-reference/list/gf/).

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUNAME` | 0x521DA0 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
| `setGFObtainedInSaveGame` | 0x47E480 | Gives the GF |
