# Bomberman Pocket

Bomberman and Bomberman World for the Analogue Pocket, with quality-of-life options inspired by modern re-releases.

This repo is a Pocket port of Martin Donlon's Irem M90 MiSTer core, built on Jotego's jtframe framework.

**Status: beta.** Both main games boot and play on my Pocket. I have tested two-player docked play, but not a full playthrough or three and four controllers. Service Mode currently stops on the RAM OK / ROM OK screen and is still under investigation. Feedback is welcome.

These two arcade Bomberman games don't play quite like the console ones. There is no exit to find: defeat every enemy on screen and you move on to the next stage. Your power-ups don't follow you either — bomb count, fire and speed reset at every stage, so each maze starts from scratch and you have to gear up again, fast. Both games run six worlds of six stages, with a boss at the end of each world, and the Normal Game can be played in co-op. Battle mode depends on the version: in the first Bomberman, the Vs Game is only in the Japanese version, while Bomberman World has its Vs Super Game in every version, with the computer filling the empty slots.

## Download

Grab the latest zip from the [Releases](https://github.com/syltendo/openfpga-bomberman/releases) page.

## Install

1. Unzip at the root of your Pocket SD card.
2. Build your ROMs from your own MAME sets with the mra tool. The .mra files are in `Assets/bomberman/syltendo.bomberman`, next to the game entries, with more versions in its `_alternatives/` folder.
3. Place the .rom files in `Assets/bomberman/common`.

No ROMs are included in this repo or in the release zip.

## Versions

In the main menu:

- **Bomberman (JP, Vs Mode)**
- **Bomberman - Dynablaster**
- **Bomberman World - New Dynablaster**

The Japanese version is the one with the Vs battle mode, so it sits in the main list.

Under Alternatives: Atomic Punk (US), Bomberman World (JP), Bomberman World (JP, revised sound hardware) and New Atomic Punk (US).

## Controls

| Pocket button (SNES layout) | Game |
| --- | --- |
| B | Drop Bomb |
| A | Detonate |
| Select | Coin |
| Start | Start |
| R | Pause |

Press R to pause: the game freezes with the sound muted. Press R again to resume. The game also pauses while the Pocket menu is open, and resumes when you close it.

## Core settings

Coinage, Difficulty, Start World, Player 1 is, Lives, Allow Continue, Game Title, Demo Sounds, Players / Coins and Service Mode. **Start World** starts a new game directly in the world you want to practice. **Player 1 is** lets you play solo as White, Red, Blue or Yellow instead of always White; Bomberman (JP, Vs Mode) offers White or Red. **Game Title** defaults to Bomberman and is saved; Dynablaster is still there if you prefer it. **Players / Coins** says how many players can join and how the coin slots are shared. Start World and Player 1 is reset at every launch. Changing a setting restarts the game, like on the real board.

## Credits

- Martin Donlon — the Irem M90 MiSTer core this is a port of.
- Jotego — the jtframe framework.
- Irem and Hudson Soft — the original games.

## About

I'm not a developer. The technical work was done by AI assistants under my direction, and I did the hardware testing.