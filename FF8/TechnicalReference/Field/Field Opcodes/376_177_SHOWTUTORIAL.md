---
layout: default
parent: Field Opcodes
title: 177_SHOWTUTORIAL
nav_order: 376
permalink: /technical-reference/field/field-opcodes/177-showtutorial/
---

# SHOWTUTORIAL: show a tutorial

Shows one tutorial, such as the explanation of junctions.

| | |
|---|---|
| **Opcode** | `0x177` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 13 times in 8 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Tutorial** | Tutorial number | `0` to `8`, mostly `0`, `8`, `2` |

## Description

The script goes on when the player leaves the menu.

## Example

From `ggview2`:

```
PSHN_L 8      # Tutorial
SHOWTUTORIAL
```

## Notes

-   Its original name is not in the executable: see [where the names come from](../#how-to-read-a-page). Deling calls it TUTO and accepts both names.

## See also

[MENUTUTO](../15a-menututo/), [MENUTIPS](../156-menutips/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHOWTUTORIAL` | 0x522030 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
