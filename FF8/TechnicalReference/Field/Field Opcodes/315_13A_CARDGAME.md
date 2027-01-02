---
layout: default
parent: Field Opcodes
title: 13A_CARDGAME
nav_order: 315
permalink: /technical-reference/field/field-opcodes/13a-cardgame/
---

# CARDGAME: play Triple Triad

Starts a game of Triple Triad.

| | |
|---|---|
| **Opcode** | `0x13A` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Result** | registers 0 and 1, see below |
| **Script flow** | Waits until the game ends |
| **Used by the game** | 289 times in 170 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Deck ID** | Owner number of the opponent, see [Deck ID](#deck-id-owner-location) | `0` to `232` |
| Stack 2 | **Game rules** | See [Game rules](#game-rules). Usually the rules of the region, from variable 292 | `7`, `222` (99% computed) |
| Stack 3 | **Trade rules** | See [Trade rules](#trade-rules). Usually the rule of the region, from variable 293 | `1`, `4` (99% computed) |
| Stack 4 | **Rare card chance** | 0 to 100, see [Rare card chance](#rare-card-chance) | `0` to `100`, mostly `50`, `30`, `10` |
| Stack 5 | **AI search profile** | How far the opponent thinks ahead, see [below](#ai-search-profile-ai_behavior_profile) | `0` to `23` |
| Stack 6 | **AI strategy profile** | What the opponent looks for, see [below](#ai-strategy-profile-ai_power_weight_profile) | `0`, `1`, `2`, `3`, `4`, `5` |
| Stack 7 (top) | **Card levels** | See [Allowed card level mask](#allowed-card-level-mask) | `1` to `247` |

## Description

| Register | Content |
|---|---|
| 0 | Number of cards the player has. **Below 5, no game is played** |
| 1 | Result: 0 the player won, 1 lost, 2 draw, -1 the player refused the rules |

When no game is played, register 1 holds the result of the previous one, so test register 0 first.

A field with card players needs a copy of the `cardgamemaster` entity. Scripts call its `[region]_maeshori0` method before the game, to load the rules of the region, and `[region]_shori0` after it, to deal with the result. The talk script knows that the player used the card button from register 0, see [LBL](../005-lbl/).

## Example

From `eapod1`:

```
PSHN_L 1    # Deck ID
PSHN_L 222  # Game rules
PSHN_L 1    # Trade rules
PSHN_L 100  # Rare card chance
PSHN_L 23   # AI search profile
PSHN_L 4    # AI strategy profile
PSHN_L 127  # Card levels
CARDGAME
```

## Notes

-   Only the low 8 bits of each value are kept, except for the game rules.

## Game rules

[*Game rules*]({{ site.baseurl }}/technical-reference/list/card-list#game-rules)
(`CARD_GAME_RULES_SCRIPT`, enum `CardGameRulesFlag`) is a bitfield. The opcode
keeps the full 32-bit value, and the card module copies it as is when the match
boots, so the three high control-mode bits can come from the script too. In
practice a literal push (`PSHN_L`) is a 24-bit value sign-extended to 32 bits: a
literal can set the 7 real rules, but it sets either **none** of the high byte or
**all** of it (bit 23 set). Setting only one control bit needs a 32-bit savemap
variable push (`PSHM_L`). No vanilla script uses the control bits.

| Bit          | Rule                             | Notes                                                                   |
|--------------|----------------------------------|-------------------------------------------------------------------------|
| `0x00000001` | **Open**                         | Both hands shown; the AI also knows the real hand of the player            |
| `0x00000002` | **Same**                         |                                                                         |
| `0x00000004` | **Plus**                         | Only the first pair of equal sums counts (up, down, left, right)        |
| `0x00000008` | **Random**                       | Hand becomes 5 random cards from the collection. Each card owned has the same chance, whatever its number of copies, rare ones included                         |
| `0x00000010` | **Sudden Death**                 |                                                                         |
| `0x00000020` | *(unused)*                       | Not referenced anywhere                                                 |
| `0x00000040` | **Wall**                         | Need **Same** (`0x02`) to get Same Wall rule                            |
| `0x00000080` | **Elemental**                    |                                                                         |
| `0x20000000` | **Force give cards**             | Both hands are built from the level mask, with no rares. At the end the player receives the 5 cards they were dealt, whatever the result |
| `0x40000000` | **Both sides AI controlled**     | Demo/auto-play (`PARTICIPANT_CONTROLLER_TYPE = 0x0303`)                 |
| `0x80000000` | **Both sides player controlled** | (`PARTICIPANT_CONTROLLER_TYPE = 0x0202`)                                |

With no control bits set, the game is player vs AI (`0x0203`).

### What a move takes
{: #captures }

The card played is tested against its four neighbours in this order:

1. **Same**: at least two neighbours have the same number as the side they touch, whoever owns them (with Wall, an A against the edge
   is one of them). It takes the opponent's neighbours whose number is **equal or lower**: a lower card is taken too, although it is not
   part of the Same.
2. **Plus**: at least two sums are equal. It takes the opponent's neighbours of that sum only.
3. **Basic rule**: it takes the opponent's neighbours whose number is lower. Only this rule counts the Elemental bonuses.

When a Same or a Plus takes a card, **combos** follow: every card taken by the move, the lower ones of step 1 and the ones of step 3
included, attacks its own neighbours with the basic rule, then the cards taken that way do the same, until nothing is taken. Without a
Same nor a Plus there is no combo.

## Trade rules

[*Trade rules*]({{ site.baseurl }}/technical-reference/list/card-list#trade-rules)
(`CARD_TRADES_RULES_SCRIPT`, enum `CardTradeRule`) decides how cards change hands
at the end of the match:

| Value | Rule           | Effect                                                                |
|-------|----------------|-----------------------------------------------------------------------|
| `0`   | **None**       | No trade — each player keeps their own cards (also the draw fallback) |
| `1`   | **One**        | Winner takes 1 card                                                   |
| `2`   | **Difference** | Winner takes `2 × captured − 10` cards (the score difference), all 5 from 5 up         |
| `3`   | **Direct**     | Each player keeps every card they captured on the board, also after a draw               |
| `4`   | **All**        | Winner takes all 5                                                    |

{: .note }
The **Game rules** and **Trade rules** arguments are normally *not* hard-coded.
The `[region]_maeshori0` script copies the region's current ruleset from the
save-map card-game block (variables **272–299**, for example Balamb's rules byte
272 and trade byte 280; see
[Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables)) into
variables **292** (rules) and **293** (trade rule), and the NPC script pushes
those two variables (`PSHM_B 292`, `PSHM_B 293`). This is why the rules reflect
whatever the Queen of Cards has spread or abolished. Every vanilla CARDGAME call
but one (the Queen's challenge in `eapod1`) does this. A mod can instead push a
literal rules/trade value to force a fixed ruleset.

## Start and end of a match

- The player who begins is drawn at random.
- With **Sudden Death**, a draw starts a new match: the other participant begins, and each one plays with the cards of their own colour on the board.
- A draw without Sudden Death trades nothing, except with the Direct rule.

## Rare card chance

The rare cards (IDs 77-109) whose current location equals the challenge's
**Deck ID** are tested one by one in card-ID order. The first one is added to the
NPC's hand with a `RARE_CARD_CHANCE / 100` probability. After the first rare card
is added, every following rare card is tested at **half** the original chance
(`RARE_CARD_CHANCE / 2`, it is not halved again), up to 5 rare cards.

- Rare cards are card IDs **77–109** (33 cards: the GF / boss / special cards).
- A card is eligible only if its current owner-location matches the Deck ID.
  Deck ID `0` never gets rare cards.
- `RARE_CARD_CHANCE = 0` → never; `100` → the first rare card is guaranteed,
  every further one has 50 %.

## Deck ID (owner location)

The **Deck ID** is a location/owner code: the NPC's "pocket" for rare cards. It
has **no effect on the NPC's normal cards**, which come only from the
[allowed card level mask](#allowed-card-level-mask). Its roles:

- **Which rare cards the NPC can play.** Every rare card whose current location
  equals the Deck ID is a candidate (see [Rare card chance](#rare-card-chance)).
  Deck ID `0` disables rare cards completely.
- **Where the player's cards go while in play.** Each card the player picks for
  the match is moved to the Deck ID at pick time (a rare card's location becomes
  the Deck ID, a normal card's count drops by one). The cards the player keeps or
  wins come back at the end. So a rare card the player **loses** stays at the
  Deck ID, and that NPC can play it in a later match.
- The **Random** rule does the same with the 5 random cards drawn for the player.

Rare-card locations are **savegame state** (see
[Triple Triad save data]({{ site.baseurl }}/technical-reference/miscellaneous/game-save-format)).
Reserved values:

| Deck ID   | Meaning                                                                         |
|-----------|---------------------------------------------------------------------------------|
| `0`       | No rare cards                                                                   |
| `1`       | Queen of Cards                                                                  |
| `200-232` | Starting owner of rare card `Deck ID - 123` (card 77-109), see below            |
| `240`     | The player (`0xF0`)                                                             |

On a new game every rare card **N** (77-109) starts at location **N + 123**.
Those 33 locations are the Deck IDs of the NPCs that hold each rare card at the
start, for example Deck ID `213` (Joker) holds card 90 (Leviathan) and `232`
(Laguna) holds card 109 (Squall). The full list is in the
[Card List]({{ site.baseurl }}/technical-reference/list/card-list#rare-card-starting-owners).

Several NPCs can share one Deck ID (for example the Trepies use `38`): they share
the same pocket, so a rare card lost to one of them can come back from another.

## Allowed card level mask

A 7-bit mask (`ALLOWED_CARD_LEVEL_MASK`, bits 0–6) that selects which card levels
the generated deck may pick from. For example `0x0A` allows level 2 and level 4.
Each level is a contiguous group of 11 card IDs:

| Bit    | Level | Card IDs |
|--------|-------|----------|
| `0x01` | Lv 1  | 0–10     |
| `0x02` | Lv 2  | 11–21    |
| `0x04` | Lv 3  | 22–32    |
| `0x08` | Lv 4  | 33–43    |
| `0x10` | Lv 5  | 44–54    |
| `0x20` | Lv 6  | 55–65    |
| `0x40` | Lv 7  | 66–76    |

Deck-building details:

- For each non-rare slot: pick a random enabled level, `card = 11×level + rand%11`.
- Card ID **47** is explicitly excluded (re-rolled).
- Duplicates within the same hand are re-rolled.
- If the mask is `0`, it defaults to level 1 only.

## Deck-source logic (per participant)

Which hand each participant receives:

```mermaid
flowchart TD
    S{"Force give cards?<br/>rule 0x20000000"}
    S -->|yes| F["Deck from level mask only<br/>(no rares)"]
    S -->|no| R{"Random rule? 0x08"}
    R -->|yes| RH{"Participant?"}
    RH -->|human| RHh["5 random OWNED cards"]
    RH -->|AI| RHa["Deck ID deck"]
    R -->|no| N{"Participant?"}
    N -->|human| Nh["Picks own 5 from menu"]
    N -->|AI| Na["Deck ID deck<br/>(BuildOpponentDeck)"]
```

Controller type comes from the Game-rules high bits: default `0x0203`
(P0 = AI, P1 = human), Both-AI `0x0303`, Both-player `0x0202`
(controller value 2 = human, 3 = AI).

---

## How the NPC plays — the Triple Triad AI

Two of the bytes control the computer opponent, and they are independent knobs:

| Wiki name               | Engine global             | Controls                                                                     |
|-------------------------|---------------------------|------------------------------------------------------------------------------|
| **AI Search Profile**   | `AI_BEHAVIOR_PROFILE`     | *How hard it thinks* — look-ahead depth + whether it knows your hidden hand |
| **AI Strategy Profile** | `AI_POWER_WEIGHT_PROFILE` | *What it wants* — how it scores a board (5 weights)                          |

These two are usually hard-coded constants in the calling script (each NPC has a
fixed difficulty), unlike the rules, which are read from the region's save-map
state.

```mermaid
flowchart TD
    A["AI Search Profile<br/>AI_BEHAVIOR_PROFILE"] -->|how deep? knows your hand?| C["AI's turn"]
    B["AI Strategy Profile<br/>AI_POWER_WEIGHT_PROFILE"] -->|5 scoring weights| C
    C --> D["1. List legal moves<br/>each hand card x each tile"]
    D --> E["2. Minimax search to the chosen depth"]
    E --> F["3. Score leaf boards with the weights"]
    F --> G["4. Play the highest-scoring move"]
```

Think of it as **effort × taste**: the Search Profile decides *how far ahead* it
looks, the Strategy Profile decides *what a good position looks like*.

### A quick primer: what is minimax?

Minimax is the classic algorithm for two-player, turn-based games. It assumes
**both players play to win**, and looks a few moves ahead to find the move that is
best *even after the opponent replies as well as they can*.

- On **its own turn** the AI takes the move with the **highest** score → **MAX**.
- On **your turn** it assumes you take the move that is **worst for it** → **MIN**.

It builds a small tree of "what if I play here, then they play there, then I…",
scores the boards at the bottom, and bubbles the values back up — max at its own
levels, min at yours.

{% raw %}

```mermaid
flowchart TD
    R{{"AI to move - take MAX"}}
    R --> Q7["play Q7"]
    R --> M2["play M2"]
    R --> I5["play I5"]
    Q7 --> Q7m{{"you reply - MIN"}}
    M2 --> M2m{{"you reply - MIN"}}
    I5 --> I5m{{"you reply - MIN"}}
    Q7m --> Q7a["+6"]
    Q7m --> Q7b["+2"]
    M2m --> M2a["-1"]
    M2m --> M2b["+4"]
    I5m --> I5a["+5"]
    I5m --> I5b["+3"]
```

{% endraw %}

Each branch is worth the **minimum** of its leaves (your best reply):
`Q7 → +2`, `M2 → -1`, `I5 → +3`. The AI then takes the **maximum**: `+3` → it
plays **I5**. Note Q7's tempting `+6` is ignored, because you would just answer
with the `+2` line — that "assume the opponent is smart" step is what makes
minimax strong.

**Depth** is how many half-moves (plies) it looks ahead before scoring:

- depth **1** = greedy: score right after its own move, ignore your reply
- depth **2** = its move + your best reply
- depth **3–4** = its move + your reply + its counter (+ your counter)

### AI Search Profile (`AI_BEHAVIOR_PROFILE`)

#### 1) Look-ahead depth — low 3 bits (`profile & 7`, 0–7)

The low 3 bits pick a **row** of `CARD_AI_SEARCH_DEPTH_TABLE`, and the number of **free tiles** on the board, from 9 to 1,
picks the column. The value is the **search depth**:

| profile | 1 free | 2 free | 3 free | 4 free | 5 free | 6 free | 7 free | 8 free | 9 free |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| 0       | 1      | 1      | 1      | 1      | 1      | 1      | 1      | 1      | 1      |
| 1       | 1      | 2      | 2      | 2      | 1      | 1      | 1      | 1      | 1      |
| 2       | 1      | 2      | 2      | 2      | 2      | 2      | 2      | 2      | 2      |
| 3       | 1      | 2      | 3      | 3      | 3      | 2      | 2      | 2      | 2      |
| 4       | 1      | 2      | 3      | 3      | 3      | 3      | 3      | 2      | 2      |
| 5       | 1      | 2      | 3      | 4      | 3      | 3      | 3      | 2      | 2      |
| 6       | 1      | 2      | 3      | 4      | 4      | 3      | 3      | 3      | 3      |
| 7       | 1      | 2      | 3      | 4      | 4      | 4      | 4      | 3      | 3      |

Higher profile = deeper search, so a stronger opponent. Profile **0** never looks further than its own move. Profile **7**
looks 3 moves ahead on the first two turns, then 4 until 4 tiles are left. When only 1 tile is left there is nothing more to look at.

#### 2) Your hidden hand — bit `0x10`

- **bit clear**, without the Open rule: the AI **invents a hand for you**, always 5 cards even when you have fewer left, each of a random level up to the
  level of its own card in the same place. It does not know your cards.
- **bit set**, or with the Open rule: the AI **knows your real hand** and searches with it, even when the cards are hidden.

The bit makes the AI stronger: from depth 2 on, it answers the move you can really play.

### AI Strategy Profile (`AI_POWER_WEIGHT_PROFILE`)

`profile & 7` (0–7) selects one of 8 weight presets from
`AI_POWER_WEIGHT_PROFILE_ARRAY` (`CardAIPowerWeightProfile`). Those
weights are the only tunable inputs to the board **scoring function** the minimax
uses at its leaves (`EvaluateBoardScore`). Everything is scored **from
the AI's point of view** (positive = good for the AI):

```
score = 0

# board - the 9 tiles
for each occupied tile:
    strength   = POWER_WEIGHT[card]                 # 0, 1 or 2 (see below)
    tile_value = TILE_BASE_VALUE + strength
    if the AI owns the tile:   score += tile_value
    else (you own it):         score -= tile_value

# the AI's own remaining hand - 5 slots
for each card still in the AI's hand:
    score += HAND_VALUE_SCALE * POWER_WEIGHT[card]

# noise
if RANDOMNESS > 0:
    score += random(0 .. RANDOMNESS)
```

`POWER_WEIGHT[card]` is `(card_power_scale × card_power / 200) >> 12`, where `1.0 = 4096`. `card_power` is not one of the four
sides of the card: it is a separate byte (+5 in the card's data), from 18 (Fungar) to 116 (Squall). So the strength is **0 for every card** with a
scale of 1.0, and 0 to 2 with a scale of 4.0, next to 4096 for a tile.

A last weight is used in the search itself: when the AI's own move makes a **Same** or a **Plus** that takes a card, the
score of that move is multiplied by `self_turn_score_scale`.

Between moves of equal score the AI keeps the first one it tried: first card of its hand first, then the tiles from left to right and from top to bottom.

**What each weight does:**

| Weight (field name)        | Effect                                                                                                    |
|----------------------------|-----------------------------------------------------------------------------------------------------------|
| `tile_occupied_base_value` | Value of each tile held, whatever the card on it. It decides nearly everything                            |
| `card_power_scale`         | Value of the power of a card on the board. Too small to matter in the original presets                    |
| `hand_card_value_scale`    | Value of the power of the cards still in hand. Nothing in the original presets, as the strength is 0 to 2 |
| `self_turn_score_scale`    | Makes the AI look for Same and Plus captures. A move with a negative score becomes worse                  |
| `evaluation_randomness`    | Random amount added to each score                                                                         |

**The 8 presets** (1.0 = 4096):

| idx     | tile | power | random | Same / Plus | hand | What it does in the game                                                    |
|---------|------|-------|--------|-------------|------|-----------------------------------------------------------------------------|
| 0, 6, 7 | 1.0  | 0     | 0      | 1.0         | 1.0  | Counts the tiles                                                            |
| 1       | 0.5  | 1.0   | 0      | 1.0         | 4.0  | Same play as 0: the strength of every card is 0                             |
| 2       | 1.0  | 4.0   | 0      | 1.0         | 0.5  | Counts the tiles; a more powerful card only decides between equal moves     |
| 3       | 1.0  | 0     | 1.0    | 1.0         | 1.0  | Counts the tiles, with a random amount of up to one tile: it makes mistakes |
| 4       | 1.0  | 0     | 0      | 2.0         | 1.0  | Counts the tiles, and prefers Same and Plus captures                        |
| 5       | 1.0  | 0     | 0      | 4.0         | 1.0  | Same as 4, stronger                                                         |

Without the Same and Plus rules, presets 0, 1, 4, 5, 6 and 7 play the same way. What makes an opponent hard is the **search**:
a deep profile with bit `0x10`, and not preset 3.

The AI does not see **combos**: in its search, the cards taken by a Same or a Plus never take others in turn.

When the last move it studies is its own, the card of that move counts both on the board and in its hand.

### How long it thinks

The search is spread over the frames of the game, so that the picture never stops:

- **100 positions per frame.** Each time the search puts a card on a tile, it spends one. At 0 it stops, and goes on from the same
  place on the next frame.
- **10 frames per card.** While it searches, the cursor of the AI moves along its hand and stays at least 10 frames on each card. It is only a
  delay for the eye: a search that needs more frames goes on until it is finished.
- **15 frames** on the chosen card before it is played.

So the search always reaches its depth. A higher number of positions per frame makes the AI answer sooner, not play better.

## See also

[GETCARD](../136-getcard/), [SETCARD](../15e-setcard/), [LBL](../005-lbl/)

Mistakes of the opponents, of Plus and of the combos: [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#triple-triad)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CARDGAME` | 0x5225A0 | Opcode handler |
| `ALLOWED_CARD_LEVEL_MASK` | 0x1DCD7B0 |  |
| `AI_POWER_WEIGHT_PROFILE` | 0x1DCD7AE | AI Strategy Profile |
| `AI_BEHAVIOR_PROFILE` | 0x1DCD7AF | AI Search Profile |
| `RARE_CARD_CHANCE` | 0x1DCD7B1 |  |
| `CARD_TRADES_RULES_SCRIPT` | 0x1DCD7AC |  |
| `CARD_GAME_RULES_SCRIPT` | 0x1DCD7A8 |  |
| `CARD_DECK_ID` | 0x1DCD7AD | Deck ID |
| `CARD_GAME_SCRIPT_RESULT` | 0x1DCD7B4 | result copied to I[1] |
| `BuildParticipantDecksTask` | 0x537110 | deck-source logic |
| `PlayerChooseHandTask` | 0x537380 | moves picked cards to the Deck ID |
| `CardMatchTurnAndResultTask` | 0x535D00 | match result, win/lose/draw counters |
| `CardRuleConfirmTask` | 0x536CB0 | rules shown, player can refuse |
| `MoveCardToLocation` | 0x5347F0 |  |
| `Savemap_InitTripleTriadNewGame` | 0x8DFF20 | rare card N starts at N+123 |
| `BuildOpponentDeck` | 0x537640 |  |
| `PrepareAIMoveDecisionTask` | 0x53ADF0 |  |
| `ExecuteAIMoveSelectionTask` | 0x53AFA0 |  |
| `SearchBestMoveMinimax` | 0x53B170 |  |
| `EvaluateBoardScore` | 0x53B430 |  |
| `EnterCardTradePhase` | 0x534BC0 | trade resolution |
| `AI_POWER_WEIGHT_PROFILE_ARRAY` | 0xC75BF8 |  |
| `CARD_AI_SEARCH_DEPTH_TABLE` | 0xC75BB0 | search-depth table |
| `CARD_AI_SEARCH_POSITION_BUDGET` | 0x1DFF3F4 | positions left in this frame, from 100 |
| `CARD_AI_HAND_CARD_FRAMES_LEFT` | 0x1DFF394 | frames left on this card, from 10 |
| `CARD_AI_SEARCH_NODE_STACK` | 0x1DFF2B8 | minimax per-ply node stack; root at base |
| `CARD_BOARD` | 0x1DFF010 | the board, copied by the AI for its search |
| `CARD_GAME_RULES` | 0x1DCD794 | live |
| `CARD_TRADE_RULES_ENGINE` | 0x1DCD766 | live |
