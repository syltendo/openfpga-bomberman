# Bomberman Pocket

Bomberman World and Dynablaster / Bomberman (Irem M90 / M97 arcade hardware, 1991-1992) for the Analogue Pocket.

This repo is a Pocket port of Martin Donlon's Irem M90 MiSTer core, built on Jotego's jtframe framework.

**Status: beta.** Both main games boot and play on my Pocket, with sound and samples. It has not been tested over a full playthrough, so I can't guarantee everything works perfectly through the whole game. Feedback is welcome.

These two arcade Bomberman games don't play quite like the console ones. There is no exit to find: defeat every enemy on screen and you move on to the next stage. Your power-ups don't follow you either — bomb count, fire and speed reset at every stage, so each maze starts from scratch and you have to gear up again, fast. Both games run six worlds of six stages, with a boss at the end of each world, and the Normal Game can be played in co-op. Battle mode depends on the version: in the first Bomberman, the Vs Game is only in the Japanese version (the overseas versions are Normal Game only, for up to four players in co-op), while Bomberman World has its Vs Super Game in every version, with the computer filling the empty slots, so it works solo too.

## Download

Grab the latest zip from the [Releases](https://github.com/syltendo/openfpga-bomberman/releases) page.

## Install

1. Unzip at the root of your Pocket SD card.
2. Build your ROMs from your own MAME sets with the mra tool (the .mra files are in `Assets/bomberman/syltendo.bomberman`, next to the game entries, with more versions in its `_alternatives/` folder): `bbmanw.rom` for Bomberman World and `dynablst.rom` for Dynablaster / Bomberman.
3. Place the .rom files in `Assets/bomberman/common`.

No ROMs are included in this repo or in the release zip.

## Versions

In the main menu:

- **Bomberman World - New Dynablaster**
- **Bomberman - Dynablaster**

Under Alternatives: Atomic Punk (US), Bomberman (Japan), Bomberman World (Japan), Bomberman World (Japan, revised sound hardware) and New Atomic Punk.

## Controls

| Pocket button | Game |
|---|---|
| B | Drop Bomb |
| A | Detonate |
| Select | Coin |
| Start | Start |

The game pauses while the Pocket menu is open, and resumes when you close it.

## Core settings

Coinage (with Free Play), Difficulty, Start World, Player 1 is, Lives, Allow Continue, Game Title, Demo Sounds, Cabinet, Flip Screen and Service Mode — the arcade DIP switches, plus two options I added. **Start World** starts a new game directly in the world you want to practice (Japan, Africa, South America, North Pole, Eurasia and North America in Bomberman World; World 1 to World 6 in the first Bomberman). **Player 1 is** lets you play solo as White, Red, Blue or Yellow instead of always White; in co-op, player 2 gets White. Bomberman (Japan) is a 2-player game, so there the choice is White or Red. Start World and Player 1 is are not saved: they reset to the first world and White every time you launch the core. Changing a setting restarts the game, like on the real board.

## Credits

The core itself is not mine:

- Martin Donlon — the Irem M90 MiSTer core this is a port of.
- Jotego — the jtframe framework.
- Irem and Hudson Soft — the original games.

## About

I'm not a developer. AI tools took charge of the technical side, and I did the hardware testing.
