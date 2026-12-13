---
layout: default
title: Opcode handler table (PC)
parent: Field Opcodes
grand_parent: Field
permalink: /technical-reference/field/field-opcodes/handler-table/
author: HobbitDur
---

# Field script opcode handler table (FF8_EN.exe)
{: .no_toc }

Every field script opcode in numerical order, with the function that runs it in the PC executable. The table at `FIELD_SCRIPT_OPCODE_TABLE` (0xB8DE94) has **376 entries, opcodes 0x000 to 0x177**, and each one points to its own function. For opcodes grouped by use, see [Field Opcodes](../). For the engine that runs them, see [Field module runtime]({{ site.baseurl }}/technical-reference/field/field-module-runtime/).

1. TOC
{:toc}

## How a handler is called

A handler receives the entity and the inline argument, a signed 24-bit number. It returns a sum of these values:

| Value | Meaning |
|---|---|
| 1 | Stop running this entity until the next frame |
| 2 | Go to the next instruction |
| 4 | The handler has handled the position itself, or must be started again from the beginning |

| Return | Use |
|---|---|
| 0 | Run the same instruction again at once ([NOP](../000-nop/)) |
| 1 | Wait: run the same instruction again on the next frame |
| 2 | Done, continue in the same frame |
| 3 | Done, continue on the next frame |
| 4 | Jump done |
| 5 | Not started: try again on the next frame as if for the first time |

Opcodes that wait use a "first time" bit for each priority (`opcode_ready_mask`). It is set when the script reaches the instruction and cleared after the first call, unless the handler returns 4 or 5. This is how they read their arguments only once.

## Entity fields used by the handlers

| Offset | Content |
|---|---|
| +0 | Stack, 80 values of 32 bits |
| +320 | The eight temporary registers |
| +352 | Flags |
| +356 | Saved position of the script of each priority, -1 if free |
| +372 | Current priority |
| +373 | "First time" bits |
| +374 | Current position, in instructions |
| +376 | First script of the entity in the entry-point table |
| +380 | Saved stack size of each priority |
| +388 | Index of the top of the stack |

Flags at +352:

| Flag | Meaning |
|---|---|
| `0x1` | Scripts paused ([SPLIT](../0e6-split/), [JOIN](../093-join/)) |
| `0x2` | The entity is used in this field ([USE](../0e5-use/), [UNUSE](../01a-unuse/)) |
| `0x4` | The entity is driven by the player's movement: leader and followers |
| `0x8` | Hidden ([HIDE](../061-hide/)) |
| `0x10` | Was walk-through before being hidden |
| `0x20` | Talk started with the card button, see [LBL](../005-lbl/) |
| `0x40` | Does not follow the player ([FOLLOWOFF](../0ab-followoff/)) |
| `0x80` | Footstep sounds on ([FOOTSTEPON](../0e0-footstepon/)) |
| `0x800` | The animation has ended |
| `0x1000` | The animation is stopped |
| `0x2000`, `0x4000`, `0x8000` | At the end of the animation: loop, go back to idle, hold the last frame |
| `0x10000` | A movement was interrupted and will resume |
| `0x20000` | Moving without a script waiting for it (opcodes starting with `R`) |
| `0x40000` | Playing the walk or run animation |
| `0x10000000`, `0x20000000`, `0x40000000`, `0x80000000` | Type of entity: character, line, door, background |

Background entities use some of these bits differently: `0x100` plays the states backwards, `0x200` and `0x400` are used by [RBGSHADELOOP](../0d2-rbgshadeloop/).

## Differences with older lists

* **Opcodes 0x16A to 0x177 were shifted**: older lists place HASITEM at 0x170 and SHOWTUTORIAL at 0x17D or later. On PC they are 0x16A and 0x177, six lower. Nothing exists above 0x177. With a tool that uses the old numbers, subtract 6 from 0x170 and above.
* The executable has its own spelling for some names. The wiki uses the corrected one:

| Opcode | Wiki | Executable |
|---|---|---|
| 0x073 | CSCROLL | SCSROLL |
| 0x097 | RBGANIMELOOP | RGBANIMELOOP |
| 0x0E2 | FOOTSTEPOFFALL | FOOSTEPOFFALL |
| 0x10C | FOOTSTEPCOPY | FOOSTEPCOPY |
| 0x13E | SCROLLRATIO2 | SCROLLRAIO2 |

* 0x05C is MAPJUMP0 with the digit 0, and 0x102 to 0x105 are SALARY..., not SARALY...

## Table

"Stack" is the number of values the opcode takes.

