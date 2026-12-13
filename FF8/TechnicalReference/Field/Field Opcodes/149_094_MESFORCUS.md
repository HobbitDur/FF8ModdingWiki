---
layout: default
parent: Field Opcodes
title: 094_MESFORCUS
nav_order: 149
permalink: /technical-reference/field/field-opcodes/094-mesforcus/
---

# MESFORCUS: choose the active window

Chooses which open window reacts to the buttons.

| | |
|---|---|
| **Opcode** | `0x094` |
| **Category** | Messages |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Window** | Message window, 0 to 7 | – |

## Notes

-   Message opcodes already do it for the window they open.
-   The spelling is the one of the executable.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MESFORCUS` | 0x5299F0 | Opcode handler |
