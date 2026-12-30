---
layout: default
title: World Map Encounters
parent: WorldMap
permalink: /technical-reference/worldmap/world-map-encounters/
author: HobbitDur
---

### W.I.P.

The World Map is divided in _Regions_, and each _Region_ is made up of different _Ground IDs_.  
For each _Ground ID_, wmset section 0 gives a `group_id`, and section 3 holds the 8 encounter slots of that group (section 2 holds its encounter rate). Slots are picked with a fixed weight table out of 256: slot 0 = 38, slots 1-3 = 37 each, slots 4-5 = 36 each, slot 6 = 24, slot 7 = 11. The Rarity column groups them as common (slots 0-3), medium (slots 4-5) and rare (slots 6-7); slots 4-5 are almost as likely as slots 0-3. If the picked encounter is the same as the previous world-map encounter, the slot is rolled once more.  
These 8 slots each contain an [EncounterID](../../battle/encounter-codes/), these IDs are used to load the correct encounter from [scene.out](../../battle/battle-structure-sceneout/).  
The following is a list of all the possible encounters in FF8's World Map.

World-map random encounters are selected by `WM_Encounter_wm123456`, called from `FFWorldDirector`. Encounters are blocked by Enc-None, most vehicle states, lack of movement, and some terrain ids (27 and 28). While moving, `WM_ENC_METER` increases by 16 each frame, or 4 with Enc-Half. When it exceeds 256, the world map uses `Encounter_RandomRollArray` with the current step/cycle bonus and terrain encounter rate to decide whether an encounter triggers. The selected scene id is handed to the battle module through `WM_PENDING_MODULE_ID = 3` and `WM_PENDING_SCENE_LO/HI`. See [Encounter Trigger Runtime](../../battle/encounter-trigger-runtime/) for the full runtime flow.

1. TOC
{:toc}

# Balamb

## Balamb Region (Region ID 0)

### Grasslands (Ground ID 6)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 514          | Bite Bug    | Common |
| 514          | Bite Bug    | Common |
| 514          | Bite Bug    | Common |
| 512          | 2 Bite Bug  | Common |
| 512          | 2 Bite Bug  | Medium |
| 520          | Glacial Eye | Medium |
| 513          | 3 Bite Bug  | Rare   |
| 513          | 3 Bite Bug  | Rare   |

### Forest (Ground ID 0)
{: .no_toc }

Uses the same group as Grasslands (Ground ID 6), `group_id` 0.

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 514          | Bite Bug    | Common |
| 514          | Bite Bug    | Common |
| 514          | Bite Bug    | Common |
| 512          | 2 Bite Bug  | Common |
| 512          | 2 Bite Bug  | Medium |
| 520          | Glacial Eye | Medium |
| 513          | 3 Bite Bug  | Rare   |
| 513          | 3 Bite Bug  | Rare   |

### Forest (Ground ID 4)
{: .no_toc }

| Encounter ID | Description                 | Rarity |
|--------------|-----------------------------|--------|
| 515          | Caterchipillar              | Common |
| 515          | Caterchipillar              | Common |
| 515          | Caterchipillar              | Common |
| 515          | Caterchipillar              | Common |
| 516          | Caterchipillar + 2 Bite Bug | Medium |
| 516          | Caterchipillar + 2 Bite Bug | Medium |
| 521          | T-Rexaur                    | Rare   |
| 521          | T-Rexaur                    | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description      | Rarity |
|--------------|------------------|--------|
| 517          | 2 Fastitocalon-F | Common |
| 517          | 2 Fastitocalon-F | Common |
| 517          | 2 Fastitocalon-F | Common |
| 517          | 2 Fastitocalon-F | Common |
| 517          | 2 Fastitocalon-F | Medium |
| 517          | 2 Fastitocalon-F | Medium |
| 517          | 2 Fastitocalon-F | Rare   |
| 517          | 2 Fastitocalon-F | Rare   |

### Next to Mountains (Ground ID 24)
{: .no_toc }

| Encounter ID | Description   | Rarity |
|--------------|---------------|--------|
| 518          | Glacial Eye   | Common |
| 518          | Glacial Eye   | Common |
| 518          | Glacial Eye   | Common |
| 518          | Glacial Eye   | Common |
| 518          | Glacial Eye   | Medium |
| 519          | 2 Glacial Eye | Medium |
| 519          | 2 Glacial Eye | Rare   |
| 519          | 2 Glacial Eye | Rare   |

# Centra

## Centra (Region ID 7)

### Forest (Ground ID 3)
{: .no_toc }

| Encounter ID | Description              | Rarity |
|--------------|--------------------------|--------|
| 640          | Blitz                    | Common |
| 641          | Grand Mantis             | Common |
| 639          | Death Claw               | Common |
| 644          | Blitz + Geezard          | Common |
| 643          | Grand Mantis + 2 Geezard | Medium |
| 643          | Grand Mantis + 2 Geezard | Medium |
| 642          | Ruby Dragon              | Rare   |
| 640          | Blitz                    | Rare   |

### Dirt (Ground ID 7)
{: .no_toc }

| Encounter ID | Description         | Rarity |
|--------------|---------------------|--------|
| 636          | Jelleye             | Common |
| 636          | Jelleye             | Common |
| 636          | Jelleye             | Common |
| 637          | 2 Jelleye           | Common |
| 637          | 2 Jelleye           | Medium |
| 637          | 2 Jelleye           | Medium |
| 638          | Jelleye + 2 Geezard | Rare   |
| 638          | Jelleye + 2 Geezard | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description                     | Rarity |
|--------------|---------------------------------|--------|
| 645          | 3 Fastitocalon-F                | Common |
| 645          | 3 Fastitocalon-F                | Common |
| 645          | 3 Fastitocalon-F                | Common |
| 646          | 2 Fastitocalon-F + Fastitocalon | Common |
| 646          | 2 Fastitocalon-F + Fastitocalon | Medium |
| 646          | 2 Fastitocalon-F + Fastitocalon | Medium |
| 647          | Fastitocalon-F + 2 Fastitocalon | Rare   |
| 647          | Fastitocalon-F + 2 Fastitocalon | Rare   |

### Next to Mountains (Ground ID 16)
{: .no_toc }

