---
layout: default
parent: Battle
title: Battle Scripts
author: nihil, hobbitdur
permalink: /technical-reference/battle/battle-scripts/
---

Each monster has a script that decides what it does in battle: which ability it uses, on whom, what it says, how it answers an attack and what happens when it dies.
It is in the [section 8](../model-sections/battle-scripts-ai/) of its `c0mxxx.dat` file, and **IfritAI**, in FF8UltimateEditor, shows it as code.

This page explains the five sections of a script, then every opcode. The lists of values (targets, stats, variables...) are in the [Opcode Type List](../opcode-type-list/), and how the
game runs all this is in [Enemy AI VM Runtime](../enemy-ai-vm-runtime/).

1. TOC
{:toc}

## The five sections

| Section         | When it is executed                                                                                  |
|-----------------|------------------------------------------------------------------------------------------------------|
| **Init**        | Once, when the monster comes into the battle. A monster that leaves and comes back executes it again |
| **Turn**        | Each time its ATB bar is full, after its [turn counter](#cond-10) is increased                       |
| **Counter**     | After an action that hit the monster, if it survived                                                 |
| **Death**       | When its HP reach 0 or it gets the *Death* status                                                    |
| **Pre-counter** | In the middle of each hit, before the counter or the death                                           |

When a monster is attacked, the order is **pre-counter**, then **death** if it is killed or **counter** if it is not. Death and counter wait for the end of the attacker's action, and the monsters
execute them in the order they were hit.

### Turn

A monster with *Berserk* does not execute its turn section: it uses its ability line 0 on a random character.

### Counter

- It runs once for the whole action, even if the action hit the monster several times (Double, Triple, Renzokuken...). The conditions on the [attacker](#cond-10) then describe the last hit.
- It is too late to change the stats or the elemental resistances for the hit that was just taken.
- It does not run when the monster is dead, petrified, asleep, stopped or berserk. This is why a counter never sees *Sleep*, but the pre-counter can.

### Death

- **An empty death section works like [`die`](#op-08).** Only its first opcode counts: a section that starts with `stop` is empty, even with code after it.
- **If it is not empty, it must execute [`die`](#op-08) at some point** (or make the monster [leave](#op-1d) or [vanish](#op-2c)). The game takes the *Death* status away and leaves the decision to the script: without it, the monster goes on fighting at
 0 HP and the battle cannot be won. If the player cannot escape either, the game is stuck.
- A monster removed by *Eject* (Devour, Card...) executes neither its death section nor its pre-counter.

### Pre-counter

It runs while the game is applying the hit, before anything is shown on the screen: the HP are already reduced, and the reaction of the monster is chosen but not played yet.

- It is the only section where [`setHitAnim`](#op-09) works, because it can still replace this reaction. The original game mostly uses it to check for *Death* and choose another death animation.
- **Not all the opcodes can be used here**: see the [list](#precounter-opcodes) below. An ability breaks the action that hits, and `die` blocks the battle.
- The conditions on the [attacker](#cond-10), the HP and the statuses describe this hit, not the one before.
- For an attack with several hits, it runs once, on the last one.
- **On the hit that kills, it only runs if the death section is not empty.** On the other hits it always runs.

#### What can be used in the pre-counter
{: #precounter-opcodes }

| Opcodes                                                                                                                                                                  | Result                                                                                                                                                 |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`if`](#op-02), [`jump`](#op-23), [`stop`](#op-00), [`var`](#op-0e), [`add`](#op-12), [`bvar`](#op-0f), [`badd`](#op-13), [`gvar`](#op-11), [`gadd`](#op-15)             | Work                                                                                                                                                   |
| [`setHitAnim`](#op-09)                                                                                                                                                   | Works, and only here                                                                                                                                   |
| [`statChange`](#op-28), [`elemDmgMod`](#op-2d), [`autoStatus`](#op-27)                                                                                                   | Work, from the next hit                                                                                                                                |
| [`recover`](#op-16)                                                                                                                                                      | Cancels the damage of this hit. On the hit that kills, the monster stays alive, and its death section is still executed                                |
| [`addCurrentHP`](#op-3c), [`fillAtb`](#op-24), [`targetable`](#op-2f), [`untargetable`](#op-30), [`targetableSlot`](#op-3a)                                              | Work                                                                                                                                                   |
| [`print`](#op-01), [`printSpeed`](#op-18), [`printAndLock`](#op-1a), [`printWithDelay`](#op-22), [`waitText`](#op-1c), [`waitTextFast`](#op-20), [`setScanText`](#op-25) | Work. The text comes before the blow is seen                                                                                                           |
| [`draw`](#op-29), [`blowAway`](#op-2e)                                                                                                                                   | Work, on the target of the last ability that the monster used                                                                                          |
| [`enter`](#op-1f), [`assignSlot`](#op-3b), [`enable`](#op-34), [`loadAndTargetable`](#op-35)                                                                             | Work                                                                                                                                                   |
| [`enterWithAnim`](#op-1b)                                                                                                                                                | The monster comes, but the action of the attacker is not shown                                                                                         |
| [`giveItem`](#op-38), [`giveCard`](#op-37), [`giveGF`](#op-31), [`gilgamesh`](#op-36), [`proofOfOmega`](#op-3d), [`cannotEscape`](#op-17), [`gameOver`](#op-39)          | Work                                                                                                                                                   |
| [`leave`](#op-1d)                                                                                                                                                        | Works: the monster disappears, and the battle can end                                                                                                  |
| [`vanish`](#op-2c)                                                                                                                                                       | Works when the monster survives the hit. **On the hit that kills, it blocks the battle**: the monster is out, but not dead, so the victory never comes |
| [`die`](#op-08)                                                                                                                                                          | **Blocks the battle**, always with a weapon attack (except a gunblade) and sometimes with a magic                                                      |
| [`use`](#op-0c), [`useRandom`](#op-0b), [`usePrepared`](#op-06), [`cast`](#op-2a), [`attackAnimation`](#op-1e)                                                           | **Not usable**: the action of the attacker is not shown, and the one of the monster is played twice, with its damage. It can also crash the game       |
| [`target`](#op-04), [`targetStatus`](#op-26), [`targetBattleSlot`](#op-2b), [`prepareMagic`](#op-03), [`prepareMonsterAbility`](#op-07), [`prepareAnim`](#op-05)         | Nothing alone: they prepare an ability, and are forgotten at the end of the section                                                                    |
| [`activate`](#op-33), [`prepareSummon`](#op-32), [`doNothing`](#op-19), [`noOp13`](#op-0d)                                                                               | Nothing to see                                                                                                                                         |

- `die` removes the model of the monster at once, before the action of the attacker is played. The action then waits for its target to be ready, which never happens. Only an action that starts with a [camera shot](../battle-cameras/) does not wait: always for a GF, at random for a magic, never for a weapon. With a gunblade, the attack is already on the screen when the hit is computed.
- An ability writes its result in the place of the one of the attacker, which is still being computed.

To answer an attack with an ability, set a variable here and use the ability in the counter section.

## How a script reads

A script is a list of opcodes of one byte, each followed by its parameters. IfritAI shows them as functions, and turns the jumps into blocks. In the names, `_` replaces the spaces:

```
if(STATUS, SELF, ==, CONFUSE)
{
    stop();
}
else
{
    target(RANDOM_ENEMY);
    use(0);
}
```

- **The words are the monster's.** An *enemy* is a character of the party, an *ally* is another monster.
- A section goes on until a [`stop`](#op-00), so it must always end with one. A monster can use several abilities in the same section.
- An ability needs a [target](#op-04) before it.
- **Three numbers can designate a monster**, and each opcode wants its own:

| Name           | Values      | What it is                                                                                                                        |
|----------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Encounter slot | 0 to 7      | Its place in the encounter, in [scene.out](../battle-structure-sceneout/)                                                         |
| Battle slot    | 0 to 6      | Its place in the battle: 0 to 2 are the characters in the order of the menu, 3 to 6 the monsters. There are four monsters at most |
| ID             | 16 and more | The monster itself: the number of its `c0mxxx.dat` + 16. 0 to 10 are the characters                                               |

## List of opcodes

By use:

- [Conditions and jumps](#conditions-and-jumps): [`if`](#op-02), [`jump`](#op-23), [`stop`](#op-00)
- [Choosing the target](#choosing-the-target): [`target`](#op-04), [`targetStatus`](#op-26), [`targetBattleSlot`](#op-2b)
- [Using an ability](#using-an-ability): [`use`](#op-0c), [`useRandom`](#op-0b), [`prepareMagic`](#op-03), [`prepareMonsterAbility`](#op-07), [`prepareAnim`](#op-05), [`usePrepared`](#op-06), [`attackAnimation`](#op-1e)
- [Taking magic from the party](#taking-magic-from-the-party): [`draw`](#op-29), [`cast`](#op-2a), [`blowAway`](#op-2e)
- [Variables](#variables): [`var`](#op-0e), [`add`](#op-12), [`bvar`](#op-0f), [`badd`](#op-13), [`gvar`](#op-11), [`gadd`](#op-15)
- [Texts](#texts): [`print`](#op-01), [`printSpeed`](#op-18), [`printAndLock`](#op-1a), [`printWithDelay`](#op-22), [`waitText`](#op-1c), [`waitTextFast`](#op-20), [`setScanText`](#op-25)
- [The monster itself](#the-monster-itself): [`die`](#op-08), [`vanish`](#op-2c), [`recover`](#op-16), [`addCurrentHP`](#op-3c), [`fillAtb`](#op-24), [`statChange`](#op-28), [`elemDmgMod`](#op-2d), [`autoStatus`](#op-27), [`setHitAnim`](#op-09), [`targetable`](#op-2f),
 [`untargetable`](#op-30)
- [Monsters coming and leaving](#monsters-coming-and-leaving): [`enter`](#op-1f), [`enterWithAnim`](#op-1b), [`assignSlot`](#op-3b), [`enable`](#op-34), [`loadAndTargetable`](#op-35), [`targetableSlot`](#op-3a), [`leave`](#op-1d), [`activate`](#op-33), [`prepareSummon`](#op-32)
- [Rewards and the battle](#rewards-and-the-battle): [`giveItem`](#op-38), [`giveCard`](#op-37), [`giveGF`](#op-31), [`gilgamesh`](#op-36), [`proofOfOmega`](#op-3d), [`cannotEscape`](#op-17), [`gameOver`](#op-39)
- [Opcodes that do nothing](#opcodes-that-do-nothing): [`doNothing`](#op-19), [`noOp13`](#op-0d)

By number (the size counts the opcode and its parameters):

| Opcode | Dec | IfritAI name                      | Size | Use                                        |
|--------|-----|-----------------------------------|------|--------------------------------------------|
| `0x00` | 0   | [`stop`](#op-00)                  | 1    | End of the section                         |
| `0x01` | 1   | [`print`](#op-01)                 | 2    | Show a text                                |
| `0x02` | 2   | [`if`](#op-02)                    | 8    | Do something only when a condition is true |
| `0x03` | 3   | [`prepareMagic`](#op-03)          | 2    | Choose a magic                             |
| `0x04` | 4   | [`target`](#op-04)                | 2    | Someone, or a team                         |
| `0x05` | 5   | [`prepareAnim`](#op-05)           | 2    | Choose the animation                       |
| `0x06` | 6   | [`usePrepared`](#op-06)           | 1    | Use what was prepared                      |
| `0x07` | 7   | [`prepareMonsterAbility`](#op-07) | 2    | Choose a monster ability                   |
| `0x08` | 8   | [`die`](#op-08)                   | 1    | The monster dies                           |
| `0x09` | 9   | [`setHitAnim`](#op-09)            | 2    | Change the reaction to the hit             |
| `0x0B` | 11  | [`useRandom`](#op-0b)             | 4    | One ability line of three                  |
| `0x0C` | 12  | [`use`](#op-0c)                   | 2    | An ability line                            |
| `0x0D` | 13  | [`noOp13`](#op-0d)                | 2    | Nothing                                    |
| `0x0E` | 14  | [`var`](#op-0e)                   | 3    | Set a local variable                       |
| `0x0F` | 15  | [`bvar`](#op-0f)                  | 3    | Set a battle variable                      |
| `0x11` | 17  | [`gvar`](#op-11)                  | 3    | Set a global variable                      |
| `0x12` | 18  | [`add`](#op-12)                   | 3    | Add to a local variable                    |
| `0x13` | 19  | [`badd`](#op-13)                  | 3    | Add to a battle variable                   |
| `0x15` | 21  | [`gadd`](#op-15)                  | 3    | Add to a global variable                   |
| `0x16` | 22  | [`recover`](#op-16)               | 1    | All the HP back                            |
| `0x17` | 23  | [`cannotEscape`](#op-17)          | 2    | Forbid to escape                           |
| `0x18` | 24  | [`printSpeed`](#op-18)            | 2    | Show a text at the speed of the settings   |
| `0x19` | 25  | [`doNothing`](#op-19)             | 2    | Nothing                                    |
| `0x1A` | 26  | [`printAndLock`](#op-1a)          | 2    | Show a text and wait                       |
| `0x1B` | 27  | [`enterWithAnim`](#op-1b)         | 3    | A monster comes with its entrance          |
| `0x1C` | 28  | [`waitText`](#op-1c)              | 2    | Wait for some texts                        |
| `0x1D` | 29  | [`leave`](#op-1d)                 | 2    | A monster leaves                           |
| `0x1E` | 30  | [`attackAnimation`](#op-1e)       | 2    | A special action                           |
| `0x1F` | 31  | [`enter`](#op-1f)                 | 2    | A monster comes                            |
| `0x20` | 32  | [`waitTextFast`](#op-20)          | 2    | Wait half as long                          |
| `0x22` | 34  | [`printWithDelay`](#op-22)        | 3    | Show a text later                          |
| `0x23` | 35  | [`jump`](#op-23)                  | 3    | Go to another place                        |
| `0x24` | 36  | [`fillAtb`](#op-24)               | 1    | Play at once                               |
| `0x25` | 37  | [`setScanText`](#op-25)           | 2    | Change the text of Scan                    |
| `0x26` | 38  | [`targetStatus`](#op-26)          | 5    | Someone who has a status                   |
| `0x27` | 39  | [`autoStatus`](#op-27)            | 3    | Give or remove a status                    |
| `0x28` | 40  | [`statChange`](#op-28)            | 3    | Change a stat                              |
| `0x29` | 41  | [`draw`](#op-29)                  | 1    | Steal a magic                              |
| `0x2A` | 42  | [`cast`](#op-2a)                  | 1    | Cast the magic that was stolen             |
| `0x2B` | 43  | [`targetBattleSlot`](#op-2b)      | 2    | A battle slot                              |
| `0x2C` | 44  | [`vanish`](#op-2c)                | 1    | The monster disappears                     |
| `0x2D` | 45  | [`elemDmgMod`](#op-2d)            | 4    | Change an elemental resistance             |
| `0x2E` | 46  | [`blowAway`](#op-2e)              | 1    | Remove a magic                             |
| `0x2F` | 47  | [`targetable`](#op-2f)            | 1    | The monster can be targeted                |
| `0x30` | 48  | [`untargetable`](#op-30)          | 1    | The monster cannot be targeted             |
| `0x31` | 49  | [`giveGF`](#op-31)                | 2    | A GF                                       |
| `0x32` | 50  | [`prepareSummon`](#op-32)         | 1    | Keep a target that is not there yet        |
| `0x33` | 51  | [`activate`](#op-33)              | 1    | Wait for the animations                    |
| `0x34` | 52  | [`enable`](#op-34)                | 2    | Load a monster without showing it          |
| `0x35` | 53  | [`loadAndTargetable`](#op-35)     | 2    | Show a monster                             |
| `0x36` | 54  | [`gilgamesh`](#op-36)             | 1    | Gilgamesh replaces Odin                    |
| `0x37` | 55  | [`giveCard`](#op-37)              | 2    | A card                                     |
| `0x38` | 56  | [`giveItem`](#op-38)              | 2    | An item                                    |
| `0x39` | 57  | [`gameOver`](#op-39)              | 1    | The end                                    |
| `0x3A` | 58  | [`targetableSlot`](#op-3a)        | 2    | Another monster can be targeted            |
| `0x3B` | 59  | [`assignSlot`](#op-3b)            | 3    | A monster comes in a given place           |
| `0x3C` | 60  | [`addCurrentHP`](#op-3c)          | 3    | Change the HP                              |
| `0x3D` | 61  | [`proofOfOmega`](#op-3d)          | 1    | The Proof of Omega                         |

The original game never uses `prepareMagic`, `prepareMonsterAbility`, `usePrepared`, `targetable`, `printWithDelay`, `waitTextFast` and `noOp13`.

## Conditions and jumps

[`if`](#op-02) - [`jump`](#op-23) - [`stop`](#op-00)

### `0x02` if: do something only when a condition is true
{: #op-02 }

`if(<subject>, <left>, <comparator>, <right>)`

| Position | Size | Name       | Description                                                                                              |
|----------|------|------------|----------------------------------------------------------------------------------------------------------|
| 1        | 1    | subject    | What is checked: see the [list of conditions](#list-of-conditions)                                       |
| 2        | 1    | left       | Who or what is checked. Many conditions do not use it, and IfritAI does not show it then                 |
| 3        | 1    | comparator | [`==`, `!=`, `<`, `>`, `<=` or `>=`](../opcode-type-list/#comparator)                                    |
| 4        | 2    | right      | The value to compare with, in little endian. The second byte is only used by the encounter IDs above 255 |
| 6        | 2    | jump       | How many bytes to jump when the condition is false: the size of the block                                |

- An `else` or `elseif` is a [`jump`](#op-23) at the end of the block, to pass over what follows.
- **Conditions marked "yes or no" in the list only know `==` and `!=`.** With another comparator, the game answers with the result of an earlier condition. IfritAI refuses them.
- A subject that does not exist is always true.
- When `left` is not used, the original files have `200` there. Any other value does the same.

### List of conditions

| ID        | IfritAI name                       | True when                                                     | Left                                                 | Right                                                |
|-----------|------------------------------------|---------------------------------------------------------------|------------------------------------------------------|------------------------------------------------------|
| 0         | [`HP`](#cond-0)                    | The HP of someone compare with a value                        | [Who](../opcode-type-list/#target-advanced-specific) | [HP](#cond-0)                                        |
| 1         | [`HP IN`](#cond-0)                 | The same, for at least one member of a team                   | [Team](../opcode-type-list/#target-advanced-generic) | [HP](#cond-0)                                        |
| 2         | [`RANDOM`](#cond-2)                | A random number compares with a value                         | Upper bound                                          | Number                                               |
| 3         | `ENCOUNTER ID`                     | The battle is this [encounter](../battle-structure-sceneout/) | Not used                                             | Encounter ID                                         |
| 4         | [`STATUS`](#cond-4)                | Someone has a status (yes or no)                              | [Who](../opcode-type-list/#target-advanced-specific) | [Status](../opcode-type-list/#status)                |
| 5         | [`STATUS IN`](#cond-4)             | At least one member of a team has it (yes or no)              | [Team](../opcode-type-list/#target-advanced-generic) | [Status](../opcode-type-list/#status)                |
| 6         | `NB ALIVE IN`                      | The number of living members of a team                        | [Team](../opcode-type-list/#target-advanced-generic) | Number                                               |
| 7         | `LEVEL`                            | The level of someone                                          | [Who](../opcode-type-list/#target-advanced-specific) | Level                                                |
| 8         | [`IN BATTLE`](#cond-9)             | Someone is in the battle, dead or alive (yes or no)           | Not used                                             | [Who](../opcode-type-list/#target-advanced-specific) |
| 9         | [`ALIVE`](#cond-9)                 | Someone is in the battle and alive (yes or no)                | Not used                                             | [Who](../opcode-type-list/#target-advanced-specific) |
| 10        | [`ATTACKER`](#cond-10)             | The last action received, or the number of turns              | [What](#cond-10)                                     | Depends on left                                      |
| 14        | [`DIFFICULTY`](#cond-14)           | The strength of the monster, from its level                   | Not used                                             | 0, 1 or 2                                            |
| 15        | [`ALIVE IN SLOT`](#cond-9)         | A battle slot holds someone alive (yes or no)                 | Not used                                             | Battle slot                                          |
| 16        | [`GENDER IN TEAM`](#cond-16)       | A living character is a man or a woman (yes or no)            | Not used                                             | 202 man, 203 woman                                   |
| 17        | [`GFORCE DRAWABLE`](#cond-17)      | This monster still has a GF to draw (yes or no)               | Not used                                             | Not used                                             |
| 18        | [`SPECIAL BYTE CHECK`](#cond-18)   | Something about the save (yes or no)                          | Not used                                             | [What](#cond-18)                                     |
| 19        | [`COUNTDOWN`](#cond-19)            | There is no time left                                         | Not used                                             | Not used                                             |
| 20        | [`STATUS OF ALL ENEMIES`](#cond-4) | Every living character has a status (no comparator)           | Not used                                             | [Status](../opcode-type-list/#status)                |
| 80 to 227 | [A variable](#cond-var)            | A variable compares with a value                              | [Whose](#cond-var)                                   | Number                                               |

### HP, HP IN
{: #cond-0 }

`if(HP, SELF, <, 50%)`, `if(HP IN, ENEMY TEAM, <=, 25%)`

The value on the right is not a percentage but one of these:

| Value               | Meaning                    |
|---------------------|----------------------------|
| 1 to 9              | 10 % to 90 % of the max HP |
| 10                  | 25 % of the max HP         |
| 0, and more than 10 | The number of HP itself    |

Before the monster is hit for the first time, `LAST ATTACKER` is the character in slot 0.

### RANDOM
{: #cond-2 }

`if(RANDOM, 3, ==, 0)`: one time in three.

The game takes a number from 0 to the bound - 1. Each condition takes a new one, so two conditions in a row do not share it.

### STATUS, STATUS IN, STATUS OF ALL ENEMIES
{: #cond-4 }

| Condition                               | `==`                                                                   | `!=`                           |
|-----------------------------------------|------------------------------------------------------------------------|--------------------------------|
| `if(STATUS, SELF, ..., HASTE)`          | The monster has Haste                                                  | It does not                    |
| `if(STATUS_IN, ENEMY_TEAM, ..., HASTE)` | **At least one** character has Haste                                   | **Nobody** in the party has it |
| `if(STATUS_OF_ALL_ENEMIES, HASTE)`      | **Every** living character has Haste. The ones who are KO do not count | Does not exist                 |

`STATUS OF ALL ENEMIES` always looks at the party: it cannot check the monsters. It has no comparator in IfritAI, because the game does not read the one of the file (0 in the original scripts). The original scripts use it with *Reflect*, before casting a spell on the party.

### ALIVE, IN BATTLE, ALIVE IN SLOT
{: #cond-9 }

`if(ALIVE, ==, SQUALL)`, `if(ALIVE_IN_SLOT, ==, 4)`

- `ALIVE` and `IN BATTLE` want a character or a monster. `IN BATTLE` stays true when it is KO: with `!=`, it means that it is not in this battle at all.
- `ALIVE IN SLOT` wants a [battle slot](#how-a-script-reads): 0 to 2 are the characters, 3 to 6 the monsters.

### ATTACKER: the last action received
{: #cond-10 }

`if(ATTACKER, LAST_ACTION_ELEMENT, ==, THUNDER)`

| Left | IfritAI name              | Right                                                                                                                |
|------|---------------------------|----------------------------------------------------------------------------------------------------------------------|
| 0    | `LAST ACTION DAMAGE TYPE` | 0 physical, 1 magical                                                                                                |
| 1    | `LAST ATTACKER`           | ID of the character or the monster                                                                                   |
| 2    | `SELF TURN COUNTER`       | How many turns this monster had. It is already 1 in its first turn                                                   |
| 3    | `LAST ACTION COMMAND`     | [Command](#commands)                                                                                                 |
| 4    | `LAST ACTION ID`          | ID of the magic, the item or the GF                                                                                  |
| 5    | `LAST ACTION ELEMENT`     | [Element](../element-system/) (yes or no)                                                                            |
| 203  | `LAST ATTACKER SLOT`      | `SELF`, or the ID of a character or a monster. With `!=` and `SELF`, it tells if the monster was hit by someone else |

#### Commands

| ID  | Command                  | ID  | Command   | ID  | Command         |
|-----|--------------------------|-----|-----------|-----|-----------------|
| 0   | Kamikaze, Phoenix Pinion | 17  | No Mercy  | 29  | Card            |
| 1   | Attack                   | 18  | Sorcery   | 30  | Doom            |
| 2   | Magic                    | 19  | Combine   | 32  | Absorb          |
| 4   | Item                     | 23  | Defend    | 33  | LV Down         |
| 6   | Draw                     | 24  | Mad Rush  | 34  | LV Up           |
| 7   | Devour                   | 25  | Treatment | 38  | MiniMog         |
| 8   | Monster ability          | 26  | Recover   | 241 | Duel            |
| 12  | Mug                      | 27  | Revive    | 244 | Chocobo         |
| 14  | Shot                     | 28  | Darkside  | 245 | Odin, Gilgamesh |
| 15  | Blue Magic               | 16  | Slot      | 250 | Renzokuken      |
| 240 | Angelo                   |     |           | 254 | GF              |

The number can change during the action: Attack becomes 253 when a gunblade hits, and Devour, Card, LV Up and LV Down become 0 when they fail.

### DIFFICULTY
{: #cond-14 }

0 when the monster uses its low level abilities, 1 for the medium ones and 2 for the high ones. The levels where it changes are in its [stats](../model-sections/information-stats/): 20 and 30 for most monsters.

### GENDER IN TEAM
{: #cond-16 }

`==` is true when at least one living character has this gender, `!=` when none has it.

### GFORCE DRAWABLE
{: #cond-17 }

`==` is true while the monster still has a GF to draw, `!=` when it has none, or not anymore.

### SPECIAL BYTE CHECK
{: #cond-18 }

| Right | What is checked                                                 |
|-------|-----------------------------------------------------------------|
| 0     | The party is in Laguna's dream                                  |
| 1     | The player has Odin. The only one that the original scripts use |
| 2     | Phoenix can come by itself                                      |
| 3     | The player has Gilgamesh                                        |
| 4     | Angelo is not available                                         |
| 5     | Rinoa has Angel Wing                                            |

### COUNTDOWN
{: #cond-19 }

`==` is true when there is no time left, or no countdown at all. `!=` is true while the countdown is running.

### Variables in a condition
{: #cond-var }

`if(varA, SELF, >=, 5)`, `if(BattleVar96, ==, 0)`

The ID of the condition is the one of the [variable](#variables). For a local variable, `left` tells whose it is:

| Left         | Whose variable                                            |
|--------------|-----------------------------------------------------------|
| 200          | This monster. The only one that the original game uses    |
| 203          | The last attacker                                         |
| 220 to 227   | The one in the battle slot written in this local variable |
| Other values | The character or the monster with this ID                 |

### `0x23` jump: go to another place
{: #op-23 }

`jump(<distance:2>)`

The number of bytes to pass, from the end of the opcode. IfritAI shows the jumps forward as `else` and `elseif`, and only the others as `jump`.

A negative number goes back. Tri-Point uses it to choose again until it finds a character who is alive:

```
if(ALIVE, ==, SQUALL)
{
    target(SQUALL);
    use(5);
    var(varC, 0);
}
else
{
    jump(-29);
}
```

A jump back with nothing that can end the loop freezes the game.

### `0x00` stop: end of the section
{: #op-00 }

`stop()`

Nothing after it is executed. Every section must end with it.

## Choosing the target

[`target`](#op-04) - [`targetStatus`](#op-26) - [`targetBattleSlot`](#op-2b)

The target stays the same for all the abilities that follow, until another opcode changes it.

### `0x04` target: someone, or a team
{: #op-04 }

`target(<target>)`

One of the [targets](../opcode-type-list/#target-basic): `SELF`, `RANDOM ENEMY`, `ALL ALLIES`, `LAST ATTACKER`..., a character, a monster, or the battle slot written in a local variable (`varA SLOT ID`).

- If this character cannot be targeted, the ability goes to another one: the next slots are tried first, then the previous ones. Slot 0 gives slot 1, slot 1 gives slot 2, slot 2 gives slot 1.
- [`draw`](#op-29) and [`blowAway`](#op-2e) still act on the one that was asked, and [`usePrepared`](#op-06) does not.

### `0x26` targetStatus: someone who has a status
{: #op-26 }

`targetStatus(<team>, <comparator>, <status>, <several>)`

| Position | Size | Name       | Description                                                                                                                        |
|----------|------|------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1        | 1    | several    | `False` (0): one of the matches, at random. `True` (1): the whole team, even the ones who do not match                             |
| 2        | 1    | team       | `ENEMY TEAM`, `ALLY TEAM`, or an ID                                                                                                |
| 3        | 1    | comparator | `==`: who has the status, `!=`: who does not                                                                                       |
| 4        | 1    | status     | A [status](../opcode-type-list/#status), or one of the special ones: a man, a woman, the highest HP, the lowest Fire resistance... |

IfritAI writes them in another order than the file. The original game always uses `False`: with `True`, the status changes nothing, as with `target(ALL_ENEMIES)`.

**With `False`, someone must match, or the game freezes**: it draws a random target until it finds one. With `==`, a highest or lowest value always matches someone. For the other statuses, check first:

```
if(STATUS_IN, ENEMY_TEAM, ==, HAS_MAGIC)
{
    targetStatus(ENEMY_TEAM, ==, HAS_MAGIC, False);
    use(1);
    draw();
    cast();
}
```

### `0x2B` targetBattleSlot: a battle slot
{: #op-2b }

`targetBattleSlot(<battle slot>)`

0 to 2 are the characters, 3 to 6 the monsters. Only Ultimecia junctioned with Griever uses it, on her two Helixes: she first puts them in the battle slots 4 and 5 with [`assignSlot`](#op-3b), so that she knows where they are.

## Using an ability

[`use`](#op-0c) - [`useRandom`](#op-0b) - [`prepareMagic`](#op-03) - [`prepareMonsterAbility`](#op-07) - [`prepareAnim`](#op-05) - [`usePrepared`](#op-06) - [`attackAnimation`](#op-1e)

All of them need a [target](#op-04) before.

### `0x0C` use: an ability line
{: #op-0c }

`use(<ability line>)`

A [line](../opcode-type-list/#monster-line-ability) of the [abilities of the monster](../model-sections/information-stats/#abilities), from 0 to 15. The line has one ability for each difficulty: `use(3)` can be Thunder at low level and Thundaga at high level. An empty line does nothing.

### `0x0B` useRandom: one ability line of three
{: #op-0b }

`useRandom(<line 1>, <line 2>, <line 3>)`

Each one has one chance in three. Write a line twice to make it more frequent: `useRandom(0, 0, 3)`.

The value 253 means "nothing": no ability is used, and the script goes on.

### `0x03` prepareMagic: choose a magic
{: #op-03 }

`prepareMagic(<magic>)`

The [magic](../../list/magic-list/#magic) that the next [`usePrepared`](#op-06) casts, even if it is not in the abilities of the monster.

### `0x07` prepareMonsterAbility: choose a monster ability
{: #op-07 }

`prepareMonsterAbility(<ability>)`

The same, with a [monster ability](../../list/ability-list/#monster-ability).

### `0x05` prepareAnim: choose the animation
{: #op-05 }

`prepareAnim(<sequence>)`

The [animation sequence](../model-sections/animation-sequences/) that the monster plays with [`usePrepared`](#op-06) or [`attackAnimation`](#op-1e). [`use`](#op-0c) and [`useRandom`](#op-0b) take the one of their ability line instead, and keep it for what follows.

### `0x06` usePrepared: use what was prepared
{: #op-06 }

`usePrepared()`

The magic or the ability, and its animation. For example, a Fire with the usual casting animation of the monsters:

```
target(RANDOM_ENEMY);
prepareMagic(FIRE);
prepareAnim(11);
usePrepared();
```

### `0x1E` attackAnimation: a special action
{: #op-1e }

`attackAnimation(<action>)`

One of the [special actions](../../list/action-animation-list/), such as the death of Elvoret:

```
target(SELF);
prepareAnim(16);
attackAnimation("Elvoret Death");
vanish();
```

## Taking magic from the party

[`draw`](#op-29) - [`cast`](#op-2a) - [`blowAway`](#op-2e)

`draw` and `blowAway` come after a [`use`](#op-0c) or a [`useRandom`](#op-0b) that plays the attack.

### `0x29` draw: steal a magic
{: #op-29 }

`draw()`

The target loses 1 of one of its magics, chosen at random, and the monster keeps it for [`cast`](#op-2a). A message tells which one, only the first time.

- The monster holds one magic at a time. The next `draw` replaces it.
- When the target is a monster, or a character without any magic, what is stored is a nameless magic without effect, that looks and sounds like *Cure*. So check `STATUS IN ... Has magic` before.
- **`draw` on the monster itself, then `cast`, crashes the game.**

### `0x2A` cast: cast the magic that was stolen
{: #op-2a }

`cast()`

- The game chooses the target from the kind of magic, not from [`target`](#op-04).
- The magic is not consumed: the monster can cast it again.
- It does nothing when no magic was stolen.

### `0x2E` blowAway: remove a magic
{: #op-2e }

`blowAway()`

The target loses the whole stock of one of its magics, chosen at random. If this magic was junctioned, the stat, the element or the status loses its bonus. Nothing happens if the target has no magic.

## Variables

[`var`](#op-0e) - [`add`](#op-12) - [`bvar`](#op-0f) - [`badd`](#op-13) - [`gvar`](#op-11) - [`gadd`](#op-15)

They hold a number, to remember something from one turn to another. They are read with [`if`](#cond-var).

| Variables                               | IDs        | Set              | Add              | Shared with                      | Kept                                                                        |
|-----------------------------------------|------------|------------------|------------------|----------------------------------|-----------------------------------------------------------------------------|
| Local: `varA` to `varH`                 | 220 to 227 | [`var`](#op-0e)  | [`add`](#op-12)  | Nobody, each monster has its own | During the battle                                                           |
| Battle: `BattleVar96` to `BattleVar103` | 96 to 103  | [`bvar`](#op-0f) | [`badd`](#op-13) | All the monsters                 | During the battle                                                           |
| Global: `GlobalVar80` to `GlobalVar87`  | 80 to 87   | [`gvar`](#op-11) | [`gadd`](#op-15) | All the battles                  | In the [save](../../miscellaneous/game-save-format/), from 0x0CE4 to 0x0D03 |

- Each one is 4 bytes, but an opcode can only set or add a number from 0 to 255. There is no opcode to subtract.
- Local and battle variables are 0 when the battle starts.
- What the original game does with the battle and global variables is in the [list of variables](../opcode-type-list/#global-map).

### `0x0E` var: set a local variable
{: #op-0e }

`var(<variable>, <value>)`

With the value 203 (`LAST ATTACKER SLOT ID`), the variable gets the battle slot of the last attacker. The monster can then [target](#op-04) this character later, with `target(varA_SLOT_ID)`.

Never use it with a battle variable: the value is lost, and written over the data of another monster or character.

### `0x12` add: add to a local variable
{: #op-12 }

`add(<variable>, <value>)`

As in `var`, 203 is the battle slot of the last attacker.

### `0x0F` bvar: set a battle variable
{: #op-0f }

`bvar(<variable>, <value>)`

### `0x13` badd: add to a battle variable
{: #op-13 }

`badd(<variable>, <value>)`

Vysage, Lefty and Righty count their deaths with it: the third one brings Gargantua.

### `0x11` gvar: set a global variable
{: #op-11 }

`gvar(<variable>, <value>)`

### `0x15` gadd: add to a global variable
{: #op-15 }

`gadd(<variable>, <value>)`

Each Tonberry that dies adds 1 to `GlobalVar81`.

## Texts

[`print`](#op-01) - [`printSpeed`](#op-18) - [`printAndLock`](#op-1a) - [`printWithDelay`](#op-22) - [`waitText`](#op-1c) - [`waitTextFast`](#op-20) - [`setScanText`](#op-25)

A text is designated by its number in the [texts of the monster](../model-sections/battle-scripts-ai/), from 0.

| Opcode                   | How long the text stays                             | The battle |
|--------------------------|-----------------------------------------------------|------------|
| [`print`](#op-01)        | 2 seconds                                           | Goes on    |
| [`printSpeed`](#op-18)   | The *battle message speed* of the player's settings | Goes on    |
| [`printAndLock`](#op-1a) | Until the end of the text                           | Waits      |

### `0x01` print: show a text
{: #op-01 }

`print(<text>)`

It does not follow the battle message speed.

### `0x18` printSpeed: show a text at the speed of the settings
{: #op-18 }

`printSpeed(<text>)`

### `0x1A` printAndLock: show a text and wait
{: #op-1a }

`printAndLock(<text>)`

The rest of the battle waits until the message is over. This is the one for dialogues.

### `0x22` printWithDelay: show a text later
{: #op-22 }

`printWithDelay(<text>, <delay>)`

The text only comes after the delay, counted in ticks of the text queue. It is not how long it stays on the screen.

### `0x1C` waitText: wait for some texts
{: #op-1c }

`waitText(<number>)`

Stops the battle for 2 seconds (30 battle frames) for each text, the time that [`print`](#op-01) shows one. It does not look at the texts themselves. Thrustaevis uses it after the four texts about Irvine's limit break:

```
printAndLock(0);  // "Oh, I forgot to tell you..."
printAndLock(1);  // "For my Limit Break, Shot,"
printAndLock(2);  // "pull the trigger with the R1."
printAndLock(3);  // "Got it?"
waitText(4);
```

### `0x20` waitTextFast: wait half as long
{: #op-20 }

`waitTextFast(<number>)`

Like [`waitText`](#op-1c), with 1 second (15 battle frames) for each text.

### `0x25` setScanText: change the text of Scan
{: #op-25 }

`setScanText(<text>)`

The extra text at the bottom left of the [Scan]({{site.baseurl}}/technical-reference/exedata/scan/) screen, where the HP, the name, the level and the elements of the monster are. 255 removes it. Only the first 24 bytes of the text are used.

## The monster itself

[`die`](#op-08) - [`vanish`](#op-2c) - [`recover`](#op-16) - [`addCurrentHP`](#op-3c) - [`fillAtb`](#op-24) - [`statChange`](#op-28) - [`elemDmgMod`](#op-2d) - [`autoStatus`](#op-27) - [`setHitAnim`](#op-09) - [`targetable`](#op-2f) - [`untargetable`](#op-30)

### `0x08` die: the monster dies
{: #op-08 }

`die()`

Mandatory in a [death section](#death) that is not empty. In the [pre-counter](#pre-counter) it blocks the battle: use [`leave`](#op-1d) there.

### `0x2C` vanish: the monster disappears
{: #op-2c }

`vanish()`

It is dead and out of the battle at once, without any animation or message. Seifer (3rd fight) and Elvoret end their death section with it, after playing their own death.

### `0x16` recover: all the HP back
{: #op-16 }

`recover()`

### `0x3C` addCurrentHP: change the HP
{: #op-3c }

`addCurrentHP(<number:2>)`

From -32768 to 32767: a negative number takes HP away. It has no limit, so the HP can go over the maximum, which does not change. It does not kill the monster either.
Only the last form of Ultimecia uses it, to keep some HP while she says her last words.

### `0x24` fillAtb: play at once
{: #op-24 }

`fillAtb()`

Fills the ATB bar of the monster. In the init section, the monster plays first.

### `0x28` statChange: change a stat
{: #op-28 }

`statChange(<stat>, <multiplier>)`

One of the [stats](../opcode-type-list/#stat): Strength, Vitality, Magic, Spirit, Speed or Evade.

The multiplier is the percentage divided by 10: `0x28` (40) is 400 %, and IfritAI shows `400%`. It always applies to the original stat, so two changes do not add up, and 100 % gives the normal stat back.
Jelleye defends itself with it:

```
setScanText("Complete Defense Morph");
statChange(VITALITY, 400%);
statChange(SPIRIT, 400%);
```

### `0x2D` elemDmgMod: change an elemental resistance
{: #op-2d }

`elemDmgMod(<element>, <resistance:2>)`

The value in the file is 900 - the percentage of damage, and IfritAI shows the percentage: 100 % is normal, 200 % a weakness, 0 % an immunity, and below 0 the monster [absorbs](../model-sections/information-stats/#elemental-resistance) the element.
Fastitocalon becomes immune to Earth when it comes out of the ground: `elemDmgMod(EARTH, 0%)`.

The number of the element is not checked: above 7, it writes over other data of the battle.

### `0x27` autoStatus: give or remove a status
{: #op-27 }

`autoStatus(<activate>, <status>)`

| Position | Size | Name     | Description                                                     |
|----------|------|----------|-----------------------------------------------------------------|
| 1        | 1    | status   | One of the [statuses](../opcode-type-list/#status) from 0 to 47 |
| 2        | 1    | activate | 1 gives it, any other value removes it                          |

It is always done, whatever the resistance of the monster. Blitz charges itself with `autoStatus(ACTIVATE, CHARGED)`, and Iguion loses its Reflect once its GF is drawn. The look of the monster does not change: with Haste given this way, it keeps the speed of its animation.

### `0x09` setHitAnim: change the reaction to the hit
{: #op-09 }

`setHitAnim(<sequence>)`

The [animation sequence](../model-sections/animation-sequences/) that the monster plays for the hit it is taking. **It only works in the [pre-counter](#pre-counter)**: elsewhere, the game chooses the reaction again before using it.

Sequence 3 is the normal death, and most monsters that use this opcode only choose it when they have *Death*. The other ones used by the original game are 12 to 16, 36, 49 and 59: special reactions, like the one of Blitz when it is hit by Thunder:

```
if(ATTACKER, LAST_ACTION_ELEMENT, ==, THUNDER)
{
    setHitAnim(16);
}
```

### `0x2F` targetable: the monster can be targeted
{: #op-2f }

`targetable()`

### `0x30` untargetable: the monster cannot be targeted
{: #op-30 }

`untargetable()`

These two are for the monster that executes them. For another one, use [`targetableSlot`](#op-3a).

## Monsters coming and leaving

[`enter`](#op-1f) - [`enterWithAnim`](#op-1b) - [`assignSlot`](#op-3b) - [`enable`](#op-34) - [`loadAndTargetable`](#op-35) - [`targetableSlot`](#op-3a) - [`leave`](#op-1d) - [`activate`](#op-33) - [`prepareSummon`](#op-32)

The monsters that can come are the ones of the [encounter](../battle-structure-sceneout/), which has eight places. Those who are not there at the start wait in it.

| Opcode                    | Battle slot            | Its init section                          | Visible and targetable                    |
|---------------------------|------------------------|-------------------------------------------|-------------------------------------------|
| [`enter`](#op-1f)         | The first free one     | Executed                                  | At once                                   |
| [`assignSlot`](#op-3b)    | The one you choose     | Executed                                  | At once                                   |
| [`enterWithAnim`](#op-1b) | The one it already has | Executed                                  | At the end of its entrance                |
| [`enable`](#op-34)        | The first free one     | Later, with [`loadAndTargetable`](#op-35) | Later, with [`loadAndTargetable`](#op-35) |

There must be a free battle slot: four monsters at most. The game does not check it.

### `0x1F` enter: a monster comes
{: #op-1f }

`enter(<encounter slot>)`

It becomes visible and targetable whatever its flags in scene.out. Do not use it for a monster that is already in the battle.

### `0x1B` enterWithAnim: a monster comes with its entrance
{: #op-1b }

`enterWithAnim(<monster>, <sequence>)`

The monster is already loaded, in the battle slot `monster` + 3. It plays one of its own [animation sequences](../model-sections/animation-sequences/), given by `sequence`, then can be targeted and has its turns:

- `0`: no sequence;
- `3`: its death, so it leaves at once;
- an attack sequence can block the battle.

A monster hidden at the start of the battle stays invisible on screen, even when it attacks, until a sequence shows it with [`A8 02`](../model-sections/animation-sequences/#op-a8). Give `enterWithAnim` a sequence that contains it, but not the entrance (sequence 8): that one already plays when the battle loads, so the monster would be seen from the start.

Only Biggs uses it, with `enterWithAnim(1, 0)`, to call Wedge on his 4th turn or when he dies.

### `0x3B` assignSlot: a monster comes in a given place
{: #op-3b }

`assignSlot(<encounter slot>, <battle slot>)`

Like [`enter`](#op-1f), but the battle slot is chosen: 3 to 6, or 0 for the first free one. It is needed when another opcode must find this monster by its slot. Used by the last two forms of Ultimecia.

### `0x34` enable: load a monster without showing it
{: #op-34 }

`enable(<encounter slot>)`

The monster takes the first free battle slot, but keeps the flags of [scene.out](../battle-structure-sceneout/) (not visible, not targetable, not loaded). It is for a monster that another one calls with an animation:

```
activate();
enable(2);
var(varA, 1);
target(SELF);
use(2);                  // Sphinxara turns round
```

then in its counter section:

```
prepareSummon();
target(NEW_ALLY);
use(1);                  // Magic Summon
activate();
loadAndTargetable(LAST_ENABLED_MONSTER);
```

### `0x35` loadAndTargetable: show a monster
{: #op-35 }

`loadAndTargetable(<battle slot>)`

When the animation is over, the monster of this battle slot becomes visible and targetable, and its init section is executed. 209 (`LAST ENABLED MONSTER`) is the last one that was loaded with [`enable`](#op-34), [`enter`](#op-1f) or [`assignSlot`](#op-3b).

### `0x3A` targetableSlot: another monster can be targeted
{: #op-3a }

`targetableSlot(<battle slot>)`

It must already be loaded and visible: for the others, use [`loadAndTargetable`](#op-35).

### `0x1D` leave: a monster leaves
{: #op-1d }

`leave(<monster>)`

0 to 3 are the monsters of the battle in the order of their battle slots (0 is the battle slot 3), and 200 (`SELF`) is the one that executes it.

### `0x33` activate: wait for the animations
{: #op-33 }

`activate()`

What follows waits until the animations and the camera of the current action are over. It is placed before a monster comes: `activate(); enter(3);`.

### `0x32` prepareSummon: keep a target that is not there yet
{: #op-32 }

`prepareSummon()`

The next ability keeps its target even if it cannot be targeted, like a monster that is coming. Used by Sphinxaur, Sphinxara, Trauma and Griever.

## Rewards and the battle

[`giveItem`](#op-38) - [`giveCard`](#op-37) - [`giveGF`](#op-31) - [`gilgamesh`](#op-36) - [`proofOfOmega`](#op-3d) - [`cannotEscape`](#op-17) - [`gameOver`](#op-39)

### `0x38` giveItem: an item
{: #op-38 }

`giveItem(<item>)`

One [item](../../list/item) more at the end of the battle.

### `0x37` giveCard: a card
{: #op-37 }

`giveCard(<card>)`

One [card](../../list/card-list/) more at the end of the battle. Only PuPu uses it, after five Elixirs.

### `0x31` giveGF: a GF
{: #op-31 }

`giveGF(<GF>)`

Used by Diablos, Tonberry King and Jumbo Cactuar in their death section.

### `0x36` gilgamesh: Gilgamesh replaces Odin
{: #op-36 }

`gilgamesh()`

The player gets Gilgamesh and loses Odin. Only for the fourth fight against Seifer.

### `0x3D` proofOfOmega: the Proof of Omega
{: #op-3d }

`proofOfOmega()`

It is not an item, but a page of the Information menu. Only for Omega Weapon.

### `0x17` cannotEscape: forbid to escape
{: #op-17 }

`cannotEscape(<yes>)`

`True` (1): the player cannot escape. Any other value allows it again. Only X-ATM092 uses it: the player can only escape while it repairs itself.

### `0x39` gameOver: the end
{: #op-39 }

`gameOver()`

Only used when Rinoa dies in the fight against Adel.

## Opcodes that do nothing

### `0x19` doNothing
{: #op-19 }

`doNothing(<anything>)`

At the start of the init section of Biggs and Wedge.

### `0x0D` noOp13
{: #op-0d }

`noOp13(<anything>)`

The numbers `0x0A`, `0x10`, `0x14`, `0x21` and from `0x3E` do nothing either, and have no parameter.

## Full example: Belhelmel

Belhelmel has two moods, kept in `varA`: laughing (1) and scowling (0). A magical attack makes it laugh, a physical one makes it scowl, and it answers the attacks of the other kind.

**Init:** it starts laughing.

```
var(varA, 1);
setScanText(255);
setScanText("It's laughing!");
stop();
```

**Turn:** one time in three it does nothing. When it scowls it attacks, when it laughs it uses magic.

```
if(RANDOM, 3, ==, 0)
{
    stop();
}
if(varA, SELF, ==, 0)
{
    target(RANDOM_ENEMY);
    use(0);                  // Physical attack
}
else
{
    target(RANDOM_ENEMY);
    useRandom(4, 4, 5);      // Thunder twice as often as Sleep. At high level: Thundaga and Berserk
}
stop();
```

**Counter:** one time in three, and never when it is confused.

```
if(RANDOM, 3, !=, 0)
{
    stop();
}
if(STATUS, SELF, ==, CONFUSE)
{
    stop();
}
if(varA, SELF, ==, 0)
{
    if(ATTACKER, LAST_ACTION_DAMAGE_TYPE, ==, PHYSICAL)
    {
        target(LAST_ATTACKER);
        use(1);              // Counter Slice
    }
    else
    {
        var(varA, 1);
        setScanText("It's laughing!");
        target(SELF);
        use(3);              // It changes its face
        print(2);            // "Belhelmel laughed!"
    }
}
elseif(ATTACKER, LAST_ACTION_DAMAGE_TYPE, ==, MAGICAL)
{
    target(LAST_ATTACKER);
    use(2);                  // Counter Laser Eye
}
else
{
    var(varA, 0);
    setScanText("It's scowling!");
    target(SELF);
    use(3);
    print(3);                // "Belhelmel is furious!"
}
stop();
```

**Death** and **pre-counter** are empty: it dies like any monster.

## Reference (names & addresses)

FF8_EN.exe:

| Name                                 | Address     | Role                                               |
|--------------------------------------|-------------|----------------------------------------------------|
| `MonsterAI`                          | `0x487DF0`  | Reads and executes the opcodes                     |
| `MonsterAI_DispatchSection`          | `0x4877F0`  | Chooses the section                                |
| `MonsterAI_TestTargetGroupCondition` | `0x48A830`  | `HP IN` and `STATUS IN`                            |
| `MonsterAI_CompareSlotStatus`        | `0x48A7A0`  | `STATUS` and `STATUS OF ALL ENEMIES`               |
| `MonsterAI_SelectTargetsByStatus`    | `0x486E70`  | `targetStatus`                                     |
| `BATTLE_SLOT_DATA`                   | `0x1D27B10` | Data of the battle slots, with the local variables |
| `BATTLE_VAR`                         | `0x1D28D98` | The battle variables                               |
