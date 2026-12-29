# Final Fantasy IV Advance: Classic Rounds

AI-directed by Retch

| Your game | Download | CRC32 before | CRC32 after |
|---|---|---|---|
| Europe | `FFIV_Adv_EU_Classic_Rounds_v1.1.zip` | `27F2BC67` | `4649EDFB` |
| USA, Australia | `FFIV_Adv_US_Classic_Rounds_v1.1.zip` | `FEEEBDE4` | `4A1531A5` |

CRC32 and SHA-256 for every file are in [checksums.txt](checksums.txt).

Want restored sound, colors or fonts too? Use the Europe version, since most of those hacks are made for it.

The Australian game is listed as the same ROM as the USA one. Check that yours has the CRC32 above.

![Picking commands while the enemies wait, then the round plays out](screenshots/classic_rounds.gif)

A patch that turns the battles in **Final Fantasy IV Advance** (GBA) into classic, turn-based rounds, like the older Final Fantasy games.

In **Wait** mode, everyone picks what to do first. Then the round plays out, and faster fighters usually go first. No enemy will ever attack while you are still choosing, and the ATB bars are gone.

Prefer the original? Switch to **Active** mode and battles run by the original rules.

| Wait mode | Active mode |
|---|---|
| ![Wait mode, no bars](screenshots/wait_mode_plains.png) | ![Active mode, original ATB bars](screenshots/active_mode_plains.png) |

## New in v1.1

- Europe version, in all five languages
- Every fighter gets a small random roll each round, so the order changes a little from round to round
- Real agility decides the order; the original rounded it, so many fighters counted as equally fast
- Haste and Slow change the order right away, even in the middle of a round
- Two fighters with the same speed each have an even chance to go first

How often the faster fighter goes first:

| Agility lead | Goes first |
|---|---|
| Same | 50% |
| 10% more | about 70% |
| 20% more | about 84% |
| 50% more | always |

## How to play

1) Patch your ROM (see below)
2) Start the game and open the menu
3) Go to Config, then Battle Mode
4) Pick Wait for classic rounds, or Active for the original battles

## What changes in Wait mode

- Everyone on both sides gets one turn each round
- You pick commands for your party from the top of the list to the bottom, and nothing moves while you think
- Once everyone has picked, the round plays out, and faster fighters usually go first
- A first strike gives your party a free first round
- A back attack gives the enemies a free first round
- Jump leaves on Kain's turn and lands on his turn in the next round
- Spell casting time is gone; turn order is by speed only
- Stop, Sleep and Hold last about 4 rounds
- Time only passes when you act, so use Defend (Right in the command menu) to wait
- Story battles that play by themselves, like the intro fights, run as in the original

| | |
|---|---|
| ![Mist Cave](screenshots/wait_mode_mist_cave.png) | ![Summon in the desert](screenshots/wait_mode_summon.png) |

## Patching

Get the zip for your region from the [Releases](../../releases) page. It has the patch and a readme. No ROM is included. The old v1.0 for USA is still there too.

1) Start from a clean ROM, not one with v1.0 on it
2) Open an IPS patcher such as Floating IPS or Rom Patcher JS
3) Apply the patch file from the zip to your ROM
4) Load the patched ROM in your emulator or flash cart

Make a backup of your ROM and your save before patching. Saves from the original game keep working, and so do v1.0 saves. USA saves do not work in the Europe game.

## Compatibility

| Hack | Version | USA | Europe |
|---|---|---|---|
| Sound Restoration (Bregalad) | 1.3 | - | Tested |
| Color Improvement and Restoration (Piggy Chan) | 1.1 | - | Tested |
| Font Facelift, Slim (vivify93) | 0.1 | - | Tested |
| Font Facelift, Thick (vivify93) | 0.1 | - | Tested |
| European Font Enhancement (Dragonsbrethren) | 0.1 | - | Tested |
| Very Large Menu Font | 4 | Tested | Tested |
| No Gradients (lightbulb-sun) | 1.2 | Tested | Tested |
| Bit Improvement (Deathlike2) | 1.0a | Tested | Tested |
| Defender Targeting Fix, both patches (Deathlike2) | 1.0a | Tested | Tested |
| Yang's HP Fix (Deathlike2) | 1.0a | Tested | - |
| 3D Magic (PowerPanda) | 1.0 | Tested | - |

### Used together

| Hacks | USA | Europe |
|---|---|---|
| Color Improvement and Restoration + Sound Restoration | - | Tested |
| Any one font hack from the chart + Color Improvement and Restoration + Sound Restoration | - | Tested |
| Font Facelift Slim + every other Europe hack in the chart that is not a font | - | Tested |
| Any one font hack from the chart + Sound Restoration | - | Tested |
| No Gradients + Sound Restoration | - | Tested |
| Bit Improvement + Sound Restoration | - | Tested |
| No Gradients + Bit Improvement | Tested | Tested |
| Font (Slim, Thick or European Font Enhancement) + Sound Restoration + No Gradients + Bit Improvement | - | Tested |
| Very Large Menu Font + No Gradients + Bit Improvement + Defender Targeting Fix + Yang's HP Fix + 3D Magic | Tested | - |

### Do not combine

| Hacks | Region | Why |
|---|---|---|
| Two font hacks at once | Europe | They change the same font data |
| Classic Rounds v1.0 + v1.1 | USA | v1.1 needs a clean ROM |

### Patch order

1) Color
2) Font
3) Sound
4) All other hacks
5) Classic Rounds, always last

Tested means 12 enemy groups and a 25-round battle on the final v1.1 patch, by script, with every fighter acting once each round. A dash means there is no patch for that region. Yang's HP Fix is already part of the Europe game.

## Tested

All of this was done by script in an emulator, with cheats to start battles and keep fighters alive. Hand play reports are welcome.

- Every enemy group in the game, 744 with the bonus dungeons, fought twice in each region: no freezes, no extra turns, and no enemy acting while a menu was open
- One battle of 100 rounds in each region, with every fighter acting once in every round
- Turn order odds over 2,000 rounds per matchup, all within 3 points of the table above
- Haste, Slow, Stop, Sleep, Hold, Berserk, Confuse, KO and revive in the middle of a round
- Every character's commands, plus the white and black spells
- First strikes, back attacks and running away
- Battle menus and HP in English, German, French, Italian and Spanish
- Active mode compared with the original in six battles per region: the turn data matched, and only a few bytes elsewhere in memory differed
- Saves: a v1.0 save on USA, and a regular save and a quicksave from the original game on Europe
- The other hacks listed above

## Not tested

- Real hardware
- A full playthrough by hand

## Known issues

- A party member who is knocked out before their turn and then revived waits until the next round to act

## More Classic Rounds

- [Final Fantasy V Advance](https://github.com/RetchERez/FFV-Advance-Classic-Rounds)
- [Final Fantasy VI Advance](https://github.com/RetchERez/FFVI-Advance-Classic-Rounds)

## Special thanks

- altaihero, for asking for a turn-based Final Fantasy Advance and inspiring these patches

## Found a problem?

If a battle ever stops moving or something feels off, please open an [issue](../../issues). Tell us which battle it was and what you picked that round.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
