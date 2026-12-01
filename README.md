# Kindlewood

**English** | [Polski](README.pl.md)

A cozy voxel survival game for Windows — single player or with friends over the local network.
Build a home in a living valley, meet villagers, explore caves and grow a magic beanstalk up to the floating islands.

> 🤖 **Vibecoded.** Kindlewood is made almost entirely through AI-assisted development ("vibe coding"):
> the game design comes from the author and the players' ideas, while the code, the voxel models, the sounds
> and most of the content are written together with an AI assistant (Claude). It started as a Godot prototype
> and is now built in Unity 6. Expect rough edges — the game changes almost every day.

This repository only contains ready-to-play builds. The source code is not published here.

![Village by the lake](screenshots/village.jpg)

## Download and install

1. Download the zip from the [latest release](https://github.com/damian5602/kindlewood/releases/latest).
2. Unpack it anywhere and run `Kindlewood.exe`.
3. Updates are downloaded by the game itself — when a new version is available, an **Update** button appears
   in the bottom-right corner of the main menu.

**Requirements:** Windows 10/11 (64-bit), a graphics card with DirectX 11 support. On weaker computers choose
*Settings → Graphics → Graphics quality → Low*.

## What's in the game

- **A living voxel world** — forests, mountains, deserts, tropics and lakes generated from a seed; four seasons
  with snow and frozen lakes, weather (rain, storms, fog), day and night, full moons and the blood moon.
- **Survival** — health, energy, hunger, thirst and warmth; clothes and armor; campfires, cooking, smoking and
  drying food that slowly spoils.
- **Crafting and tools** — axes, pickaxes, bows, fishing rods, a workbench for repairs and upgrades, a furnace for ores.
- **Building** — wooden and stone houses piece by piece (floors, walls, windows, doors, stairs, roofs), furniture,
  fences, gates, bridges and pens for your animals.
- **Animals** — over 40 kinds: rabbits, deer, moose, foxes, wolves, bears (brown, black and polar), boars, owls,
  bees and their hives, fish, butterflies… Tame cats and wolves, keep sheep, cows and chickens.
- **Monsters** — skeletons at night, Leshy (a forest guardian disguised as a tree) and his bush minions,
  the Mushroom imp, spiders, scorpions and more. Creatures that attack you have glowing red eyes.
- **Villages** — wooden houses around a well; every villager has a name, a profession and their own goods to trade.
  Brave villagers fight monsters, the others hide at home. You can rob their chests… if nobody sees you.
- **Residents** — build a proper room and a traveler or a miner moves in, talks about the world and trades with you.
- **Caves and dungeons** — five cave styles, ores to mine, treasure chests, armored skeletons and the dungeon guardian.
- **Magic bean and floating islands** — plant the bean, climb the stalk above the clouds and explore islands with
  meadows, crystal caves, waterfalls and ancient ruins.
- **Hot-air balloon** — build it, fill it with hot air and fly over the valley.
- **Multiplayer** — host or join a game on the local network.
- **Languages** — Polish and English (more can be added, see below).

| | |
|---|---|
| ![Villagers](screenshots/villagers.jpg) | ![Building a house](screenshots/building.jpg) |
| ![Floating islands with ruins](screenshots/sky_islands.jpg) | ![Hot-air balloon](screenshots/balloon.jpg) |

## Controls

| Key | Action |
|---|---|
| W A S D | move · Shift — sprint · Space — jump / swim up · Ctrl — crouch (dive in water) · Alt — dodge |
| Left mouse | use the item in your hand (chop, throw, fish, plant, eat, build) · Right mouse — defend |
| E | interact (pick up, drink, talk, open, add wood to the fire) · hold E — action wheel (pets) |
| 1–8 | hotbar · T — torch · Q — shield (left hand) · Tab — next target |
| I · C · M · F1 | inventory · crafting · map · journal |
| H | house mode (rooms and residents) · R at a campfire — cooking |
| Mouse / arrows | rotate the camera · wheel — zoom · V — camera mode (top-down / free / first person) |
| Enter | chat (multiplayer) · G (hold) — emotes |
| F2 · F5 · F8 · F9 · Esc | photo mode · performance info · save · load last save · pause |

## Languages and translations

The game uses your system language (Polish or English). You can change it in
*Settings → Gameplay → Language*.

Translations are plain text files in `Kindlewood_Data/StreamingAssets/lang`:
`pl.lang`, `en.lang` and `example.lang` — a template with a short description of the format.
To add a language, copy `example.lang`, name it with a language code (for example `de.lang`),
set `"Lang"` to the language name and translate the texts on the right side:

```json
{
  "Lang": "Deutsch",
  "New_game": "Neues Spiel",
  "Load_game": "Spiel laden"
}
```

Missing texts fall back to English. The translation is still in progress — some parts of the game are only in Polish for now.

## Feedback

Ideas and bug reports are welcome — the game grows mostly from players' suggestions.

---

*Kindlewood is a hobby project. Builds are provided as they are, without any warranty.*
