# Gameplay and status

**Current version: Beta V4.45**

## Scores and saving

| Setting | Effect on score |
| --- | --- |
| Up to 3 starting lives and 3 continues (default) | Ranked |
| More than 3 of either (the maximum is 9) | Locked |
| Free Save switched on | Locked |
| Cheats unlocked | Locked |

- **Ranked:** your progress is saved as you go, and *Save & Quit* lets you carry on later.
- **Free Save:** adds *Save Game* and *Load Game* to the pause menu in single player. In co-op you can save during play and load from the cable menu.
- **Restart Stage** costs a life and puts your score back to what it was at the start of the stage.
- The records screen keeps four scores each for single player and co-op. Press **A** on a score for its QR code. **Online submission is not live yet**; it depends on ngpc-dev.com adding the game. The proposed format is in [`leaderboard/`](leaderboard/nzs-submission-template.json).

## Cable co-op

- Two consoles and a link cable. **Both must run the same version.**
- *Host New Game* on one console and *Join Game* on the other.
- **Shared camera** keeps both players on one screen. **Free camera** lets you split up, and runs slower.
- *Partner Plays On* decides whether one player carries on after the other runs out of lives.
- When a stage is cleared, the game pauses for about 4 seconds while it saves. That is normal.

Speed in the emulator, in game updates per second (single player runs at 20):

| Co-op, all 20 stages | Updates/s |
| --- | --- |
| Average | 18.3 |
| Slowest (4-4) | 14.5 |
| Fastest (2-4) | 20.0 |

These were measured on V4.44. V4.45 fixes co-op bugs on top of it.

## New in V4.45

- Fixed a permanent co-op freeze when an enemy grabbed a kiwi.
- Shared camera: a dying kiwi no longer holds the camera, and a kiwi that falls a long way below its partner is brought back without losing a life.
- Single-player gameplay is unchanged from V4.42.

## What has been tested

Tests were run in the NgpCraft emulator: linked co-op with both consoles compared picture by picture on six stages, long random co-op runs, and the fixes above. **A complete start-to-finish playthrough has not been recorded as a test, and the test notes for this version do not cover real hardware.** Please report bugs in Issues, with the stage and whether it was single player or co-op.
