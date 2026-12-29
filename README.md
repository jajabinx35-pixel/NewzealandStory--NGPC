# The New Zealand Story — Neo Geo Pocket Color

An unofficial fan port of the Amiga version of *The New Zealand Story* to the **Neo Geo Pocket Color**. Tiki the kiwi, 20 stages, the original bosses, and two-player co-op over a link cable.

> **BETA V4.45.** You need **your own Amiga disk image** to unlock the game. No Amiga disk or ready-to-play ROM is provided here.

<p align="center">
<img src="screenshots/01-title.png" width="310" alt="Title screen" />
<img src="screenshots/07-auckland-1-1.png" width="310" alt="Tiki in stage 1-1" />
</p>

## Get the game (Windows 10/11)

1. Download `New_Zealand_Story_NGPC_Beta_V4.45.zip` from [Releases](../../releases) and extract **all** of it into one folder.
2. Drag your New Zealand Story `.adf` or `.ipf` onto `Build_NZS_NGPC_V4.45.bat`.
3. Load `OUTPUT/New_Zealand_Story_NGPC_Beta_V4.45.ngc` in an NGPC emulator or on a flash cartridge.

Everything runs on your computer. Your disk image is only read; it is never changed, copied or uploaded.

**Which disks work:** 13 disk images catalogued by [OpenRetro](https://openretro.org/amiga/the-new-zealand-story/edit) (11 ADF, 2 IPF), plus any other ADF that still holds the original, unmodified game program. The contents are checked, so the file name doesn't matter. WHDLoad installs aren't supported. If a genuine disk is refused, open an issue with the SHA-1 it prints. **Please don't upload the disk.**

**What it does:** the download holds an encrypted, prebuilt NGPC game that your disk unlocks. It isn't an Amiga-to-NGPC converter.

## The five worlds

| Auckland | Rotorua | Waitomo Caves |
| :---: | :---: | :---: |
| <img src="screenshots/08-auckland-1-2.png" width="235" alt="Auckland 1-2" /> | <img src="screenshots/12-rotorua-2-1.png" width="235" alt="Rotorua 2-1" /> | <img src="screenshots/16-waitomo-3-2.png" width="235" alt="Waitomo Caves 3-2" /> |

| Strait Cook | Mt Cook | Boss: the whale |
| :---: | :---: | :---: |
| <img src="screenshots/19-strait-cook-4-3.png" width="235" alt="Strait Cook 4-3" /> | <img src="screenshots/24-mt-cook-5-4.png" width="235" alt="Mt Cook 5-4" /> | <img src="screenshots/10-whale-boss.png" width="235" alt="Whale boss" /> |

More in the [screenshot index](SCREENSHOT_INDEX.md).

## Features

- All **20 stages** across five worlds, with the original enemies, weapons, flying rides and bosses
- **Cable co-op** for two consoles, with a shared or free camera and co-op saves
- The original music and sound effects, as sampled audio
- **Ranked** play with one saved checkpoint, or **Free Save** to save and load whenever you like (score locked)
- Local records for single player and co-op, with a **score QR code**
- A new animated opening with Nakoruru and Mamahaha, and a new homecoming scene after the original ending

<p align="center">
<img src="screenshots/02-intro-tiki.png" width="235" alt="Opening: Tiki in Japan" />
<img src="screenshots/03-intro-rescue.png" width="235" alt="Opening: Nakoruru and Mamahaha" />
<img src="screenshots/04-intro-flight.png" width="235" alt="Opening: flying home" />
</p>

## Controls

| Input | Action |
| --- | --- |
| D-pad | Move, swim, steer rides |
| A | Shoot / confirm |
| B | Jump / back |
| Option | Pause |

See [Gameplay & status](GAMEPLAY_AND_STATUS.md) for scoring rules, co-op details and what has been tested.

## Where this project comes from

This repository began as a fork of **[MarkyTurtle's New Zealand Story Amiga project](https://github.com/MarkyTurtle/NewzealandStory--Amiga)**, and the port would not exist without that disassembly. The Amiga source is no longer kept here; please go to the original project for it. The NGPC source code is not published in this repository.

## Credits

- **Original game:** Taito
- **Amiga version:** Ocean, converted by Choice Software (code C. Gordon, graphics S. Connor)
- **Amiga disassembly:** MarkyTurtle
- **Neo Geo Pocket Color port:** jajabinx35
- **QR score support:** HardhatWarrior / [ngpc-dev.com](https://www.ngpc-dev.com)
- **Guest characters:** property of SNK, Sega and their respective owners

An **unofficial, non-commercial fan project**, not endorsed by or affiliated with any rights holder. The game, characters and other third-party material belong to their owners, and no licence over them is granted here.
