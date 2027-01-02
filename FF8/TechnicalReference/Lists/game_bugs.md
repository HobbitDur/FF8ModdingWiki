---
layout: default
title: Bugs of the original game
parent: List
author: HobbitDur
permalink: /technical-reference/list/game-bugs/
---

1. TOC
{:toc}

# Bugs of the original game

Mistakes of the game itself (PC version of 2013, English), where they come from in the code or the files, and what corrects them:

- **GameplayCustomizer**: a mod of the Cronos team, version 2.0. Each fix is an option of its own, under Game Fix, and works with the English version of the game.
- **FFNx**: the graphics and sound driver, all languages and FF8 Remastered too. The number is the one of the pull request.
- **FF8 ILP**: the translation mod, version 2.2.

"PlayStation" says whether the PlayStation version has the same mistake.

## World map

| Bug                                          | PlayStation | Corrected by                                                        |
|----------------------------------------------|-------------|---------------------------------------------------------------------|
| [The Ragnarok is too fast](#ragnarok)        | No          | FFNx [#1183](https://github.com/julianxhokaxhiu/FFNx/pull/1183)     |
| [The menu cancels a battle](#menu-battle)    | No          | FFNx [#1182](https://github.com/julianxhokaxhiu/FFNx/pull/1182)     |
| [Holes in the ground near Esthar](#holes)    | Probably not | FFNx [#1184](https://github.com/julianxhokaxhiu/FFNx/pull/1184)    |
| [Few battles on the plateaus of Esthar](#plateaus) | Yes   | GameplayCustomizer, "Esthar plateau battles fix"                    |
| [A Flare draw point on the sea](#flare)      | Not known   | GameplayCustomizer, "Flare draw point fix"                          |
| [The chocobo disappears](#chocobo)           | Yes         | GameplayCustomizer, "Chocobo running away fix"                      |
| [Talking with the back turned](#back-turned) | Yes         | Nothing                                                             |
| [The train does not brake at Timber](#train) | Yes         | Nothing                                                             |

### The Ragnarok is too fast
{: #ragnarok }

The Ragnarok flies 1.5 times faster than on PlayStation. There, the world map runs at 20 frames per second during the flight and 30 the rest of the time. The PC version still chooses between the two (`World_PollInputBeginFrame`), but only its counters use the result: the map stays at 30, with the same distance per frame. The trains and the animated textures are too fast as well during the flight.

### The menu cancels a battle
{: #menu-battle }

When Menu is pressed on the exact frame a battle is chosen, the menu opens and the battle never comes. `FFWorldDirector` chooses the battle first, then reads the buttons, and the request of the menu replaces the one of the battle. On PlayStation the frame ends as soon as a battle is chosen.

It is one press in about 150 while walking in a place with battles. A UFO sighting or PuPu can be lost for good this way: the game marks them as met before their battle.

### Holes in the ground near Esthar
{: #holes }

Before Esthar appears, the ground has holes where the city will be. They can be seen from the station by the Great Salt Lake.

![Before and after: holes in the ground near Esthar]({{site.baseurl}}/assets/bugs/esthar_holes.jpg)

`wmx.obj` stores some triangles of the city twice. The renderers with fog (`World_DrawNearBlock_Fog` and `World_DrawNearBlock_RagnarokFlight_Fog`) skip the second copies by the number of the square and of the triangle, also while other ground takes the place of the city.

### Few battles on the plateaus of Esthar
{: #plateaus }

After the Lunar Cry, the regions of Esthar get a battle rate of 8 instead of 2, except the plateaus (encounter group 80). `World_RollEncounter` uses the new rates from group 81 on, and reads them one row too early. With the right rate, battles come about 15% sooner.

### A Flare draw point on the sea
{: #flare }

Draw point 215, on the Island Closest to Hell, cannot be reached. Its record in [section 34 of wmsetxx.obj](../../worldmap/worldmap-wmsetxx-file-format/#section-34-world-map-draw-points-positions--trigger-table) says square 9,49, triangle 32, which is open sea. Triangle 33, next to it, is grass.

![Before and after: the Flare draw point]({{site.baseurl}}/assets/bugs/flare_draw_point.jpg)

To correct it in the file, byte 2 of record 86 goes from 32 to 33.

### The chocobo disappears
{: #chocobo }

When the party gets off a chocobo and it runs to the south or the west, it disappears in plain view after about 3 seconds.

![Before and after: the chocobo running away]({{site.baseurl}}/assets/bugs/chocobo.jpg)

`World_ChocoboPathfindStateMachine` goes on to the next point of the path when the distance left in x plus the one in y is under 200, without removing their signs. Toward the south or the west, the sum is negative and one point is skipped at each frame.

### Talking with the back turned
{: #back-turned }

The soldiers of the Galbadian trucks answer in three directions out of four. Conditions `FF1C` and `FF1D` of the [world map scripts](../../worldmap/script-vm/) compare the angle with 45° without removing its sign.

### The train does not brake at Timber
{: #train }

A train slows down for the last three points before a stop. For the end of a rail run backward, `World_UpdateTrains` compares with the last point instead of the first: the train stops at once from its full speed.

## Triple Triad

| Bug                                                       | PlayStation | Corrected by                                                     |
|-----------------------------------------------------------|-------------|------------------------------------------------------------------|
| [No flash on the cards of a Same or a Plus](#flash)       | No          | FFNx [#1179](https://github.com/julianxhokaxhiu/FFNx/pull/1179)  |
| [The hand on the chosen card is missing](#hand)           | No          | FFNx [#1180](https://github.com/julianxhokaxhiu/FFNx/pull/1180)  |
| [Mistakes of the opponents](#card-ai)                     | Yes         | GameplayCustomizer, "Card game AI fix"                           |
| [Plus counts one pair only](#plus)                        | Yes         | GameplayCustomizer, "Card game AI fix"                           |
| [Too many cards start combos](#combos)                    | Yes         | GameplayCustomizer, "Card game bug fix"                          |
| [Two players of Balamb's harbour ignore the rules](#harbour) | Not known | GameplayCustomizer, "Card game bug fix"                          |
| [A space is missing in the trade message](#space)         | Not known   | GameplayCustomizer, "Card game bug fix"; FF8 ILP                 |

### No flash on the cards of a Same or a Plus
{: #flash }

The cards of a Same or a Plus light up in white before they turn over. On PC, the flash is 8 times too small and in the top left corner of the screen: it is drawn in pixels, and the game reads eighths of a pixel.

### The hand on the chosen card is missing
{: #hand }

Once a card of the hand is chosen, a second hand stays on it while the player chooses the tile. The game draws it every other frame, by the number of the PlayStation's drawing buffer, which is always 0 on PC.

### Mistakes of the opponents
{: #card-ai }

They are in the search of the best move (`SearchBestMoveMinimax`) and in the value it gives to a board (`EvaluateBoardScore`).

| Mistake                              | What happens                                                                                                                      |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| The best move is missed              | The limit that lets the search skip moves is kept from one move to the next, so a good move can look worse than it is             |
| The strength of the cards is ignored | It is divided by 4096 once too often. Strategy 1 should save the strong cards, strategy 2 fight for the strong cards of the board |
| The last card counts twice           | On the board and in the hand, when the last move studied is the opponent's                                                        |
| Same and Plus are avoided            | Strategies 4 and 5 multiply the score of a Same or a Plus, also when it is negative: an opponent who is losing avoids them        |
| The limit ignores that bonus         | A Same or a Plus can be dropped too early                                                                                         |
| Combos are never seen                | The search makes a pass for the combos, but the captured cards never attack in it                                                 |
| Too many cards are imagined          | When the hand of the player is hidden, the opponent always imagines 5 cards, even when fewer are left                             |

Of the 289 card games of the field scripts, 40 use strategy 1, 48 strategy 2, and 61 strategies 4 and 5.

### Plus counts one pair only
{: #plus }

A card played between four others can make two pairs of equal sums. `CardBoard_CapturePlus` takes the cards of the first pair only, and nothing when they already belong to the player.

### Too many cards start combos
{: #combos }

After a Same or a Plus, every card taken by the move starts a combo, also a weaker card that is not part of it.

### Two players of Balamb's harbour ignore the rules
{: #harbour }

Two men of the harbour do not load the rules of Balamb before the match, as every other player does. They play with the rules left in memory, usually none, and these can replace the rules of Balamb after the match.

### A space is missing in the trade message
{: #space }

The message of a card won or lost reads "GeezardCard acquired". The game writes the name of the card, then the text of `card_texts.msd` right after it. In the Spanish and Italian versions, the order of the words is wrong for the same reason.

## Menus

| Bug                                               | PlayStation | Corrected by                                                     |
|---------------------------------------------------|-------------|------------------------------------------------------------------|
| [Haggle in the Junk Shop](#haggle)                | Yes         | GameplayCustomizer, "Haggle fix in the Junk Shop"                |
| [Order of Auto, Def](#auto-def)                   | Yes         | GameplayCustomizer, "Auto Junction Def fix"                      |
| [Auto never picks Triple for Hit](#auto-triple)   | Not known   | GameplayCustomizer, "Auto Junction fix"                          |
| [HP+ removed without a question](#hp-question)    | Yes         | GameplayCustomizer, "HP+ removal warning"                        |
| [No arrows for the pages of magic](#arrows)       | Yes         | GameplayCustomizer, "Junction page arrows fix"                   |
| [Take All disappears](#take-all)                  | Yes         | GameplayCustomizer, "Take All fix"                               |
| [The Blue Magic message stays](#blue-magic)       | Yes         | GameplayCustomizer, "Blue Magic message fix"                     |
| [The questions of the SeeD test do not slide](#seed) | Yes      | GameplayCustomizer, "SeeD test slide fix"                        |

### Haggle in the Junk Shop
{: #haggle }

With Haggle, an upgrade costs 75% of its price, but a weapon is only offered to a party that has 100% of it. `JunkShop_BuildAvailableUpgradeList`, `Menu_Prog12_JunkShop_Init` and `JunkShop_UpgradeMenuHandler` compare the gil with the full price.

### Order of Auto, Def
{: #auto-def }

Auto for Def fills status attack in fifth place and elemental defence last, when the best spells are already used. `JUNCTION_AUTO_ORDER_DEF` most likely has 10 (ST-Atk) written for 11 (Elem-Def), and the other way round.

### Auto never picks Triple for Hit
{: #auto-triple }

`Junction_AutoPickBestSpellForStat` reads the bonus of a spell as a signed byte. Above 127 it becomes negative and the spell is never chosen. In the original game it only happens with Triple and its bonus of 150 on Hit.

### HP+ removed without a question
{: #hp-question }

Removing HP+20%, 40% or 80% with Square lowers the current HP without "Changes current HP OK?". `Menu_Prog17_Junction_Update` does not note that the junctions have changed, as it does for every other change.

### No arrows for the pages of magic
{: #arrows }

In Junction > Magic, the arrows that show that there are other pages are missing with 4 GFs or fewer. There are always 8 pages: the test of `Menu_DrawJunctionMagicList` is the one of the list of GFs.

### Take All disappears
{: #take-all }

In Magic > Exchange, after Split is cancelled, the box comes back without "Take All". `Menu_Prog03_MagicMenu_Update` goes back to the box of two choices instead of the one of three.

### The Blue Magic message stays
{: #blue-magic }

The message shown when Quistis learns a Blue Magic from an item should close after 10 seconds. `Menu_Prog02_ItemMenu_Update` tests its counter but never counts down.

### The questions of the SeeD test do not slide
{: #seed }

Each question should slide in, but the movement starts at its end (`Menu_SeedTest_Update`).

## Battle

| Bug                                       | PlayStation | Corrected by                                                    |
|-------------------------------------------|-------------|-----------------------------------------------------------------|
| [Colours of the final stage](#final-stage) | No         | FFNx [#1174](https://github.com/julianxhokaxhiu/FFNx/pull/1174) |
| [Rare item slot](#rare-item)              | Not known   | GameplayCustomizer, "Bahamut rare item"                         |

### Colours of the final stage
{: #final-stage }

In the final fight, the stage should get darker as Ultimecia, junctioned with Griever, loses HP, and its sky turn red with the command `83 64` of the [animation sequences](../../battle/model-sections/animation-sequences/). On PlayStation, the stage draws a transparent rectangle over its palettes in the video memory. The PC version only draws on the screen, so the rectangle is lost.

### Rare item slot
{: #rare-item }

With the ability Rare Item, the fourth item of a monster should come 26 times in 256. The limits of the draw go beyond 255, the highest number drawn, so it never comes.

## Texts

| Bug                                                                                                   | Versions          | Corrected by                     |
|-------------------------------------------------------------------------------------------------------|-------------------|----------------------------------|
| The Queen of Cards says "some trading" for the highest level of trading, below "much"                  | English           | FF8 ILP                          |
| A card player of the hotel of Winhill says "Balamb's rules" for the rules of Fishermans Horizon        | English, Japanese | FF8 ILP, in English              |

## Limits that only matter for mods

| Limit                                             | What happens beyond                                                          |
|---------------------------------------------------|------------------------------------------------------------------------------|
| 90 vertices in a block of `wmx.obj`               | [The game freezes](../../worldmap/worldmap-wmx-file-format/#limits)           |
| 4 palette and 8 texture animations on the world map | The next one writes over other data                                        |
| 256,000 bytes for a music of the world map        | The end of the file writes over other data                                   |
| 50 spells in the sorting lists of the Magic menu  | A spell that is in none of the lists is lost when the player sorts, unless FFNx does the sorting (more than 57 spells) |

## Function addresses

| Name                                      | Address  |
|-------------------------------------------|----------|
| `World_PollInputBeginFrame`               | 0x559240 |
| `FFWorldDirector`                         | 0x53FAC0 |
| `World_DrawNearBlock_Fog`                 | 0x552380 |
| `World_DrawNearBlock_RagnarokFlight_Fog`  | 0x5519B0 |
| `World_RollEncounter`                     | 0x541C80 |
| `World_ChocoboPathfindStateMachine`       | 0x54DCF0 |
| `World_UpdateTrains`                      | 0x545480 |
| `SearchBestMoveMinimax`                   | 0x53B170 |
| `EvaluateBoardScore`                      | 0x53B430 |
| `CardBoard_CapturePlus`                   | 0x53AB30 |
| `JunkShop_BuildAvailableUpgradeList`      | 0x4EA770 |
| `Menu_Prog12_JunkShop_Init`               | 0x4EA4D0 |
| `JunkShop_UpgradeMenuHandler`             | 0x4EA890 |
| `JUNCTION_AUTO_ORDER_DEF`                 | 0xB885E8 |
| `Junction_AutoPickBestSpellForStat`       | 0x4DFE90 |
| `Menu_Prog17_Junction_Update`             | 0x4DA9B0 |
| `Menu_DrawJunctionMagicList`              | 0x4E2310 |
| `Menu_Prog03_MagicMenu_Update`            | 0x4F02F0 |
| `Menu_Prog02_ItemMenu_Update`             | 0x4F81F0 |
| `Menu_SeedTest_Update`                    | 0x4D4D30 |
