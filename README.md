# Kindlewood

**English** | [Polski](README.pl.md)

A cozy voxel survival game for Windows — single player or with friends over the local network.
Build a home in a living valley, protect the sacred statue, meet villagers, explore caves and grow a magic beanstalk
up to the floating islands.

> 🤖 **Vibecoded.** Kindlewood is made almost entirely through AI-assisted development ("vibe coding"):
> the game design comes from the author and the players' ideas, while the code, the voxel models, the sounds
> and most of the content are written together with an AI assistant (Claude). It started as a Godot prototype,
> moved to Unity 6, and now runs on its own engine written in Rust. Expect rough edges — the game changes almost every day.

This repository only contains ready-to-play builds. The source code is not published here.

![Village by the lake](screenshots/village.jpg)

## Download and install

1. Download the zip from the [latest release](https://github.com/damian5602/kindlewood/releases/latest).
2. Unpack it anywhere and run `Kindlewood.exe`.
3. Updates are downloaded by the game itself — when a new version is available, an **Update** button appears
   in the bottom-right corner of the main menu.

**Requirements:** Windows 10/11 (64-bit), a graphics card with DirectX 12 or Vulkan support. On weaker computers choose
*Settings → Graphics → Graphics quality → Low*.

Coming from an older (Unity) version? Saves and settings are moved over automatically on the first start.

## Recent updates: 0.1.55–0.1.59-dev

- **New duck voices** — four approved quack variations with a softer tone and faded sample endings.

- **Rebuilt game windows** — clearer inventory, crafting, workshop, trade, dialogue, journal and chest layouts,
  searchable lists, an available-recipes filter and **Repair all** with the total material cost.
- **Cooking stays visible** — a narrow kitchen sidebar leaves the seated character, campfire and cookware in view.
  The bottom HUD hides while cooking and returns when standing up.
- **Animal and action polish** — smoother duck preening and swimming, a more horizontal owl
  flight pose, first-person axe contact aligned with chopping impacts, and a brief red screen-edge effect when hurt.

- **One-handed first-person tools** — axes, pickaxes and other tools stay in the right hand while idle, swinging,
  charging and blocking. The left hand can hold a torch or shield; bows still use both hands.

- **More comfortable cave exploration** — wider passages and fissures, higher corridor ceilings, larger dungeon doors
  and a camera that can move to the other shoulder when obstructed. The generator checks a wide route into every room.
- **Choose your loot** — cave chests open a contents window. Take a stack or half a stack; collect an empty chest intact
  and place it again with the hammer.
- **Improved first-person view** — lower hands and weapons, corrected axe orientation, bowstring and arrow alignment,
  more natural wrists and eating animations. Hands and held items can be hidden in Gameplay settings.
- **477 cartoon-style sound effects** — softer animal voices, footsteps, materials, combat, magic and ambience;
  villagers have longer, more varied vocal phrases.
- **Less unnecessary rendering** — off-screen cave props and unused shadow draws are skipped while preserving lighting
  and visual quality. Larger interiors can still cost more GPU time.

Cave saves from before 0.1.55-dev reset their interiors, loot and creatures to the new layout. Discovered entrances and player inventory are preserved.
All LAN players need the same game version.

![One-handed first-person tools](screenshots/first_person_tools.jpg)

![Workshop tools and repair all](screenshots/interface_workshop.jpg)

![Campfire cooking](screenshots/cooking_sidebar.jpg)

![Third-person cave exploration](screenshots/caves_third_person.jpg)

## Earlier highlights: 0.1.51

- **Own game engine** — Kindlewood no longer runs on Unity: it starts faster and runs more smoothly.
- **The sacred statue** — build it within the first 2 days. While it stands you respawn at your bed (or at the statue);
  without it there is no respawn, and a curse makes hunger, cold and monsters worse every day. Every 3rd night
  a wave of skeletons marches on the statue — defend it and repair it.
  World goals guide you to your first statue. New worlds can allow a return to the last dawn if everyone dies without a statue. This rolls back progress made since dawn.
- **Combat 2.0** — attack chains, heavy attacks that break guards, blocking and parrying with counter-attacks,
  dodges, target lock, stamina, head and back hits; enemies flash white (block it) or red (dodge it) before striking.
- **Building** — draw walls, floors and roofs with the hammer. Hold the left mouse button to supply materials. Release to pause and resume later. Fit doors and windows into plans or finished walls.
- **A new sky** — clouds drifting with the wind and changing with the weather, the sun, the moon in its current phase,
  stars and the Milky Way, cloud shadows on the ground.
- **Camera** — press V to switch between first person and third person.
- **Creature Studio** — tune cues and impacts on the animation timeline, compare drafts and practice shield parries from three camera angles. Lock traits, roll four variants and compare young and adult creatures.

| | |
|---|---|
| ![The sacred statue at night](screenshots/sacred_statue.jpg) | ![The new sky at sunset](screenshots/sky.jpg) |
| ![Combat 2.0 — parrying with a shield](screenshots/combat.jpg) | ![Creature studio — generator](screenshots/creature_studio.jpg) |

## What's in the game

- **A living voxel world** — forests, mountains, deserts, tropics and lakes generated from a seed; four seasons
  with snow and frozen lakes, weather (rain, storms, fog), day and night with drifting clouds, moon phases,
  stars and the blood moon.
- **The sacred statue** — the heart of your world: it lets you respawn and has to be defended from monster waves.
- **Survival** — health, energy, hunger, thirst and warmth; clothes and armor; campfires, cooking, smoking and
  drying food that slowly spoils.
- **Crafting and tools** — axes, pickaxes, bows, fishing rods, a workbench for repairs and upgrades, a furnace for ores.
- **Combat** — swords, shields, bows and magic; chains, heavy attacks, blocks, parries and dodges; character classes
  with a skill tree and active abilities.
- **Building** — take the hammer and build wooden and stone houses piece by piece (floors, walls, windows, doors,
  stairs, roofs), furniture, fences, gates, bridges and pens for your animals — or drag out a plan and let your
  character build it.
- **Animals** — over 40 kinds: rabbits, deer, moose, foxes, wolves, bears (brown, black and polar), boars, owls,
  bees and their hives, fish, butterflies… with detailed voxel models, young animals and their own voices.
  Tame cats and wolves, keep sheep, cows and chickens.
- **Monsters** — skeletons at night, Leshy (a forest guardian disguised as a tree) and his bush minions,
  the Mushroom imp, spiders, scorpions and more. Wolves hunt in packs. Creatures that attack you have glowing red eyes.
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
| ![Villagers](screenshots/villagers.jpg) | ![Building 2.0 — a house built with the hammer](screenshots/building2.jpg) |
| ![Floating islands with ruins](screenshots/sky_islands.jpg) | ![Hot-air balloon](screenshots/balloon.jpg) |

## Controls

| Key | Action |
|---|---|
| W A S D | move (relative to the camera) · Shift — sprint · Space — jump / swim up · Alt (or a side mouse button) — dodge · Ctrl — crouch (dive in water) |
| Mouse | turn the camera · wheel — zoom · aim with the crosshair in the middle of the screen |
| V | first-person view ↔ over the shoulder (hands and held item visible in first person) |
| Left mouse | attack (hold — heavy attack) · use the item in your hand (chop, mine, fish, plant, eat, shoot) |
| Right mouse | block with a weapon or shield (right away — parry, then LMB — counter-attack) |
| Hammer in hand | Q or hold RMB — build wheel · LMB — place, drag — plan · X — dismantle · G — move · Ctrl+Z / Ctrl+Y — undo / redo |
| E | interact (pick up, drink, talk, open, add wood to the fire, repair the statue) · hold E — action wheel (pets) |
| 1–8 | hotbar · T — torch · Q — shield (left hand) · Tab — target lock |
| I · C · K · M · F1 | inventory · crafting · character and skill tree · map · journal |
| Z · F · B · R | class abilities · H — house mode (rooms and residents) · R at a campfire — cooking |
| Enter | chat (multiplayer) · G (hold) — emotes |
| F2 · F5 · F8 · F9 · Esc | photo mode · performance info · save · load last save · pause |

Mouse sensitivity, invert Y, first person as the default view and its field of view are in the settings. An arc around the crosshair warns about an enemy attacking from outside your view (white — block, red — dodge).

## Languages and translations

The game uses your system language (Polish or English). You can change it in
*Settings → Gameplay → Language*.

Translations are plain text files in `Assets/StreamingAssets/lang` (next to `Kindlewood.exe`):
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
