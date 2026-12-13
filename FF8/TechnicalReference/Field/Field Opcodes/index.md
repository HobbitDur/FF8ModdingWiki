---
layout: default
title: Field Opcodes
parent: Field
nav_order: 2
author: Aali, myst6re, Shard, HobbitDur
permalink: /technical-reference/field/field-opcodes/
---

# Field opcodes
{: .no_toc }

The scripts of a field are stored in its [.jsm file]({{ site.baseurl }}/technical-reference/field/field-file-format/field-scripts/). They are made of opcodes, small instructions that the engine runs one after the other. There are 376 of them, from `0x000` to `0x177`, and this section has one page for each.

1. TOC
{:toc}

## How a script works

The language uses a **stack**: a pile of numbers. Most opcodes take their arguments from the top of the pile, so a script first pushes the values, then calls the opcode.

```
PSHM_W 1024   # push variable 1024         stack: [var1024]
PSHN_L 6      # push the number 6          stack: [var1024, 6]
CAL    EQ     # compare the two values     stack: [1 or 0]
JPF    3      # if it is 0, skip 3 lines   stack: []
PSHN_L 0      # push 0                     stack: [0]
POPM_W 1024   # store it in variable 1024  stack: []
JMP    3      # skip the other case
PSHN_L 1
POPM_W 1024
```

This is the same as:

```
if (var1024 == 6) {
    var1024 = 0;
} else {
    var1024 = 1;
}
```

Some opcodes give a result. They do not push it: they write it in **register 0** of the entity, and the script reads it with [PSHI_L](008-pshi-l/) 0.

### Entities and priorities

A field has several entities, each with its own scripts: characters, trigger lines, doors, and parts of the background. They all run at the same time, and each can run up to 16 instructions per frame. An entity runs one script at a time, but a script with a higher priority can interrupt it. See [REQ](014-req/) for the priorities and [Field module runtime]({{ site.baseurl }}/technical-reference/field/field-module-runtime/) for the engine.

### Units

| Value | Unit |
|---|---|
| Position | World units, the same as in the [walkmesh]({{ site.baseurl }}/technical-reference/field/field-file-format/field-walkmesh/) |
| Angle | 256 for a full turn. 0 faces -Y, 64 +X, 128 +Y, 192 -X |
| Movement speed | 256 is 1 world unit per frame |
| Duration | Frames. The field runs at 30 frames per second |
| Colour of a model or of the background | 128 is normal |
| Volume | 0 to 127 |
| Pan | 0 left, 128 centre, 255 right |

### Letters in the names

Many opcodes are variants of the same one, and their letters say how they differ.

| Letter | Meaning | Example |
|---|---|---|
| `R` first | Does not wait for the end | [ANIME](02d-anime/), [RANIME](031-ranime/) |
| `D` / `L` / `C` first | At once / constant speed / starts and ends slowly | [DSCROLL](071-dscroll/), [LSCROLL](072-lscroll/), [CSCROLL](073-cscroll/) |
| `P` first or last | The target is a party member | [PMOVEA](040-pmovea/), [DSCROLLP](07f-dscrollp/) |
| `A` last | The target is an entity | [MOVEA](03f-movea/), [DIRA](054-dira/) |
| `A` first (messages) | The window size is computed from the text | [AMESW](064-amesw/), [AASK](06f-aask/) |
| `SW` / `EW` last | Waits for the start / for the end | [REQSW](015-reqsw/), [REQEW](016-reqew/) |
| `SYNC` last | Waits for something started before | [MOVESYNC](07d-movesync/), [FADESYNC](0a7-fadesync/) |
| `KEEP` last | Stays on the last frame | [ANIMEKEEP](02e-animekeep/) |

## How to read a page

Every page has the same sections:

| Section | Content |
|---|---|
| First table | Number, category, size of the stack used, whether the script waits, and how often the game uses the opcode |
| Arguments | What to push, in order: **the first row is pushed first, the last row is the top of the stack**. The inline argument is part of the instruction itself |
| Description | What the opcode does |
| Example | A real use in a script of the game |
| Notes | Traps, bugs, and corrections of older documentation |
| PC implementation | Functions and variables of `FF8_EN.exe` |

