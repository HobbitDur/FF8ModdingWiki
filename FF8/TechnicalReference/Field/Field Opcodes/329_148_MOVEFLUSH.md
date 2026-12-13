---
layout: default
parent: Field Opcodes
title: 148_MOVEFLUSH
nav_order: 329
permalink: /technical-reference/field/field-opcodes/148-moveflush/
---

# MOVEFLUSH: cancel the interrupted movement

Forgets the movement this script has interrupted, then stops the script like [HALT](../01c-halt/).

| | |
|---|---|
| **Opcode** | `0x148` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Never continues: the script stays on this instruction |
| **Used by the game** | 6 times in 1 field |

## Description

When a talk or push script interrupts a walking entity, [RET](../006-ret/) normally makes it walk again. With this opcode it does not.

## Example

From `fhpanel1`:

```
MOVEFLUSH
```

## Notes

-   Only used in `fhpanel1`.

## See also

[HALT](../01c-halt/), [RET](../006-ret/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVEFLUSH` | 0x5247E0 | Opcode handler |
