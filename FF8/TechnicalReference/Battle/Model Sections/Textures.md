---
title: Textures
layout: default
parent: Model file sections
permalink: /technical-reference/battle/model-sections/textures/
nav_order: 11
author: HobbitDur
---

1. TOC
{:toc}

## Textures

The textures of the model, as standard PlayStation [TIMs]({{site.baseurl}}/technical-reference/psx/tim-file-format).

![The four textures of Diablos, each with its palette of 256 colours]({{site.baseurl}}/assets/monster/textures.jpg)

### Header

| Offset          | Length            | Description                                  |
|-----------------|-------------------|----------------------------------------------|
| 0               | 4 bytes           | Number of TIMs (1 to 6 in the monsters)      |
| 4               | nbTIMs \* 4 bytes | TIM positions, from the start of the section |
| 4 + nbTIMs \* 4 | 4 bytes           | End offset (= section size)                  |
| 8 + nbTIMs \* 4 | Varies \* nbTIMs  | [TIMs](#tims)                                |

### TIMs

Every texture of the vanilla monsters has the same format: 128 x 128 pixels, 8 bits per pixel, one palette of 256 colours. Most monsters have two.

| Texture | Picture in VRAM (x, y) | Palette in VRAM (x, y) | TPage of the faces | CLUT of the faces | V of the faces |
|---------|------------------------|------------------------|--------------------|-------------------|----------------|
| 0       | 640, 0                 | 0, 224                 | `0xAA`             | `0x3800`          | 0 to 127       |
| 1       | 640, 128               | 0, 225                 | `0xAA`             | `0x3840`          | 128 to 255     |
| 2       | 704, 0                 | 0, 226                 | `0xAB`             | `0x3880`          | 0 to 127       |
| 3       | 704, 128               | 0, 227                 | `0xAB`             | `0x38C0`          | 128 to 255     |
| 4       | 768, 0                 | 0, 228                 | `0xAC`             | `0x3900`          | 0 to 127       |
| 5       | 768, 128               | 0, 229                 | `0xAC`             | `0x3940`          | 128 to 255     |

The faces of the [geometry](../model-geometry/) find their texture with their TPage and CLUT words.

### Where they go in the battle

The places written in the file are the ones of a monster that would be alone. When the monster loads, the game gives each TIM the first free **texture slot**, moves the TIM there, and corrects the TPage and CLUT of the faces the same way. Only the TIMs whose palette is at y = 224 to 239 and x < 256 are moved.

| Slots    | Used by                           |
|----------|-----------------------------------|
| 0 to 5   | The bodies of the party, two each |
| 6 to 11  | The monsters                      |
| 12 to 14 | The weapons                       |

The monsters of a fight share these six slots, and monsters of the same kind use the same textures. This is what limits how many different monsters can be together. When the six slots are full, the next textures go:

1. In the slots of the weapons, 12 to 14. They look right until the party appears: its weapons then replace them, and the monster shows pieces of a weapon.
2. All in the same place, which is also the one of slot 7. They overwrite each other, and a texture of another monster.

For example, with PuPu, both Fujin and Raijin (2 textures each), the staff of Raijin turns black as soon as Squall takes his gunblade.

The [dynamic textures](../dynamic-texture-data/) then change parts of these pictures during the battle.

### Reference (names & addresses)

FF8_EN.exe:

| Name                         | Address    | Role                                           |
|------------------------------|------------|------------------------------------------------|
| `BS_RelocateTimsToTexSlots`  | `0x507400` | Gives a slot to each TIM and moves it there    |
| `BS_RemapGeometryToTexSlots` | `0x507550` | Corrects the TPage and CLUT words of the faces |