"Values in the game scripts" comes from the 866 field scripts the PC version can load (1.4 million instructions). Sixteen more files, such as `bg2f_1a` and `logo`, are left out: they use an [older format](../field-file-format/field-scripts/#older-formats) with other opcode numbers, and their fields are not in `maplist`. "Computed" means that the script gives a variable or the result of a calculation instead of a number.

The names come from a list in the executable (`g_field_opcode_names`, 0xB8E5D8 in `FF8_EN.exe`). Nothing reads it, and it stops at [BROKEN](165-broken/) `0x165`: the 18 opcodes after it were added later, so their original names are unknown. The names used here follow the names of the other opcodes. Older documentation calls nine of them UNKNOWN2 to UNKNOWN17, and Deling still accepts those names. Deling also calls [DISABLEANGELO](166-disableangelo/) ANGELODISABLE and [SHOWTUTORIAL](177-showtutorial/) TUTO.

## Opcodes by category

| Category | Use |
|---|---|
| [Script control](#script-control) | Run, wait, jump and stop |
| [Script calls](#script-calls) | Ask another entity to run a script |
| [Stack and variables](#stack-and-variables) | Constants, variables and calculations |
| [Entity setup](#entity-setup) | Keep or remove an entity when the field loads |
| [Model](#model) | Look of the 3D model |
| [Shadow](#shadow) | Round shadow under a character |
| [Animation](#animation) | Animations of the model |
| [Model offset](#model-offset) | Draw the model away from its entity |
| [Movement](#movement) | Place and move entities |
| [Facing](#facing) | Turn entities |
| [Head movement](#head-movement) | Turn the head only |
| [Walkmesh](#walkmesh) | Open and close parts of the floor |
| [Interaction](#interaction) | Talk, push, collisions and trigger lines |
| [Player control](#player-control) | Controls and buttons |
| [Messages](#messages) | Text windows and questions |
| [Camera scrolling](#camera-scrolling) | Camera and background layers |
| [Background](#background) | Animated parts of the background |
| [Particles](#particles) | Smoke, rain, sparks |
| [Screen effects](#screen-effects) | Fades, colours, shake and vibration |
| [Music](#music) | Field and battle music |
| [Sound effects](#sound-effects) | Sounds, ambience and footsteps |
| [Movies](#movies) | FMV and long sound streams |
| [Party](#party) | Who is in the party and who follows |
| [Battle](#battle) | Battles and their settings |
| [Items, money and cards](#items-money-and-cards) | Give and test what the player has |
| [Draw points and magic](#draw-points-and-magic) | Draw points and spells |
| [GF and story unlocks](#gf-and-story-unlocks) | Odin, Angelo, Rinoa, Ultimecia's Castle |
| [SeeD rank](#seed-rank) | Rank and pay |
| [Menu](#menu) | Open and restrict menus |
| [Countdown timer](#countdown-timer) | Timer on the screen |
| [Gauges](#gauges) | Health bars and similar |
| [Map jumps](#map-jumps) | Leave the field |

### Script control

| Opcode | Name | Effect |
|---|---|---|
| `0x000` | [NOP](000-nop/) | Does nothing, but does not move on either: a script that reaches it is stuck there. |
| `0x002` | [JMP](002-jmp/) | Jumps forward or backward inside the current script. |
| `0x003` | [JPF](003-jpf/) | Pops a value and jumps when it is 0. This is how every `if` and `while` is made. |
| `0x004` | [GJMP](004-gjmp/) | Calls another script of the field like a subroutine. |
| `0x005` | [LBL](005-lbl/) | Starts a script. It is the first instruction of every script. |
| `0x006` | [RET](006-ret/) | Ends the current script and goes back to the one it interrupted. |
| `0x01B` | [DEBUG](01b-debug/) | Development leftover. It sets a flag that nothing reads. |
| `0x01C` | [HALT](01c-halt/) | Stops the current script forever, while the entity keeps answering requests. |
| `0x03C` | [WAIT](03c-wait/) | Pauses the script for a number of frames. |
| `0x0AD` | [GAMEOVER](0ad-gameover/) | Ends the game and goes back to the title screen. |
| `0x0AE` | [ENDING](0ae-ending/) | Does nothing on PC and never continues. |

### Script calls

| Opcode | Name | Effect |
|---|---|---|
| `0x014` | [REQ](014-req/) | Asks another entity to run one of its scripts, without waiting. |
| `0x015` | [REQSW](015-reqsw/) | Asks another entity to run one of its scripts and waits until it starts. |
| `0x016` | [REQEW](016-reqew/) | Asks another entity to run one of its scripts and waits until it ends. |
| `0x017` | [PREQ](017-preq/) | Asks a party member to run one of its scripts, without waiting. |
| `0x018` | [PREQSW](018-preqsw/) | Asks a party member to run one of its scripts and waits until it starts. |
| `0x019` | [PREQEW](019-preqew/) | Asks a party member to run one of its scripts and waits until it ends. |

### Stack and variables

| Opcode | Name | Effect |
|---|---|---|
| `0x001` | [CAL](001-cal/) | Runs one arithmetic, comparison or bitwise operation on the top of the stack. |
| `0x007` | [PSHN\_L](007-pshn-l/) | Pushes a constant on the stack. |
| `0x008` | [PSHI\_L](008-pshi-l/) | Pushes one of the eight temporary registers of the entity. |
| `0x009` | [POPI\_L](009-popi-l/) | Stores the top of the stack in one of the eight temporary registers of the entity. |
| `0x00A` | [PSHM\_B](00a-pshm-b/) | Reads an unsigned 8-bit savemap variable and pushes it on the stack. |
| `0x00B` | [POPM\_B](00b-popm-b/) | Stores the top of the stack in an 8-bit savemap variable. |
| `0x00C` | [PSHM\_W](00c-pshm-w/) | Reads an unsigned 16-bit savemap variable and pushes it on the stack. |
| `0x00D` | [POPM\_W](00d-popm-w/) | Stores the top of the stack in a 16-bit savemap variable. |
| `0x00E` | [PSHM\_L](00e-pshm-l/) | Reads an unsigned 32-bit savemap variable and pushes it on the stack. |
| `0x00F` | [POPM\_L](00f-popm-l/) | Stores the top of the stack in a 32-bit savemap variable. |
| `0x010` | [PSHSM\_B](010-pshsm-b/) | Reads a signed 8-bit savemap variable and pushes it on the stack. |
| `0x011` | [PSHSM\_W](011-pshsm-w/) | Reads a signed 16-bit savemap variable and pushes it on the stack. |
| `0x012` | [PSHSM\_L](012-pshsm-l/) | Reads a signed 32-bit savemap variable and pushes it on the stack. |
| `0x013` | [PSHAC](013-pshac/) | Pushes the ID of an entity of the field, for an opcode that takes an entity as argument. |
| `0x07E` | [CLEAR](07e-clear/) | Sets the story variables to 0. Used when a new game starts. |
| `0x0E8` | [RND](0e8-rnd/) | Gives a random number. |

### Entity setup

| Opcode | Name | Effect |
|---|---|---|
| `0x01A` | [UNUSE](01a-unuse/) | Removes the entity from the field. It only works in the first script of the entity. |
| `0x0E5` | [USE](0e5-use/) | Marks the entity as used in the field. It undoes UNUSE, or the removal done by SETPC. |

### Model

| Opcode | Name | Effect |
|---|---|---|
| `0x02B` | [SETMODEL](02b-setmodel/) | Chooses the 3D model of the entity. |
| `0x060` | [SHOW](060-show/) | Makes a hidden entity visible again. |
| `0x061` | [HIDE](061-hide/) | Makes the entity invisible. It no longer blocks the way and cannot be talked to or pushed. |
| `0x09F` | [SETGETA](09f-setgeta/) | Stores a height offset for the model. No visible effect was found on PC. |
| `0x0A0` | [SETROOTTRANS](0a0-setroottrans/) | Shifts the root of the model along its vertical axis, under its animations. |
| `0x0B7` | [POLYCOLOR](0b7-polycolor/) | Colours the model of this entity. |
| `0x0B8` | [POLYCOLORALL](0b8-polycolorall/) | Colours the models of every entity of the field, to match its light. |
| `0x12D` | [ACTORMODE](12d-actormode/) | Makes the model of this entity semi-transparent, or hides the gunblade it holds. |
| `0x15B` | [OPENEYES](15b-openeyes/) | Keeps the eyes of the model open. They no longer blink. |
| `0x15C` | [CLOSEEYES](15c-closeeyes/) | Closes the eyes of the model. |
| `0x15D` | [BLINKEYES](15d-blinkeyes/) | Makes the eyes of the model blink again, after OPENEYES or CLOSEEYES. |

### Shadow

| Opcode | Name | Effect |
|---|---|---|
| `0x0AF` | [SHADELEVEL](0af-shadelevel/) | Sets how dark the round shadow under the entity is. |
| `0x0B0` | [SHADEFORM](0b0-shadeform/) | Sets the shape of the shadow under the entity, with one radius for each of eight directions. |
| `0x0B3` | [SHADESET](0b3-shadeset/) | Sets the size of the round shadow under the entity. |

### Animation

| Opcode | Name | Effect |
|---|---|---|
| `0x02C` | [BASEANIME](02c-baseanime/) | Sets the idle, walk and run animations of the entity. |
| `0x02D` | [ANIME](02d-anime/) | Plays an animation, then goes back to its idle animation. The script waits for the end. |
| `0x02E` | [ANIMEKEEP](02e-animekeep/) | Plays an animation, then stays on the last frame. The script waits for the end. |
| `0x02F` | [CANIME](02f-canime/) | Plays the chosen frames of an animation, then goes back to its idle animation. The script waits for the end. |
| `0x030` | [CANIMEKEEP](030-canimekeep/) | Plays the chosen frames of an animation, then stays on the last frame. The script waits for the end. |
| `0x031` | [RANIME](031-ranime/) | Plays an animation, then goes back to its idle animation. The script does not wait. |
| `0x032` | [RANIMEKEEP](032-ranimekeep/) | Plays an animation, then stays on the last frame. The script does not wait. |
| `0x033` | [RCANIME](033-rcanime/) | Plays the chosen frames of an animation, then goes back to its idle animation. The script does not wait. |
| `0x034` | [RCANIMEKEEP](034-rcanimekeep/) | Plays the chosen frames of an animation, then stays on the last frame. The script does not wait. |
| `0x035` | [RANIMELOOP](035-ranimeloop/) | Plays an animation, and repeats it. The script does not wait. |
| `0x036` | [RCANIMELOOP](036-rcanimeloop/) | Plays the chosen frames of an animation, and repeats it. The script does not wait. |
| `0x037` | [LADDERANIME](037-ladderanime/) | Sets the three animations used by LADDERUP2 and LADDERDOWN2. |
| `0x044` | [ANIMESYNC](044-animesync/) | Waits until the current animation of the entity has ended. |
| `0x045` | [ANIMESTOP](045-animestop/) | Stops the current animation and goes back to the idle one. |
| `0x0E7` | [ANIMESPEED](0e7-animespeed/) | Sets the speed of the animations of the entity. |
| `0x14A` | [PUSHANIME](14a-pushanime/) | Remembers the current animation of the entity, with its frame, speed and mode. |
| `0x14B` | [POPANIME](14b-popanime/) | Goes back to the animation saved by PUSHANIME. |

### Model offset

| Opcode | Name | Effect |
|---|---|---|
| `0x0F0` | [DOFFSET](0f0-doffset/) | Draws the model at a distance from the entity. |
| `0x0F1` | [LOFFSETS](0f1-loffsets/) | Moves the model offset from one value to another, at constant speed. |
| `0x0F2` | [COFFSETS](0f2-coffsets/) | Moves the model offset from one value to another, starting and ending slowly. |
| `0x0F3` | [LOFFSET](0f3-loffset/) | Moves the model offset from the last one to a new one, at constant speed. |
| `0x0F4` | [COFFSET](0f4-coffset/) | Moves the model offset from the last one to a new one, starting and ending slowly. |
| `0x0F5` | [OFFSETSYNC](0f5-offsetsync/) | Waits until the model offset has finished moving. |

### Movement

| Opcode | Name | Effect |
|---|---|---|
| `0x01D` | [SET](01d-set/) | Places the entity at a point of the walkmesh. The height is found by the engine. |
| `0x01E` | [SET3](01e-set3/) | Places the entity at a point, with its height. |
| `0x023` | [JUMP](023-jump/) | Makes the entity jump in an arc to a point of the walkmesh. |
| `0x024` | [JUMP3](024-jump3/) | Makes the entity jump in an arc to a point of the walkmesh. The height argument is ignored. |
| `0x025` | [LADDERUP](025-ladderup/) | Moves the entity up a ladder in a straight line, with an animation. |
| `0x026` | [LADDERDOWN](026-ladderdown/) | Moves the entity down a ladder in a straight line, with an animation. |
| `0x027` | [LADDERUP2](027-ladderup2/) | Moves the entity up a ladder in three parts: getting on, climbing, getting off. |
| `0x028` | [LADDERDOWN2](028-ladderdown2/) | Moves the entity down a ladder in three parts: getting on, climbing, getting off. |
| `0x03D` | [MSPEED](03d-mspeed/) | Sets how fast the entity moves. |
| `0x03E` | [MOVE](03e-move/) | Makes the entity walk or run to a point, with its animation. |
| `0x03F` | [MOVEA](03f-movea/) | Makes the entity walk or run to another entity, even if that one moves. |
| `0x040` | [PMOVEA](040-pmovea/) | Makes the entity walk or run to a party member, even if they move. |
| `0x041` | [CMOVE](041-cmove/) | Moves the entity to a point without changing its animation or the direction it faces. |
| `0x042` | [FMOVE](042-fmove/) | Moves the entity to a point. It faces the way it goes, but its animation does not change. |
| `0x043` | [PJUMPA](043-pjumpa/) | Makes the entity jump in an arc to where a party member stands. |
| `0x066` | [GETINFO](066-getinfo/) | Reads the position, direction and speed of this entity. |
| `0x070` | [PGETINFO](070-pgetinfo/) | Reads the position, direction and speed of a party member. |
| `0x078` | [RMOVE](078-rmove/) | Makes the entity walk or run to a point, with its animation. The script does not wait. |
| `0x079` | [RMOVEA](079-rmovea/) | Makes the entity walk or run to where another entity stands. The script does not wait. |
| `0x07A` | [RPMOVEA](07a-rpmovea/) | Makes the entity walk or run to where a party member stands. The script does not wait. |
| `0x07B` | [RCMOVE](07b-rcmove/) | Moves the entity to a point without changing its animation or the direction it faces. The script does not wait. |
| `0x07C` | [RFMOVE](07c-rfmove/) | Moves the entity to a point. It faces the way it goes, but its animation does not change. The script does not wait. |
| `0x07D` | [MOVESYNC](07d-movesync/) | Waits until the entity arrives, after a movement that does not wait. |
| `0x0B1` | [FMOVEA](0b1-fmovea/) | Moves the entity to another entity. It faces the way it goes, but its animation does not change. |
| `0x0B2` | [FMOVEP](0b2-fmovep/) | Moves the entity to a party member. It faces the way it goes, but its animation does not change. |
| `0x114` | [COPYINFO](114-copyinfo/) | Moves this entity to the place of another one, with the same direction and speed. |
| `0x115` | [PCOPYINFO](115-pcopyinfo/) | Moves this entity to the place of a party member, with the same direction and speed. |
| `0x123` | [MACCEL](123-maccel/) | Moves the entity to a point while its speed goes up or down to a given value. |
| `0x124` | [MLIMIT](124-mlimit/) | Sets how fast the entity can turn while it moves, so that it takes curves. |
| `0x12B` | [MOVECANCEL](12b-movecancel/) | Stops the movement of another entity, or of this one. |
| `0x12C` | [PMOVECANCEL](12c-pmovecancel/) | Stops the movement of a party member. |
| `0x148` | [MOVEFLUSH](148-moveflush/) | Forgets the movement this script has interrupted, then stops the script like HALT. |
| `0x169` | [DIRLOCK](169-dirlock/) | Chooses whether the entity turns towards where it goes. |
| `0x174` | [LADDERSPEED](174-ladderspeed/) | Sets how fast entities climb ladders. |

### Facing

| Opcode | Name | Effect |
|---|---|---|
| `0x052` | [DIR](052-dir/) | Turns the entity at once to a direction. |
| `0x053` | [DIRP](053-dirp/) | Turns the entity towards a point. |
| `0x054` | [DIRA](054-dira/) | Turns the entity at once towards another entity. |
| `0x055` | [PDIRA](055-pdira/) | Turns the entity at once towards a party member. |
| `0x082` | [LTURNR](082-lturnr/) | Turns the entity to an angle, at constant speed. |
| `0x083` | [LTURNL](083-lturnl/) | Turns the entity to an angle, at constant speed. |
| `0x084` | [CTURNR](084-cturnr/) | Turns the entity to an angle, starting and ending slowly. |
| `0x085` | [CTURNL](085-cturnl/) | Turns the entity to an angle, starting and ending slowly. |
| `0x08F` | [LTURN](08f-lturn/) | Turns the entity towards another entity, at constant speed. |
| `0x090` | [CTURN](090-cturn/) | Turns the entity towards another entity, starting and ending slowly. |
| `0x091` | [PLTURN](091-plturn/) | Turns the entity towards a party member, at constant speed. |
| `0x092` | [PCTURN](092-pcturn/) | Turns the entity towards a party member, starting and ending slowly. |
| `0x16B` | [CLOCKWISETURN](16b-clockwiseturn/) | Turns the entity clockwise to an angle, at constant speed. |
| `0x16C` | [COUNTERCLOCKWISETURN](16c-counterclockwiseturn/) | Turns the entity counterclockwise to an angle, at constant speed. |
| `0x16D` | [CLOCKWISETURN2](16d-clockwiseturn2/) | Turns the entity clockwise to an angle, starting and ending slowly. |
| `0x16E` | [COUNTERCLOCKWISETURN2](16e-counterclockwiseturn2/) | Turns the entity counterclockwise to an angle, starting and ending slowly. |
| `0x170` | [RPCTURN](170-rpcturn/) | Turns the entity towards a party member, starting and ending slowly. The script does not wait. |
| `0x171` | [TURNSYNC](171-turnsync/) | Waits until the entity has finished turning. |

### Head movement

| Opcode | Name | Effect |
|---|---|---|
| `0x0FD` | [FACEDIR](0fd-facedir/) | Turns the head towards a point. The body does not move. |
| `0x0FE` | [FACEDIRA](0fe-facedira/) | Turns the head towards the head of another entity. The body does not move. |
| `0x0FF` | [FACEDIRP](0ff-facedirp/) | Turns the head towards the head of a party member. The body does not move. |
| `0x100` | [FACEDIRLIMIT](100-facedirlimit/) | Sets how far the head of this entity can turn, so that it stays natural. |
| `0x101` | [FACEDIROFF](101-facediroff/) | Turns the head back to the position given by the animation. |
| `0x107` | [FACEDIRINIT](107-facedirinit/) | Prepares the head of this entity for the other head opcodes. |
| `0x108` | [FACEDIRI](108-facediri/) | Turns the head to given angles. The body does not move. |
| `0x10E` | [RFACEDIRI](10e-rfacediri/) | Turns the head to given angles. The script does not wait. |
| `0x10F` | [RFACEDIR](10f-rfacedir/) | Turns the head towards a point. The script does not wait. |
| `0x110` | [RFACEDIRA](110-rfacedira/) | Turns the head towards the head of another entity. The script does not wait. |
| `0x111` | [RFACEDIRP](111-rfacedirp/) | Turns the head towards the head of a party member. The script does not wait. |
| `0x112` | [RFACEDIROFF](112-rfacediroff/) | Turns the head back to the position given by the animation. The script does not wait. |
| `0x113` | [RFACEDIRSYNC](113-rfacedirsync/) | Waits until the head has finished turning. |
| `0x167` | [LOOKDOWN](167-lookdown/) | Makes the entity look down, in 30 frames. |
| `0x168` | [LOOKUP](168-lookup/) | Makes the entity look up, in 30 frames. |

### Walkmesh

| Opcode | Name | Effect |
|---|---|---|
| `0x01F` | [IDLOCK](01f-idlock/) | Closes a walkmesh triangle: nothing can walk onto it. |
| `0x020` | [IDUNLOCK](020-idunlock/) | Opens a walkmesh triangle closed by IDLOCK. |

### Interaction

| Opcode | Name | Effect |
|---|---|---|
| `0x039` | [SETLINE](039-setline/) | Places the line that starts the scripts of a line entity when the player reaches it, and turns it on. |
| `0x03A` | [LINEON](03a-lineon/) | Turns the trigger line of this entity on. |
| `0x03B` | [LINEOFF](03b-lineoff/) | Turns the trigger line of this entity off: the player no longer starts its scripts. |
| `0x057` | [TALKON](057-talkon/) | Lets the player talk to this entity. |
| `0x058` | [TALKOFF](058-talkoff/) | Prevents the player from talking to this entity. |
| `0x059` | [PUSHON](059-pushon/) | Lets the player start the push script of this entity by walking into it. |
| `0x05A` | [PUSHOFF](05a-pushoff/) | Walking into this entity no longer starts its push script. |
| `0x05B` | [ISTOUCH](05b-istouch/) | Tests whether another entity is close to this one. |
| `0x062` | [TALKRADIUS](062-talkradius/) | Sets how close the player must be to talk to this entity. |
| `0x063` | [PUSHRADIUS](063-pushradius/) | Sets the size of the entity for collisions and for its push script. |
| `0x067` | [THROUGHON](067-throughon/) | Lets the player and other entities walk through this one. |
| `0x068` | [THROUGHOFF](068-throughoff/) | Makes this entity block the way again. |
| `0x142` | [DOORLINEOFF](142-doorlineoff/) | The door no longer opens when the player comes close. |
| `0x143` | [DOORLINEON](143-doorlineon/) | The door opens when the player comes close. Doors are on by default. |

### Player control

| Opcode | Name | Effect |
|---|---|---|
| `0x04D` | [UCON](04d-ucon/) | Gives control back to the player and enables the menu. |
| `0x04E` | [UCOFF](04e-ucoff/) | Takes control away from the player and disables the menu. Used at the start of every scene. |
| `0x06D` | [KEYSCAN](06d-keyscan/) | Tests whether a button is held down. |
| `0x06E` | [KEYON](06e-keyon/) | Tests whether a button has just been pressed. |
| `0x0F6` | [RUNENABLE](0f6-runenable/) | Lets the player run again. |
| `0x0F7` | [RUNDISABLE](0f7-rundisable/) | Makes the player walk only. |
| `0x118` | [AXIS](118-axis/) | Changes which way the player walks for each direction of the D-pad. |
| `0x119` | [AXISSYNC](119-axissync/) | Waits until AXIS has finished. |
| `0x139` | [KEY](139-key/) | Gives or takes away the control of the player's character. |
| `0x14C` | [KEYSCAN2](14c-keyscan2/) | Tests whether a button is held down, whatever the player's button settings. |
| `0x14D` | [KEYON2](14d-keyon2/) | Tests whether a button has just been pressed, whatever the player's button settings. |

### Messages

| Opcode | Name | Effect |
|---|---|---|
| `0x046` | [MESW](046-mesw/) | Shows a message in a window and waits until the player closes it. |
| `0x047` | [MES](047-mes/) | Shows a message that stays until the script closes it. The script does not wait. |
| `0x048` | [MESSYNC](048-messync/) | Lets the player close a message shown by MES or AMES, and waits for it. |
| `0x049` | [MESVAR](049-mesvar/) | Gives a number to show in the next messages. |
| `0x04A` | [ASK](04a-ask/) | Shows a message with choices and waits for the answer. |
| `0x04B` | [WINSIZE](04b-winsize/) | Sets the position and size of a message window, for MESW, MES and ASK. |
| `0x04C` | [WINCLOSE](04c-winclose/) | Closes a message window. |
| `0x05F` | [SETMESSPEED](05f-setmesspeed/) | Sets the speed of the text of a window. |
| `0x064` | [AMESW](064-amesw/) | Shows a message and waits until the player closes it. This is the usual dialogue opcode. |
| `0x065` | [AMES](065-ames/) | Shows a message that stays until the script closes it. The script does not wait. |
| `0x06F` | [AASK](06f-aask/) | Shows a message with choices and waits for the answer. This is the usual question opcode. |
| `0x094` | [MESFORCUS](094-mesforcus/) | Chooses which open window reacts to the buttons. |
| `0x106` | [MESMODE](106-mesmode/) | Sets how the next messages of a window look. |
| `0x116` | [RAMESW](116-ramesw/) | Shows a message without waiting. The player closes it when they want. |

### Camera scrolling

| Opcode | Name | Effect |
|---|---|---|
| `0x071` | [DSCROLL](071-dscroll/) | Moves the camera to a position, at once. |
| `0x072` | [LSCROLL](072-lscroll/) | Moves the camera to a position, at constant speed. |
| `0x073` | [CSCROLL](073-cscroll/) | Moves the camera to a position, starting and ending slowly. |
| `0x074` | [DSCROLLA](074-dscrolla/) | Moves the camera to an entity, at once. |
| `0x075` | [LSCROLLA](075-lscrolla/) | Moves the camera to an entity, at constant speed. |
| `0x076` | [CSCROLLA](076-cscrolla/) | Moves the camera to an entity, starting and ending slowly. |
| `0x077` | [SCROLLSYNC](077-scrollsync/) | Waits until the camera has finished moving. |
| `0x07F` | [DSCROLLP](07f-dscrollp/) | Moves the camera to a party member, at once. |
| `0x080` | [LSCROLLP](080-lscrollp/) | Moves the camera to a party member, at constant speed. |
| `0x081` | [CSCROLLP](081-cscrollp/) | Moves the camera to a party member, starting and ending slowly. |
| `0x0D3` | [DSCROLL2](0d3-dscroll2/) | Moves one background layer to a position, at once. |
| `0x0D4` | [LSCROLL2](0d4-lscroll2/) | Moves one background layer to a position, at constant speed. |
| `0x0D5` | [CSCROLL2](0d5-cscroll2/) | Moves one background layer to a position, starting and ending slowly. |
| `0x0D6` | [DSCROLLA2](0d6-dscrolla2/) | Moves one background layer to an entity, at once. |
| `0x0D7` | [LSCROLLA2](0d7-lscrolla2/) | Moves one background layer to an entity, at constant speed. |
| `0x0D8` | [CSCROLLA2](0d8-cscrolla2/) | Moves one background layer to an entity, starting and ending slowly. |
| `0x0D9` | [DSCROLLP2](0d9-dscrollp2/) | Moves one background layer to a party member, at once. |
| `0x0DA` | [LSCROLLP2](0da-lscrollp2/) | Moves one background layer to a party member, at constant speed. |
| `0x0DB` | [CSCROLLP2](0db-cscrollp2/) | Moves one background layer to a party member, starting and ending slowly. |
| `0x0DC` | [SCROLLSYNC2](0dc-scrollsync2/) | Waits until a background layer has finished moving. |
| `0x0DD` | [SCROLLMODE2](0dd-scrollmode2/) | Sets how a background layer follows the camera: this is the parallax effect. |
| `0x10A` | [SETCAMERA](10a-setcamera/) | Chooses which camera of the field is used. |
| `0x120` | [DSCROLL3](120-dscroll3/) | Moves one background layer to a position, at once. The code does the same as DSCROLL2. |
| `0x121` | [LSCROLL3](121-lscroll3/) | Moves one background layer from a start position to an end position, at constant speed. |
| `0x122` | [CSCROLL3](122-cscroll3/) | Moves one background layer from a start position to an end position, starting and ending slowly. |
| `0x13E` | [SCROLLRATIO2](13e-scrollratio2/) | Sets how much a background layer follows the camera. |

### Background

| Opcode | Name | Effect |
|---|---|---|
| `0x095` | [BGANIME](095-bganime/) | Plays an animation of the background once, and waits for its end. |
| `0x096` | [RBGANIME](096-rbganime/) | Plays an animation of the background once. The script does not wait. |
| `0x097` | [RBGANIMELOOP](097-rbganimeloop/) | Repeats an animation of the background. The script does not wait. |
| `0x098` | [BGANIMESYNC](098-bganimesync/) | Waits until the animation of this background entity ends. |
| `0x099` | [BGDRAW](099-bgdraw/) | Shows one state of a part of the background. |
| `0x09A` | [BGOFF](09a-bgoff/) | Stops drawing this part of the background. |
| `0x09B` | [BGANIMESPEED](09b-bganimespeed/) | Sets how long each state of a background animation stays on the screen. |
| `0x0CE` | [BGANIMEFLAG](0ce-bganimeflag/) | Does nothing on PC. |
| `0x0D0` | [BGSHADE](0d0-bgshade/) | Changes the colour of a part of the background from one to another, and waits. |
| `0x0D1` | [BGSHADESTOP](0d1-bgshadestop/) | Stops the colour change of this background entity. |
| `0x0D2` | [RBGSHADELOOP](0d2-rbgshadeloop/) | Makes a part of the background go back and forth between two colours. Used for lights. |
| `0x117` | [BGSHADEOFF](117-bgshadeoff/) | Stops the colour change of this background entity and sets its colours to 0. |
| `0x11C` | [BGCLEAR](11c-bgclear/) | Clears the screen before each frame is drawn. |

### Particles

| Opcode | Name | Effect |
|---|---|---|
| `0x14E` | [PARTICLEON](14e-particleon/) | Starts a particle emitter of the field: smoke, rain, sparks... |
| `0x14F` | [PARTICLEOFF](14f-particleoff/) | Stops a particle emitter of the field. |
| `0x154` | [PARTICLESET](154-particleset/) | Starts a particle emitter that follows this entity. |

### Screen effects

| Opcode | Name | Effect |
|---|---|---|
| `0x0A1` | [SETVIBRATE](0a1-setvibrate/) | Makes the controller vibrate. |
| `0x0A2` | [STOPVIBRATE](0a2-stopvibrate/) | Does nothing on PC. |
| `0x0A5` | [FADEIN](0a5-fadein/) | Fades the screen from black to the picture, in 16 frames. |
| `0x0A6` | [FADEOUT](0a6-fadeout/) | Fades the screen to black, in 32 frames. |
| `0x0A7` | [FADESYNC](0a7-fadesync/) | Waits until FADEIN or FADEOUT has finished. |
| `0x0A8` | [SHAKE](0a8-shake/) | Shakes the screen until SHAKEOFF. |
| `0x0A9` | [SHAKEOFF](0a9-shakeoff/) | Stops SHAKE. The current swing ends first. |
| `0x0AA` | [FADEBLACK](0aa-fadeblack/) | Turns the screen black at once. There is no fade. |
| `0x0B6` | [FADENONE](0b6-fadenone/) | Shows the picture at once and removes any fade or colour. |
| `0x0E9` | [DCOLADD](0e9-dcoladd/) | Adds a colour to the whole screen at once. |
| `0x0EA` | [DCOLSUB](0ea-dcolsub/) | Removes a colour from the whole screen at once. |
| `0x0EB` | [TCOLADD](0eb-tcoladd/) | Goes little by little from the current colour of the screen to a new one, which is added to the picture. |
| `0x0EC` | [TCOLSUB](0ec-tcolsub/) | Goes little by little from the current colour of the screen to a new one, which is removed from the picture. |
| `0x0ED` | [FCOLADD](0ed-fcoladd/) | Goes little by little from one colour to another, added to the picture. |
| `0x0EE` | [FCOLSUB](0ee-fcolsub/) | Goes little by little from one colour to another, removed from the picture. This is the usual way to fade to black and back. |
| `0x0EF` | [COLSYNC](0ef-colsync/) | Waits until the colour change of the screen ends. |

### Music

| Opcode | Name | Effect |
|---|---|---|
| `0x0B4` | [MUSICCHANGE](0b4-musicchange/) | Plays the music loaded by MUSICLOAD instead of the current one. |
| `0x0B5` | [MUSICLOAD](0b5-musicload/) | Loads a music, without playing it. |
| `0x0BA` | [CROSSMUSIC](0ba-crossmusic/) | Plays the music loaded by MUSICLOAD instead of the current one, at a given volume. |
| `0x0BB` | [DUALMUSIC](0bb-dualmusic/) | Plays the music loaded by MUSICLOAD on top of the current one. |
| `0x0BF` | [MUSICSTOP](0bf-musicstop/) | Stops a music. |
| `0x0C0` | [MUSICVOL](0c0-musicvol/) | Sets the volume of a music. |
| `0x0C1` | [MUSICVOLTRANS](0c1-musicvoltrans/) | Changes the volume of a music little by little. |
| `0x0C2` | [MUSICVOLFADE](0c2-musicvolfade/) | Sets the volume of a music, then changes it little by little. |
| `0x0CB` | [SETBATTLEMUSIC](0cb-setbattlemusic/) | Chooses the music of the next battles. |
| `0x135` | [CHOICEMUSIC](135-choicemusic/) | Plays the concert of Fisherman's Horizon, with the chosen instruments. |
| `0x140` | [MUSICSTATUS](140-musicstatus/) | Tests whether a music is playing. |
| `0x141` | [MUSICREPLAY](141-musicreplay/) | Plays the last music of the field again, from the start. |
| `0x144` | [MUSICSKIP](144-musicskip/) | Plays the music loaded by MUSICLOAD from a given place, to continue a music in the next field. |
| `0x149` | [MUSICVOLSYNC](149-musicvolsync/) | Does not wait on PC. It was meant to wait for the end of MUSICVOLTRANS. |
| `0x150` | [KEYSIGNCHANGE](150-keysignchange/) | Does nothing on PC. |
| `0x16F` | [GETMUSICPOS](16f-getmusicpos/) | Gives the current place in the music. On PC the result is always 0. |

### Sound effects

| Opcode | Name | Effect |
|---|---|---|
| `0x021` | [EFFECTPLAY2](021-effectplay2/) | Plays a sound effect from the sound list of the field. |
| `0x022` | [FOOTSTEP](022-footstep/) | Chooses the footstep sounds of the entity, for example for grass or metal. |
| `0x0BC` | [EFFECTPLAY](0bc-effectplay/) | Plays a sound effect of the game, even if it is not in the sound list of the field. |
| `0x0BD` | [EFFECTLOAD](0bd-effectload/) | Chooses the ambient sound bank of the field. |
| `0x0BE` | [LOADSYNC](0be-loadsync/) | Does nothing on PC. |
| `0x0C3` | [ALLSEVOL](0c3-allsevol/) | Sets the volume of every sound effect. |
| `0x0C4` | [ALLSEVOLTRANS](0c4-allsevoltrans/) | Changes the volume of every sound effect little by little. |
| `0x0C5` | [ALLSEPOS](0c5-allsepos/) | Sets the left and right balance of every sound effect. |
| `0x0C6` | [ALLSEPOSTRANS](0c6-allsepostrans/) | Moves every sound effect to the left or to the right little by little. |
| `0x0C7` | [SEVOL](0c7-sevol/) | Sets the volume of a sound effect. |
| `0x0C8` | [SEVOLTRANS](0c8-sevoltrans/) | Changes the volume of a sound effect little by little. |
| `0x0C9` | [SEPOS](0c9-sepos/) | Sets the left and right balance of a sound effect. |
| `0x0CA` | [SEPOSTRANS](0ca-sepostrans/) | Moves a sound effect to the left or to the right little by little. |
| `0x0CD` | [SESTOP](0cd-sestop/) | Stops a sound effect. |
| `0x0CF` | [INITSOUND](0cf-initsound/) | Stops every sound effect and puts all volumes and pans back to normal. |
| `0x0E0` | [FOOTSTEPON](0e0-footstepon/) | Turns on the footstep sounds of the entity. |
| `0x0E1` | [FOOTSTEPOFF](0e1-footstepoff/) | Turns off the footstep sounds of the entity. |
| `0x0E2` | [FOOTSTEPOFFALL](0e2-footstepoffall/) | Turns off the footstep sounds of every entity. |
| `0x0E3` | [FOOTSTEPCUT](0e3-footstepcut/) | Goes back to the default footstep sounds, after FOOTSTEP. |
| `0x10C` | [FOOTSTEPCOPY](10c-footstepcopy/) | Gives the footstep sounds of this entity (FOOTSTEP) to every entity. |
| `0x172` | [SESTATUS](172-sestatus/) | Was meant to test whether a sound effect is playing. On PC the result is always 0. |
| `0x173` | [PRESERVESOUNDCHANNEL](173-preservesoundchannel/) | Keeps a sound effect playing when the next field loads. |

### Movies

| Opcode | Name | Effect |
|---|---|---|
| `0x04F` | [MOVIE](04f-movie/) | Starts the movie prepared by MOVIEREADY. |
| `0x050` | [MOVIESYNC](050-moviesync/) | Waits until the current movie ends. |
| `0x056` | [SPUREADY](056-spuready/) | Starts a long sound that a scene follows, and resets its frame counter. |
| `0x0A3` | [MOVIEREADY](0a3-movieready/) | Prepares a movie, to be started by MOVIE. |
| `0x132` | [MOVIECUT](132-moviecut/) | Turns off every movie: MOVIEREADY, MOVIE and MOVIESYNC then do nothing. |
| `0x134` | [SETDCAMERA](134-setdcamera/) | Turns the mask that hides characters behind the picture of a movie on or off. |
| `0x164` | [SPUSYNC](164-spusync/) | Waits until a number of frames has passed since SPUREADY. |

### Party

| Opcode | Name | Effect |
|---|---|---|
| `0x051` | [SETPC](051-setpc/) | Tells which playable character this entity is. |
| `0x086` | [ADDPARTY](086-addparty/) | Puts a character in the first free place of the party. |
| `0x087` | [SUBPARTY](087-subparty/) | Takes a character out of the party. |
| `0x088` | [CHANGEPARTY](088-changeparty/) | Puts a character in a given place of the party, instead of whoever is there. |
| `0x089` | [REFRESHPARTY](089-refreshparty/) | Finds the entities of the current party members again. |
| `0x08A` | [SETPARTY](08a-setparty/) | Chooses the three members of the party. |
| `0x08B` | [ISPARTY](08b-isparty/) | Tests whether a character is in the party. |
| `0x08C` | [ADDMEMBER](08c-addmember/) | Makes a character available. The party of three does not change. |
| `0x08D` | [SUBMEMBER](08d-submember/) | Makes a character unavailable and takes off what they have junctioned. |
| `0x08E` | [ISMEMBER](08e-ismember/) | Tests whether a character is available, even if they are not in the party of three. |
| `0x093` | [JOIN](093-join/) | Makes the two other party members walk to this entity, then follow the player again. |
| `0x0AB` | [FOLLOWOFF](0ab-followoff/) | This party member no longer follows the player. |
| `0x0AC` | [FOLLOWON](0ac-followon/) | This party member follows the player again. |
| `0x0E6` | [SPLIT](0e6-split/) | Sends each of the three party members to a point. Used at the start of scenes. |
| `0x0FA` | [INITTRACE](0fa-inittrace/) | Forgets the path the two followers walk on, and starts it again from where the player is. |
| `0x0FB` | [SETDRESS](0fb-setdress/) | Chooses the clothes a character wears in battle and in the menu. |
| `0x0FC` | [GETDRESS](0fc-getdress/) | Reads which clothes a character wears. |
| `0x109` | [JUNCTION](109-junction/) | Starts or ends a Laguna dream. |
| `0x11D` | [GETPARTY](11d-getparty/) | Reads which character is in a place of the party. |
| `0x128` | [RESETGF](128-resetgf/) | Takes off all the GF, magic and abilities a character has junctioned. |
| `0x12A` | [REST](12a-rest/) | Heals the HP and status of the whole group, as a night at the hotel does. |
| `0x13F` | [WHOAMI](13f-whoami/) | During a Laguna dream, tells which party member is behind a character. |
| `0x145` | [DYING](145-dying/) | Gives 1 HP to the party members who have none. |
| `0x146` | [SETHP](146-sethp/) | Sets the HP of a character. |
| `0x147` | [GETHP](147-gethp/) | Reads the HP of a character. |
| `0x162` | [SWAP](162-swap/) | Exchanges the party with the second one, in Ultimecia's Castle. |
| `0x163` | [SETPARTY2](163-setparty2/) | Puts the characters who are not in the party in the second party, used by SWAP. |

### Battle

| Opcode | Name | Effect |
|---|---|---|
| `0x069` | [BATTLE](069-battle/) | Starts a battle. |
| `0x06A` | [BATTLERESULT](06a-battleresult/) | Reads how the last battle ended. |
| `0x06B` | [BATTLEON](06b-battleon/) | Enables random battles. |
| `0x06C` | [BATTLEOFF](06c-battleoff/) | Disables random battles. BATTLE still works. |
| `0x0CC` | [BATTLEMODE](0cc-battlemode/) | Sets the flags of the random battles of the field. |
| `0x10B` | [BATTLECUT](10b-battlecut/) | Turns off every battle: random ones and those started by BATTLE. |

### Items, money and cards

| Opcode | Name | Effect |
|---|---|---|
| `0x125` | [ADDITEM](125-additem/) | Gives items to the player. |
| `0x136` | [GETCARD](136-getcard/) | Gives a Triple Triad card to the player. |
| `0x13A` | [CARDGAME](13a-cardgame/) | Starts a game of Triple Triad. |
| `0x151` | [ADDGIL](151-addgil/) | Gives gil to the player, or takes some. |
| `0x152` | [ADDPASTGIL](152-addpastgil/) | Gives gil to Laguna's party, or takes some. Their money is separate. |
| `0x15E` | [SETCARD](15e-setcard/) | Moves a Triple Triad card to someone. |
| `0x15F` | [HOWMANYCARD](15f-howmanycard/) | Counts how many copies of a card the player has. |
| `0x160` | [WHERECARD](160-wherecard/) | Tells who has a rare card. |
| `0x16A` | [HASITEM](16a-hasitem/) | Tests whether the player has an item. |

### Draw points and magic

| Opcode | Name | Effect |
|---|---|---|
| `0x137` | [DRAWPOINT](137-drawpoint/) | Runs a whole draw point: messages, choice of the character, and magic received. |
| `0x155` | [SETDRAWPOINT](155-setdrawpoint/) | Shows the swirl of the draw point of the field, at the position of this entity. |
| `0x161` | [ADDMAGIC](161-addmagic/) | Gives spells to a party member. |
| `0x175` | [SETDRAWPOINTID](175-setdrawpointid/) | Tells which draw point is in this field, so that the swirl shows its state. |

### GF and story unlocks

| Opcode | Name | Effect |
|---|---|---|
| `0x126` | [SETWITCH](126-setwitch/) | Unlocks the Angel Wing limit break of Rinoa, or removes it. |
| `0x127` | [SETODIN](127-setodin/) | Unlocks Odin, as if the player had beaten him. |
| `0x157` | [LASTIN](157-lastin/) | Starts the rules of Ultimecia's Castle: sealed functions and two parties. |
| `0x158` | [LASTOUT](158-lastout/) | Ends the rules of Ultimecia's Castle: all functions are available again. |
| `0x159` | [SEALEDOFF](159-sealedoff/) | Gives back one or more sealed functions in Ultimecia's Castle. |
| `0x166` | [DISABLEANGELO](166-disableangelo/) | Prevents Angelo from taking part in battles, or allows it again. |

### SeeD rank

| Opcode | Name | Effect |
|---|---|---|
| `0x102` | [SALARYOFF](102-salaryoff/) | Stops the SeeD pay, and its messages. |
| `0x103` | [SALARYON](103-salaryon/) | Starts the SeeD pay, and its messages. |
| `0x104` | [SALARYDISPOFF](104-salarydispoff/) | Hides the message shown when the SeeD pay arrives. The money is still paid. |
| `0x105` | [SALARYDISPON](105-salarydispon/) | Shows the message when the SeeD pay arrives. |
| `0x153` | [ADDSEEDLEVEL](153-addseedlevel/) | Adds points to the SeeD rank, or removes some. |

### Menu

| Opcode | Name | Effect |
|---|---|---|
| `0x0DE` | [MENUENABLE](0de-menuenable/) | Lets the player open the menu. |
| `0x0DF` | [MENUDISABLE](0df-menudisable/) | Prevents the player from opening the menu. |
| `0x11A` | [MENUNORMAL](11a-menunormal/) | Opens the main menu. |
| `0x11B` | [MENUPHS](11b-menuphs/) | Opens the PHS menu, where the player chooses the party. |
| `0x11E` | [MENUSHOP](11e-menushop/) | Opens a shop. |
| `0x129` | [MENUNAME](129-menuname/) | Opens the screen where the player chooses a name. For a GF, the party also receives it. |
| `0x12E` | [MENUSAVE](12e-menusave/) | Opens the save menu. |
| `0x12F` | [SAVEENABLE](12f-saveenable/) | Allows or forbids saving from the menu. |
| `0x130` | [PHSENABLE](130-phsenable/) | Allows or forbids changing the party from the menu. |
| `0x131` | [HOLD](131-hold/) | Prevents the player from moving a character in or out of the party, or allows it again. |
| `0x133` | [SETPLACE](133-setplace/) | Sets the name of the place shown in the menu and on saved games. |
| `0x138` | [PHSPOWER](138-phspower/) | Turns on or off the possibility of changing the party, everywhere in the game. |
| `0x156` | [MENUTIPS](156-menutips/) | Adds a topic to the Information page of the Tutorial menu. |
| `0x15A` | [MENUTUTO](15a-menututo/) | Opens the Tutorial menu. |
| `0x177` | [SHOWTUTORIAL](177-showtutorial/) | Shows one tutorial, such as the explanation of junctions. |

### Countdown timer

| Opcode | Name | Effect |
|---|---|---|
| `0x09C` | [SETTIMER](09c-settimer/) | Sets the time left on the countdown timer. |
| `0x09D` | [DISPTIMER](09d-disptimer/) | Shows the countdown timer and starts it. |
| `0x09E` | [SHADETIMER](09e-shadetimer/) | Sets the shade of the digits of the countdown timer. |
| `0x0A4` | [GETTIMER](0a4-gettimer/) | Reads the time left on the countdown timer. |
| `0x0B9` | [KILLTIMER](0b9-killtimer/) | Stops the countdown timer and hides it. |

### Gauges

| Opcode | Name | Effect |
|---|---|---|
| `0x13B` | [SETBAR](13b-setbar/) | Changes the value shown by a gauge. |
| `0x13C` | [DISPBAR](13c-dispbar/) | Shows a gauge, for example the health of the two fighters in Balamb Garden. |
| `0x13D` | [KILLBAR](13d-killbar/) | Removes a gauge from the screen. |
| `0x165` | [BROKEN](165-broken/) | Shows a gauge, like DISPBAR, with a chosen width. |

### Map jumps

| Opcode | Name | Effect |
|---|---|---|
| `0x029` | [MAPJUMP](029-mapjump/) | Leaves the field and loads another one. |
| `0x02A` | [MAPJUMP3](02a-mapjump3/) | Leaves the field and loads another one. The height it takes is ignored. |
| `0x038` | [DISCJUMP](038-discjump/) | Asks for another disc, then loads a field. |
| `0x05C` | [MAPJUMP0](05c-mapjump0/) | Leaves the field and loads another one, placing the player at the centre of a triangle. |
| `0x05D` | [MAPJUMPON](05d-mapjumpon/) | Lets the player leave the field through its exits again. |
| `0x05E` | [MAPJUMPOFF](05e-mapjumpoff/) | Prevents the player from leaving the field by walking through its exits. |
| `0x0E4` | [PREMAPJUMP](0e4-premapjump/) | Tells the engine where an exit made by a script leads, without jumping. It has no effect on PC. |
| `0x0F8` | [MAPFADEOFF](0f8-mapfadeoff/) | The screen does not fade to black the next time the player leaves the field. |
| `0x0F9` | [MAPFADEON](0f9-mapfadeon/) | The screen fades to black when the player leaves the field. This is the normal behaviour. |
| `0x10D` | [WORLDMAPJUMP](10d-worldmapjump/) | Leaves the field and goes to the world map. |
| `0x11F` | [DISC](11f-disc/) | Sets the disc the game asks for at the next DISCJUMP. |
| `0x176` | [PREMAPJUMP2](176-premapjump2/) | Does nothing on PC. |

See also the [opcode handler table](handler-table/), in numerical order.
