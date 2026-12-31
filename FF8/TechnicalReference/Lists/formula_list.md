---
layout: default
title: Formula
parent: List
author: HobbitDur
permalink: /technical-reference/list/formula/
---

Here you'll find all formula as found in the game

## Rounding {#rounding}

The game only uses whole numbers: **every division is rounded down before the next step**. In the formulas below,
$$\lfloor x \rfloor$$ marks each place where it happens. Rounding only once at the end, or merging two divisions into one,
gives a result 1 point off, sometimes 2. It shows mostly at a low level, where the damage is small.

Example, a physical attack with Power 18, STR 6 and VIT 10, average roll (256):

| Step | Calculation | Result |
|------|-------------|--------|
| 1    | `⌊6² / 16⌋` | 2 |
| 2    | `⌊(265 − 10) × (6 + 2) / 256⌋` | 7 |
| 3    | `⌊18 × 7 / 16⌋` | 7 |
| 4    | `⌊256 × 7 / 256⌋` | **7** |

The same numbers rounded only once, at the end, give 9.24, so **9**: 2 points too many.

{: .note }
>The divisions round toward zero, so a negative number (an absorbed element) is rounded up. The few halvings done with a
>shift (`>> 1`) round down.

# Magic

## Classic

$$
\text{Damage} = \Big\lfloor ([0..32] + 240) \times \big\lfloor \text{Power} \times \lfloor (265 - \text{TargetSpr}) \times (\text{AttackerMag} + \text{Power}) / 4 \rfloor / 256 \big\rfloor / 256 \Big\rfloor
$$

