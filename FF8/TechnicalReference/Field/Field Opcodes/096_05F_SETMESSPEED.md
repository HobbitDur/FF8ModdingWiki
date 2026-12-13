---
layout: default
parent: Field Opcodes
title: 05F_SETMESSPEED
nav_order: 96
permalink: /technical-reference/field/field-opcodes/05f-setmesspeed/
---

# SETMESSPEED: set message speed

Sets the speed of the text of a window.

| | |
|---|---|
| **Opcode** | `0x05F` |
| **Category** | Messages |
| **Inline argument** | none |
| **Stack** | reads 2, pops nothing (bug, see Notes) |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 1 field |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Window** | Message window, 0 to 7 | `0`, `1` |
| Stack 2 (top) | **Speed** | Higher is faster | always `6144` |

## Description

The normal speed comes from the player's settings and is set again when a field loads.

## Example

From `rgcock3`:

```
PSHN_L 1     # Window
PSHN_L 6144  # Speed
SETMESSPEED
```

## Notes

-   **Bug:** the handler reads its two values but leaves them on the stack. They stay there until the script ends. Tools such as Deling count it as popping nothing, so the two values still show as its arguments.
-   The early demo script `logo` uses it too, as `PSHN_L 0`, `PSHN_L 4096`, SETMESSPEED.
-   The game only uses it in the Ragnarok scene where the dialogue goes on by itself.

## See also

[MESMODE](../106-mesmode/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETMESSPEED` | 0x528E10 | Opcode handler |