| Encounter ID | Description    | Rarity |
|--------------|----------------|--------|
| 649          | Jelleye        | Common |
| 649          | Jelleye        | Common |
| 649          | Jelleye        | Common |
| 649          | Jelleye        | Common |
| 648          | Jelleye, Blitz | Medium |
| 648          | Jelleye, Blitz | Medium |
| 648          | Jelleye, Blitz | Rare   |
| 648          | Jelleye, Blitz | Rare   |

# Esthar

## Esthar (Region ID 10)

### Top of Plateau (Ground ID 14)
{: .no_toc }

| Encounter ID | Description                         | Rarity |
|--------------|-------------------------------------|--------|
| 713          | Forbidden                           | Common |
| 713          | Forbidden                           | Common |
| 713          | Forbidden                           | Common |
| 714          | Cockatrice + Forbidden + Cockatrice | Common |
| 714          | Cockatrice + Forbidden + Cockatrice | Medium |
| 715          | Ruby Dragon + Cockatrice            | Medium |
| 715          | Ruby Dragon + Cockatrice            | Rare   |
| 715          | Ruby Dragon + Cockatrice            | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 716          | Mesmerize   | Common |
| 716          | Mesmerize   | Common |
| 716          | Mesmerize   | Common |
| 717          | 2 Mesmerize | Common |
| 717          | 2 Mesmerize | Medium |
| 718          | 3 Mesmerize | Medium |
| 719          | Malboro     | Rare   |
| 718          | 3 Mesmerize | Rare   |

### Esthar Streets (Ground ID 12)
{: .no_toc }

| Encounter ID | Description                    | Rarity |
|--------------|--------------------------------|--------|
| 724          | Bite Bug                       | Common |
| 724          | Bite Bug                       | Common |
| 720          | Gayla                          | Common |
| 720          | Gayla                          | Common |
| 722          | Glacial Eye                    | Medium |
| 722          | Glacial Eye                    | Medium |
| 721          | 2 Bite Bug                     | Rare   |
| 723          | Gayla + Glacial Eye + Bite Bug | Rare   |

### Next to Mountains (Ground ID 16)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 725          | Caterchipillar         | Common |
| 725          | Caterchipillar         | Common |
| 725          | Caterchipillar         | Common |
| 664          | Gayla + Glacial Eye    | Common |
| 664          | Gayla + Glacial Eye    | Medium |
| 665          | Bite Bug + Glacial Eye | Medium |
| 726          | Hexadragon             | Rare   |
| 726          | Hexadragon             | Rare   |

### Dirt (red sky) (Ground ID 25)
{: .no_toc }

Shared with Ground ID 7 above, identical `group_id` 81.

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 716          | Mesmerize   | Common |
| 716          | Mesmerize   | Common |
| 716          | Mesmerize   | Common |
| 717          | 2 Mesmerize | Common |
| 717          | 2 Mesmerize | Medium |
| 718          | 3 Mesmerize | Medium |
| 719          | Malboro     | Rare   |
| 718          | 3 Mesmerize | Rare   |

### After the Lunar Cry
{: .no_toc }

When the world-map state is 4 (the red-sky state after the Lunar Cry), every group from 80 upward is read from wmset section 5 instead of section 3, and groups 81 to 83 also take their encounter rate from section 4 (8 instead of 2). Only Esthar uses these groups. Group 80 (Top of Plateau, Ground ID 14) has the same eight IDs in both sections, so only the following grounds change:

| Ground ID | `group_id` | Normal IDs (section 3)                 | After the Lunar Cry (section 5)        |
|-----------|------------|----------------------------------------|----------------------------------------|
| 7, 25     | 81         | 716, 716, 716, 717, 717, 718, 719, 718 | 732, 727, 728, 728, 729, 730, 731, 727 |
| 12        | 82         | 724, 724, 720, 720, 722, 722, 721, 723 | 733, 734, 734, 735, 736, 737, 738, 733 |
| 16        | 83         | 725, 725, 725, 664, 664, 665, 726, 726 | 739, 739, 739, 739, 741, 741, 740, 740 |

### Badlands and Dirt after the Lunar Cry (Ground IDs 7 and 25)
{: .no_toc }

| Encounter ID | Description  | Rarity |
|--------------|--------------|--------|
| 732          | Behemoth     | Common |
| 727          | Imp          | Common |
| 728          | Torama       | Common |
| 728          | Torama       | Common |
| 729          | Imp + Torama | Medium |
| 730          | 3 Imp        | Medium |
| 731          | Iron Giant   | Rare   |
| 727          | Imp          | Rare   |

### Esthar Streets after the Lunar Cry (Ground ID 12)
{: .no_toc }

| Encounter ID | Description    | Rarity |
|--------------|----------------|--------|
| 733          | Turtapod       | Common |
| 734          | Imp + Turtapod | Common |
| 734          | Imp + Turtapod | Common |
| 735          | 2 Imp          | Common |
| 736          | 2 Torama       | Medium |
| 737          | Iron Giant     | Medium |
| 738          | Elnoyle        | Rare   |
| 733          | Turtapod       | Rare   |

### Next to Mountains after the Lunar Cry (Ground ID 16)
{: .no_toc }

| Encounter ID | Description         | Rarity |
|--------------|---------------------|--------|
| 739          | 2 Turtapod          | Common |
| 739          | 2 Turtapod          | Common |
| 739          | 2 Turtapod          | Common |
| 739          | 2 Turtapod          | Common |
| 741          | 2 Turtapod + Torama | Medium |
| 741          | 2 Turtapod + Torama | Medium |
| 740          | Behemoth            | Rare   |
| 740          | Behemoth            | Rare   |

## North Esthar (Region ID 11)

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description                     | Rarity |
|--------------|---------------------------------|--------|
| 586          | Fastitocalon-F                  | Common |
| 586          | Fastitocalon-F                  | Common |
| 744          | Fastitocalon-F + Fastitocalon   | Common |
| 744          | Fastitocalon-F + Fastitocalon   | Common |
| 646          | 2 Fastitocalon-F + Fastitocalon | Medium |
| 646          | 2 Fastitocalon-F + Fastitocalon | Medium |
| 647          | Fastitocalon-F + 2 Fastitocalon | Rare   |
| 647          | Fastitocalon-F + 2 Fastitocalon | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 653          | Gayla                  | Common |
| 658          | Glacial Eye + Bite Bug | Common |
| 654          | Bite Bug               | Common |
| 654          | Bite Bug               | Common |
| 655          | Glacial Eye            | Medium |
| 656          | 2 Bite Bug + Gayla     | Medium |
| 657          | Gayla + Glacial Eye    | Rare   |
| 653          | Gayla                  | Rare   |

