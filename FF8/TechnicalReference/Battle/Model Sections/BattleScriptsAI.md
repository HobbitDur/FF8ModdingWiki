---
title: Battle scripts / AI
layout: default
parent: Model file sections
permalink: /technical-reference/battle/model-sections/battle-scripts-ai/
nav_order: 8
author: HobbitDur
---

## Battle scripts/AI

| Offset | Length  | Description                |
|--------|---------|-----------------------------|
| 0      | 4 bytes | Number of sub-sections (always 3) |
| 4      | 4 bytes | Offset to AI sub-section   |
| 8      | 4 bytes | Offset to text offsets     |
| 12     | 4 bytes | Offset to text sub-section |

### AI

The offsets are from the start of the AI sub-section.

| Offset | Length  | Description                              |
|--------|---------|--------------------------------------------|
| 0      | 4 bytes | Offset to init code                      |
| 4      | 4 bytes | Offset to code executed at enemy's turn |
| 8      | 4 bytes | Offset to counterattack code             |
| 12     | 4 bytes | Offset to death code                     |
| 16     | 4 bytes | Offset to pre-counter code               |

The runtime interpreter and section dispatch are documented in [Enemy AI VM Runtime](../../enemy-ai-vm-runtime/). The per-opcode authoring reference
is [Battle Scripts](../../battle-scripts/).

### Texts

Text offsets is a list of text positions (2 bytes each) in the text sub-section. There is no count: the list goes on until the text sub-section. The number of a text in the scripts is its place in this list.
The texts are in [FF8 String]({{site.baseurl}}/technical-reference/miscellaneous/ff8-string/) format.
