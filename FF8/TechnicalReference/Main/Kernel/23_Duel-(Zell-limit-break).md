---
layout: default
title: Duel (zell limit break)
nav_order: 25
parent: Kernel
permalink: /technical-reference/main/kernel/duel-zell-limit-break/
---

## General

| Offset | Sections | Section Size |
|--------|----------|--------------|
| 0x48B8 | 10       | 32 bytes     |

## Sections

| Offset | Ability         |
|--------|-----------------|
| 0x48B8 | Punch Rush      |
| 0x48D8 | Booya           |
| 0x48F8 | Heel Drop       |
| 0x4918 | Mach Kick       |
| 0x4938 | Dolphin Blow    |
| 0x4958 | Meteor Strike   |
| 0x4978 | Burning Rave    |
| 0x4998 | Meteor Barret   |
| 0x49B8 | Different Beat  |
| 0x49D8 | My Final Heaven |

## Section Structure

| Offset | Length  | Description                 |
|--------|---------|-----------------------------|
| 0x0000 | 2 bytes | Offset to limit name        |
| 0x0002 | 2 bytes | Offset to limit description |
| 0x0004 | 2 bytes | Attack animation — effect ID (`AttackAnimationID`), not a Magic-section entry ID                    |
| 0x0006 | 1 byte  | Attack type                 |
| 0x0007 | 1 byte  | Attack power                |
| 0x0008 | 1 byte  | Target hit animation — the hit/impact animation byte. Duel swaps the flags/animation byte order vs. Magic/Enemy-attack layouts (`Battle_applyDamage`) |
| 0x0009 | 1 byte  | Padding (unused; IDA: 0 xrefs) |
| 0x000A | 1 byte  | Target Info                 |
| 0x000B | 1 bytes | Attack flags — behavior bitfield (low 2 bits also stored as the last-attacker `ATTACK_FLAG`) |
| 0x000C | 1 byte  | [Hit count]({{site.baseurl}}/technical-reference/list/kernel#hit-count) |
| 0x000D | 1 byte  | Element Attack              |
| 0x000E | 1 byte  | Element Attack %            |
| 0x000F | 1 byte  | Status attack accuracy       |
| 0x0010 | 2 bytes | [Sequence Button 1](#sequence-buttons) — also carries the [finisher flag](#the-finisher-flag-bit-0x0100-of-button-1) in bit 0x0100 |
| 0x0012 | 2 bytes | Sequence Button 2           |
| 0x0014 | 2 bytes | Sequence Button 3           |
| 0x0016 | 2 bytes | Sequence Button 4           |
| 0x0018 | 2 bytes | Sequence Button 5           |
| 0x001A | 2 bytes | [Status 1]({{site.baseurl}}/technical-reference/list/status-flags#status-1) (statuses 0-15)    |
| 0x001C | 4 bytes | [Status 2]({{site.baseurl}}/technical-reference/list/status-flags#status-2) (statuses 16-47)   |

## Sequence buttons

Each of the five slots is a `u16`, but it is **never used raw** — the engine masks it with `0xF0FF`
everywhere, and bit `0x0100` of *button 1 only* is not a button at all but a finisher flag.

### The button bits

`BattleMenu_ZellDuel_Update` (0x4AF840) builds the recorded input as
`(unsigned __int8)read_pad_pressed_raw(...) | (ctx+20 & 0xF000)` — the low byte from the engine pad
mask plus the D-pad nibble — and compares it against `stored & 0xF0FF`. `BuildZellDuelMenu`
(0x4B0280) picks the on-screen glyph from the *index of the lowest set bit* of the same masked value
(icon id = bit index + 0x80).

Each bit is a remappable **slot**, not a fixed key: the value stored in the kernel never changes,
but which key or pad button performs it depends on the player's controls. The table gives the slot's
default gamepad button and the `ff8input.cfg` line that rebinds it — `Create_ff8input_cfg`
(0x498CB0) writes the fourteen commands in order and `sub_498550` maps each one to its pad bit.

| Value    | Default pad button | `ff8input.cfg` command |
|----------|--------------------|------------------------|
| `0x0001` | L2                 | 7. `RotLt`             |
| `0x0002` | R2                 | 8. `RotRt`             |
| `0x0004` | L1                 | 5. `Toggle`            |
| `0x0008` | R1                 | 6. `Trigger`           |
| `0x0010` | Triangle           | 4. `Menu`              |
| `0x0020` | Circle             | 1. `Select`            |
| `0x0040` | Cross              | 2. `Exit`              |
| `0x0080` | Square             | 3. `Misc`              |
| `0x1000` | Up                 | 11. `Up`               |
| `0x2000` | Right              | 14. `Right`            |
| `0x4000` | Down               | 12. `Down`             |
| `0x8000` | Left               | 13. `Left`             |
| `0xFFFF` | *unused slot*      |                        |

Two more commands exist but cannot appear in a Duel input: `9. Start` (`0x0800`) and
`10. Select` (`0x0100`) are above the low byte the matcher reads — which is exactly why `0x0100`
was free to be reused as the finisher flag below.

The number of the line is what counts, not its name: `Create_ff8input_cfg` writes the names above, but the file
of the Steam version names lines 1 to 4 `Menu`, `Select`, `Misc` and `Exit`. The button drawn in the menus is the
one bound to that line. With `227, 225, 224, 226` on lines 1 to 4 (pad buttons 4, 2, 1, 3), slot `0x0020` is
drawn as Triangle and slot `0x0010` as Circle (FFNx's `ff8_use_gamepad_icons`), the other way round from the table.

> **This corrects an earlier version of this page**, which listed the raw PSX hardware button word
> (directions at `0x0010`-`0x0080`, face buttons at `0x1000`-`0x8000`, finisher at `0x0001`). The
> kernel stores the *engine* pad mask instead, whose two halves are swapped relative to the hardware
> word. The give-away is Dolphin Blow, whose four inputs are `0x0004 0x0008 0x0004 0x0008`: those are
> L1/R1 in the engine mask, but R3/Start in the hardware word — and the PC input layer can never emit
> R3 or Start (`sub_498550` emits `0x0001`-`0x0100`, `0x0800` and `0x1000`-`0x8000`, never `0x0200`
> or `0x0400`). No vanilla entry sets `0x0001` at all.

The pad-button names match the engine pad mask documented for the button-remap table (bits 0-11 =
L2, R2, L1, R1, Triangle, Circle, Cross, Square, Select, L3, R3, Start). The direction bits are
confirmed the same way, through `Create_ff8input_cfg`'s command order, and corroborated by My Final
Heaven reading as a full clockwise circle.

Bits `0x0200` and `0x0400` (L3/R3) are masked off and unreachable anyway — `sub_498550` never emits
them, which is why the Controls menu greys those rows out without an analog pad. The same
goes for bit `0x0100` of buttons 2-5.

`0xFFFF` marks an unused slot. The matcher counts a move's inputs by walking **back** from button 5
while the slot reads `0xFFFF`, so the used slots must be packed from button 1 with no gap in the
middle.

### The two-button flag (bit `0x0800`)

No vanilla input sets it. The limit page of the status menu (`0x4CD190`) reads it as "this input is two
buttons": it draws the icons of the two lowest set bits of `stored & 0xF0FF` side by side, instead of
one. Nothing else reads it: in battle, `BuildZellDuelMenu` only ever draws the first button, and so does
the Combat King page of the magazine menu.

Set on an input that holds a single button, the search for a second one returns `-1` and the page draws
icon `128 - 1 = 127`, a small double arrow, after the button. That is what a word made by writing a
button over an unused slot without clearing it (`0xFFFF` -> `0x0F10`) looks like in game.

The matcher compares the whole masked word, so an input holding two buttons is done by pressing both in the
same input poll. Pressed in two polls, they are recorded as two inputs, even when the first is still held.
Tested in game at 15 fps, the flag set:

| Input                | Pressed                                         | Result                          |
|----------------------|-------------------------------------------------|---------------------------------|
| L1 + ○ (`0x0824`)    | on the same frame                               | accepted                        |
| L1 + ○               | one frame apart (0.07 s), the first still held  | refused, recorded as two inputs |
| ↓ + ✕ (`0x4840`)     | on the same frame                               | accepted                        |
| 5 two-button inputs  | each pair on the same frame                     | accepted, the move comes out    |

Two directions cannot be asked of a player on the analog stick, which gives one at a time, and L2 + R2
is the escape command.

| Screen                        | Function                                | Step per input | Two buttons            |
|-------------------------------|-----------------------------------------|----------------|------------------------|
| Status menu, limit page       | `0x4CD190`                              | 40 px          | both, 16 px apart      |
| Battle, Duel window           | `BattleMenu_ZellDuel_Draw` (`0x4B00E0`) | 24 px          | only the lowest bit's  |
| Magazine page (Combat King)   | `Menu_ItemMagazine_DrawPage` (`0x4FD6E0`) | 40 px        | only the lowest bit's  |

The Duel window cannot show a second button by data alone: its rows hold one icon id per input (5 bytes a
row at `0x1D76770`). The window is 242 x 52 at (12, 164), in a 320 x 216 screen, its first icon at x = 131:
five inputs already reach its right edge.

FF8UltimateEditor's SolomonRing edits these inputs with its "Double button" box, and sets or clears the flag
by itself.

### The order of two buttons (bit `0x0400`, Cronos)

The word holds no order: every screen of the game draws the lower button first (L2, R2, L1, R1, Triangle,
Circle, Cross, Square, Up, Right, Down, Left). Cronos uses bit `0x0400`, which no game code reads, for "the
higher button first": a Square + Triangle input is `0x0C90`, and Triangle + Square `0x0890`. Only Cronos's
DLLs read it: `DuelDoubleButton.dll` (the Duel window and the Combat King pages) and `DuelPadButtons.dll`
(the limit page of the status menu). SolomonRing sets it only with its Cronos box ticked, and keeps it
unchanged without the box, where it shows the pair in the game's order. The bit is only kept with two
buttons.

### Showing and doing two-button inputs in battle (Cronos `DuelDoubleButton.dll`)

The Cronos mod adds what the game lacks with a DLL of three 5-byte hooks:

| Hook       | Function                                  | Vanilla instruction                   | What the DLL does there |
|------------|-------------------------------------------|---------------------------------------|-------------------------|
| `0x4AF917` | `BattleMenu_ZellDuel_Update`              | `test cx, cx` / `jz` (cx = pressed)   | Joins a press to the last ring entry instead of making a new one (below) |
| `0x4B0110` | `BattleMenu_ZellDuel_Draw`                | `mov eax, offset` row flags (`0x1D7676A`) | Draws the rows in the two-line layout (below) |
| `0x4FD81D` | `Menu_ItemMagazine_DrawPage`              | `and eax, 0F0FFh` (the input to draw) | Draws both buttons, 16 px apart, as the status menu does |

**Input.** Buttons going down at most 3 menu ticks (0.05 s; the menu ticks 60 times a second at 15 and at
30 fps; Cronos's `FF8Battle30.dll` reads the pad twice a 30 fps frame, so 3 menu ticks are 3 pad reads, while
vanilla's 15 fps reads it every 4 ticks) after the last ring entry join that entry when the entry's buttons are still held and the two together
are the input a shown row waits for at that position. Every other press makes a new entry, as in vanilla, so
moves without a double button never merge anything. Tested in game in Cronos at 30 fps: pairs
pressed 1 frame apart (2 pad reads) are accepted, 2 frames apart (4 pad reads) are recorded as two inputs.

**Duel window.** When at least one move of kernel.bin has a double button, the whole Duel uses this layout
(otherwise vanilla code draws vanilla's window):

- The window is 39 px taller: 242 x 91 at (12, 125), its bottom where vanilla's is.
- Each row takes two 13 px lines: the move's name at x = 17, then its inputs from x = 18 to 250.
- The two buttons of a double input sit side by side, 2 px from a white "+" (6 px, 2 px thick) between them:
  `L1+△ · ✕`.
- Inputs are 8 px apart, with the dot icon (55) centred in the gap.

A button is either a picture (the d-pad, and every button with FFNx's `ff8_use_gamepad_icons`) or its key
name ("B5"). Neither fills the 16 px the game gives it. To centre the "+" and the dots, the DLL lays the
inputs out from what is visible of each button. It measures each one by drawing it once off screen (x = -600):

- icons 128-143, from the quad they produce;
- key names, from `get_command_key` (`0x468260`) and `Text_CalcWidth` (`0x4A0F80`).

A line too long for the window first narrows the gap around each "+", then the gap between inputs. The dots
are left out when that gap is under 5 px.

The "+" is two plain rectangles drawn with the gouraud quad of the ATB gauges (`sub_49C030`). Menu sprites
and rectangles are layered in drawing order, the first one drawn on top: a box drawn behind a pair would
have to come after its icons.

### The pad's own buttons, and each player's Duel buttons (Cronos `DuelPadButtons.dll`)

A Duel input is a game button (the slots above), reached from the pad through the controls of
`ff8input.cfg`. So the button a player presses for a "Circle" in a move depends on the controls: with the
Steam version's file (`227, 225, 224, 226` on lines 1 to 4) and FFNx's pad layout when Junction VIII starts
the game, the game's Circle is on the pad's Triangle and its Triangle on the pad's Circle. Cross and Square
match. This is also the trap when reading these values in an editor.

The Cronos mod makes a Duel button the pad's own button: a Circle in kernel.bin is the pad's Circle, whatever
the controls, and is drawn as one. Each player can then move a Duel button to another pad button, for that
save only, without touching `ff8input.cfg`.

**The pad button behind a game button.** `ff8input.cfg`'s Joystick lines are read in their order
(`Read_ff8input_cfg` `0x498B50`, index = line number - 1) into 8 slots at `0x1D2A290`, which
`input_set_command_user_keys` (`0x498F70`) gives to Circle, Cross, Square, Triangle, L1, R1, L2, R2. A
slot's value is 224 + the pad button (FFNx's `rgbButtons` index). FFNx names those buttons in one of two
layouts:

| Layout | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|--------|---|---|---|---|---|---|---|---|---|---|
| Steam stock launcher | Cross | Circle | Square | Triangle | L1 | R1 | Select | Start | L2 | R2 |
| Any other start | Square | Cross | Circle | Triangle | L1 | R1 | L2 | R2 | Select | Start |

FFNx takes the first layout when `FF8_Launcher.exe` in the **current folder** has a copyright holding
"SQUARE ENIX CO., LTD" (`common.cpp`), checked once at its start. That folder depends on how the game was
started, and need not be the one current when a mod DLL loads: under Junction VIII, FFNx took the second
layout while the DLL, testing the same file later, found it. So the DLL does not guess the layout. It asks
FFNx: it draws icons 128-135 once off screen, into a buffer of its own, with `Menu_DrawSp1SpriteById`
(`0x4B7210`, which FFNx takes over for ids 128-139). It then recognises each sprite drawn by its icon.sp1 quad
(`+16` uv and palette, `+20` size), and measures again whenever the controls change. A game button drawn as
Select or Start gives nothing. With a keyboard (`0xB8600E` = 0), for the d-pad, and without FFNx's icons (key
names such as "B2"), each game button is its own.

**The player's table.** 12 entries of 4 bits at `0x1CFEF00`: the world map part of the save, `+0x48`, 24 bytes
that no code reads (`World_SaveWorldmapStateToSavemap` writes `+0x00` to `+0x47`; `init.out` stops before
it). Duel button i (0-7 = bits 0-7, 8-11 = Up, Right, Down, Left) is done with pad button
`(i + nibble) % 12`. All 0, as in every save made without it and a new game, means every button its own; a
table that is not a permutation reads the same way.

The Duel records the buttons pressed, turns each into its pad button, then into the Duel button done with
that pad button. The icons go the other way: a Duel button is drawn as the game button whose pad button is
the one it is done with.

**The Duel buttons row.** Zell's limit page in the status menu gets a second option row under Duel-Auto, as
Squall's page has its Indicator row: "Duel buttons  Edit". The moves are drawn 17 px lower, still 13 px apart (at
12 px the d-pad icons of two lines touch), so the page and its list box end 14 px lower. Cross on Edit works as the game's own submenus: the row's hand stays there, blinking
(`0x4BD730`, the hand the main menu leaves on a command while its submenu is open), and a second hand picks a
line of the Duel buttons list, shown in the moves' box: "MOVE > YOU PRESS" over both columns, the 12 Duel
buttons (Triangle, Circle, Cross, Square, L1, R1 | L2, R2, Up, Down, Left, Right), each `button > pad button`
with each icon centred under its header and the arrow halfway between them, and Default. The help line names no
button ("Select a Duel button to change it"): the menus confirm with the Config controls' button, which is not
always the pad's Cross. On the page and in the list, the face button icons (Triangle, Circle, Cross, Square) and
the shoulder ones (L1, R1, L2, R2) are drawn 1 px lower, level with the d-pad's: their sprites sit
higher, and vanilla draws all of them on the same line. Cross on one: "Press a
button" in yellow on its line, the help line "Press the new pad button for Circle"; the pad button pressed is
taken, and the Duel button that had it gets the old one. The two lines' arrows turn yellow for 1.5 s and the help
line says "Circle and Square swapped". Default puts every button back on its own. Triangle goes back to the Edit
row, the moves shown again.

In this menu every text and sprite is drawn over every window box, whatever the order: the list is drawn in the
moves' box only, with the moves and SPECIAL left out while it is shown.

| Hook | Function | What the DLL does there |
|------|----------|-------------------------|
| `0x4AF905` | `BattleMenu_ZellDuel_Update` | The recorded word (`read_pad_pressed_raw` low byte, the d-pad, `& 0xF0FF`), translated |
| `0x4B0386` | `BuildZellDuelMenu` (its end) | The 15 row icons (`0x1D76770`), translated |
| `0x4CD190` | `sub_4CD190` (Zell's limit page) | Replaced: the second row, the moves 17 px lower, or the Duel buttons list in their place |
| `0x4CE116` | `sub_4CE080` (the page's input, Triangle first) | Cross on Edit opens the list; while it is shown, it takes the input and keeps the Edit row's hand, blinking |
| `0x4CE3BB` | `sub_4CE080` | Zell's rows 0 and 1 are option rows; Left and Right only change row 0 (bit `0x2`) |
| `0x4CE536` | `sub_4CE080` | A move's help is the move of row - 2 (was - 1) |
| `0x4CE989`, `0x4CE9AD`, `0x4CE9C5` | `StatusMenu_InitLimitHelpList` | Zell: 2 option rows 17 px apart, the moves from y 99, the second row's help |

`DuelDoubleButton.dll` reads its held buttons and draws its window and the Combat King pages through
`DuelPadButtons_PadBits` and `DuelPadButtons_IconBits`.

### The finisher flag (bit `0x0100` of button 1)

`BuildZellDuelMenu` reads it from button 1 alone (`v8 = *SequenceButton1 & 0x100`) and turns it into
bit `0x40` of the menu row byte; `BattleMenu_ZellDuel_Update` then selects the state that **closes the
Duel window** (`BattleUI_CloseWindow(6)`) instead of returning to the input loop. In other words, a
move with this bit set **ends the limit break**. Both the matched-input path and the auto-limit path
use it.

Vanilla sets it on exactly the four five-input moves.

### Vanilla sequences

Decoded from `kernel.bin` with the mask applied:

| Move            | Inputs                      | Ends Duel |
|-----------------|-----------------------------|-----------|
| Punch Rush      | ○ ✕                         |           |
| Booya           | → ←                         |           |
| Heel Drop       | ↑ ↓                         |           |
| Mach Kick       | ← ← ○                       |           |
| Dolphin Blow    | L1 R1 L1 R1                 |           |
| Meteor Strike   | ↓ ○ ↑ ○                     |           |
| Burning Rave    | ↓ ↓ ↓ ↓ ○                   | yes       |
| Meteor Barret   | ↑ ✕ ↓ △ ○                   | yes       |
| Different Beat  | △ □ ✕ ○ ↑                   | yes       |
| My Final Heaven | ↑ → ↓ ← △                   | yes       |

The four raw words carrying the finisher bit are Burning Rave `0x4100`, Meteor Barret `0x1100`,
Different Beat `0x0110` and My Final Heaven `0x1100` — always in button 1.
