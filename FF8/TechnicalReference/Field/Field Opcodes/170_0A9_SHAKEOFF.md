---
layout: default
parent: Field Opcodes
title: 0A9_SHAKEOFF
nav_order: 170
permalink: /technical-reference/field/field-opcodes/0a9-shakeoff/
---

# SHAKEOFF: stop shaking

Stops [SHAKE](../0a8-shake/). The current swing ends first.

| | |
|---|---|
| **Opcode** | `0x0A9` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 198 times in 83 fields |

## Example

From `bgmast_1`:

```
SHAKEOFF
```

## See also

[SHAKE](../0a8-shake/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHAKEOFF` | 0x520C20 | Opcode handler |
| `Field_ScreenShake_UpdateAxis` | 0x4765C0 | Computes the shake |