### Next to Mountains (Ground ID 16)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 627          | Gayla                  | Common |
| 665          | Glacial Eye + Bite Bug | Common |
| 665          | Glacial Eye + Bite Bug | Common |
| 665          | Glacial Eye + Bite Bug | Common |
| 627          | Gayla                  | Medium |
| 664          | Gayla + Glacial Eye    | Medium |
| 664          | Gayla + Glacial Eye    | Rare   |
| 664          | Gayla + Glacial Eye    | Rare   |

### Tundra (Ground ID 18)
{: .no_toc }

Shared with _Region ID 8_ (identical `group_id` 52 to Trabia Region's Frozen Grasslands table).

| Encounter ID | Description                  | Rarity |
|--------------|------------------------------|--------|
| 622          | Mesmerize                    | Common |
| 622          | Mesmerize                    | Common |
| 622          | Mesmerize                    | Common |
| 623          | 2 Mesmerize                  | Common |
| 623          | 2 Mesmerize                  | Medium |
| 623          | 2 Mesmerize                  | Medium |
| 624          | Bite Bug + Gayla + Mesmerize | Rare   |
| 624          | Bite Bug + Gayla + Mesmerize | Rare   |

### Tundra Next to Mountains (Ground ID 23)
{: .no_toc }

Shared with _Region ID 8_ (identical `group_id` 53 to Trabia Region's "Next to Frozen Mountains on Frozen Grasslands" table).

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 625          | Gayla       | Common |
| 625          | Gayla       | Common |
| 625          | Gayla       | Common |
| 625          | Gayla       | Common |
| 626          | 2 Gayla     | Medium |
| 626          | 2 Gayla     | Medium |
| 626          | 2 Gayla     | Rare   |
| 626          | 2 Gayla     | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

Shared with _Region ID 18_.

| Encounter ID | Description  | Rarity |
|--------------|--------------|--------|
| 666          | Cockatrice   | Common |
| 666          | Cockatrice   | Common |
| 666          | Cockatrice   | Common |
| 667          | 2 Cockatrice | Common |
| 667          | 2 Cockatrice | Medium |
| 667          | 2 Cockatrice | Medium |
| 668          | Hexadragon   | Rare   |
| 668          | Hexadragon   | Rare   |

### Grandidi Forest (Ground ID 2)
{: .no_toc }

Shared with _Region ID 18_ (Ground ID 0 there, identical `group_id` 62).

| Encounter ID | Description                | Rarity |
|--------------|----------------------------|--------|
| 659          | 3 Mesmerize                | Common |
| 660          | Mesmerize + Caterchipillar | Common |
| 660          | Mesmerize + Caterchipillar | Common |
| 661          | Cockatrice + Forbidden     | Common |
| 661          | Cockatrice + Forbidden     | Medium |
| 662          | Malboro                    | Medium |
| 663          | Hexadragon                 | Rare   |
| 659          | 3 Mesmerize                | Rare   |

## Esthar Southern Island (Region ID 12)

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description                                 | Rarity |
|--------------|---------------------------------------------|--------|
| 543          | 3 Fastitocalon-F                            | Common |
| 543          | 3 Fastitocalon-F                            | Common |
| 586          | Fastitocalon-F                              | Common |
| 586          | Fastitocalon-F                              | Common |
| 650          | Adamantoise                                 | Medium |
| 651          | Fastitocalon-F + Fastitocalon + Adamantoise | Medium |
| 548          | 2 Adamantoise                               | Rare   |
| 647          | Fastitocalon-F + 2 Fastitocalon             | Rare   |

### Desert (Ground ID 8)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 677          | Cactuar                | Common |
| 677          | Cactuar                | Common |
| 678          | 2 Cactuar              | Common |
| 678          | 2 Cactuar              | Common |
| 679          | Abyss Worm             | Medium |
| 680          | 2 Cactuar + Abyss Worm | Medium |
| 681          | Chimera                | Rare   |
| 680          | 2 Cactuar + Abyss Worm | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description          | Rarity |
|--------------|----------------------|--------|
| 636          | Jelleye              | Common |
| 674          | Blitz                | Common |
| 674          | Blitz                | Common |
| 636          | Jelleye              | Common |
| 676          | Grand Mantis         | Medium |
| 676          | Grand Mantis         | Medium |
| 675          | Blitz + Grand Mantis | Rare   |
| 675          | Blitz + Grand Mantis | Rare   |

### Forest (Ground ID 3)
{: .no_toc }

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 684          | Bomb                  | Common |
| 684          | Bomb                  | Common |
| 685          | 2 Bomb                | Common |
| 682          | 2 Grand Mantis        | Common |
| 683          | 2 Jelleye + Blitz     | Medium |
| 682          | 2 Grand Mantis        | Medium |
| 686          | 2 Bomb + Grand Mantis | Rare   |
| 687          | Ruby Dragon + Blitz   | Rare   |

### Next to Mountains (Ground ID 16)
{: .no_toc }

| Encounter ID | Description          | Rarity |
|--------------|----------------------|--------|
| 688          | Grand Mantis         | Common |
| 688          | Grand Mantis         | Common |
| 688          | Grand Mantis         | Common |
| 688          | Grand Mantis         | Common |
| 689          | Blitz + Grand Mantis | Medium |
| 689          | Blitz + Grand Mantis | Medium |
| 689          | Blitz + Grand Mantis | Rare   |
| 689          | Blitz + Grand Mantis | Rare   |

## South Esthar (Region ID 13)

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description      | Rarity |
|--------------|------------------|--------|
| 669          | Jelleye          | Common |
| 669          | Jelleye          | Common |
| 670          | Bomb             | Common |
| 670          | Bomb             | Common |
| 671          | 2 Bomb           | Medium |
| 672          | 2 Jelleye        | Medium |
| 673          | 2 Jelleye + Bomb | Rare   |
| 669          | Jelleye          | Rare   |

## Cactaur Island (Region ID 14)

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 706          | Cactuar     | Common |
| 706          | Cactuar     | Common |
| 706          | Cactuar     | Common |
| 707          | 2 Cactuar   | Common |
| 707          | 2 Cactuar   | Medium |
| 707          | 2 Cactuar   | Medium |
| 708          | 3 Cactuar   | Rare   |
| 708          | 3 Cactuar   | Rare   |

### Desert (Ground ID 8)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 709          | 2 Cactuar   | Common |
| 709          | 2 Cactuar   | Common |
| 709          | 2 Cactuar   | Common |
| 710          | 3 Cactuar   | Common |
| 710          | 3 Cactuar   | Medium |
| 710          | 3 Cactuar   | Medium |
| 711          | 4 Cactuar   | Rare   |
| 711          | 4 Cactuar   | Rare   |

## Island Closest to Heaven (Region ID 18)

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 690          | Malboro     | Common |
| 690          | Malboro     | Common |
| 691          | Ochu        | Common |
| 691          | Ochu        | Common |
| 692          | Chimera     | Medium |
| 692          | Chimera     | Medium |
| 693          | Tri-Face    | Rare   |
| 693          | Tri-Face    | Rare   |

### Forest (Ground ID 0)
{: .no_toc }

Shared with _Region ID 11_ (Ground ID 2 there, identical `group_id` 62).

| Encounter ID | Description                | Rarity |
|--------------|----------------------------|--------|
| 659          | 3 Mesmerize                | Common |
| 660          | Mesmerize + Caterchipillar | Common |
| 660          | Mesmerize + Caterchipillar | Common |
| 661          | Cockatrice + Forbidden     | Common |
| 661          | Cockatrice + Forbidden     | Medium |
| 662          | Malboro                    | Medium |
| 663          | Hexadragon                 | Rare   |
| 659          | 3 Mesmerize                | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

Shared with _Region ID 11_.

| Encounter ID | Description  | Rarity |
|--------------|--------------|--------|
| 666          | Cockatrice   | Common |
| 666          | Cockatrice   | Common |
| 666          | Cockatrice   | Common |
| 667          | 2 Cockatrice | Common |
| 667          | 2 Cockatrice | Medium |
| 667          | 2 Cockatrice | Medium |
| 668          | Hexadragon   | Rare   |
| 668          | Hexadragon   | Rare   |

# Galbadia

## Dollet Region (Region ID 1)

### Forest (Ground Type 0)
{: .no_toc }

| Encounter ID | Description                    | Rarity |
|--------------|--------------------------------|--------|
| 542          | 3 Funguar                      | Common |
| 542          | 3 Funguar                      | Common |
| 542          | 3 Funguar                      | Common |
| 542          | 3 Funguar                      | Common |
| 549          | Wendigo + Anacondaur + Funguar | Medium |
| 549          | Wendigo + Anacondaur + Funguar | Medium |
| 549          | Wendigo + Anacondaur + Funguar | Rare   |
| 549          | Wendigo + Anacondaur + Funguar | Rare   |

### Grasslands (Ground Type 6)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 539          | Geezard     | Common |
| 539          | Geezard     | Common |
| 539          | Geezard     | Common |
| 540          | 2 Geezard   | Common |
| 540          | 2 Geezard   | Medium |
| 540          | 2 Geezard   | Medium |
| 541          | 3 Geezard   | Rare   |
| 541          | 3 Geezard   | Rare   |

### Beach (Ground Type 10)
{: .no_toc }

| Encounter ID | Description      | Rarity |
|--------------|------------------|--------|
| 543          | 3 Fastitocalon-F | Common |
| 543          | 3 Fastitocalon-F | Common |
| 543          | 3 Fastitocalon-F | Common |
| 543          | 3 Fastitocalon-F | Common |
| 543          | 3 Fastitocalon-F | Medium |
| 548          | 2 Adamantoise    | Medium |
| 548          | 2 Adamantoise    | Rare   |
| 548          | 2 Adamantoise    | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 544          | Anacondaur             | Common |
| 544          | Anacondaur             | Common |
| 544          | Anacondaur             | Common |
| 544          | Anacondaur             | Common |
| 545          | Anacondaur + 2 Geezard | Medium |
| 545          | Anacondaur + 2 Geezard | Medium |
| 545          | Anacondaur + 2 Geezard | Rare   |
| 545          | Anacondaur + 2 Geezard | Rare   |

### Next to Plateau on Grass (Ground ID 15)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 546          | Geezard                | Common |
| 546          | Geezard                | Common |
| 546          | Geezard                | Common |
| 546          | Geezard                | Common |
| 547          | Anacondaur + 2 Geezard | Medium |
| 547          | Anacondaur + 2 Geezard | Medium |
| 547          | Anacondaur + 2 Geezard | Rare   |
| 547          | Anacondaur + 2 Geezard | Rare   |

## Timber Region (Region ID 2)

### Forest (Ground ID 0)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 528          | 2 Funguar + Cockatrice | Common |
| 528          | 2 Funguar + Cockatrice | Common |
| 528          | 2 Funguar + Cockatrice | Common |
| 529          | Wendigo                | Common |
| 529          | Wendigo                | Medium |
| 530          | Ochu                   | Medium |
| 527          | 2 Anacondaur           | Rare   |
| 527          | 2 Anacondaur           | Rare   |

### Grasslands (Ground ID 6)
{: .no_toc }

Shared with _Region ID 19_.  

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 522          | Thrustaevis           | Common |
| 522          | Thrustaevis           | Common |
| 535          | Funguar               | Common |
| 535          | Funguar               | Common |
| 523          | 2 Thrustaevis         | Medium |
| 524          | Thrustaevis + Geezard | Medium |
| 524          | Thrustaevis + Geezard | Rare   |
| 523          | 2 Thrustaevis         | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 525          | Geezard     | Common |
| 525          | Geezard     | Common |
| 525          | Geezard     | Common |
| 525          | Geezard     | Common |
| 525          | Geezard     | Medium |
| 526          | 2 Geezard   | Medium |
| 526          | 2 Geezard   | Rare   |
| 526          | 2 Geezard   | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

Shared with _Region ID 19_.  

| Encounter ID | Description      | Rarity |
|--------------|------------------|--------|
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Medium |
| 536          | 3 Fastitocalon-F | Medium |
| 536          | 3 Fastitocalon-F | Rare   |
| 536          | 3 Fastitocalon-F | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

Shared with _Region ID 19_.  

| Encounter ID | Description   | Rarity |
|--------------|---------------|--------|
| 537          | Wendigo       | Common |
| 537          | Wendigo       | Common |
| 537          | Wendigo       | Common |
| 537          | Wendigo       | Common |
| 532          | 2 Thrustaevis | Medium |
| 532          | 2 Thrustaevis | Medium |
| 532          | 2 Thrustaevis | Rare   |
| 532          | 2 Thrustaevis | Rare   |

### Next to Plateau on Grass (Ground ID 15)
{: .no_toc }

Shared with _Region ID 19_.  

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 533          | Geezard     | Common |
| 533          | Geezard     | Common |
| 533          | Geezard     | Common |
| 533          | Geezard     | Common |
| 533          | Geezard     | Medium |
| 538          | 3 Geezard   | Medium |
| 538          | 3 Geezard   | Rare   |
| 538          | 3 Geezard   | Rare   |

### Next to Plateau on Badlands (Ground ID 16)
{: .no_toc }

Shared with _Region ID 19_

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Medium |
| 534          | Thrustaevis + Geezard | Medium |
| 534          | Thrustaevis + Geezard | Rare   |
| 534          | Thrustaevis + Geezard | Rare   |

## Small 1 chunk area roughly around Galbadia Garden (Region ID 3)

### Forest (Ground ID 0)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 553          | Grendel     | Common |
| 553          | Grendel     | Common |
| 553          | Grendel     | Common |
| 553          | Grendel     | Common |
| 553          | Grendel     | Medium |
| 553          | Grendel     | Medium |
| 553          | Grendel     | Rare   |
| 553          | Grendel     | Rare   |

### Grasslands (Ground ID 6)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 550          | Blood Soul  | Common |
| 550          | Blood Soul  | Common |
| 550          | Blood Soul  | Common |
| 550          | Blood Soul  | Common |
| 550          | Blood Soul  | Medium |
| 550          | Blood Soul  | Medium |
| 550          | Blood Soul  | Rare   |
| 550          | Blood Soul  | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

Shared with _Region ID 19_

| Encounter ID | Description             | Rarity |
|--------------|-------------------------|--------|
| 551          | Belhelmel + Blood Soul  | Common |
| 551          | Belhelmel + Blood Soul  | Common |
| 551          | Belhelmel + Blood Soul  | Common |
| 552          | Belhelmel + Geezard     | Common |
| 552          | Belhelmel + Geezard     | Medium |
| 552          | Belhelmel + Geezard     | Medium |
| 556          | Thrustaevis + 2 Geezard | Rare   |
| 556          | Thrustaevis + 2 Geezard | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 554          | Thrustaevis | Common |
| 554          | Thrustaevis | Common |
| 554          | Thrustaevis | Common |
| 554          | Thrustaevis | Common |
| 554          | Thrustaevis | Medium |
| 554          | Thrustaevis | Medium |
| 554          | Thrustaevis | Rare   |
| 554          | Thrustaevis | Rare   |

### Next to Plateau on Badlands (Ground ID 16)
{: .no_toc }

| Encounter ID | Description                | Rarity |
|--------------|----------------------------|--------|
| 555          | Thrustaevis + 2 Blood Soul | Common |
| 555          | Thrustaevis + 2 Blood Soul | Common |
| 555          | Thrustaevis + 2 Blood Soul | Common |
| 555          | Thrustaevis + 2 Blood Soul | Common |
| 555          | Thrustaevis + 2 Blood Soul | Medium |
| 555          | Thrustaevis + 2 Blood Soul | Medium |
| 555          | Thrustaevis + 2 Blood Soul | Rare   |
| 555          | Thrustaevis + 2 Blood Soul | Rare   |

## Deling City Area (Region ID 4)

### Grasslands (Ground ID 6)
{: .no_toc }

| Encounter ID | Description   | Rarity |
|--------------|---------------|--------|
| 557          | Geezard       | Common |
| 557          | Geezard       | Common |
| 557          | Geezard       | Common |
| 558          | Thrustaevis   | Common |
| 558          | Thrustaevis   | Medium |
| 558          | Thrustaevis   | Medium |
| 559          | 2 Thrustaevis | Rare   |
| 559          | 2 Thrustaevis | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description                    | Rarity |
|--------------|--------------------------------|--------|
| 560          | Wendigo                        | Common |
| 560          | Wendigo                        | Common |
| 580          | Geezard                        | Common |
| 580          | Geezard                        | Common |
| 561          | 2 Wendigo                      | Medium |
| 561          | 2 Wendigo                      | Medium |
| 562          | Wendigo + Geezard + Blood Soul | Rare   |
| 563          | Belhelmel                      | Rare   |

### Desert (Ground ID 8)
{: .no_toc }

Shared with _Region ID 19_.  
Unused in _Region ID 3_.  

| Encounter ID | Description                     | Rarity |
|--------------|---------------------------------|--------|
| 568          | 3 Fastitocalon-F                | Common |
| 568          | 3 Fastitocalon-F                | Common |
| 581          | 1 Fastitocalon                  | Common |
| 569          | 2 Fastitocalon-F + Fastitocalon | Common |
| 570          | Abyss Worm                      | Medium |
| 571          | 2 Fastitocalon-F                | Medium |
| 571          | 2 Fastitocalon-F                | Rare   |
| 572          | Chimera                         | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description                   | Rarity |
|--------------|-------------------------------|--------|
| 564          | 2 Fastitocalon-F              | Common |
| 564          | 2 Fastitocalon-F              | Common |
| 564          | 2 Fastitocalon-F              | Common |
| 564          | 2 Fastitocalon-F              | Common |
| 564          | 2 Fastitocalon-F              | Medium |
| 578          | Fastitocalon-F + Fastitocalon | Medium |
| 578          | Fastitocalon-F + Fastitocalon | Rare   |
| 578          | Fastitocalon-F + Fastitocalon | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

| Encounter ID | Description               | Rarity |
|--------------|---------------------------|--------|
| 565          | 2 Geezard                 | Common |
| 565          | 2 Geezard                 | Common |
| 565          | 2 Geezard                 | Common |
| 565          | 2 Geezard                 | Common |
| 566          | Thrustaevis + Geezard     | Medium |
| 566          | Thrustaevis + Geezard     | Medium |
| 567          | 2 Thrustaevis + Belhelmel | Rare   |
| 567          | 2 Thrustaevis + Belhelmel | Rare   |

### Next to Plateau on Grass (Ground ID 15)
{: .no_toc }

| Encounter ID | Description         | Rarity |
|--------------|---------------------|--------|
| 573          | 3 Geezard           | Common |
| 573          | 3 Geezard           | Common |
| 573          | 3 Geezard           | Common |
| 573          | 3 Geezard           | Common |
| 574          | 2 Funguar           | Medium |
| 574          | 2 Funguar           | Medium |
| 579          | Funguar + 2 Geezard | Rare   |
| 579          | Funguar + 2 Geezard | Rare   |

### Next to Plateau on Badlands (Ground ID 16)
{: .no_toc }

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 575          | Thrustaevis           | Common |
| 575          | Thrustaevis           | Common |
| 575          | Thrustaevis           | Common |
| 576          | Thrustaevis + Geezard | Common |
| 576          | Thrustaevis + Geezard | Medium |
| 576          | Thrustaevis + Geezard | Medium |
| 577          | 2 Thrustaevis         | Rare   |
| 577          | 2 Thrustaevis         | Rare   |

## Winhillll Region (Region ID 6)

### Grasslands (Ground ID 6)
{: .no_toc }

| Encounter ID | Description    | Rarity |
|--------------|----------------|--------|
| 582          | Blood Soul     | Common |
| 582          | Blood Soul     | Common |
| 582          | Blood Soul     | Common |
| 583          | Lefty + Righty | Common |
| 583          | Lefty + Righty | Medium |
| 584          | Vysage         | Medium |
| 584          | Vysage         | Rare   |
| 584          | Vysage         | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description             | Rarity |
|--------------|-------------------------|--------|
| 585          | Cockatrice + Blood Soul | Common |
| 585          | Cockatrice + Blood Soul | Common |
| 585          | Cockatrice + Blood Soul | Common |
| 585          | Cockatrice + Blood Soul | Common |
| 585          | Cockatrice + Blood Soul | Medium |
| 585          | Cockatrice + Blood Soul | Medium |
| 585          | Cockatrice + Blood Soul | Rare   |
| 585          | Cockatrice + Blood Soul | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description                     | Rarity |
|--------------|---------------------------------|--------|
| 586          | Fastitocalon-F                  | Common |
| 586          | Fastitocalon-F                  | Common |
| 586          | Fastitocalon-F                  | Common |
| 586          | Fastitocalon-F                  | Common |
| 586          | Fastitocalon-F                  | Medium |
| 587          | Lefty + Fastitocalon-F + Righty | Medium |
| 587          | Lefty + Fastitocalon-F + Righty | Rare   |
| 587          | Lefty + Fastitocalon-F + Righty | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 588          | 2 Grendel   | Common |
| 588          | 2 Grendel   | Common |
| 588          | 2 Grendel   | Common |
| 588          | 2 Grendel   | Common |
| 589          | Grendel     | Medium |
| 589          | Grendel     | Medium |
| 589          | Grendel     | Rare   |
| 589          | Grendel     | Rare   |

### Next to Plateau on Grass (Ground ID 15)
{: .no_toc }

| Encounter ID | Description         | Rarity |
|--------------|---------------------|--------|
| 590          | Lefty               | Common |
| 590          | Lefty               | Common |
| 590          | Lefty               | Common |
| 590          | Lefty               | Common |
| 591          | Righty + Blood Soul | Medium |
| 591          | Righty + Blood Soul | Medium |
| 591          | Righty + Blood Soul | Rare   |
| 591          | Righty + Blood Soul | Rare   |

### Next to Plateau on Badlands (Ground ID 16)
{: .no_toc }

| Encounter ID | Description             | Rarity |
|--------------|-------------------------|--------|
| 592          | Vysage + Lefty + Righty | Common |
| 592          | Vysage + Lefty + Righty | Common |
| 592          | Vysage + Lefty + Righty | Common |
| 592          | Vysage + Lefty + Righty | Common |
| 592          | Vysage + Lefty + Righty | Medium |
| 592          | Vysage + Lefty + Righty | Medium |
| 592          | Vysage + Lefty + Righty | Rare   |
| 592          | Vysage + Lefty + Righty | Rare   |

## Island Closest to Hell (Region ID 15)

### Grasslands (Ground ID 6)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 699          | Malboro     | Common |
| 700          | Grendel     | Common |
| 701          | 2 Grendel   | Common |
| 702          | Blue Dragon | Common |
| 703          | T-Rexaur    | Medium |
| 704          | Hexadragon  | Medium |
| 705          | Ruby Dragon | Rare   |
| 700          | Grendel     | Rare   |

### Next to Plateau on Grass (Ground ID 15)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 700          | Grendel     | Common |
| 700          | Grendel     | Common |
| 700          | Grendel     | Common |
| 701          | 2 Grendel   | Common |
| 701          | 2 Grendel   | Medium |
| 699          | Malboro     | Medium |
| 699          | Malboro     | Rare   |
| 701          | 2 Grendel   | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

Identical formation set to Ground ID 15 above (same `group_id` 74 in the source data).

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 700          | Grendel     | Common |
| 700          | Grendel     | Common |
| 700          | Grendel     | Common |
| 701          | 2 Grendel   | Common |
| 701          | 2 Grendel   | Medium |
| 699          | Malboro     | Medium |
| 699          | Malboro     | Rare   |
| 701          | 2 Grendel   | Rare   |

## Central and North-West Galbadia (Region ID 19)

### Grasslands (Ground ID 6)
{: .no_toc }

Shared with _Region ID 2_.  

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 522          | Thrustaevis           | Common |
| 522          | Thrustaevis           | Common |
| 535          | Funguar               | Common |
| 535          | Funguar               | Common |
| 523          | 2 Thrustaevis         | Medium |
| 524          | Thrustaevis + Geezard | Medium |
| 524          | Thrustaevis + Geezard | Rare   |
| 523          | 2 Thrustaevis         | Rare   |

### Badlands (Ground ID 7)
{: .no_toc }

Shared with _Region ID 3_.  

| Encounter ID | Description             | Rarity |
|--------------|-------------------------|--------|
| 551          | Belhelmel + Blood Soul  | Common |
| 551          | Belhelmel + Blood Soul  | Common |
| 551          | Belhelmel + Blood Soul  | Common |
| 552          | Belhelmel + Geezard     | Common |
| 552          | Belhelmel + Geezard     | Medium |
| 552          | Belhelmel + Geezard     | Medium |
| 556          | Thrustaevis + 2 Geezard | Rare   |
| 556          | Thrustaevis + 2 Geezard | Rare   |


### Desert (Ground ID 8)
{: .no_toc }

Shared with _Region ID 3_.  

| Encounter ID | Description                     | Rarity |
|--------------|---------------------------------|--------|
| 568          | 3 Fastitocalon-F                | Common |
| 568          | 3 Fastitocalon-F                | Common |
| 581          | 1 Fastitocalon                  | Common |
| 569          | 2 Fastitocalon-F + Fastitocalon | Common |
| 570          | Abyss Worm                      | Medium |
| 571          | 2 Fastitocalon-F                | Medium |
| 571          | 2 Fastitocalon-F                | Rare   |
| 572          | Chimera                         | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

Shared with _Region ID 2_.  

| Encounter ID | Description      | Rarity |
|--------------|------------------|--------|
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Common |
| 531          | 2 Fastitocalon-F | Medium |
| 536          | 3 Fastitocalon-F | Medium |
| 536          | 3 Fastitocalon-F | Rare   |
| 536          | 3 Fastitocalon-F | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

Shared with _Region ID 2_.  

| Encounter ID | Description   | Rarity |
|--------------|---------------|--------|
| 537          | Wendigo       | Common |
| 537          | Wendigo       | Common |
| 537          | Wendigo       | Common |
| 537          | Wendigo       | Common |
| 532          | 2 Thrustaevis | Medium |
| 532          | 2 Thrustaevis | Medium |
| 532          | 2 Thrustaevis | Rare   |
| 532          | 2 Thrustaevis | Rare   |


### Next to Plateau on Grass (Ground ID 15)
{: .no_toc }

Shared with _Region ID 2_.  

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 533          | Geezard     | Common |
| 533          | Geezard     | Common |
| 533          | Geezard     | Common |
| 533          | Geezard     | Common |
| 533          | Geezard     | Medium |
| 538          | 3 Geezard   | Medium |
| 538          | 3 Geezard   | Rare   |
| 538          | 3 Geezard   | Rare   |

### Next to Plateau on Badlands (Ground ID 16)
{: .no_toc }

Shared with _Region ID 2_.  

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Common |
| 534          | Thrustaevis + Geezard | Medium |
| 534          | Thrustaevis + Geezard | Medium |
| 534          | Thrustaevis + Geezard | Rare   |
| 534          | Thrustaevis + Geezard | Rare   |

# Trabia

## Trabia Region (Region ID 8)

### Frosted Forest (Ground ID 1)
{: .no_toc }

| Encounter ID | Description            | Rarity |
|--------------|------------------------|--------|
| 612          | 2 Bite Bug             | Common |
| 612          | 2 Bite Bug             | Common |
| 613          | Gayla + 2 Bite Bug     | Common |
| 613          | Gayla + 2 Bite Bug     | Common |
| 614          | Snow Lion + 2 Bite Bug | Medium |
| 614          | Snow Lion + 2 Bite Bug | Medium |
| 615          | Blue Dragon            | Rare   |
| 615          | Blue Dragon            | Rare   |

### Forest (Ground ID 5)
{: .no_toc }

| Encounter ID | Description         | Rarity |
|--------------|---------------------|--------|
| 629          | Gayla + Mesmerize   | Common |
| 630          | 2 Gayla + Mesmerize | Common |
| 629          | Gayla + Mesmerize   | Common |
| 629          | Gayla + Mesmerize   | Common |
| 630          | 2 Gayla + Mesmerize | Medium |
| 630          | 2 Gayla + Mesmerize | Medium |
| 632          | Ochu                | Rare   |
| 631          | Blue Dragon         | Rare   |

### Frozen Grasslands (Ground ID 7)
{: .no_toc }

Shared with _Region ID 11_.

| Encounter ID | Description                  | Rarity |
|--------------|------------------------------|--------|
| 622          | Mesmerize                    | Common |
| 622          | Mesmerize                    | Common |
| 622          | Mesmerize                    | Common |
| 623          | 2 Mesmerize                  | Common |
| 623          | 2 Mesmerize                  | Medium |
| 623          | 2 Mesmerize                  | Medium |
| 624          | Bite Bug + Gayla + Mesmerize | Rare   |
| 624          | Bite Bug + Gayla + Mesmerize | Rare   |

### Snowlands (Ground ID 9)
{: .no_toc }

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 610          | Bite Bug              | Common |
| 610          | Bite Bug              | Common |
| 608          | Gayla                 | Common |
| 608          | Gayla                 | Common |
| 608          | Gayla                 | Medium |
| 609          | 2 Gayla               | Medium |
| 609          | 2 Gayla               | Rare   |
| 611          | Mesmerize + Snow Lion | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description      | Rarity |
|--------------|------------------|--------|
| 616          | Fastitocalon-F   | Common |
| 616          | Fastitocalon-F   | Common |
| 616          | Fastitocalon-F   | Common |
| 617          | 3 Fastitocalon-F | Common |
| 617          | 3 Fastitocalon-F | Medium |
| 617          | 3 Fastitocalon-F | Medium |
| 618          | Fastitocalon     | Rare   |
| 618          | Fastitocalon     | Rare   |

### Top of Plateau (Ground ID 14)
{: .no_toc }

| Encounter ID | Description              | Rarity |
|--------------|--------------------------|--------|
| 633          | Bite Bug                 | Common |
| 633          | Bite Bug                 | Common |
| 633          | Bite Bug                 | Common |
| 633          | Bite Bug                 | Common |
| 634          | Blue Dragon              | Medium |
| 634          | Blue Dragon              | Medium |
| 635          | Blue Dragon + 2 Bite Bug | Rare   |
| 635          | Blue Dragon + 2 Bite Bug | Rare   |

### Next to Frozen Mountains on Frozen Grasslands (Ground ID 16)
{: .no_toc }

Shared with _Region ID 11_ (Ground ID 23 there, identical `group_id` 53).

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 625          | Gayla       | Common |
| 625          | Gayla       | Common |
| 625          | Gayla       | Common |
| 625          | Gayla       | Common |
| 626          | 2 Gayla     | Medium |
| 626          | 2 Gayla     | Medium |
| 626          | 2 Gayla     | Rare   |
| 626          | 2 Gayla     | Rare   |

### Next to Frozen Mountains on Snowlands (Ground ID 17)
{: .no_toc }

| Encounter ID | Description       | Rarity |
|--------------|-------------------|--------|
| 619          | Gayla             | Common |
| 619          | Gayla             | Common |
| 619          | Gayla             | Common |
| 621          | 3 Bite Bug        | Common |
| 621          | 3 Bite Bug        | Medium |
| 621          | 3 Bite Bug        | Medium |
| 604          | Mesmerize + Gayla | Rare   |
| 604          | Mesmerize + Gayla | Rare   |

## Shumi Village Area (Region ID 9)

### Frozen Grasslands (Ground ID 7)
{: .no_toc }

| Encounter ID | Description           | Rarity |
|--------------|-----------------------|--------|
| 598          | Mesmerize             | Common |
| 598          | Mesmerize             | Common |
| 598          | Mesmerize             | Common |
| 596          | Forbidden             | Common |
| 596          | Forbidden             | Medium |
| 597          | Forbidden + Mesmerize | Medium |
| 597          | Forbidden + Mesmerize | Rare   |
| 599          | Ochu                  | Rare   |

### Snowlands (Ground ID 9)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 593          | Mesmerize   | Common |
| 593          | Mesmerize   | Common |
| 593          | Mesmerize   | Common |
| 594          | 2 Mesmerize | Common |
| 594          | 2 Mesmerize | Medium |
| 594          | 2 Mesmerize | Medium |
| 595          | Snow Lion   | Rare   |
| 595          | Snow Lion   | Rare   |

### Beach (Ground ID 10)
{: .no_toc }

| Encounter ID | Description                   | Rarity |
|--------------|-------------------------------|--------|
| 616          | Fastitocalon-F                | Common |
| 600          | Snow Lion                     | Common |
| 601          | 2 Fastitocalon-F              | Common |
| 601          | 2 Fastitocalon-F              | Common |
| 602          | Fastitocalon + Fastitocalon-F | Medium |
| 602          | Fastitocalon + Fastitocalon-F | Medium |
| 603          | Adamantoise                   | Rare   |
| 603          | Adamantoise                   | Rare   |

### Next to Frozen Mountains on Snowlands (Ground ID 17)
{: .no_toc }

| Encounter ID | Description             | Rarity |
|--------------|-------------------------|--------|
| 604          | Mesmerize + Gayla       | Common |
| 604          | Mesmerize + Gayla       | Common |
| 605          | 2 Gayla                 | Common |
| 605          | 2 Gayla                 | Common |
| 606          | Snow Lion + 2 Mesmerize | Medium |
| 606          | Snow Lion + 2 Mesmerize | Medium |
| 607          | Blue Dragon             | Rare   |
| 607          | Blue Dragon             | Rare   |

## Winter Island (Region ID 17)

### Snowlands (Ground ID 9)
{: .no_toc }

| Encounter ID | Description       | Rarity |
|--------------|-------------------|--------|
| 694          | Snow Lion         | Common |
| 695          | Gayla + Mesmerize | Common |
| 695          | Gayla + Mesmerize | Common |
| 695          | Gayla + Mesmerize | Common |
| 696          | Gayla + Forbidden | Medium |
| 696          | Gayla + Forbidden | Medium |
| 696          | Gayla + Forbidden | Rare   |
| 694          | Snow Lion         | Rare   |

### Next to Frozen Mountains on Snowlands (Ground ID 17)
{: .no_toc }

| Encounter ID | Description | Rarity |
|--------------|-------------|--------|
| 697          | Forbidden   | Common |
| 697          | Forbidden   | Common |
| 697          | Forbidden   | Common |
| 697          | Forbidden   | Common |
| 698          | 2 Forbidden | Medium |
| 698          | 2 Forbidden | Medium |
| 698          | 2 Forbidden | Rare   |
| 698          | 2 Forbidden | Rare   |

# Inaccessible Encounters

### Fisherman's Horizon Region (Region ID 5)
{: .no_toc }

### Roads
{: .no_toc }

### Railways
{: .no_toc }

## Visual region map
![]({{site.baseurl}}/FF8/TechnicalReference/WorldMap/assets/images/worldmap_region_grid_labeled.png)

## Function addresses

| Function                    | Address   | Description                                                                                          |
|-----------------------------|-----------|------------------------------------------------------------------------------------------------------|
| `WM_Encounter_wm123456`     | 0x541C80  | Encounter roll/selection                                                                             |
| `FFWorldDirector`           | 0x53FAC0  | Per-frame world logic                                                                                |
| `WM_ENC_METER`              | 0x2040A5C | Global variable/data, not a function                                                                 |
| `Encounter_RandomRollArray` | 0xC75D20  | Global variable/data, not a function                                                                 |
| `Wmset_ParseSections`       | 0x542DA0  | Sets the wmset section pointers (section 0, 2, 3, 4 and 5 are used by the encounter roll)            |
| `byte_2036BD8`              | 0x2036BD8 | World-map state; low 5 bits = 4 selects sections 4/5 for groups 80+ and a different sky-colour table |
| `byte_C75F10`               | 0xC75F10  | Slot weight table (38/37/37/37/36/36/24/11 after the off-by-one of the first entry)                  |
