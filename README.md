# Final Fantasy IV Advance: Classic Rounds

AI-directed by Retch

![Picking commands while the enemies wait, then the round plays out](screenshots/classic_rounds.gif)

A patch that turns the battles in **Final Fantasy IV Advance** (GBA) into classic, turn-based rounds, like the older Final Fantasy games.

In **Wait** mode, everyone picks what to do first. Then the round plays out, fastest fighter first. No enemy will ever attack while you are still choosing, and the ATB bars are gone.

Prefer the original? Switch to **Active** mode and the game plays exactly like it always did.

| Wait mode | Active mode |
|---|---|
| ![Wait mode, no bars](screenshots/wait_mode_plains.png) | ![Active mode, original ATB bars](screenshots/active_mode_plains.png) |

## How to play

1) Patch your ROM (see below)
2) Start the game and open the menu
3) Go to Config, then Battle Mode
4) Pick Wait for classic rounds, or Active for the original battles

There's no extra switch to find.

## What changes in Wait mode

- Everyone on both sides gets one turn each round
- You pick commands for your party from the top of the list to the bottom, and nothing moves while you think
- Once everyone has picked, the round plays out from fastest to slowest
- Agility, Haste and Slow decide the order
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

## Download and patch

Get the zip from the [Releases](../../releases) page. It has the patch and a readme. No ROM is included.

1) Use the ROM: Final Fantasy IV Advance (USA)
2) Open an IPS patcher such as Floating IPS or Rom Patcher JS
3) Apply the patch file from the zip to your ROM
4) Load the patched ROM in your emulator or flash cart

Make a backup of your ROM and your save before patching. Saves from the unpatched game keep working.

| | CRC32 |
|---|---|
| Before patching | `FEEEBDE4` |
| After patching | `1D7157D8` |

The Europe version is not supported yet.

## Tested

- Every enemy group in the game, 744 with the bonus dungeons, fought twice in rounds with different parties: no freezes
- Every character's commands, including Twin, Cover, Hide, Sing, Jump, Kick, Brace, Pray, Throw and Steal
- 33 white and black spells, on enemies and on the party
- One battle run for 100 rounds, with every fighter acting once in every round
- First strikes, back attacks, running away and party wipes
- Active mode compared with the original game byte for byte
- All of this was done by script in an emulator; hand play reports are welcome

## Special thanks

- altaihero, for asking for a turn-based Final Fantasy Advance and inspiring these patches

## Found a problem?

If a battle ever stops moving or something feels off, please open an [issue](../../issues). Tell us which battle it was and what you picked that round.
