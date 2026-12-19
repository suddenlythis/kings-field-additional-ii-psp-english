# King's Field Additional II (PSP) English translation v1.0.3

An unofficial fan translation patch for **King's Field Additional II** (キングスフィールド アディショナルII).
It contains only the changes to the game's disc image, not the game. You need your own disc image
of **King's Field Additional II (Asia)**, the Redump dump (ULJS-00076, also listed as UCAS-40105).

Additional II is the sequel to Additional I, a first-person dungeon crawler in the King's Field
series, created by FromSoftware. It has a town, gambling games and a deep Labyrinth to explore.

Ten-odd years after the King of Rikistria fell, earthquakes shake the ruined town of Trauzit, and
the Republic's Council sends a survey team down into the Labyrinth of the Holy Land. When word comes
that the Survey Leader has died at his post, his son sets out for Trauzit to learn the truth.

**[Download the patch (v1.0.3)](https://github.com/suddenlythis/kings-field-additional-ii-psp-english/releases/tag/v1.0.3)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" width="720" alt="The title screen with Data Convert">
</p>

## Progress

Version 1.0.3: all the text, the pictures with text and the movie captions are translated.

| Area | Status | Details |
|---|---|---|
| Story and characters | Done | All dialogue, signs, inscriptions and notes, in town and on every floor of the Labyrinth |
| Items and magic | Done | Every item, weapon, armor and spell name, and their descriptions |
| Menus and system text | Done | The camp menu, the status screen, the shop, the inn, the smithy, the pause menu and its controls screen, the settings screen, pickup and battle messages |
| Tavern games | Done | The rules and messages of High & Low, poker, roulette, blackjack, Concentration and the slot machine |
| Pictures with text | Done | The town map, the status panels, the shop panels, the HUD labels, the roulette help screen, the slot machine panels and the puzzle buttons, redrawn in English |
| Movies | Done | The captions burned into all seven movies: the prologue, the two versions of the story so far, and the three endings |
| Saving and Data Convert | Done | The save, load, data conversion and Memory Stick messages, and the location name written into each save file |
| Tested on | PPSSPP | |

Details are in [What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 24 August 2006, Japan |
| Developer and publisher | FromSoftware |
| Platform | PlayStation Portable |
| Product code | ULJS-00076 (also UCAS-40105) |

It was never released in English. It came out 35 days after Additional I. FromSoftware's King's
Field series is the forerunner of Demon's Souls and Dark Souls, and the two Additional games are the
last new King's Field games so far.

**Not like the other King's Field games.** Like Additional I, it runs on FromSoftware's "Adventure
Player" engine: instead of the free-roaming 3D of the earlier games, you move step by step and turn
on the spot through pre-drawn corridors, and monsters are fought in separate encounters. The battles
are still in real time, so timing matters as it does in the earlier games.

**The story.** More than ten years after the King of Rikistria was driven out, earthquakes shake
Trauzit, now a town of ruins above the Labyrinth. The Republic's Council sends a survey team, and
its leader dies at his post. His son comes to Trauzit to find out what happened, with the help of the
young man of the town watch, an old scholar who has studied the ruins for more than ten years, and
the tavern landlady.

**How it plays.** As in Additional I, Trauzit is your base: the shop, the inn, the smithy, the
Highway and the tavern with its casino, which now also has Concentration and a slot machine. Below
it, the Labyrinth goes down floor by floor. Battles are in real time and in first person. Monsters
wind up before they strike: raise your shield to guard, and swing your weapon when the POWER gauge is
full for the most damage. Spells have their own MAGIC gauge, and you learn them by using magic
stones, one for each element. You gain levels, your weapons wear down and need the smithy, and
everything you carry has weight.

**Data Convert.** If you have finished Additional I and saved its clear data, choose DATA CONVERT on
the title screen to carry your game in Additional I over into Additional II. You play the Survey
Leader's son either way, but how Additional I ended, and which of its characters lived, change the
people you meet and the story. Only those who finish both games see the true ending. The game can
also be played on its own. This works with the English patches for both games.
The English patch for Additional I is at
[kings-field-additional-i-psp-english](https://github.com/suddenlythis/kings-field-additional-i-psp-english).

## Screenshots

| | |
|---|---|
| ![The title screen with Data Convert](screenshots/01_title.png) | ![The town of Trauzit](screenshots/02_town.png) |
| ![The Labyrinth Gate](screenshots/03_labyrinth_gate.png) | ![The Old Scholar's story](screenshots/04_scholar_story.png) |
| ![A Green Slime at a door](screenshots/05_battle_door.png) | ![A surveyor in the tavern](screenshots/06_tavern_surveyor.png) |
| ![The tavern landlady](screenshots/07_landlady.png) | ![The bard offers a song he wrote](screenshots/08_bard_song.png) |
| ![The shopkeeper](screenshots/09_shopkeeper.png) | ![The smith's advice](screenshots/10_smithy.png) |
| ![Concentration, a new tavern game](screenshots/11_concentration.png) | ![Choosing a weapon](screenshots/12_equipment.png) |
| ![The Moss-Grown Ruins](screenshots/13_labyrinth.png) | ![A hit on a Green Slime](screenshots/14_battle_hit.png) |

## How to Patch

In short, patch your `King's Field - Additional II (Asia).iso` with the `.xdelta` file and save the
result as a new `.iso`. The image is large, so xdelta3 needs the `-B` option.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Updating from an earlier version of the patch? Apply the new patch to the original Japanese
`.iso` again, not to an image you have already patched.

## About this translation

**One translation for both games.** It follows the English translation of Additional I made by the
same project, so names, terms and the voices of returning characters match between the two games.

**Names.** Names follow the earlier English King's Field games where the series shares them
(Verdite, the Moonlight Sword, Guyra). Money is shown as a number followed by G.
The two main place names, リキストリア and トラウジト, have no official English spelling, and
other spellings such as "Liquistoria", "Toragito" and "Traujito" can be found online. This
translation uses **Rikistria** and **Trauzit**: a reading that follows the sounds of the Japanese
name, written the way a Western fantasy place name would be, in the manner of the series' own
Verdite.

**Room.** Some names are shorter than a literal translation would be, because the game leaves little
room for them. Location and character name plates hold 16 letters and item lists 17. In the item
info boxes the damage types are two-letter codes (SL ST PR FR EA WN WA LT DK for Slash, Strike,
Pierce, Fire, Earth, Wind, Water, Light and Dark), where the Japanese has one kanji each.

## What was changed in the game

Nothing about the rules or the content was changed.

- The game's font has English letters, placed so that they draw cleanly at upscaled resolutions.
- Text that grew was repacked inside the game's own data files.
- The pictures with text were redrawn in English in the style of the originals.
- The movie captions were blurred out line by line, replaced with English and re-encoded. Sound and
  timing are untouched.
- The title screen has a line for the English version.
- The disc image stays the same size.

## Not translated

- The save and load screens themselves (the list of saves, "Save completed." and so on), which are
  drawn by the PSP system, not by the game. They appear in the language your PSP or emulator is set
  to.

## Known issues

- Data Convert was tested with clear data saved by the English patch for Additional I. The game reads
  it and starts with it. How the story changes later on was checked in the text, not by playing
  through.
- In battle the damage messages have wide gaps ("Dealt   36   damage"). The game draws the pieces of
  the message at fixed places.

If you find a problem, please open an issue and say where in the game it happened, with a screenshot
if you can.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.3 | 2026-12-19 | Sound effects were fixed |
| v1.0.2 | 2026-12-13 | Movies fixed for real PSP hardware, where the game could crash when a movie played (for example after choosing New Game). The movies look and sound the same |
| v1.0.1 | 2026-12-12 | Item info boxes use PR, FR, WN and LT for Pierce, Fire, Wind and Light, because a capital I looked like a 1 in the game font ("FI00" read as "F100") |
| v1.0 | 2026-12-12 | First release. All text, pictures with text, movie captions |

---

This is an unofficial, non-commercial fan work. King's Field Additional II is (c) 1994-2006
FromSoftware, Inc. This work is not affiliated with or endorsed by FromSoftware. Please support the
official releases. The patch contains no game data that can be used without an original disc image.