{: .note }
>`ComputeMagicAndGFDamage` reads TargetSpr from the same `BATTLE_SLOT_DATA[]` slot array for players and monsters: the SPR term is one shared code path. The only monster-related asymmetry found is on the attacker side: if the caster is a monster, magic damage dealt is halved (rounded down) after this formula. **Vit 0 also makes TargetSpr 0**, for the damage and for the chance of the statuses. Then the [modifiers](#damage-modifiers) apply.

## Demi, Percent

$$
\text{Damage} = \left\lfloor \frac{\text{AttackPower} \times \text{TargetCurrentHP}}{16} \right\rfloor
$$

{: .note }
>Demi power = 4  
>Percent = 15

# GF

## Classic damage:

`ComputeMagicAndGFDamage` (GF-damage case). `Power` = the `gfPower` byte (offset 0x07);
`LevelMod`/`PowerMod` = the `levelMod`/`powerMod` tail bytes (offsets 0x83/0x82).

$$
\text{Base} = \Big\lfloor \text{Power} \times \big\lfloor (265 - \text{TargetSpr}) \times (\lfloor \text{LevelMod} \times \text{Level} / 10 \rfloor + \text{Power} + \text{PowerMod}) / 8 \big\rfloor / 256 \Big\rfloor
$$

$$
\text{Damage} = \Big\lfloor ([0..32] + 240) \times \big\lfloor (100 + \text{SummonMagBonus}) \times \lfloor \text{Boost} \times \text{Base} / 100 \rfloor / 100 \big\rfloor / 256 \Big\rfloor
$$

### Modifiers {#damage-modifiers}

Magic and GF damage then go through these steps, in this order, each one rounded:

| Step | When | Damage |
|------|------|--------|
| Monster caster | Magic only, not GF | `⌊Damage / 2⌋` |
| Shell | The target has Shell | `⌊Damage / 2⌋` |
| Defend | The target has Defend | `⌊Damage / 2⌋` |
| Element | The attack has an element | `⌊Damage × (900 − ElemDef) / 100⌋` |

## Diablos

$$
\text{Damage} = \left\lfloor \frac{\text{TargetMaxHP} \times \text{Level}}{\text{PowerMod} - \text{LevelMod} + 100} \right\rfloor
$$

{: .note }
>Diablos PowerMod = 0  
>Diablos LevelMod = 0


## Cactuar

$$
\text{Damage} = 1000 \times \left(\left\lfloor \frac{\text{AttackPower} \times \text{GFLevel}}{1000} \right\rfloor + 1\right)
$$

{: .note }
>Cactuar AttackPower = 90

## Moomba

$$
\text{Damage} = \text{TargetCurrentHP} - 1
$$

## Angelo recover

$$
\text{DamageHeal} = \left\lfloor \frac{\text{Power} \times \text{TargetMaxHP}}{16} \right\rfloor
$$

# Item

## Curative item

$$
\text{DamageHeal} = 50 \times \text{Powers}
$$

# Magic
## Curative magic

$$
\text{DamageHeal} = \big\lfloor \text{Power} \times ([0..32] + 240) \times \lfloor (\text{Power} + \text{AttackerMagic}) / 2 \rfloor / 256 \big\rfloor
$$

### Protective magic:
If Shell:
DamageHeal = ⌊DamageHeal / 2⌋

## Blue magic
### White wind


$$
\text{DamageHeal} = \text{QuistisMaxHP} - \text{QuistisCurrentHP}
$$ 

# Physical

## Classic {#physical-classic}

Base physical damage, straight from the engine (`ComputeWithDamageSTRFormula` and the
hit+crit-rolling `computeAttackPhysical` — identical arithmetic):

$$
\text{Damage} = \Big\lfloor ([0..32] + 240) \times \big\lfloor \text{AttackPower} \times \lfloor (265 - \text{VIT}) \times (\text{STR} + \lfloor \text{STR}^2 / 16 \rfloor) / 256 \rfloor / 16 \big\rfloor / 256 \Big\rfloor
$$

where `AttackPower` = weapon attack power, `STR` = attacker STR (with the weapon's STR bonus added),
`VIT` = target VIT (0 under Vit0/Meltdown or the ignore-VIT sub-formula). The `/ 256` and the `/ 16` are two separate
roundings: one division by 4096 does not give the same result.

{: .warning }
>The STR term is **`STR + STR²/16`** (1152 for STR 128).
>The `(CritDamage+40)/20` factor only exists for the [gunblade](#physical-gunblade).

Then `HpModifierComputationForPhysical` applies, in order: **Protect** `⌊dmg / 2⌋`, **Back Attack**
×2, **Critical** ×2, **Zombie target** `⌊dmg / 2⌋`, and the elemental term
`dmg += ⌊dmg × elemAttack% × (800 − elemDef) / 10000⌋`. (VIT is read from the same `BATTLE_SLOT_DATA[]`
slot array for players and monsters — one shared code path.)

## Gunblade {#physical-gunblade}

Squall's and Seifer's Attack, and the Renzokuken hits before the finisher, have their own copy of the formula
(`Damage_ComputeGunblade`):

$$
\text{Damage} = \Big\lfloor ([0..32] + 240) \times \text{Trigger} \times \big\lfloor \text{AttackPower} \times \lfloor (265 - \text{VIT}) \times (\text{STR} + \lfloor \text{STR}^2 / 16 \rfloor) / 256 \rfloor / 32 \big\rfloor / 256 \Big\rfloor
$$

`Trigger` = `⌊CritDamage / 20⌋ + 2`: **2** for a normal hit, **3** for a well-timed R1 (×1.5). There is no critical roll.
The code writes the `/ 32` as `× 4 / 128`, which gives the same result. As the division comes before the ×2, a normal hit can deal 1 less than the classic formula with the same numbers. The modifiers
that follow are the same.

## Compute crit {#compute-crit}

Rolled in `Damage_RollCrit`: **crit if `CritBonus + LUCK` is not 0 and a random byte `0..255` ≤ `CritBonus + LUCK`** (the
`255×x/255` in the code is a no-op), so

$$
P(\text{crit}) = \frac{\text{CritBonus} + \text{LUCK} + 1}{256}
$$

`CritBonus` is the weapon's crit bonus (or the enemy attack's / Shot's crit increase), staged in
`RELATED_TO_CRIT_BONUS`. A crit doubles the physical damage above.

`LUCK` is read from the attacker's battle slot (`charaStat[5]`). **When the attacker is a monster it
is always 0** — `setMonsterInfoFromDatInfoSection` zeroes that byte at load and nothing writes it
again (monster stat data has no LUCK curve), so an
[enemy attack]({{site.baseurl}}/technical-reference/main/kernel/enemy-attacks/)'s crit chance is
exactly `(CritBonus + 1)/256`, and 0 when `CritBonus` is 0. The same applies to the `LUCK/2` term of the hit% below.

## Hit % {#hit-rate}

Physical accuracy, from `computeAttackPhysical`:

$$
\text{hit\%} = \text{HitRate} + \left\lfloor\frac{\text{LUCK}}{2}\right\rfloor - \text{EVA}_{tgt} - \text{LUCK}_{tgt}
\qquad(\text{clamped} \ge 0)
$$

The attack lands if `⌊255 × hit% / 100⌋ ≥ rand(0..255)`. **`HitRate = 255` always hits** (the roll is
skipped); **Darkness** quarters `HitRate` first (rounded down); **Sleep/Stop** targets are always hit.

## Status inflict chance {#status-accuracy}

Every "Status attack accuracy" byte across the kernel (Magic, GF, Enemy attacks, Renzokuken,
Battle items, Non-J GF, Command abilities, Blue Magic, Shot, Duel, Rinoa, ...) is the SAME kernel
field — but which formula actually reads it (if any) depends entirely on the ability's own
[Attack Type]({{site.baseurl}}/technical-reference/list/kernel#attack-type) byte, which selects a
damage-compute function in `Damage_DispatchByAttackType`. Each function below was
individually decompiled — nothing here is inferred from the byte's *name* alone:

| Attack Types | Function | Behaviour |
|---|---|---|
| Physical Attack, % Physical Damage, Renzokuken Finisher, Squall Gunblade Attack, Kamikaze, Everyone's Grudge, Physical Attack (Ignore Target VIT) | `Battle_ApplyStatusWithResistRoll` via the STR/VIT physical core | `chance = accuracy + ⌊STR/4⌋ − ⌊VIT/4⌋ − resistance`, rolled |
| Magic Attack, % Magic Damage, GF, GF (Ignore Target SPR), % GF Damage, Magic Attack (Ignore Target SPR), LV? Attack, Magic damage from step count (`0x21`) | same roll, via `Damage_ComputeMagicAndGF`'s MAG/SPR path | `chance = accuracy + ⌊MAG/4⌋ − ⌊SPR/4⌋ − resistance`, rolled |
| Curative Item, White Wind, Give Percentage HP (Angelo Recover) | `Damage_ComputeCurativeItemSpecial` | `cures if accuracy > rand(1..100)` — flat %, no stat terms. **Cures** the listed statuses, doesn't inflict them |
| Curative Magic, Curative Magic % of target's Max HP (`0x15`) | `Damage_ComputeCurativeMagic` | `checkDoubleStatusApply` runs **unconditionally** — `HIT_ATTACK_ACCURACY` is never read. **Byte is dead** |
| Revive, Revive At Full HP | `GetReviveHP` | Clears Death unconditionally if present and not sealed — accuracy never read. **Byte is dead**, except reviving a Zombie-status target instead deals unmissable magic damage via the Magic-dispatch path |
| LV Down, LV Up | `computeLvlUpDown` | `succeeds if accuracy > rand(0..255)` — gates the WHOLE level-change action (not a status roll at all); also fails outright if the target is level-change-immune |
| Fixed Damage, Target Current HP - 1, Fixed Magic Damage Based on GF Level, 1 HP Damage | `Damage_ComputeFixedSpecial` | No reference to `HIT_ATTACK_ACCURACY` anywhere in the function. **Byte is dead** |
| Card | `Battle_RollCardCommand` | Capture depends on the **target's HP ratio**, not this byte: `T = 256 − 255×curHP/maxHP`, chance `(T + 1)/256` (2/256 = 0.8% at full HP → 100% near 0 HP); a second `rand < 16` (6.25%) gives the rare card. **Byte is dead** |
| Devour | Devour dispatcher case | Uses the [Devour HP-ratio roll](#devour-success), including integer rounding and a nonzero-threshold check. The effect comes from the Devour kernel section. **Byte is dead** |
| Scan, Angelo Search, Moogle Dance | Scan / Angelo Search / Moogle Dance dispatcher cases | Utility actions (reveal info / find item / GF HP recovery) — no roll, accuracy never read. **Byte is dead** |
| None, `0x1E`, `0x1F` | dispatcher `LABEL_46` / no-op default | No damage or status roll at all. **Byte is dead** |
| Summon item (`0x0E`) | rerouted before damage by `computeCommandAction` | The item's own bytes are never consulted — the action becomes the Non-junctionable GF attack named by its Special action ID, and that entry's accuracy applies instead. **Byte is dead** |

```
Battle_ApplyStatusWithResistRoll roll (the two confirmed-rolled rows above):
chance = accuracy + floor(atkStat/4) − floor(tgtStat/4) − targetResistance
accuracy = 255      -> guaranteed (stat/resistance check skipped entirely)
chance ≤ 0          -> fails (0%)
accuracy 250..254   -> guaranteed, as long as chance > 0
otherwise           -> roll floor(chance × 255 / 100) against rand(0..255)
(fails outright if the target already has the status, or per-status resistance ≥ 200)
```

{: .note }
>All 37 defined Attack Types (0–36) are accounted for above — every one was read out of the
>dispatcher `Damage_DispatchByAttackType`. Only two groups actually consume the
>status-accuracy byte (the STR/VIT and MAG/SPR rows); for the rest it is genuinely dead, or the
>Attack Type has its own success mechanic (Card HP-ratio, Devour HP-ratio, LV Up/Down action gate).

## Cover {#cover}

A character with *Cover* takes the hit of an ally, and the damage is halved. It always works when all of this is true:

- the attack comes from a monster, is physical, has a single hit and a single target;
- the ally has less than 25% HP;
- the character stands next to the ally: slots 0 and 1, or 1 and 2. Slots 0 and 2 cover each other only when nobody is in slot 1;
- the character is not KO, petrified, berserk, asleep, stopped, confused or in Angel Wing.

If both neighbours of slot 1 can cover it, one of them is chosen at random.

# Devour {#devour}

Read from the English PC `FF8_EN.exe` (2013 release; image base `0x400000`,
MD5 `be8b278becf6757bb811acd45d717d9c`). Devour has two separate calculations:
the chance to consume the monster, then the selected kernel effect on the devourer.

## Effect selection and immunity

`computeDevour` (`0x48fc60`) selects an effect ID from the monster's
[information section]({{site.baseurl}}/technical-reference/battle/model-sections/information-stats/):
byte **251** for its low level tier, **252** for medium, or **253** for high. The tier
boundaries are the monster's own medium/high level-start bytes **244/245**; they are
not a universal level requirement. Effect ID **255** means immune and rejects Devour
before the HP roll. Other IDs select a record in the
[Devour kernel section]({{site.baseurl}}/technical-reference/main/kernel/devour/).

## Success chance {#devour-success}

Let `A` be the devourer's **current HP**, `T` the monster's **current HP**, and
`R = GetRandomInt()` a random byte in `0..255`. For a living devourer (`A > 0`),
the Devour dispatcher case (`0x4926bc`, HP reads at `0x4926cf`) does:

```text
if A < T: fail
q = floor(255 * (A - T) / A)
succeed if q != 0 and R <= q
```

The helper `isRandomNumeratorDenominator` (`0x48f0c0`) computes
`floor(255 * q / 255)`, which leaves `q` unchanged, and explicitly rejects zero.
Thus, counting the successful byte values out of 256:

$$
q = \left\lfloor \frac{255 \times (A-T)}{A} \right\rfloor
\qquad (A \ge T)
$$

$$
P(\text{Devour}) =
\begin{cases}
0 & \text{if immune, } A<T \text{, or } q=0 \\
\frac{q+1}{256} & \text{otherwise}
\end{cases}
$$

The familiar `100 * (A - T) / A` percentage is an approximation. Both HP values
are **current**, so healing the devourer also improves the chance; the monster's
maximum HP is not used in this roll. Equal current HP always fails, and a positive
HP difference can still fail automatically when rounding gives `q = 0`.

| Devourer current HP (`A`) | Monster current HP (`T`) | `q` | Exact success chance |
|---|---|---|---|
| 8000 | 9000 | Not rolled | 0% |
| 8000 | 8000 | 0 | 0% |
| 8000 | 7999 | 0 | 0% |
| 8000 | 4000 | 127 | 128/256 = 50% |
| 8000 | 2000 | 191 | 192/256 = 75% |
| 8000 | 1 | 254 | 255/256 = 99.609375% |

On success the monster receives **Eject**, the result suppresses the damage
number, and the selected Devour message is shown. The dispatcher returns the
monster's **category byte 255** as its internal hit amount; this is separate from
the effect ID and from the HP effect below. On a failed HP roll it instead returns
**8**, sets the **Miss** flag, and clears `DEVOUR_SUCEED`; no Devour benefit is applied, and the monster loses these 8 HP.
See [Devour category]({{site.baseurl}}/technical-reference/battle/model-sections/information-stats/#byte-255-devour-category).

## HP and status effect on the devourer {#devour-hp-effect}

The follow-up effect in `Battle_applyDamage` (HP calculation at `0x490479`)
reads the selected kernel record. Let `H` be its **HP heal/damage quantity** byte
at offset `0x03`, and `M` the devourer's **battle maximum HP**:

$$
\text{HPAmount} = \left\lfloor \frac{H \times M}{16} \right\rfloor
$$

`H` is a linear quantity in sixteenths of maximum HP: **4 = 25%**, **8 = 50%**,
**12 = 75%**, and **16 = 100%**. There is no damage-variance roll or MAG/SPR term
in this HP calculation. It uses the devourer's maximum HP, not either participant's
current HP or the monster's maximum HP.

| Kernel offset `0x02` | HP effect | Status effect |
|---|---|---|
| `0x1E` (Cure) | Restore `HPAmount` | Cure the record's status masks via `Battle_CureStatusesAndSetFeedback`; then apply its permanent stat bonuses |
| `0x1F` (Damage) | Deal `HPAmount` | Pass the record's status masks through the normal MAG/SPR status-infliction routine (`sub_4914E0`); this follow-up stages status accuracy **200** |

These are the calculated HP amounts before the common HP application and caps.
The record's status masks are at offsets **0x04** (Status 2) and **0x08** (Status 1).
The command ability's status-accuracy byte does not control the consumption roll.

## Permanent stat bonuses {#devour-stat-bonuses}

For a Cure (`0x1E`) record, `Battle_ApplyDevourStatBonuses` (`0x492220`) tests each bit in the
**Raised Stat Flag** byte at kernel offset **0x0A** independently:

| Bit | Saved stat increased |
|---|---|
| `0x01` | STR |
| `0x02` | VIT |
| `0x04` | MAG |
| `0x08` | SPR |
| `0x10` | SPD |
| `0x20` | LUCK |

For each selected stat, `increaseCharaStatBy1` (`0x495f90`) writes:

$$
\text{SavedStat}' = \min(255,\ \text{SavedStat}+1)
$$

Multiple bits can raise multiple stats in one effect. The separate **Raised Stat HP
Quantity** byte at offset **0x0B**, `B`, is added directly to the character's saved
base maximum HP by `sub_495F50` (`0x495f50`):

$$
\text{SavedBaseMaxHP}' = \min(9999,\ \text{SavedBaseMaxHP}+B)
$$

Thus a Max HP +10 effect stores **10** in `B`; it is not multiplied by 10 or
divided by 16. This permanent HP bonus is separate from `H`, the immediate HP
heal/damage quantity. The selected effect record determines the bonus; the
monster's category byte does not. See the [Devour effect IDs]({{site.baseurl}}/technical-reference/list/devour-list/#devour-effects).

# Stat

## Character stat
Each character stat is defined by 4 coefficients (noted `stat_0`..`stat_3`, i.e. the four
bytes stored per stat in the [Characters kernel section]({{site.baseurl}}/technical-reference/main/kernel/characters/#stat-curves)).
There are three distinct curve shapes — HP, the STR family, and the SPD/LCK pair — all read
below from the engine (`Stat_ComputeCharaMaxHP` for HP, `Stat_ComputeCharaStat`
for the rest; the final sum is clamped by `CapTo255`).

{: .warning }
>The [doomtrain](https://github.com/DarkShinryu/doomtrain) editor charts SPD and LCK with the
>STR-family formula, which is **incorrect** — those two use the simpler linear shape below
>(no quadratic term, no `/4`). Its HP and STR/VIT/MAG/SPR charts are correct.

### LCK & SPD

magicJunctionnedValue is the junction value defined in kernel.bin for the stat.

$$
\begin{aligned}
\text{charaStat} = \text{CapTo255}\Big( & \text{charaBasedStat} + \text{charaLvl} \times \text{stat}_0
+ \left\lfloor \frac{\text{charaLvl}}{\text{stat}_1} \right\rfloor
+ \text{stat}_2
- \left\lfloor \frac{\text{charaLvl}}{\text{stat}_3} \right\rfloor \\
& + \left\lfloor \frac{\text{magicJunctionnedValue} \times \text{magicAmount}}{100} \right\rfloor \Big)
\end{aligned}
$$


### STR & VIT & MAG & SPR

strBonus is 0 if we don't compute STR

$$
\begin{aligned}
& \text{charaStat} = \text{CapTo255}\Big( \text{charaBasedStat} + \text{strBonus} + \left\lfloor \frac{\text{magicJunctionnedValue} \times \text{magicAmount}}{100} \right\rfloor \\
& \qquad + \Big\lfloor \big( \text{stat}_2 + \lfloor \text{charaLvl} \times \text{stat}_0 / 10 \rfloor + \lfloor \text{charaLvl} / \text{stat}_1 \rfloor
- \lfloor \lfloor \text{charaLvl}^2 / \text{stat}_3 \rfloor / 2 \rfloor \big) / 4 \Big\rfloor \Big)
\end{aligned}
$$

### HP

$$
\begin{aligned}
\text{charaHP} = {} & \text{charaBaseMaxHP} + \text{charaLvl} \times \text{hp}_0
- \left\lfloor \frac{10 \times \text{charaLvl}^2}{\text{hp}_1} \right\rfloor + \text{hp}_2 \\
& + \text{magicAmount} \times \text{magicJunctionnedValue}
\end{aligned}
$$

{: .note }
>Only 3 of HP's 4 coefficients are used: `hp_3` (the 4th byte) is never read. There is no cap
>in this function; the final battle max-HP is `⌊charaHP × junctionMultiplier% / 100⌋`, capped at 9999.


## Monster stat

Read from the exe. Coefficient blocks live in the monster's battle-`.dat` info section
(`ff8_battle_monster_info`): 4 bytes per stat. HP: `computeMonsterHP`; the other
stats: `Stat_ComputeMonsterStatCurve` (with SPR/SPD computed inline in
`updateStatChange`). Curve→stat mapping: STR and MAG use the quadratic curve; VIT,
SPR, SPD, EVA use the linear curve. All divisions truncate.

{: .note }
>`updateStatChange` applies a final per-monster multiplier to every battle stat:
>`finalStat = CapTo255(⌊curveResult × statMult / 10⌋)`. `statMult` defaults to **10 (×1.0)**, so
>the curve formulas below give the base value; AI scripts can scale a stat via this byte.

### HP

$$
\text{MonsterHP} =
\left\lfloor \frac{\text{HP}_0 \times \text{Lvl}^2}{20} \right\rfloor
+ \text{Lvl} \times \left(\text{HP}_0 + 100 \times \text{HP}_2\right)
+ 10 \times \left(\text{HP}_1 + 100 \times \text{HP}_3\right)
$$

{: .note }
>Written directly to max-HP; no clamp in this function.

### STR & MAG

Same shape as the character STR family (a single outer `/4`, quadratic term **subtracted**),
capped at 255:

$$
\text{Stat} = \text{CapTo255}\left(
\left\lfloor \frac{
    \text{S}_2
    + \left\lfloor \frac{\text{Lvl} \times \text{S}_0}{10} \right\rfloor
    + \left\lfloor \frac{\text{Lvl}}{\text{S}_1} \right\rfloor
    - \left\lfloor \frac{1}{2}\left\lfloor \frac{\text{Lvl}^2}{\text{S}_3} \right\rfloor \right\rfloor
}{4} \right\rfloor \right)
$$

### VIT & SPR & SPD & EVA

Plain linear curve, capped at 255:

$$
\text{Stat} = \text{CapTo255}\left(
\text{Lvl} \times \text{V}_0
+ \left\lfloor\frac{\text{Lvl}}{\text{V}_1}\right\rfloor
+ \text{V}_2
- \left\lfloor\frac{\text{Lvl}}{\text{V}_3}\right\rfloor
\right)
$$

# Experience

## Character level-up curve

The cumulative EXP a character needs to **reach level L** is driven by two bytes in the kernel
[Characters section]({{site.baseurl}}/technical-reference/main/kernel/characters/): `expLow` at
offset **0x06** scales a linear term, `expHigh` at offset **0x07** a quadratic term. (These were
historically read together as one little-endian "EXP modifier" WORD, but they are independent
parameters.)

$$
\text{TotalExp}(L) = 10 \times (L-1) \times \text{expLow} + \left\lfloor \frac{(L-1)^2 \times \text{expHigh}}{256} \right\rfloor
$$

{: .note }
>`Stat_ComputeLevelFromExp` accumulates this threshold per level and returns the first
>level whose threshold exceeds the character's EXP. Retail value **100** (`expLow=100, expHigh=0`)
>gives a flat **1000 EXP per level** (99 000 to reach level 100). A non-zero high byte makes the
>curve accelerate.

## Monster-given experience

{: .warning }
>Work in progress
>

### Regular experience

$$
\text{Exp} = \left\lfloor X \times \left(5 \times \frac{\text{M} - \text{P}}{\text{P}} + 4\right) \right\rfloor
$$

{: .note }
>Minimum of 1, provided X > 0 and it's not a boss. The result is multiplied by the share of its HP that the monster has lost, which is 1
>for a killed monster.

### Kill bonus

$$
\text{KillBonusExp} = \left\lfloor Y \times \left(5 \times \frac{\text{M} - \text{C}}{\text{C}} + 4\right) \right\rfloor
$$

{: .note }
>Minimum of 1, provided Y > 0 and it's not a boss.

### What each kind of kill gives

| Kill | Regular experience | Kill bonus | AP |
|------|--------------------|------------|----|
| Attack, magic, GF, item, limit break... | yes | yes | yes |
| End of the Doom countdown, Odin, Gilgamesh | yes | no | yes |
| Card, Devour | no | no | yes |

{: .warning }
>Regular experience, kill bonus and their totals are limited to 60000, but the test only looks at the low 16 bits of the number: a
>result above 65535 becomes `result − 65536`.

M = monster level  
P = average party level (active members only, rounded down)  
C = level of character/GF who gets kill shot and thus kill bonus  
X and Y depend on the monster

# Draw formula

MagicDrawResist is defined in the kernel associated to the magic  
MagicQuantity is the number of magic in the draw magic defined in the c0m file (always 0 in vanilla)


$$
\text{NumberMagDraw} = \left\lfloor \frac{ \left\lfloor \frac{\text{CharaLvl} - \text{MonsterLvl} + 10}{2} \right\rfloor - \text{MagicDrawResist} + [1..32] + \text{MagChara} }{5} \right\rfloor - \text{MagicQuantity}
$$

## Draw → Cast damage {#draw-cast}

Casting a spell straight from a monster's draw list (Draw → Cast, command parameter 9) goes
through two steps:

1. **The cast can fail.** `computeCommandAction` (`0x48D706`) first computes the draw quantity
   above (`Battle_ComputeDrawQuantity`, `0x48FD20`). If it is 0, the cast fails. The quantity's
   value does nothing else: 1 and 9 give the same damage. Casting from your stock (the Magic
   command) has no such check.
2. **The damage gets an extra random factor.** `Battle_applyDamage` (Draw case, `0x4909F7`–`0x490A1C`)
   takes the spell's normal damage, the same `Damage_DispatchByAttackType` call with the same
   `K_MAGIC` fields as the Magic command, and multiplies it once more:

$$
\text{Damage} = \left\lfloor \frac{\text{SpellDamage} \times \left([0..255] + 10\right)}{150} \right\rfloor
$$

| Term          | Value                                                                                                                       |
|---------------|-----------------------------------------------------------------------------------------------------------------------------|
| `SpellDamage` | The spell's damage from its attack type's formula ([Magic classic](#classic) for a Magic Attack), with its own `[0..32] + 240` variance |
| `[0..255]`    | One `GetRandomInt` byte (`and eax, 0FFh`)                                                                                    |
| Factor        | **×0.067 to ×1.767**, uniform in steps of 1/150; average **×0.917**                                                          |

The 9999 cap (60000 with the Break Damage Limit flag) comes after this factor. The Magic command
has no such factor, so the same spell cast from stock does ×1 of `SpellDamage`. A Draw → Cast can
therefore deal from about 6 % to 188 % of a stock cast's average damage at the extremes of both
random rolls.

The code, after `Damage_DispatchByAttackType` returns `SpellDamage` in `eax`:

```
0x4909F7  8B F0              mov  esi, eax              ; esi = SpellDamage
0x4909F9  E8 22 E6 FF FF     call GetRandomInt
0x4909FE  25 FF 00 00 00     and  eax, 0FFh
0x490A03  83 C0 0A           add  eax, 10
0x490A06  0F AF C6           imul eax, esi
0x490A09  8B C8              mov  ecx, eax
0x490A0B  B8 B5 81 4E 1B     mov  eax, 1B4E81B5h        ; signed division by 150
0x490A10  F7 E9              imul ecx
0x490A12  C1 FA 04           sar  edx, 4
0x490A15  8B C2              mov  eax, edx
0x490A17  C1 E8 1F           shr  eax, 1Fh
0x490A1A  03 D0              add  edx, eax
0x490A1C  8B F2              mov  esi, edx              ; damage
```

{: .note }
>**Cronos** replaces the 5-byte `call GetRandomInt` at `0x4909F9` with `mov eax, 80h`
>(`B8 80 00 00 00`, in `DamageFormulaUpdate.hext`). The factor is then always
>(128 + 10) / 150 = **×0.92**, close to vanilla's average, with no random spread. Any fixed factor
>(K + 10) / 150 can be set this way, with K from 0 to 255.

# Limit Break {#limit-break}

A character can use a Limit Break when their **crisis level** is 1 to 4. The crisis level is
rolled by `Battle_ComputeCrisisLevelAndLimitFlag`, which stores it in the character's battle
slot (`crisis_level`) and sets or clears the Limit Break flag of their command list. Crisis
level 0 means no Limit Break.

## Crisis level {#crisis-level}

$$
N = 10 \times \left(\text{StatusSum} + 4 \times (5 \times \text{DeadAllies} + 40)\right)
- \left\lfloor \frac{10 \times \text{HPMult} \times \text{CurrentHP}}{\text{MaxHP}} \right\rfloor
$$

$$
\text{CrisisLevel} = \text{clamp}\left( \left\lfloor \frac{N}{[0..255] + 160} \right\rfloor - 4,\ 0,\ 4 \right)
$$

Expanded, `N = 10 × StatusSum + 1600 + 200 × DeadAllies − ⌊10 × HPMult × CurrentHP / MaxHP⌋`.
All divisions truncate. Any result below 1 gives 0, any result above 4 gives 4.

| Term         | Source                                                                                                                                                                                                                                              |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `StatusSum`  | Sum of the [Misc section]({{site.baseurl}}/technical-reference/main/kernel/misc/) limit-effect bytes (offsets 0x10–0x2F) of every status the character currently has: the 8 Status 1 bits use 0x10–0x17, the 24 Status 2 bits use 0x18–0x2F |
| `DeadAllies` | Number of active party slots (0–2) with the Death status                                                                                                                                                                                            |
| `HPMult`     | The character's **Crisis level HP multiplier** (offset 0x02 in the [Characters section]({{site.baseurl}}/technical-reference/main/kernel/characters/))                                                                                              |
| `CurrentHP`  | The character's current HP                                                                                                                                                                                                                          |
| `MaxHP`      | The character's battle maximum HP                                                                                                                                                                                                                   |
| `[0..255]`   | One `GetRandomInt` byte                                                                                                                                                                                                                             |

Before the formula runs, three cases replace it:

| Case                                                 | Crisis level          |
|------------------------------------------------------|-----------------------|
| `LINKED_CRISIS_LEVEL` is not 0                       | That value, unclamped |
| The battle has the Limit Break seal (`MAP_SEAL` bit) | 0                     |
| The character has **Curse**                          | 0                     |

In the vanilla kernel, `HPMult` is **250** for every character except **Seifer (100)**. The
non-zero vanilla limit effects are:

| Status     | Misc offset | Value |
|------------|-------------|-------|
| Poison     | 0x11        | 30    |
| Darkness   | 0x13        | 30    |
| Silence    | 0x14        | 30    |
| Slow       | 0x1A        | 15    |
| Aura       | 0x20        | 200   |
| Doom       | 0x22        | 45    |
| Petrifying | 0x24        | 30    |
| Confusion  | 0x26        | 30    |

Each limit-effect point adds 10 to `N`, so Aura adds 2000 and each dead ally adds 200. The
HP term removes up to `10 × HPMult` (2500 for a vanilla character other than Seifer) at full HP.

## Chance to get a Limit Break {#limit-chance}

The random byte is the only random part, so the chance comes from counting the bytes that
reach each level. Crisis level is at least `k` when `N ≥ (k + 4) × (r + 160)`:

$$
P(\text{CrisisLevel} \ge k) = \frac{\text{clamp}\left( \left\lfloor \frac{N}{k+4} \right\rfloor - 159,\ 0,\ 256 \right)}{256}
\qquad (k = 1..4)
$$

The chance to get a Limit Break is the `k = 1` case:

$$
P(\text{Limit}) = \frac{\text{clamp}\left( \left\lfloor \frac{N}{5} \right\rfloor - 159,\ 0,\ 256 \right)}{256}
$$

The chance of an exact level is `P(≥k) − P(≥k+1)`, with `P(≥5) = 0`.

| Crisis level reached | Possible from `N ≥` | Guaranteed from `N ≥` |
|----------------------|---------------------|-----------------------|
| 1 (Limit Break)      | 800                 | 2075                  |
| 2                    | 960                 | 2490                  |
| 3                    | 1120                | 2905                  |
| 4                    | 1280                | 3320                  |

With no status and no dead ally, `N` never goes above 1600, so the chance is at most
`161/256` (62.9%) even at 1 HP. A Limit Break is possible only when `CurrentHP / MaxHP ≤ 80 / HPMult`:
**32%** of max HP for most characters, **80%** for Seifer.

Examples (vanilla kernel, `MaxHP = 1000`, no dead ally). The level columns give the number of
random bytes out of 256 that produce each crisis level:

| Character    | Status | HP   | `N`  | Limit chance | CL1 | CL2 | CL3 | CL4 |
|--------------|--------|------|------|--------------|-----|-----|-----|-----|
| HPMult 250   | None   | 100% | -900 | 0%           | 0   | 0   | 0   | 0   |
| HPMult 250   | None   | 50%  | 350  | 0%           | 0   | 0   | 0   | 0   |
| HPMult 250   | None   | 25%  | 975  | 14.1%        | 33  | 3   | 0   | 0   |
| HPMult 250   | None   | 10%  | 1350 | 43.4%        | 45  | 33  | 24  | 9   |
| HPMult 250   | None   | 1%   | 1575 | 60.9%        | 53  | 37  | 29  | 37  |
| HPMult 250   | Aura   | 100% | 1100 | 23.8%        | 37  | 24  | 0   | 0   |
| HPMult 250   | Aura   | 75%  | 1725 | 72.7%        | 58  | 41  | 31  | 56  |
| HPMult 250   | Aura   | 50%  | 2350 | 100%         | 24  | 56  | 42  | 134 |
| Seifer (100) | None   | 100% | 600  | 0%           | 0   | 0   | 0   | 0   |
| Seifer (100) | None   | 75%  | 850  | 4.3%         | 11  | 0   | 0   | 0   |
| Seifer (100) | None   | 50%  | 1100 | 23.8%        | 37  | 24  | 0   | 0   |

### When the roll happens

The crisis level is rolled each time a character's command window opens
(`BattleMenu_CommandWindow_Update` state 0, through `BattleCommandMenu_InitCommandSetAndLimitState`).
This happens when the character's turn comes up and every time the player switches back to that
character, so switching characters re-rolls the random byte and reads current HP and statuses
again. The stored level stays until the next roll; the Limit Break action uses that stored
value (Duel and Shot durations, Duel starting sequence, Renzokuken finisher roll).

## Renzokuken finisher {#renzokuken-finisher}

`Battle_RollRenzokukenFinisherFromCrisisLevel` decides whether a Renzokuken ends with a
finisher, from the stored crisis level `CL`:

$$
T = \left\lfloor \frac{15300 \times \text{CL}}{255} \right\rfloor = 60 \times \text{CL}
$$

The finisher is used when `T ≠ 0` and `T ≥ [0..255]`, so:

$$
P(\text{Finisher}) = \frac{60 \times \text{CL} + 1}{256}
$$

| Crisis level | `T` | Finisher chance |
|--------------|-----|-----------------|
| 1            | 60  | 61/256 = 23.8%  |
| 2            | 120 | 121/256 = 47.3% |
| 3            | 180 | 181/256 = 70.7% |
| 4            | 240 | 241/256 = 94.1% |

The finisher itself is then picked by a second random roll, `0..3` with equal chances (Rough Divide, Fated Circle, Blasting Zone,
Lion Heart). If the weapon does not have that one, the game goes down to the next lower one it has. So the finishers of a weapon do not
have equal chances:

| Finishers of the weapon | Chances |
|-------------------------|---------|
| Rough Divide only | 100% |
| Rough Divide, Fated Circle | 25%, 75% |
| Rough Divide, Fated Circle, Blasting Zone | 25%, 25%, 50% |
| All four | 25% each |

A weapon with finishers but without Rough Divide makes the game hang each time the roll falls under its lowest finisher.

# Stat formula per level
## GF HP

`getGFhpForLvl`. The quadratic term is genuinely **added** (unlike character HP, which
subtracts it). `HPMod_1/2/3` = the `gfHPModifier1/2/3` bytes at kernel offsets 0x14/0x15/0x16.

$$
\text{GFHP} = \text{HPMod}_3 + \text{GFLvl} \times \text{HPMod}_1 + \left\lfloor \frac{10 \times \text{GFLvl}^2}{\text{HPMod}_2} \right\rfloor
$$

{: .note }
>No clamp in this function; the caller `computeGFBattleStats` does
>`gf_hp = ⌊GFHP × percentHPBonus% / 100⌋` (default ×1.0, raised by HP-Up abilities), capped at 9999.

## GF exp for next level needed

`GF_GetExpForNextLevel` (÷256 confirmed). `NextLvlMod_1/2` = the
`nextLevelModifier1/2` bytes at kernel offsets 0x18/0x19.

$$
\text{GFNextLevelExp} = \left\lfloor \frac{\text{GFLvl}^2 \times \text{NextLvlMod}_2}{256} \right\rfloor + 10 \times \text{GFLvl} \times \text{NextLvlMod}_1
$$

# Function addresses

Reverse-engineering addresses for the functions referenced above, for readers who want to look them up in the exe.

| Function                                           | Address   |
|----------------------------------------------------|-----------|
| `ComputeMagicAndGFDamage`                          | 0x491ad0  |
| `ComputeWithDamageSTRFormula`                      | 0x492c40  |
| `computeAttackPhysical`                            | 0x492e10  |
| `Damage_ComputeGunblade`                           | 0x48f480  |
| `HpModifierComputationForPhysical`                 | 0x48f600  |
| `Damage_RollCrit`                                  | 0x492b30  |
| `Damage_DispatchByAttackType`                      | 0x4922b0  |
| `Battle_ApplyStatusWithResistRoll`                 | 0x48f9f0  |
| `Damage_ComputeCurativeItemSpecial`                | 0x493450  |
| `Damage_ComputeCurativeMagic`                      | 0x493280  |
| `GetReviveHP`                                      | 0x491940  |
| `computeLvlUpDown`                                 | 0x493650  |
| `Damage_ComputeFixedSpecial`                       | 0x4931c0  |
| `Battle_RollCardCommand`                           | 0x48fba0  |
| Devour dispatcher case (HP reads at `0x4926cf`)    | 0x4926bc  |
| `computeDevour`                                    | 0x48fc60  |
| `isRandomNumeratorDenominator`                     | 0x48f0c0  |
| `GetRandomInt`                                     | 0x48f020  |
| Devour HP/status follow-up in `Battle_applyDamage` | 0x490479  |
| `Battle_CureStatusesAndSetFeedback`                | 0x491820  |
| `sub_4914E0` (status-infliction core)              | 0x4914e0  |
| `Battle_ApplyDevourStatBonuses`                                  | 0x492220  |
| `increaseCharaStatBy1`                             | 0x495f90  |
| `sub_495F50` (permanent HP bonus)                  | 0x495f50  |
| Scan dispatcher case                               | 0x4925a6  |
| Angelo Search dispatcher case                      | 0x49284b  |
| Moogle Dance dispatcher case                       | 0x4928d3  |
| `Stat_ComputeCharaMaxHP`                           | 0x496310  |
| `Stat_ComputeCharaStat`                            | 0x496440  |
| `CapTo255`                                         | 0x495930  |
| `computeMonsterHP`                                 | 0x48c500  |
| `Stat_ComputeMonsterStatCurve`                     | 0x48c3f0  |
| `updateStatChange`                                 | 0x48c1c0  |
| `Battle_ComputeCrisisLevelAndLimitFlag`            | 0x4941f0  |
| `BattleCommandMenu_InitCommandSetAndLimitState`    | 0x4bb910  |
| `BattleMenu_CommandWindow_Update`                  | 0x4bb9e0  |
| `Battle_RollRenzokukenFinisherFromCrisisLevel`     | 0x494190  |
| Renzokuken finisher roll in `computeCommandAction` | 0x48de1f  |
| `Battle_ComputeDrawQuantity`                       | 0x48fd20  |
| Draw → Cast quantity check in `computeCommandAction` | 0x48d706 |
| Draw → Cast damage factor in `Battle_applyDamage`  | 0x4909f7  |
| `LINKED_CRISIS_LEVEL` (global)                     | 0x1cff838 |
| `Stat_ComputeLevelFromExp`                         | 0x4961d0  |
| `getGFhpForLvl`                                    | 0x496120  |
| `computeGFBattleStats`                             | 0x495e6b  |
| `GF_GetExpForNextLevel`                       | 0x496080  |


