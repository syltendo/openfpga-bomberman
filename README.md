# Bomberman Pocket

Bomber Man World and Dynablaster / Bomber Man (Irem M90 / M97 arcade hardware, 1991-1992) for the Analogue Pocket.

This repo is a Pocket port of Martin Donlon's Irem M90 MiSTer core, built on Jotego's jtframe framework.

**Status: beta.** Both main games boot and play on my Pocket, with sound and samples. It has not been tested over a full playthrough, so I can't guarantee everything works perfectly through the whole game. Feedback is welcome.

## Download

Grab the latest zip from the [Releases](https://github.com/syltendo/openfpga-bomberman/releases) page.

## Install

1. Unzip at the root of your Pocket SD card.
2. Build your ROMs from your own MAME sets with the mra tool (the .mra files are in `Assets/bomberman/syltendo.bomberman`, next to the game entries, with more versions in its `_alternatives/` folder): `bbmanw.rom` for Bomber Man World and `dynablst.rom` for Dynablaster / Bomber Man.
3. Place the .rom files in `Assets/bomberman/common`.

No ROMs are included in this repo or in the release zip.

## Versions

In the main menu:

- **Bomber Man World - New Dyna Blaster - Global Quest**
- **Dynablaster - Bomber Man**

Under Alternatives: Atomic Punk (US), Bomber Man (Japan), Bomber Man World (Japan), Bomber Man World (Japan, revised sound hardware) and New Atomic Punk - Global Quest (US).

## Controls

| Pocket button | Game |
|---|---|
| B | Drop Bomb |
| A | Detonate |
| Select | Coin |
| Start | Start |

## Core settings

Coinage (with Free Play), Difficulty, Lives, Allow Continue, Game Title, Demo Sounds, Cabinet, Flip Screen and Service Mode — the arcade DIP switches. Changing a setting restarts the game, like on the real board.

## Credits

The core itself is not mine:

- Martin Donlon — the Irem M90 MiSTer core this is a port of.
- Jotego — the jtframe framework.
- Irem and Hudson Soft — the original games.

## About

I'm not a developer. AI tools took charge of the technical side, and I did the hardware testing.
