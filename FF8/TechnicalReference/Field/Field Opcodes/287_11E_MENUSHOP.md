---
layout: default
parent: Field Opcodes
title: 11E_MENUSHOP
nav_order: 287
permalink: /technical-reference/field/field-opcodes/11e-menushop/
---

# MENUSHOP: open a shop

Opens a shop.

| | |
|---|---|
| **Opcode** | `0x11E` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 37 times in 18 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Shop** | See the table below | `0` to `39` |

## Description

| Shop | Result |
|---|---|
| 0 to 20 | Item shop: the record with this number in [shop.bin]({{ site.baseurl }}/technical-reference/menu/shop-shopbin/) |
| 32 to 42 | Junk Shop, where weapons are upgraded. They all open the same menu |
| 21 to 31, 43 to 51 | Not used: they open item shop 0 |

The menu converts the number with the table `SHOP_ID_REMAP_TABLE`, which holds 52 values. The script goes on when the player leaves the menu.

## Example

From `bgmon_4`:

```
PSHN_L 16  # Shop
MENUSHOP
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUSHOP` | 0x521D60 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
| `SHOP_ID_REMAP_TABLE` | 0xB88918 | Converts the shop number |
| `Menu_Prog11_ShopMenu_Init` | 0x4EDA40 | Opens an item shop |
| `Menu_Prog12_JunkShop_Init` | 0x4EA4D0 | Opens the Junk Shop |