| Opcode | Name | Inline argument | Stack | Handler | Address |
|---|---|---|---|---|---|
| 0x000 | [NOP](../000-nop/) |  | 0 | `Script_NOP` | 0x51C160 |
| 0x001 | [CAL](../001-cal/) | Operation | 2 | `Script_CAL` | 0x51C4B0 |
| 0x002 | [JMP](../002-jmp/) | Distance | 0 | `SCRIPT_JMP` | 0x51C4D0 |
| 0x003 | [JPF](../003-jpf/) | Distance | 1 | `SCRIPT_JPF` | 0x51C4F0 |
| 0x004 | [GJMP](../004-gjmp/) | Script | 0 | `SCRIPT_GJMP` | 0x51C530 |
| 0x005 | [LBL](../005-lbl/) | Script ID | 0 | `SCRIPT_LBL` | 0x51C570 |
| 0x006 | [RET](../006-ret/) | Mode | 0 | `SCRIPT_RET` | 0x51C5C0 |
| 0x007 | [PSHN\_L](../007-pshn-l/) | Value | 0 | `SCRIPT_PSHN_L` | 0x51C990 |
| 0x008 | [PSHI\_L](../008-pshi-l/) | Register | 0 | `SCRIPT_PSHI_L` | 0x51CAB0 |
| 0x009 | [POPI\_L](../009-popi-l/) | Register | 1 | `SCRIPT_POPI_L` | 0x51CC70 |
| 0x00A | [PSHM\_B](../00a-pshm-b/) | Variable | 0 | `SCRIPT_PSHM_B` | 0x51CAF0 |
| 0x00B | [POPM\_B](../00b-popm-b/) | Variable | 1 | `SCRIPT_POPM_B` | 0x51CCA0 |
| 0x00C | [PSHM\_W](../00c-pshm-w/) | Variable | 0 | `SCRIPT_PSHM_W` | 0x51CB30 |
| 0x00D | [POPM\_W](../00d-popm-w/) | Variable | 1 | `SCRIPT_POPM_W` | 0x51CCD0 |
| 0x00E | [PSHM\_L](../00e-pshm-l/) | Variable | 0 | `SCRIPT_PSHM_L` | 0x51CB70 |
| 0x00F | [POPM\_L](../00f-popm-l/) | Variable | 1 | `SCRIPT_POPM_L` | 0x51CD00 |
| 0x010 | [PSHSM\_B](../010-pshsm-b/) | Variable | 0 | `SCRIPT_PSHSM_B` | 0x51CBB0 |
| 0x011 | [PSHSM\_W](../011-pshsm-w/) | Variable | 0 | `SCRIPT_PSHSM_W` | 0x51CBF0 |
| 0x012 | [PSHSM\_L](../012-pshsm-l/) | Variable | 0 | `SCRIPT_PSHSM_L` | 0x51CC30 |
| 0x013 | [PSHAC](../013-pshac/) | Entity | 0 | `SCRIPT_PSHAC` | 0x51CD30 |
| 0x014 | [REQ](../014-req/) | Entity | 2 | `SCRIPT_REQ` | 0x51CD60 |
| 0x015 | [REQSW](../015-reqsw/) | Entity | 2 | `SCRIPT_REQSW` | 0x51CED0 |
| 0x016 | [REQEW](../016-reqew/) | Entity | 2 | `SCRIPT_REQEW` | 0x51D060 |
| 0x017 | [PREQ](../017-preq/) | Party slot | 2 | `SCRIPT_PREQ` | 0x51D1F0 |
| 0x018 | [PREQSW](../018-preqsw/) | Party slot | 2 | `SCRIPT_PREQSW` | 0x51D360 |
| 0x019 | [PREQEW](../019-preqew/) | Party slot | 2 | `SCRIPT_PREQEW` | 0x51D530 |
| 0x01A | [UNUSE](../01a-unuse/) | Unused | 0 | `SCRIPT_UNUSE` | 0x51DD80 |
| 0x01B | [DEBUG](../01b-debug/) |  | 0 | `SCRIPT_DEBUG` | 0x51D700 |
| 0x01C | [HALT](../01c-halt/) | Unused | 0 | `SCRIPT_HALT` | 0x51D710 |
| 0x01D | [SET](../01d-set/) | Triangle | 2 | `SCRIPT_SET` | 0x51D720 |
| 0x01E | [SET3](../01e-set3/) | Triangle | 3 | `SCRIPT_SET3` | 0x51D780 |
| 0x01F | [IDLOCK](../01f-idlock/) | Triangle | 0 | `SCRIPT_IDLOCK` | 0x51D7F0 |
| 0x020 | [IDUNLOCK](../020-idunlock/) | Triangle | 0 | `SCRIPT_IDUNLOCK` | 0x51D830 |
| 0x021 | [EFFECTPLAY2](../021-effectplay2/) | Sound | 3 | `SCRIPT_EFFECTPLAY2` | 0x51FF00 |
| 0x022 | [FOOTSTEP](../022-footstep/) | Second foot | 1 | `SCRIPT_FOOTSTEP` | 0x520460 |
| 0x023 | [JUMP](../023-jump/) | Triangle | 3 | `SCRIPT_JUMP` | 0x5256A0 |
| 0x024 | [JUMP3](../024-jump3/) | Triangle | 4 | `SCRIPT_JUMP3` | 0x525740 |
| 0x025 | [LADDERUP](../025-ladderup/) | Triangle | 4 | `SCRIPT_LADDERUP` | 0x525900 |
| 0x026 | [LADDERDOWN](../026-ladderdown/) | Triangle | 4 | `SCRIPT_LADDERDOWN` | 0x525A30 |
| 0x027 | [LADDERUP2](../027-ladderup2/) | Triangle | 9 | `SCRIPT_LADDERUP2` | 0x525B60 |
| 0x028 | [LADDERDOWN2](../028-ladderdown2/) | Triangle | 9 | `SCRIPT_LADDERDOWN2` | 0x525CA0 |
| 0x029 | [MAPJUMP](../029-mapjump/) | Triangle | 4 | `SCRIPT_MAPJUMP` | 0x521A20 |
| 0x02A | [MAPJUMP3](../02a-mapjump3/) | Triangle | 5 | `SCRIPT_MAPJUMP3` | 0x521AC0 |
| 0x02B | [SETMODEL](../02b-setmodel/) | Model | 0 | `SCRIPT_SETMODEL` | 0x51D8F0 |
| 0x02C | [BASEANIME](../02c-baseanime/) | Idle | 2 | `SCRIPT_BASEANIME` | 0x51D9B0 |
| 0x02D | [ANIME](../02d-anime/) | Animation | 0 | `SCRIPT_ANIME` | 0x526570 |
| 0x02E | [ANIMEKEEP](../02e-animekeep/) | Animation | 0 | `SCRIPT_ANIMEKEEP` | 0x526620 |
| 0x02F | [CANIME](../02f-canime/) | Animation | 2 | `SCRIPT_CANIME` | 0x5266D0 |
| 0x030 | [CANIMEKEEP](../030-canimekeep/) | Animation | 2 | `SCRIPT_CANIMEKEEP` | 0x526810 |
| 0x031 | [RANIME](../031-ranime/) | Animation | 0 | `SCRIPT_RANIME` | 0x526890 |
| 0x032 | [RANIMEKEEP](../032-ranimekeep/) | Animation | 0 | `SCRIPT_RANIMEKEEP` | 0x526910 |
| 0x033 | [RCANIME](../033-rcanime/) | Animation | 2 | `SCRIPT_RCANIME` | 0x526990 |
| 0x034 | [RCANIMEKEEP](../034-rcanimekeep/) | Animation | 2 | `SCRIPT_RCANIMEKEEP` | 0x5269E0 |
| 0x035 | [RANIMELOOP](../035-ranimeloop/) | Animation | 0 | `SCRIPT_RANIMELOOP` | 0x526A30 |
| 0x036 | [RCANIMELOOP](../036-rcanimeloop/) | Animation | 2 | `SCRIPT_RCANIMELOOP` | 0x526AB0 |
| 0x037 | [LADDERANIME](../037-ladderanime/) | Bottom | 2 | `SCRIPT_LADDERANIME` | 0x51DA00 |
| 0x038 | [DISCJUMP](../038-discjump/) | Triangle | 5 | `SCRIPT_DISCJUMP` | 0x521B70 |
| 0x039 | [SETLINE](../039-setline/) |  | 6 | `SCRIPT_SETLINE` | 0x51DC30 |
| 0x03A | [LINEON](../03a-lineon/) |  | 0 | `SCRIPT_LINEON` | 0x51DCE0 |
| 0x03B | [LINEOFF](../03b-lineoff/) |  | 0 | `SCRIPT_LINEOFF` | 0x51DD00 |
| 0x03C | [WAIT](../03c-wait/) |  | 1 | `SCRIPT_WAIT` | 0x51D870 |
| 0x03D | [MSPEED](../03d-mspeed/) |  | 1 | `SCRIPT_MSPEED` | 0x5233E0 |
| 0x03E | [MOVE](../03e-move/) |  | 4 | `SCRIPT_MOVE` | 0x523410 |
| 0x03F | [MOVEA](../03f-movea/) |  | 2 | `SCRIPT_MOVEA` | 0x523640 |
| 0x040 | [PMOVEA](../040-pmovea/) |  | 2 | `SCRIPT_PMOVEA` | 0x523880 |
| 0x041 | [CMOVE](../041-cmove/) |  | 4 | `SCRIPT_CMOVE` | 0x523AD0 |
| 0x042 | [FMOVE](../042-fmove/) |  | 4 | `SCRIPT_FMOVE` | 0x523C20 |
| 0x043 | [PJUMPA](../043-pjumpa/) |  | 2 | `SCRIPT_PJUMPA` | 0x525800 |
| 0x044 | [ANIMESYNC](../044-animesync/) |  | 0 | `SCRIPT_ANIMESYNC` | 0x5264D0 |
| 0x045 | [ANIMESTOP](../045-animestop/) |  | 0 | `SCRIPT_ANIMESTOP` | 0x5264F0 |
| 0x046 | [MESW](../046-mesw/) |  | 2 | `SCRIPT_MESW` | 0x528E40 |
| 0x047 | [MES](../047-mes/) |  | 2 | `SCRIPT_MES` | 0x528F20 |
| 0x048 | [MESSYNC](../048-messync/) |  | 1 | `SCRIPT_MESSYNC` | 0x529900 |
| 0x049 | [MESVAR](../049-mesvar/) |  | 2 | `SCRIPT_MESVAR` | 0x528D40 |
| 0x04A | [ASK](../04a-ask/) |  | 6 | `SCRIPT_ASK` | 0x529520 |
| 0x04B | [WINSIZE](../04b-winsize/) |  | 5 | `SCRIPT_WINSIZE` | 0x529A20 |
| 0x04C | [WINCLOSE](../04c-winclose/) |  | 1 | `SCRIPT_WINCLOSE` | 0x529B60 |
| 0x04D | [UCON](../04d-ucon/) |  | 0 | `SCRIPT_UCON` | 0x51DDA0 |
| 0x04E | [UCOFF](../04e-ucoff/) |  | 0 | `SCRIPT_UCOFF` | 0x51DE90 |
| 0x04F | [MOVIE](../04f-movie/) |  | 0 | `SCRIPT_MOVIE` | 0x51F390 |
| 0x050 | [MOVIESYNC](../050-moviesync/) |  | 0 | `SCRIPT_MOVIESYNC` | 0x51F4F0 |
| 0x051 | [SETPC](../051-setpc/) |  | 1 | `SCRIPT_SETPC` | 0x51E0E0 |
| 0x052 | [DIR](../052-dir/) |  | 1 | `SCRIPT_DIR` | 0x526E60 |
| 0x053 | [DIRP](../053-dirp/) |  | 3 | `SCRIPT_DIRP` | 0x526E90 |
| 0x054 | [DIRA](../054-dira/) |  | 1 | `SCRIPT_DIRA` | 0x526F30 |
| 0x055 | [PDIRA](../055-pdira/) |  | 1 | `SCRIPT_PDIRA` | 0x526F70 |
| 0x056 | [SPUREADY](../056-spuready/) |  | 1 | `SCRIPT_SPUREADY` | 0x51F520 |
| 0x057 | [TALKON](../057-talkon/) |  | 0 | `SCRIPT_TALKON` | 0x51EBB0 |
| 0x058 | [TALKOFF](../058-talkoff/) |  | 0 | `SCRIPT_TALKOFF` | 0x51EBD0 |
| 0x059 | [PUSHON](../059-pushon/) |  | 0 | `SCRIPT_PUSHON` | 0x51EBF0 |
| 0x05A | [PUSHOFF](../05a-pushoff/) |  | 0 | `SCRIPT_PUSHOFF` | 0x51EC10 |
| 0x05B | [ISTOUCH](../05b-istouch/) |  | 1 | `SCRIPT_ISTOUCH` | 0x51ED80 |
| 0x05C | [MAPJUMP0](../05c-mapjump0/) |  | 2 | `SCRIPT_MAPJUMP0` | 0x521C30 |
| 0x05D | [MAPJUMPON](../05d-mapjumpon/) |  | 0 | `SCRIPT_MAPJUMPON` | 0x521CB0 |
| 0x05E | [MAPJUMPOFF](../05e-mapjumpoff/) |  | 0 | `SCRIPT_MAPJUMPOFF` | 0x521CC0 |
| 0x05F | [SETMESSPEED](../05f-setmesspeed/) |  | 2 | `SCRIPT_SETMESSPEED` | 0x528E10 |
| 0x060 | [SHOW](../060-show/) |  | 0 | `SCRIPT_SHOW` | 0x51EAD0 |
| 0x061 | [HIDE](../061-hide/) |  | 0 | `SCRIPT_HIDE` | 0x51EB40 |
| 0x062 | [TALKRADIUS](../062-talkradius/) |  | 1 | `SCRIPT_TALKRADIUS` | 0x51EDD0 |
| 0x063 | [PUSHRADIUS](../063-pushradius/) |  | 1 | `SCRIPT_PUSHRADIUS` | 0x51EE00 |
| 0x064 | [AMESW](../064-amesw/) |  | 4 | `SCRIPT_AMESW` | 0x529020 |
| 0x065 | [AMES](../065-ames/) |  | 4 | `SCRIPT_AMES` | 0x5291E0 |
| 0x066 | [GETINFO](../066-getinfo/) |  | 0 | `SCRIPT_GETINFO` | 0x51EE30 |
| 0x067 | [THROUGHON](../067-throughon/) |  | 0 | `SCRIPT_THROUGHON` | 0x51ED40 |
| 0x068 | [THROUGHOFF](../068-throughoff/) |  | 0 | `SCRIPT_THROUGHOFF` | 0x51ED60 |
| 0x069 | [BATTLE](../069-battle/) |  | 2 | `SCRIPT_BATTLE` | 0x523270 |
| 0x06A | [BATTLERESULT](../06a-battleresult/) |  | 0 | `SCRIPT_BATTLERESULT` | 0x5232E0 |
| 0x06B | [BATTLEON](../06b-battleon/) |  | 0 | `SCRIPT_BATTLEON` | 0x523300 |
| 0x06C | [BATTLEOFF](../06c-battleoff/) |  | 0 | `SCRIPT_BATTLEOFF` | 0x523330 |
| 0x06D | [KEYSCAN](../06d-keyscan/) |  | 1 | `SCRIPT_KEYSCAN` | 0x51DA50 |
| 0x06E | [KEYON](../06e-keyon/) |  | 1 | `SCRIPT_KEYON` | 0x51DAA0 |
| 0x06F | [AASK](../06f-aask/) |  | 8 | `SCRIPT_AASK` | 0x5296C0 |
| 0x070 | [PGETINFO](../070-pgetinfo/) |  | 1 | `SCRIPT_PGETINFO` | 0x51EEB0 |
| 0x071 | [DSCROLL](../071-dscroll/) |  | 2 | `SCRIPT_DSCROLL` | 0x520C40 |
| 0x072 | [LSCROLL](../072-lscroll/) |  | 3 | `SCRIPT_LSCROLL` | 0x520C90 |
| 0x073 | [CSCROLL](../073-cscroll/) |  | 3 | `SCRIPT_SCSROLL` | 0x520CF0 |
| 0x074 | [DSCROLLA](../074-dscrolla/) |  | 1 | `SCRIPT_DSCROLLA` | 0x520D50 |
| 0x075 | [LSCROLLA](../075-lscrolla/) |  | 2 | `SCRIPT_LSCROLLA` | 0x520D90 |
| 0x076 | [CSCROLLA](../076-cscrolla/) |  | 2 | `SCRIPT_CSCROLLA` | 0x520DF0 |
| 0x077 | [SCROLLSYNC](../077-scrollsync/) |  | 0 | `SCRIPT_SCROLLSYNC` | 0x520F50 |
| 0x078 | [RMOVE](../078-rmove/) |  | 4 | `SCRIPT_RMOVE` | 0x524030 |
| 0x079 | [RMOVEA](../079-rmovea/) |  | 2 | `SCRIPT_RMOVEA` | 0x5241A0 |
| 0x07A | [RPMOVEA](../07a-rpmovea/) |  | 2 | `SCRIPT_RPMOVEA` | 0x524310 |
| 0x07B | [RCMOVE](../07b-rcmove/) |  | 4 | `SCRIPT_RCMOVE` | 0x524490 |
| 0x07C | [RFMOVE](../07c-rfmove/) |  | 4 | `SCRIPT_RFMOVE` | 0x524550 |
| 0x07D | [MOVESYNC](../07d-movesync/) |  | 0 | `SCRIPT_MOVESYNC` | 0x524600 |
| 0x07E | [CLEAR](../07e-clear/) |  | 0 | `SCRIPT_CLEAR` | 0x51D8B0 |
| 0x07F | [DSCROLLP](../07f-dscrollp/) |  | 1 | `SCRIPT_DSCROLLP` | 0x520E50 |
| 0x080 | [LSCROLLP](../080-lscrollp/) |  | 2 | `SCRIPT_LSCROLLP` | 0x520E90 |
| 0x081 | [CSCROLLP](../081-cscrollp/) |  | 2 | `SCRIPT_CSCROLLP` | 0x520EF0 |
| 0x082 | [LTURNR](../082-lturnr/) |  | 2 | `SCRIPT_LTURNR` | 0x527250 |
| 0x083 | [LTURNL](../083-lturnl/) |  | 2 | `SCRIPT_LTURNL` | 0x527320 |
| 0x084 | [CTURNR](../084-cturnr/) |  | 2 | `SCRIPT_CTURNR` | 0x5273F0 |
| 0x085 | [CTURNL](../085-cturnl/) |  | 2 | `SCRIPT_CTURNL` | 0x5274C0 |
| 0x086 | [ADDPARTY](../086-addparty/) |  | 1 | `SCRIPT_ADDPARTY` | 0x51E160 |
| 0x087 | [SUBPARTY](../087-subparty/) |  | 1 | `SCRIPT_SUBPARTY` | 0x51E270 |
| 0x088 | [CHANGEPARTY](../088-changeparty/) |  | 2 | `SCRIPT_CHANGEPARTY` | 0x51E350 |
| 0x089 | [REFRESHPARTY](../089-refreshparty/) |  | 0 | `SCRIPT_REFRESHPARTY` | 0x51E5D0 |
| 0x08A | [SETPARTY](../08a-setparty/) |  | 3 | `SCRIPT_SETPARTY` | 0x51E400 |
| 0x08B | [ISPARTY](../08b-isparty/) |  | 1 | `SCRIPT_ISPARTY` | 0x51E5E0 |
| 0x08C | [ADDMEMBER](../08c-addmember/) |  | 1 | `SCRIPT_ADDMEMBER` | 0x51E670 |
| 0x08D | [SUBMEMBER](../08d-submember/) |  | 1 | `SCRIPT_SUBMEMBER` | 0x51E710 |
| 0x08E | [ISMEMBER](../08e-ismember/) |  | 1 | `SCRIPT_ISMEMBER` | 0x51E7D0 |
| 0x08F | [LTURN](../08f-lturn/) |  | 2 | `SCRIPT_LTURN` | 0x527590 |
| 0x090 | [CTURN](../090-cturn/) |  | 2 | `SCRIPT_CTURN` | 0x527690 |
| 0x091 | [PLTURN](../091-plturn/) |  | 2 | `SCRIPT_PLTURN` | 0x527790 |
| 0x092 | [PCTURN](../092-pcturn/) |  | 2 | `SCRIPT_PCTURN` | 0x5278A0 |
| 0x093 | [JOIN](../093-join/) |  | 0 | `SCRIPT_JOIN` | 0x524BA0 |
| 0x094 | [MESFORCUS](../094-mesforcus/) |  | 1 | `SCRIPT_MESFORCUS` | 0x5299F0 |
| 0x095 | [BGANIME](../095-bganime/) |  | 2 | `SCRIPT_BGANIME` | 0x520570 |
| 0x096 | [RBGANIME](../096-rbganime/) |  | 2 | `SCRIPT_RBGANIME` | 0x520640 |
| 0x097 | [RBGANIMELOOP](../097-rbganimeloop/) |  | 2 | `SCRIPT_RGBANIMELOOP` | 0x5206E0 |
| 0x098 | [BGANIMESYNC](../098-bganimesync/) |  | 0 | `SCRIPT_BGANIMESYNC` | 0x520780 |
| 0x099 | [BGDRAW](../099-bgdraw/) |  | 1 | `SCRIPT_BGDRAW` | 0x5207A0 |
| 0x09A | [BGOFF](../09a-bgoff/) |  | 0 | `SCRIPT_BGOFF` | 0x520800 |
| 0x09B | [BGANIMESPEED](../09b-bganimespeed/) |  | 1 | `SCRIPT_BGANIMESPEED` | 0x520850 |
| 0x09C | [SETTIMER](../09c-settimer/) |  | 1 | `SCRIPT_SETTIMER` | 0x5216E0 |
| 0x09D | [DISPTIMER](../09d-disptimer/) |  | 2 | `SCRIPT_DISPTIMER` | 0x521730 |
| 0x09E | [SHADETIMER](../09e-shadetimer/) |  | 1 | `SCRIPT_SHADETIMER` | 0x5217F0 |
| 0x09F | [SETGETA](../09f-setgeta/) |  | 1 | `SCRIPT_SETGETA` | 0x526C30 |
| 0x0A0 | [SETROOTTRANS](../0a0-setroottrans/) |  | 1 | `SCRIPT_SETROOTTRANS` | 0x526C80 |
| 0x0A1 | [SETVIBRATE](../0a1-setvibrate/) |  | 2 | `SCRIPT_SETVIBRATE` | 0x51F620 |
| 0x0A2 | [STOPVIBRATE](../0a2-stopvibrate/) |  | 0 | `SCRIPT_STOPVIBRATE` | 0x51F670 |
| 0x0A3 | [MOVIEREADY](../0a3-movieready/) |  | 2 | `SCRIPT_MOVIEREADY` | 0x51F2C0 |
| 0x0A4 | [GETTIMER](../0a4-gettimer/) |  | 0 | `SCRIPT_GETTIMER` | 0x521710 |
| 0x0A5 | [FADEIN](../0a5-fadein/) |  | 0 | `SCRIPT_FADEIN` | 0x5283B0 |
| 0x0A6 | [FADEOUT](../0a6-fadeout/) |  | 0 | `SCRIPT_FADEOUT` | 0x528490 |
| 0x0A7 | [FADESYNC](../0a7-fadesync/) |  | 0 | `SCRIPT_FADESYNC` | 0x528CA0 |
| 0x0A8 | [SHAKE](../0a8-shake/) |  | 4 | `SCRIPT_SHAKE` | 0x520BA0 |
| 0x0A9 | [SHAKEOFF](../0a9-shakeoff/) |  | 0 | `SCRIPT_SHAKEOFF` | 0x520C20 |
| 0x0AA | [FADEBLACK](../0aa-fadeblack/) |  | 0 | `SCRIPT_FADEBLACK` | 0x528D10 |
| 0x0AB | [FOLLOWOFF](../0ab-followoff/) |  | 0 | `SCRIPT_FOLLOWOFF` | 0x51EC30 |
| 0x0AC | [FOLLOWON](../0ac-followon/) |  | 0 | `SCRIPT_FOLLOWON` | 0x51ECF0 |
| 0x0AD | [GAMEOVER](../0ad-gameover/) |  | 0 | `SCRIPT_GAMEOVER` | 0x523370 |
| 0x0AE | [ENDING](../0ae-ending/) |  | 0 | `SCRIPT_ENDING` | 0x523380 |
| 0x0AF | [SHADELEVEL](../0af-shadelevel/) |  | 1 | `SCRIPT_SHADELEVEL` | 0x526E30 |
| 0x0B0 | [SHADEFORM](../0b0-shadeform/) |  | 8 | `SCRIPT_SHADEFORM` | 0x526D30 |
| 0x0B1 | [FMOVEA](../0b1-fmovea/) |  | 2 | `SCRIPT_FMOVEA` | 0x523D70 |
| 0x0B2 | [FMOVEP](../0b2-fmovep/) |  | 2 | `SCRIPT_FMOVEP` | 0x523ED0 |
| 0x0B3 | [SHADESET](../0b3-shadeset/) |  | 1 | `SCRIPT_SHADESET` | 0x526CD0 |
| 0x0B4 | [MUSICCHANGE](../0b4-musicchange/) |  | 0 | `SCRIPT_MUSICCHANGE` | 0x51F7F0 |
| 0x0B5 | [MUSICLOAD](../0b5-musicload/) |  | 1 | `SCRIPT_MUSICLOAD` | 0x51F730 |
| 0x0B6 | [FADENONE](../0b6-fadenone/) |  | 0 | `SCRIPT_FADENONE` | 0x528CE0 |
| 0x0B7 | [POLYCOLOR](../0b7-polycolor/) |  | 3 | `SCRIPT_POLYCOLOR` | 0x526B00 |
| 0x0B8 | [POLYCOLORALL](../0b8-polycolorall/) |  | 3 | `SCRIPT_POLYCOLORALL` | 0x526B80 |
| 0x0B9 | [KILLTIMER](../0b9-killtimer/) |  | 0 | `SCRIPT_KILLTIMER` | 0x5217B0 |
| 0x0BA | [CROSSMUSIC](../0ba-crossmusic/) |  | 2 | `SCRIPT_CROSSMUSIC` | 0x51FA50 |
| 0x0BB | [DUALMUSIC](../0bb-dualmusic/) |  | 1 | `SCRIPT_DUALMUSIC` | 0x51FB00 |
| 0x0BC | [EFFECTPLAY](../0bc-effectplay/) |  | 4 | `SCRIPT_EFFECTPLAY` | 0x51FEA0 |
| 0x0BD | [EFFECTLOAD](../0bd-effectload/) |  | 1 | `SCRIPT_EFFECTLOAD` | 0x51FDE0 |
| 0x0BE | [LOADSYNC](../0be-loadsync/) |  | 0 | `SCRIPT_LOADSYNC` | 0x51F680 |
| 0x0BF | [MUSICSTOP](../0bf-musicstop/) |  | 1 | `SCRIPT_MUSICSTOP` | 0x51FBD0 |
| 0x0C0 | [MUSICVOL](../0c0-musicvol/) |  | 2 | `SCRIPT_MUSICVOL` | 0x51FC70 |
| 0x0C1 | [MUSICVOLTRANS](../0c1-musicvoltrans/) |  | 3 | `SCRIPT_MUSICVOLTRANS` | 0x51FCD0 |
| 0x0C2 | [MUSICVOLFADE](../0c2-musicvolfade/) |  | 4 | `SCRIPT_MUSICVOLFADE` | 0x51FD40 |
| 0x0C3 | [ALLSEVOL](../0c3-allsevol/) |  | 1 | `SCRIPT_ALLSEVOL` | 0x51FFA0 |
| 0x0C4 | [ALLSEVOLTRANS](../0c4-allsevoltrans/) |  | 2 | `SCRIPT_ALLSEVOLTRANS` | 0x51FFD0 |
| 0x0C5 | [ALLSEPOS](../0c5-allsepos/) |  | 1 | `SCRIPT_ALLSEPOS` | 0x520010 |
| 0x0C6 | [ALLSEPOSTRANS](../0c6-allsepostrans/) |  | 2 | `SCRIPT_ALLSEPOSTRANS` | 0x520040 |
| 0x0C7 | [SEVOL](../0c7-sevol/) |  | 2 | `SCRIPT_SEVOL` | 0x520080 |
| 0x0C8 | [SEVOLTRANS](../0c8-sevoltrans/) |  | 3 | `SCRIPT_SEVOLTRANS` | 0x5200C0 |
| 0x0C9 | [SEPOS](../0c9-sepos/) |  | 2 | `SCRIPT_SEPOS` | 0x520110 |
| 0x0CA | [SEPOSTRANS](../0ca-sepostrans/) |  | 3 | `SCRIPT_SEPOSTRANS` | 0x520150 |
| 0x0CB | [SETBATTLEMUSIC](../0cb-setbattlemusic/) |  | 1 | `SCRIPT_SETBATTLEMUSIC` | 0x51F700 |
| 0x0CC | [BATTLEMODE](../0cc-battlemode/) |  | 1 | `SCRIPT_BATTLEMODE` | 0x523230 |
| 0x0CD | [SESTOP](../0cd-sestop/) |  | 1 | `SCRIPT_SESTOP` | 0x5201A0 |
| 0x0CE | [BGANIMEFLAG](../0ce-bganimeflag/) |  | 1 | `SCRIPT_BGANIMEFLAG` | 0x520880 |
| 0x0CF | [INITSOUND](../0cf-initsound/) |  | 0 | `SCRIPT_INITSOUND` | 0x51F690 |
| 0x0D0 | [BGSHADE](../0d0-bgshade/) |  | 7 | `SCRIPT_BGSHADE` | 0x5208B0 |
| 0x0D1 | [BGSHADESTOP](../0d1-bgshadestop/) |  | 0 | `SCRIPT_BGSHADESTOP` | 0x520AD0 |
| 0x0D2 | [RBGSHADELOOP](../0d2-rbgshadeloop/) |  | 10 | `SCRIPT_RBGSHADELOOP` | 0x5209A0 |
| 0x0D3 | [DSCROLL2](../0d3-dscroll2/) |  | 3 | `SCRIPT_DSCROLL2` | 0x520FA0 |
| 0x0D4 | [LSCROLL2](../0d4-lscroll2/) |  | 4 | `SCRIPT_LSCROLL2` | 0x521010 |
| 0x0D5 | [CSCROLL2](../0d5-cscroll2/) |  | 4 | `SCRIPT_CSCROLL2` | 0x521090 |
| 0x0D6 | [DSCROLLA2](../0d6-dscrolla2/) |  | 2 | `SCRIPT_DSCROLLA2` | 0x521110 |
| 0x0D7 | [LSCROLLA2](../0d7-lscrolla2/) |  | 3 | `SCRIPT_LSCROLLA2` | 0x521170 |
| 0x0D8 | [CSCROLLA2](../0d8-cscrolla2/) |  | 3 | `SCRIPT_CSCROLLA2` | 0x5211F0 |
| 0x0D9 | [DSCROLLP2](../0d9-dscrollp2/) |  | 2 | `SCRIPT_DSCROLLP2` | 0x521270 |
| 0x0DA | [LSCROLLP2](../0da-lscrollp2/) |  | 3 | `SCRIPT_LSCROLLP2` | 0x5212D0 |
| 0x0DB | [CSCROLLP2](../0db-cscrollp2/) |  | 3 | `SCRIPT_CSCROLLP2` | 0x521350 |
| 0x0DC | [SCROLLSYNC2](../0dc-scrollsync2/) |  | 1 | `SCRIPT_SCROLLSYNC2` | 0x520F60 |
| 0x0DD | [SCROLLMODE2](../0dd-scrollmode2/) |  | 5 | `SCRIPT_SCROLLMODE2` | 0x5213D0 |
| 0x0DE | [MENUENABLE](../0de-menuenable/) |  | 0 | `SCRIPT_MENUENABLE` | 0x521D00 |
| 0x0DF | [MENUDISABLE](../0df-menudisable/) |  | 0 | `SCRIPT_MENUDISABLE` | 0x521CF0 |
| 0x0E0 | [FOOTSTEPON](../0e0-footstepon/) |  | 0 | `SCRIPT_FOOTSTEPON` | 0x5204E0 |
| 0x0E1 | [FOOTSTEPOFF](../0e1-footstepoff/) |  | 0 | `SCRIPT_FOOTSTEPOFF` | 0x520500 |
| 0x0E2 | [FOOTSTEPOFFALL](../0e2-footstepoffall/) |  | 0 | `SCRIPT_FOOSTEPOFFALL` | 0x520520 |
| 0x0E3 | [FOOTSTEPCUT](../0e3-footstepcut/) |  | 0 | `SCRIPT_FOOTSTEPCUT` | 0x520550 |
| 0x0E4 | [PREMAPJUMP](../0e4-premapjump/) |  | 4 | `SCRIPT_PREMAPJUMP` | 0x521960 |
| 0x0E5 | [USE](../0e5-use/) |  | 0 | `SCRIPT_USE` | 0x51DD60 |
| 0x0E6 | [SPLIT](../0e6-split/) |  | 9 | `SCRIPT_SPLIT` | 0x525090 |
| 0x0E7 | [ANIMESPEED](../0e7-animespeed/) |  | 1 | `SCRIPT_ANIMESPEED` | 0x5264A0 |
| 0x0E8 | [RND](../0e8-rnd/) |  | 0 | `SCRIPT_RND` | 0x51D8D0 |
| 0x0E9 | [DCOLADD](../0e9-dcoladd/) |  | 3 | `SCRIPT_DCOLADD` | 0x528570 |
| 0x0EA | [DCOLSUB](../0ea-dcolsub/) |  | 3 | `SCRIPT_DCOLSUB` | 0x528670 |
| 0x0EB | [TCOLADD](../0eb-tcoladd/) |  | 4 | `SCRIPT_TCOLADD` | 0x528770 |
| 0x0EC | [TCOLSUB](../0ec-tcolsub/) |  | 4 | `SCRIPT_TCOLSUB` | 0x5288A0 |
| 0x0ED | [FCOLADD](../0ed-fcoladd/) |  | 7 | `SCRIPT_FCOLADD` | 0x5289D0 |
| 0x0EE | [FCOLSUB](../0ee-fcolsub/) |  | 7 | `SCRIPT_FCOLSUB` | 0x528B20 |
| 0x0EF | [COLSYNC](../0ef-colsync/) |  | 0 | `SCRIPT_COLSYNC` | 0x528C70 |
| 0x0F0 | [DOFFSET](../0f0-doffset/) |  | 3 | `SCRIPT_DOFFSET` | 0x525DE0 |
| 0x0F1 | [LOFFSETS](../0f1-loffsets/) |  | 7 | `SCRIPT_LOFFSETS` | 0x525E70 |
| 0x0F2 | [COFFSETS](../0f2-coffsets/) |  | 7 | `SCRIPT_COFFSETS` | 0x525F30 |
| 0x0F3 | [LOFFSET](../0f3-loffset/) |  | 4 | `SCRIPT_LOFFSET` | 0x525FF0 |
| 0x0F4 | [COFFSET](../0f4-coffset/) |  | 4 | `SCRIPT_COFFSET` | 0x5260A0 |
| 0x0F5 | [OFFSETSYNC](../0f5-offsetsync/) |  | 0 | `SCRIPT_OFFSETSYNC` | 0x526150 |
| 0x0F6 | [RUNENABLE](../0f6-runenable/) |  | 0 | `SCRIPT_RUNENABLE` | 0x526180 |
| 0x0F7 | [RUNDISABLE](../0f7-rundisable/) |  | 0 | `SCRIPT_RUNDISABLE` | 0x526170 |
| 0x0F8 | [MAPFADEOFF](../0f8-mapfadeoff/) |  | 0 | `SCRIPT_MAPFADEOFF` | 0x521CD0 |
| 0x0F9 | [MAPFADEON](../0f9-mapfadeon/) |  | 0 | `SCRIPT_MAPFADEON` | 0x521CE0 |
| 0x0FA | [INITTRACE](../0fa-inittrace/) |  | 0 | `Script_INITTRACE` | 0x526190 |
| 0x0FB | [SETDRESS](../0fb-setdress/) |  | 2 | `SCRIPT_SETDRESS` | 0x51D910 |
| 0x0FC | [GETDRESS](../0fc-getdress/) |  | 1 | `SCRIPT_GETDRESS` | 0x51D960 |
| 0x0FD | [FACEDIR](../0fd-facedir/) |  | 4 | `SCRIPT_FACEDIR` | 0x527B90 |
| 0x0FE | [FACEDIRA](../0fe-facedira/) |  | 2 | `SCRIPT_FACEDIRA` | 0x527C30 |
| 0x0FF | [FACEDIRP](../0ff-facedirp/) |  | 2 | `SCRIPT_FACEDIRP` | 0x527D30 |
| 0x100 | [FACEDIRLIMIT](../100-facedirlimit/) |  | 3 | `SCRIPT_FACEDIRLIMIT` | 0x528300 |
| 0x101 | [FACEDIROFF](../101-facediroff/) |  | 1 | `SCRIPT_FACEDIROFF` | 0x527E40 |
| 0x102 | [SALARYOFF](../102-salaryoff/) |  | 0 | `SCRIPT_SALARYOFF` | 0x51DB90 |
| 0x103 | [SALARYON](../103-salaryon/) |  | 0 | `SCRIPT_SALARYON` | 0x51DBC0 |
| 0x104 | [SALARYDISPOFF](../104-salarydispoff/) |  | 0 | `SCRIPT_SALARYDISPOFF` | 0x51DBF0 |
| 0x105 | [SALARYDISPON](../105-salarydispon/) |  | 0 | `SCRIPT_SALARYDISPON` | 0x51DC10 |
| 0x106 | [MESMODE](../106-mesmode/) |  | 3 | `SCRIPT_MESMODE` | 0x528D80 |
| 0x107 | [FACEDIRINIT](../107-facedirinit/) |  | 0 | `SCRIPT_FACEDIRINIT` | 0x528350 |
| 0x108 | [FACEDIRI](../108-facediri/) |  | 4 | `SCRIPT_FACEDIRI` | 0x527AF0 |
| 0x109 | [JUNCTION](../109-junction/) |  | 1 | `SCRIPT_JUNCTION` | 0x51EFB0 |
| 0x10A | [SETCAMERA](../10a-setcamera/) |  | 1 | `SCRIPT_SETCAMERA` | 0x5218E0 |
| 0x10B | [BATTLECUT](../10b-battlecut/) |  | 0 | `SCRIPT_BATTLECUT` | 0x523350 |
| 0x10C | [FOOTSTEPCOPY](../10c-footstepcopy/) |  | 0 | `SCRIPT_FOOSTEPCOPY` | 0x520490 |
| 0x10D | [WORLDMAPJUMP](../10d-worldmapjump/) |  | 3 | `SCRIPT_WORLDMAPJUMP` | 0x521820 |
| 0x10E | [RFACEDIRI](../10e-rfacediri/) |  | 4 | `SCRIPT_RFACEDIRI` | 0x527F10 |
| 0x10F | [RFACEDIR](../10f-rfacedir/) |  | 4 | `SCRIPT_RFACEDIR` | 0x527FA0 |
| 0x110 | [RFACEDIRA](../110-rfacedira/) |  | 2 | `SCRIPT_RFACEDIRA` | 0x528030 |
| 0x111 | [RFACEDIRP](../111-rfacedirp/) |  | 2 | `SCRIPT_RFACEDIRP` | 0x528130 |
| 0x112 | [RFACEDIROFF](../112-rfacediroff/) |  | 1 | `SCRIPT_RFACEDIROFF` | 0x528240 |
| 0x113 | [RFACEDIRSYNC](../113-rfacedirsync/) |  | 0 | `SCRIPT_RFACEDIRSYNC` | 0x527AD0 |
| 0x114 | [COPYINFO](../114-copyinfo/) |  | 1 | `SCRIPT_COPYINFO` | 0x51F0C0 |
| 0x115 | [PCOPYINFO](../115-pcopyinfo/) |  | 1 | `SCRIPT_PCOPYINFO` | 0x51F140 |
| 0x116 | [RAMESW](../116-ramesw/) |  | 4 | `SCRIPT_RAMESW` | 0x529380 |
| 0x117 | [BGSHADEOFF](../117-bgshadeoff/) |  | 0 | `SCRIPT_BGSHADEOFF` | 0x520B00 |
| 0x118 | [AXIS](../118-axis/) |  | 2 | `SCRIPT_AXIS` | 0x5261C0 |
| 0x119 | [AXISSYNC](../119-axissync/) |  | 0 | `SCRIPT_AXISSYNC` | 0x5261A0 |
| 0x11A | [MENUNORMAL](../11a-menunormal/) |  | 0 | `SCRIPT_MENUNORMAL` | 0x521D10 |
| 0x11B | [MENUPHS](../11b-menuphs/) |  | 0 | `SCRIPT_MENUPHS` | 0x521D40 |
| 0x11C | [BGCLEAR](../11c-bgclear/) |  | 1 | `SCRIPT_BGCLEAR` | 0x5216B0 |
| 0x11D | [GETPARTY](../11d-getparty/) |  | 1 | `SCRIPT_GETPARTY` | 0x51E640 |
| 0x11E | [MENUSHOP](../11e-menushop/) |  | 1 | `SCRIPT_MENUSHOP` | 0x521D60 |
| 0x11F | [DISC](../11f-disc/) |  | 1 | `SCRIPT_DISC` | 0x523390 |
| 0x120 | [DSCROLL3](../120-dscroll3/) |  | 3 | `SCRIPT_DSCROLL3` | 0x5214C0 |
| 0x121 | [LSCROLL3](../121-lscroll3/) |  | 6 | `SCRIPT_LSCROLL3` | 0x521530 |
| 0x122 | [CSCROLL3](../122-cscroll3/) |  | 6 | `SCRIPT_CSCROLL3` | 0x5215F0 |
| 0x123 | [MACCEL](../123-maccel/) |  | 5 | `SCRIPT_MACCEL` | 0x524840 |
| 0x124 | [MLIMIT](../124-mlimit/) |  | 1 | `SCRIPT_MLIMIT` | 0x524810 |
| 0x125 | [ADDITEM](../125-additem/) |  | 2 | `SCRIPT_ADDITEM` | 0x522380 |
| 0x126 | [SETWITCH](../126-setwitch/) |  | 1 | `SCRIPT_SETWITCH` | 0x523180 |
| 0x127 | [SETODIN](../127-setodin/) |  | 0 | `SCRIPT_SETODIN` | 0x5231C0 |
| 0x128 | [RESETGF](../128-resetgf/) |  | 1 | `SCRIPT_RESETGF` | 0x51EA10 |
| 0x129 | [MENUNAME](../129-menuname/) |  | 1 | `SCRIPT_MENUNAME` | 0x521DA0 |
| 0x12A | [REST](../12a-rest/) |  | 0 | `SCRIPT_REST` | 0x5220A0 |
| 0x12B | [MOVECANCEL](../12b-movecancel/) |  | 1 | `SCRIPT_MOVECANCEL` | 0x524620 |
| 0x12C | [PMOVECANCEL](../12c-pmovecancel/) |  | 1 | `SCRIPT_PMOVECANCEL` | 0x5246F0 |
| 0x12D | [ACTORMODE](../12d-actormode/) |  | 1 | `SCRIPT_ACTORMODE` | 0x51F1F0 |
| 0x12E | [MENUSAVE](../12e-menusave/) |  | 0 | `SCRIPT_MENUSAVE` | 0x522190 |
| 0x12F | [SAVEENABLE](../12f-saveenable/) |  | 1 | `SCRIPT_SAVEENABLE` | 0x5221B0 |
| 0x130 | [PHSENABLE](../130-phsenable/) |  | 1 | `SCRIPT_PHSENABLE` | 0x522280 |
| 0x131 | [HOLD](../131-hold/) |  | 3 | `SCRIPT_HOLD` | 0x51EA50 |
| 0x132 | [MOVIECUT](../132-moviecut/) |  | 0 | `SCRIPT_MOVIECUT` | 0x51F600 |
| 0x133 | [SETPLACE](../133-setplace/) |  | 1 | `SCRIPT_SETPLACE` | 0x523200 |
| 0x134 | [SETDCAMERA](../134-setdcamera/) |  | 1 | `SCRIPT_SETDCAMERA` | 0x521930 |
| 0x135 | [CHOICEMUSIC](../135-choicemusic/) |  | 2 | `SCRIPT_CHOICEMUSIC` | 0x51F9A0 |
| 0x136 | [GETCARD](../136-getcard/) |  | 1 | `SCRIPT_GETCARD` | 0x5224D0 |
| 0x137 | [DRAWPOINT](../137-drawpoint/) |  | 1 | `SCRIPT_DRAWPOINT` | 0x522770 |
| 0x138 | [PHSPOWER](../138-phspower/) |  | 1 | `SCRIPT_PHSPOWER` | 0x522230 |
| 0x139 | [KEY](../139-key/) |  | 1 | `SCRIPT_KEY` | 0x51E0B0 |
| 0x13A | [CARDGAME](../13a-cardgame/) |  | 7 | `SCRIPT_CARDGAME` | 0x5225A0 |
| 0x13B | [SETBAR](../13b-setbar/) |  | 2 | `SCRIPT_SETBAR` | 0x529BF0 |
| 0x13C | [DISPBAR](../13c-dispbar/) |  | 7 | `SCRIPT_DISPBAR` | 0x529C40 |
| 0x13D | [KILLBAR](../13d-killbar/) |  | 1 | `SCRIPT_KILLBAR` | 0x529E70 |
| 0x13E | [SCROLLRATIO2](../13e-scrollratio2/) |  | 3 | `SCRIPT_SCROLLRAIO2` | 0x521460 |
| 0x13F | [WHOAMI](../13f-whoami/) |  | 1 | `SCRIPT_WHOAMI` | 0x51EF70 |
| 0x140 | [MUSICSTATUS](../140-musicstatus/) |  | 0 | `SCRIPT_MUSICSTATUS` | 0x51FC20 |
| 0x141 | [MUSICREPLAY](../141-musicreplay/) |  | 0 | `SCRIPT_MUSICREPLAY` | 0x51F880 |
| 0x142 | [DOORLINEOFF](../142-doorlineoff/) |  | 0 | `SCRIPT_DOORLINEOFF` | 0x51DD40 |
| 0x143 | [DOORLINEON](../143-doorlineon/) |  | 0 | `SCRIPT_DOORLINEON` | 0x51DD20 |
| 0x144 | [MUSICSKIP](../144-musicskip/) |  | 1 | `SCRIPT_MUSICSKIP` | 0x51F900 |
| 0x145 | [DYING](../145-dying/) |  | 0 | `SCRIPT_DYING` | 0x5220B0 |
| 0x146 | [SETHP](../146-sethp/) |  | 2 | `SCRIPT_SETHP` | 0x522110 |
| 0x147 | [GETHP](../147-gethp/) |  | 1 | `SCRIPT_GETHP` | 0x522150 |
| 0x148 | [MOVEFLUSH](../148-moveflush/) |  | 0 | `SCRIPT_MOVEFLUSH` | 0x5247E0 |
| 0x149 | [MUSICVOLSYNC](../149-musicvolsync/) |  | 0 | `SCRIPT_MUSICVOLSYNC` | 0x51FDC0 |
| 0x14A | [PUSHANIME](../14a-pushanime/) |  | 0 | `SCRIPT_PUSHANIME` | 0x526390 |
| 0x14B | [POPANIME](../14b-popanime/) |  | 0 | `SCRIPT_POPANIME` | 0x5263F0 |
| 0x14C | [KEYSCAN2](../14c-keyscan2/) |  | 1 | `SCRIPT_KEYSCAN2` | 0x51DAF0 |
| 0x14D | [KEYON2](../14d-keyon2/) |  | 1 | `SCRIPT_KEYON2` | 0x51DB40 |
| 0x14E | [PARTICLEON](../14e-particleon/) |  | 1 | `SCRIPT_PARTICLEON` | 0x5230E0 |
| 0x14F | [PARTICLEOFF](../14f-particleoff/) |  | 1 | `SCRIPT_PARTICLEOFF` | 0x523110 |
| 0x150 | [KEYSIGNCHANGE](../150-keysignchange/) |  | 1 | `SCRIPT_KEYSIGNCHANGE` | 0x51FBA0 |
| 0x151 | [ADDGIL](../151-addgil/) |  | 1 | `SCRIPT_ADDGIL` | 0x5223C0 |
| 0x152 | [ADDPASTGIL](../152-addpastgil/) |  | 1 | `SCRIPT_ADDPASTGIL` | 0x522420 |
| 0x153 | [ADDSEEDLEVEL](../153-addseedlevel/) |  | 1 | `SCRIPT_ADDSEEDLEVEL` | 0x522480 |
| 0x154 | [PARTICLESET](../154-particleset/) |  | 1 | `SCRIPT_PARTICLESET` | 0x523140 |
| 0x155 | [SETDRAWPOINT](../155-setdrawpoint/) |  | 1 | `SCRIPT_SETDRAWPOINT` | 0x523030 |
| 0x156 | [MENUTIPS](../156-menutips/) |  | 1 | `SCRIPT_MENUTIPS` | 0x522070 |
| 0x157 | [LASTIN](../157-lastin/) |  | 1 | `SCRIPT_LASTIN` | 0x51E910 |
| 0x158 | [LASTOUT](../158-lastout/) |  | 0 | `SCRIPT_LASTOUT` | 0x51E990 |
| 0x159 | [SEALEDOFF](../159-sealedoff/) |  | 1 | `SCRIPT_SEALEDOFF` | 0x51E9C0 |
| 0x15A | [MENUTUTO](../15a-menututo/) |  | 0 | `SCRIPT_MENUTUTO` | 0x522010 |
| 0x15B | [OPENEYES](../15b-openeyes/) |  | 0 | `SCRIPT_OPENEYES` | 0x526240 |
| 0x15C | [CLOSEEYES](../15c-closeeyes/) |  | 0 | `SCRIPT_CLOSEEYES` | 0x526280 |
| 0x15D | [BLINKEYES](../15d-blinkeyes/) |  | 1 | `SCRIPT_BLINKEYES` | 0x5262C0 |
| 0x15E | [SETCARD](../15e-setcard/) |  | 2 | `SCRIPT_SETCARD` | 0x522500 |
| 0x15F | [HOWMANYCARD](../15f-howmanycard/) |  | 1 | `SCRIPT_HOWMANYCARD` | 0x522540 |
| 0x160 | [WHERECARD](../160-wherecard/) |  | 1 | `SCRIPT_WHERECARD` | 0x522570 |
| 0x161 | [ADDMAGIC](../161-addmagic/) |  | 3 | `SCRIPT_ADDMAGIC` | 0x5222D0 |
| 0x162 | [SWAP](../162-swap/) |  | 0 | `SCRIPT_SWAP` | 0x51E8A0 |
| 0x163 | [SETPARTY2](../163-setparty2/) |  | 0 | `SCRIPT_SETPARTY2` | 0x51E860 |
| 0x164 | [SPUSYNC](../164-spusync/) |  | 1 | `SCRIPT_SPUSYNC` | 0x51F5B0 |
| 0x165 | [BROKEN](../165-broken/) |  | 8 | `SCRIPT_BROKEN` | 0x529D40 |
| 0x166 | [DISABLEANGELO](../166-disableangelo/) |  | 1 | `SCRIPT_DISABLE_ANGELO` | 0x529EB0 |
| 0x167 | [UNKNOWN2](../167-unknown2/) |  | 1 | `SCRIPT_UNKNOWN2_look_down` | 0x529EF0 |
| 0x168 | [UNKNOWN3](../168-unknown3/) |  | 1 | `SCRIPT_UNKNOWN3_look_up` | 0x529F70 |
| 0x169 | [UNKNOWN4](../169-unknown4/) |  | 1 | `SCRIPT_UNKNOWN4_keep_facing` | 0x526210 |
| 0x16A | [HASITEM](../16a-hasitem/) |  | 1 | `SCRIPT_HAS_ITEM` | 0x522350 |
| 0x16B | [CLOCKWISETURN](../16b-clockwiseturn/) |  | 2 | `SCRIPT_CLOCKWISETURN` | 0x526FD0 |
| 0x16C | [COUNTERCLOCKWISETURN](../16c-counterclockwiseturn/) |  | 2 | `SCRIPT_COUNTERCLOCKWISETURN` | 0x527070 |
| 0x16D | [CLOCKWISETURN2](../16d-clockwiseturn2/) |  | 2 | `SCRIPT_CLOCKWISETURN2` | 0x527110 |
| 0x16E | [COUNTERCLOCKWISETURN2](../16e-counterclockwiseturn2/) |  | 2 | `SCRIPT_COUNTERCLOCKWISETURN2` | 0x5271B0 |
| 0x16F | [UNKNOWN10](../16f-unknown10/) |  | 0 | `SCRIPT_UNKNOWN10_music_position_stub` | 0x51FC40 |
| 0x170 | [UNKNOWN11](../170-unknown11/) |  | 2 | `SCRIPT_UNKNOWN11_start_turn_to_party_member` | 0x5279B0 |
| 0x171 | [UNKNOWN12](../171-unknown12/) |  | 0 | `SCRIPT_UNKNOWN12_wait_turn` | 0x527AB0 |
| 0x172 | [UNKNOWN13](../172-unknown13/) |  | 1 | `SCRIPT_UNKNOWN13_sound_playing_stub` | 0x520200 |
| 0x173 | [PRESERVESOUNDCHANNEL](../173-preservesoundchannel/) |  | 1 | `SCRIPT_PRESERVESOUNDCHANNEL` | 0x520230 |
| 0x174 | [UNKNOWN15](../174-unknown15/) |  | 1 | `SCRIPT_UNKNOWN15_set_climb_speed` | 0x5258D0 |
| 0x175 | [SETDRAWPOINTID](../175-setdrawpointid/) |  | 1 | `SCRIPT_SETDRAWPOINTID` | 0x5230A0 |
| 0x176 | [UNKNOWN17](../176-unknown17/) |  | 1 | `SCRIPT_UNKNOWN17_nop_stub` | 0x5219F0 |
| 0x177 | [SHOWTUTORIAL](../177-showtutorial/) |  | 1 | `SCRIPT_SHOWTUTORIAL` | 0x522030 |
