[Kindlewood](README.md)　·　[Polski](CHANGELOG.pl.md)　·　[Download](https://github.com/damian5602/kindlewood/releases/latest)

# Changelog

Screenshots illustrate the features. Some were taken in later builds.

## [0.1.64-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.64-dev) · Settlement defenses

**Latest release**　·　02.01.2027

![Settlement defenses](screenshots/defense-storm.jpg)

### Added

- Equip a hammer and open the Defense tab. Attack ranges appear during placement and construction. Yellow markers mean the structure needs power from a statue.
- Storm Eye strikes the nearest visible ground or flying monster within 16 m. Frost Bloom slows ground enemies by half for 3 seconds. Both need a statue within 20 m.
- The Sentry Ballista shoots up to 22 m. Hold E for 2 seconds to load 6 bolts using 6 sticks and an iron ingot. The Gate Hammer knocks enemies back and stuns them. Hold E for 3 seconds to wind it for 4 strikes.
- Each defense has its own animation and sound. A red flag tells you when to reload the ballista or wind the hammer.
- F6 → Building → Build without materials. Solo players and hosts can also finish existing plans without further deliveries. Turn the option off to restore normal costs.

## [0.1.63-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.63-dev) · Wings of the Curse

01.01.2027

<details>
<summary>Show changes · 0.1.63-dev</summary>

![Wings of the Curse](screenshots/winged.png)

### Added

- Nine new flying monsters hunt at night, even near a sacred statue. They arrive more often under a Blood Moon, the only time you can encounter a Shadow Wyrm.
- Each species has a special attack with its own animations and sounds. Watch the Strzyga’s hands for lightning and jump over the Gargoyle’s shockwave.
- Open the Monsters tab in F6 to preview 15 animations for each flying creature. Preview creatures do not attack.

### Changed

- Skeletons now roam in daylight while the curse is active. Build the sacred statue to lift the curse and make clear days safe from skeletons again.
- Without a statue, flying monsters also appear in daylight. A stronger curse brings more enemies and a wider range of species.
- Chests now hold 40 stacks instead of 20. Existing chests keep their contents.
- Mining with a pickaxe now yields stone in batches as you break up the rock.

### Fixed

- E shows a single interaction. When a chest and workbench stand together, you open the nearer one. You can hide the E prompt for cats in Settings.
- The campfire preview shows the actual model and changes color to indicate whether you can place it.

</details>

## [0.1.62-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.62-dev) · Creature Studio and the campfire menu

29.12.2026

<details>
<summary>Show changes · 0.1.62-dev</summary>

![Creature Studio and the campfire menu](screenshots/trial.png)

### Added

- In Creature Studio, adjust the warning cue, contact and impact sound on a timeline. Compare a draft with the original and export your settings to JSON.
- Watch the same attack from three cameras in the combat preview. Adjust the distance, add a wall and press Q in the green window to parry.
- Lock traits and roll four variants in the generator. Pin favorites, check paw clearance and compare young and adult creatures.
- World goals guide you from gathering supplies to building the sacred statue. In a new world, you can opt to restore the last dawn if everyone dies without a statue.

### Changed

- The main menu has a new layout and logo. The pause menu shows world protection and respawn rules.
- Fit doors and windows into existing walls or blueprints. Floors now show individual planks and adjust their height to the terrain.

### Fixed

- Plants no longer grow back under floors. You can move while chopping trees and splitting fallen trunks.

### Notes

- Workshop settings are for previews. Exporting them does not change combat in saved worlds.

</details>

## [0.1.61-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.61-dev) · Building, combat and caves

27.12.2026

<details>
<summary>Show changes · 0.1.61-dev</summary>

![Building, combat and caves](screenshots/blueprint.png)

### Added

- Arcs around the crosshair show where spiders, scorpions and other creatures are about to strike from, including behind you.
- The HUD shows time remaining for poison, burning, slowing and a broken guard.

### Changed

- Footsteps are quieter on every surface, and pigs now grunt in four distinct rhythms.
- In first person, wrists bend as you move your hands and your elbows stay closer to your sides. Your right hand reaches for the string when you draw the bow.
- Set wall, floor and roof dimensions. Hold the left mouse button with a hammer at the outline to supply materials and build. You can pause and resume construction.
- Caves now include jars and skeletons. Exit stairs and ladders sit against the cave wall.
- Updated character and animal animations, creature calls, weapon sounds and tool effects.

### Fixed

- Spells and staff shots no longer lose their cooldowns every few seconds.
- You can no longer cast spells while charging a staff or start charging while aiming a spell or channeling Recall.
- Crosshair lines no longer appear doubled. In first person, staff charging sparks gather around your hand.
- In first person, your hand grips the sword below the guard. The shield rests at your side and moves in front of you when you block.
- Cave walls, stairs and closed doors now hide health bars behind them.
- The stone landing joins the stairs without a gap. You can no longer clip into its sides, and turning back right away lets you exit the cave.
- Launching the Windows game no longer opens a separate console window.

### Notes

- For multiplayer, update all players to the same version.

</details>

## [0.1.60-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.60-dev) · Tree chopping and performance

22.12.2026

<details>
<summary>Show changes · 0.1.60-dev</summary>

![Tree chopping and performance](screenshots/chopping.png)

### Changed

- Chop trees without a minigame. Approach with an axe and click LMB to swing, or hold it to keep chopping.
- The game skips more off-screen objects and plants while preserving world detail and visible shadows.
- Cave interiors are prepared in the background as you approach the entrance to reduce pauses when entering.

### Fixed

- A missed swing no longer blocks chopping for several seconds. Clicking again during a swing queues one more hit on the same tree.
- In first person, the axe now uses the direction you're facing as you click, even when turning the camera.
- Fixed flickering lines between logs on wooden house walls when turning the camera.

</details>

## [0.1.59-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.59-dev) · New duck calls

22.12.2026

<details>
<summary>Show changes · 0.1.59-dev</summary>

![New duck calls](screenshots/duck.png)

### Fixed

- Four new, approved duck quack variants replace the previous sounds, with a softer tone and faded sample endings.

</details>

## [0.1.58-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.58-dev) · Cooking and interface updates

22.12.2026

<details>
<summary>Show changes · 0.1.58-dev</summary>

![Cooking and interface updates](screenshots/cooking_sidebar.jpg)

### Added

- Taking damage briefly reddens the screen edges. The effect scales with health actually lost while keeping the centre clear.

### Changed

- Rebuilt inventory, crafting, workshop, trade, dialogue, cooking, journal and chest interfaces with shared layouts, clearer buttons and searchable lists.

### Fixed

- The kitchen is a side panel without scene dimming. The seated character, campfire and cooking animations remain visible; the bottom HUD returns when standing up.
- The workshop shows the total cost and can repair all tools with one button, without partially spending materials when the full cost is unavailable.
- Ducks turn their heads smoothly while preening and paddle their feet while swimming. Owls adopt a more horizontal flight posture with smoother body and head transitions.
- First-person chopping brings the axe edge to the trunk or log surface at the actual impact moment. Target selection ignores trees behind the camera, and the axe stays in one hand. Nearby plants no longer fade in this view due to the third-person camera effect.

### Notes

- New duck sound previews are not included. The sound bank matches the last public version, 0.1.56-dev.

</details>

## [0.1.56-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.56-dev) · One-handed tools

22.12.2026

<details>
<summary>Show changes · 0.1.56-dev</summary>

![One-handed tools](screenshots/first_person_tools.jpg)

### Changed

- First-person axes, pickaxes and other tools use a single right-handed grip, including swings, charged attacks and blocking. The left hand remains free for a torch or shield; bows still use both hands.

</details>

## [0.1.55-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.55-dev) · Cave passages and chests

22.12.2026

<details>
<summary>Show changes · 0.1.55-dev</summary>

![Cave passages and chests](screenshots/caves_third_person.jpg)

### Added

- Gameplay settings now let you hide first-person hands and held items. The choice is saved; torch lighting and shooting continue to work normally.
- Cave chests now have a contents window: left-click takes a stack, right-click takes half. Empty wooden and iron-bound chests can be collected intact and placed again with the hammer.

### Changed

- Caves have wider corridors and fissures, higher passage ceilings and larger dungeon doors. The generator checks a wide route into every room for more comfortable third-person exploration.
- All 477 sound effects now use a soft cartoon style, including animals, materials, footsteps, combat, magic and ambience. Villagers use 10 distinct, longer vocal phrases, and ambience loops have smooth joins.

### Fixed

- The cave camera now correctly shifts to the other shoulder or the centre when obstructed. Off-screen cave props no longer submit draw calls, and unused shadow draws are skipped without reducing visual quality.
- First-person arrows now launch from the visible bow instead of the third-person hand. The forearm-to-wrist connection has also been straightened to remove unnatural hand bends.
- First-person hands and weapons sit lower; the bow stays clear of the aiming line, sword and axe swings follow lower arcs, the axe blade faces the target, and eating keeps a neutral forearm pose. Swing trails are shorter and softer.
- First-person view: the draw hand follows the bowstring and arrow, buckets hang by the handle, and the last food portion remains visible until the eating animation ends. Sleeves no longer end inside the frame during swings, and the fishing rod stays visible near walls.
- First-person tools are stowed while swimming and climbing, and the torch frees the hand when using a bow. Switching back to first person clears old weapon trails.
- Opening cave chests no longer collects everything automatically. Partially emptied and collected chests persist in saves and synchronize over LAN, while a full inventory does not lose items.
- Cave chest placement now checks the entire body and open lid, keeping them clear of walls and other chests.
- The tree-chopping minigame keeps receiving clicks when a nearby threat appears. Moving into chopping range and clicking in the same frame no longer triggers an accidental combat attack.
- Wild fallen logs now have rounded voxel trunks, bark, growth rings and patches of moss instead of a boxy greenish model. The hollow stays open for hedgehogs.

### Notes

- The new layout resets older cave interiors, loot and creatures. Discovered entrances and player inventory are preserved. All LAN players need the same game version.

</details>

## [0.1.54-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.54-dev) · Hand poses and camera rotation

20.12.2026

<details>
<summary>Show changes · 0.1.54-dev</summary>

![Hand poses and camera rotation](screenshots/hud.png)

### Fixed

- First-person arms no longer cover the bottom of the screen: forearms with sleeves come in from the bottom-right (and bottom-left) corner, angled toward the item, instead of lying flat along the edges; the hands are normal-sized and no longer overlap the hotbar or the bars — also in wide windows.
- In first person the axe and pickaxe are held with both hands on the handle, one above the other, head up and to the right (before, the left hand floated next to the blade and the handle cut across the whole screen).
- The over-the-shoulder camera in caves orbits around the character again (before, moving the mouse turned it in place like first person and the character drifted out of frame); on the surface the camera no longer clips into cave entrance mounds.

</details>

## [0.1.53-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.53-dev) · First-person view and warnings

20.12.2026

<details>
<summary>Show changes · 0.1.53-dev</summary>

![First-person view and warnings](screenshots/first_person_tools.jpg)

### Added

- First-person view: V switches between over-the-shoulder and first person (smooth transition; works on the surface, in caves and on sky islands). Settings (Gameplay) let you make first person the default and set its field of view.
- In first person you see your own voxel hands — fingers wrapped around the grip, thumb, knuckles and nails, a sleeve cuff from your clothing (leather bracers and gloves with armour) — and a detailed held item (sword with a fuller and wrapped grip, wood grain on handles, plank shield with an iron rim and boss, wrapped torch): separate sword and axe swings, heavy attack charge, block and parry, counterattack, pickaxe mining, bow draw, spell casting, hammer, eating, item switching, torch and shield in the left hand, ladder climbing.
- Threat indicator: an arc around the crosshair shows an enemy winding up an attack outside your view or waiting for its turn behind you (white — blockable, red — unblockable). Works in both views.
- The wand, crystal staff and ancient-wood staff now have their own in-hand models (previously invisible) — in both views.

### Changed

- In first person a dodge kicks the camera sideways / backwards (a forward roll is a quick dip), and getting hit gives it a small shake.
- First-person sword and axe swings now travel in arcs: a wind-up to the side, a fast sweep across the screen with a blade smear, then recovery.

</details>

## [0.1.52-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.52-dev) · Caves and dodging

20.12.2026

<details>
<summary>Show changes · 0.1.52-dev</summary>

![Caves and dodging](screenshots/caves_third_person.jpg)

### Changed

- Space now always jumps (in combat too); dodge is on Alt, or on a side mouse button. The dodge goes where you steer with WASD: forward is a roll, sideways a lunge, no direction a hop back.
- Caves rebuilt: rooms on several levels joined by ramps, new room types (pillared hall, fissure, pool with water or lava, crystal grotto, crypt, colonnade, vault), full walls and ceilings. Walls no longer disappear, the camera stays under the ceiling, and a round see-through cut shows your character through rock.
- Skeletons and the guardian in caves find their way to you around walls and up ramps, hear you nearby and no longer lose you around a corner.
- Caves are brighter: in the dark you can make out the floor, walls and monsters a few metres away, big rooms have more torches, mushrooms and crystals glow stronger, and without a torch in hand there is a faint warm glow around your character. A torch still makes a difference.

### Fixed

- A Leszy woken from its tree no longer stands still: it chases and attacks.
- Cave skeletons no longer jitter in place by dungeon torches: they roam their rooms, notice the player only with line of sight (not through rock) and go to where they last saw you.
- Labels above creatures, villagers, players, grave statues and the sacred statue are now crisp and readable (whole pixels, outline) and fade out with distance instead of shrinking.
- Forward dodge: the character does a quick combat roll (crouch, a tight tuck just above the ground, back up from a crouch) instead of sinking into the ground halfway through.
- In tight cave spots the camera no longer ends up inside your character: it stays at least 2 m behind (higher or over the other shoulder when needed), and rock in front of the lens is cut away.

### Notes

- Old saves: discovered caves stay on the map, but their interiors are new, so chests, ore veins and monsters inside start fresh. Multiplayer needs the same version for every player.

</details>

## [0.1.51-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.51-dev) · Custom engine and sacred statue

20.12.2026

<details>
<summary>Show changes · 0.1.51-dev</summary>

![Custom engine and sacred statue](screenshots/statue.png)

### Added

- New game engine: Kindlewood now runs on its own engine instead of Unity. The game starts faster and runs more smoothly. Saves and settings from the previous version move over automatically.
- Sacred statue: you have to build it within 2 days (build wheel → Statue; 20 stone, 10 wood, 3 torches). While it stands you respawn at your bed, or at the statue if you have no bed. Without the statue there is no respawn, and when every player is dead the game ends and the world is lost.
- Curse: after 2 days without a statue it gets worse every day — hunger and cold drain faster, and monsters are more numerous and stronger. The curse lifts once the statue is built.
- Monster waves: every 3rd night skeletons march straight at the sacred statue. You hear a warning at dusk and the HUD shows where the attack comes from. Repair the statue with E (stone and sticks); a destroyed one can be built again.
- Combat 2.0: attack chains (LMB), heavy attack (hold LMB, breaks guards), block with RMB with a parry window and counter-attack, dodge with Space in combat (Alt always), Tab target lock, stamina, head and back hits, enemy stagger.
- Attack telegraphs: before striking, an enemy flashes white (blockable) or red (dodge it). At most two enemies attack at once; the rest circle and wait.
- Damage numbers above enemies (crits in yellow), can be turned off in settings.
- Building 2.0: just take the hammer. Q or holding RMB opens the build wheel, LMB places right away, dragging adds a row of walls, a floor rectangle or a fence to a plan your character builds by itself. Pieces snap to each other. X dismantles (full refund within 10 s), G moves, Ctrl+Z / Ctrl+Y undo and redo, Shift+1–5 are your recent pieces.
- Sky: clouds drifting with the wind (amount and colour follow the weather), the sun, the moon in its current phase, stars and the Milky Way. Cloud shadows on the ground move with the clouds.
- New character animations: strafing and walking backwards, dodges in every direction, block, parry, hit reactions, wind-up, exhaustion, jumping with landing, climbing ladders and beanstalks, swimming.
- Creature studio (button in the main menu): browse every animal, monster and villager with animations, stats and sound playback, generate new creatures and compare sizes.
- New animal voices: duck, crow, sparrow, tit, deer, moose, panther, spider, centipede, scorpion, snake, rabbit, capybara, mousedeer, camel, lizard, fennec and the cave guardian.
- Female duck — brown and speckled, appears alongside drakes.
- Sounds: taking damage, hunger, thirst, cold, hits on your shield, ladder rungs, dodge whoosh, hits on bone, fur and metal.
- Tamed cats and wolves have a command in the action wheel: “Stay out of fights” or “Help in fights”.

### Changed

- The camera is now always over the shoulder: the mouse turns the camera and the wheel zooms. With a weapon or tool in hand your character faces the crosshair, and chopping, mining, building and spells aim with the crosshair. Settings have mouse sensitivity and invert Y.
- No more auto-attack or lunging at targets — you strike every blow yourself.
- The shield protects against creature attacks: a shield block stops 95% of damage in a wide arc, a weapon block 70%.
- Tamed animals help but don't fight for you: they join once you start, bite less often, stagger enemies more and leave the killing blow to you.
- Wolves chase longer and further (they hear you running, follow your trail and attack as a pack), and give up when you run far away, into water or up high.
- Young animals (wolf cubs, piglets, boar piglets, lambs, calves, chicks, fox kits) have full models with every detail and baby proportions.
- New, more detailed models: cats, fish, birds, sheep, squirrels, capybara, mousedeer, fennec, lizard, camel, panther and moose (with palmate antlers).
- All animal, monster and world sounds were remade — more natural and with several variants.
- Footsteps now follow your feet.
- Distant animals move smoothly, and animals spawn in view and around you — the animal range setting is gone.
- Trees, bushes and plants fade smoothly between detail levels without popping. Plants right next to the camera become see-through.
- Left-side notifications: at most 3 at a time, similar ones merge into one.

### Fixed

- Foam stripes along water edges no longer flicker or vanish.
- The village guard and miner now hold their tools (their hands were empty before).
- The arctic fox, coloured squirrels and the polar bear have heads in their own colours.
- The camel's head and the panther's, fennec's and squirrel's tails no longer float in the air.

### Removed

- The isometric view (angled top-down camera) and the separate build mode.

### Notes

- Multiplayer: both players need the same, new version.

</details>

## [0.1.50-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.50-dev) · Third-person combat and archery

08.12.2026

<details>
<summary>Show changes · 0.1.50-dev</summary>

![Third-person combat and archery](screenshots/combat.jpg)

### Added

- Over-the-shoulder combat view: V switches between the angled camera and a view from behind your character (and back). The mouse turns the camera, a crosshair sits in the middle of the screen, and your swings and shots go where you look.
- Aiming over the shoulder: while drawing a bow or charging a wand / staff you see the flight line, how far the shot will go, and a circle showing how far it can stray to the side.
- Bow drawing: hold LMB to draw further and release to shoot. A full draw shoots further, harder and more accurately. A weak shot drops close and spreads wide.
- The wand and staffs can now be upgraded and repaired at the workbench. Upgrades improve accuracy, and the crystal and ancient wood staffs are more accurate than the wand.
- New mage skill in the tree — Focus (3 ranks, from level 3, next to the class start): staff and wand bolts are 15% more accurate per rank, 24% while standing still.
- Aiming in the top-down view: while drawing a bow or charging a staff, the ground shows a line to the target, two edge lines of the spread (how far the shot can stray sideways), an arc at the end, the distance, the draw bar and a faint arc at maximum range. The stronger the draw and the better your accuracy, the narrower the fan.

### Changed

- Bow accuracy depends on how far you draw, bow upgrades at the workbench and the “Aimed shot” skill in the tree. Arrows spread more while running and less while crouching.
- Arrows (yours and skeletons') now fly along a real arc and drop over distance.
- Top-down bow: a missed arrow lands inside the spread circle shown in the preview.

### Fixed

- The arrow and the aiming line now come from the bow in your hand instead of the middle of the character (bow on the right, aim on the left).

</details>

## [0.1.49-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.49-dev) · Vegetation and wildlife

07.12.2026

<details>
<summary>Show changes · 0.1.49-dev</summary>

![Vegetation and wildlife](screenshots/sky.jpg)

### Added

- A dense carpet of voxel grass blades, from lush green to straw yellow, in patches like a real meadow.
- Forest undergrowth: low shrubs and ferns around tree trunks.
- New bear attack: paw swipes alternating left and right, and sometimes it rears up roaring and slams both paws into the ground (harder, but you can dodge it).

### Changed

- Rebuilt trees: taller trunks with ridged bark and roots at the base, crowns made of several leaf clusters with shade inside and brighter tops.
- Fuller bushes made of leaf clumps.
- Smoother character attacks: wind-up, strike and follow-through with the whole body (step, hip twist, bent knees); the sword combo cuts from the right, then from the left, and the overhead strike has a clear wind-up.
- The skeleton warrior clearly telegraphs its slash (lean-back wind-up, a moment of tension), then cuts with a lunge.
- Wolves crouch and leap forward on their front paws when attacking, boars toss their heads.
- New look for bears (brown, black, polar): shoulder hump, shaggy fur with grizzled tips, neck ruff, snout with fangs and an opening jaw, claws and paw pads.
- New look for skeletons: separate ribs with gaps, a skull with glowing eye sockets and a chattering jaw, tattered clothes. The warrior has a rusty sword, a cracked shield and a leather pauldron, the archer a hood and quiver, the armored one chainmail and a nasal helmet, and the underground guardian black armor with gold, a horned helmet, a cape and a two-handed sword (it parries with it).

</details>

## [0.1.48-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.48-dev) · Performance improvements

06.12.2026

<details>
<summary>Show changes · 0.1.48-dev</summary>

![Performance improvements](screenshots/building.jpg)

### Changed

- Performance: the game runs noticeably faster, especially in villages and forests — interface text is drawn in one call instead of letter by letter, plants, trees and items on the ground are processed in portions, and the game creates half as much temporary memory (fewer short hitches). Looks and behaviour are unchanged.

### Fixed

- Smoothness: the brief hitches every fraction of a second in areas with many plants and trees (village fields, forests) are gone — the game now spreads that work across frames.
- Fallen logs (birch, spruce and tropical) no longer flutter in the wind like bushes.

</details>

## [0.1.47-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.47-dev) · Interface and translations

06.12.2026

<details>
<summary>Show changes · 0.1.47-dev</summary>

![Interface and translations](screenshots/interface_workshop.jpg)

### Fixed

- The bars at the bottom of the screen (health, energy, experience, abilities) no longer cover the journal, inventory or other windows — the HUD always stays beneath them.
- English version: the journal (title, tabs, hints), the day and season panel, moon phases, weather, cave names, dawn / night / weather / season messages and the save descriptions in the menu are now translated.

</details>

## [0.1.46-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.46-dev) · Classes, magic and skills

06.12.2026

<details>
<summary>Show changes · 0.1.46-dev</summary>

![Classes, magic and skills](screenshots/skills.png)

### Added

- Character classes: Warrior, Archer, Mage and Hunter — chosen once, the first time you enter a world (old saves and servers too). Each class has a free bonus and a starting weapon (the mage — a wand).
- Experience and levels (up to 30): XP for defeated creatures, felled trees, fish, ore, discovered caves and creatures, crafting and building. Each level gives a skill point (two every 5 levels).
- Character window (K) with a skill tree: four sides — one per class — and a ring of shared traits. Fields are bought one by one next to the ones you own; other classes' skills must be reached. Includes health, energy, energy recovery, speed, melee and bow damage, slower hunger and cheaper shield blocks.
- Other players show their class and level above their heads.
- Experience bar above the health bars: class icon, level, progress to the next level (XP / XP) and unspent skill points (K).
- Active abilities on Z, F, B and an ultimate on R (assign them in the character window, K): warrior — charge, whirlwind, battle cry (monsters attack you), and from level 20 undying or earthquake; archer — arrow rain or doom arrow; hunter — instinct (shows nearby animals), call of the wild (3 helper wolves) or predator's eye (the marked target takes ×1.5).
- Mage spells: fireball, wall of fire, ice bolt, freeze (ice slows enemies and freezes water into a bridge), ice armour, heal, orb of light (burns skeletons), recall home, and from level 20 meteor or storm. Spells cost mana (a bar next to the ability bar).
- Mage wand and staffs: LMB — a free mana bolt, hold for a second — a charged bolt (×2.5, 10 mana). Wand (stick + crystal), ancient wood staff (stronger, faster mana) and crystal staff (strongest, cheaper spells). Lily tea restores 40 mana.
- Crystal of oblivion (3 crystals + a lily flower): refunds all skill points in the character window (K).
- New passive skills: the archer's aimed shot and weak spot (×2 crits), dodge (farther, cheaper), and the hunter's quiet step, camouflage near bushes and surprise strike.
- Special abilities (8), earned through deeds instead of points: Blessing of the forest (the Leszy), Spore cloud (the Grzybiec in winter, key N), Guardian's seal (the underground guardian), Lightness of clouds (chests on 3 sky islands), Blood frenzy (surviving a blood moon), Friend of the village (trading in 3 villages — better prices, and village guards run to help you), Lord of beasts (5 tamed kinds) and Wanderer (4 biomes and 5 cave styles). Only one works at a time.
- The Szeptucha — a herbalist in a hut at the edge of every village (with a herb-drying rack outside). She awakens an earned special ability: the first choice is free, every change costs a gift (2 honeycombs, or a lily flower and a dried mushroom). She trades lily tea, lily flowers, dried mushrooms and the Crystal of oblivion.
- Journal: a new "Abilities" tab describing every special ability, how to earn it and your progress.
- Hunter traps: the snare (catches small animals) and the bear trap (wounds and holds bigger creatures and monsters). Place it, wait, then E to re-arm it or pick it up.
- Archer special arrows: fire (sets targets alight, double damage to the Leszy), piercing (always hits, extra damage to armoured creatures) and net (holds and slows). The bow takes the first special arrows from the hotbar.
- Every skill-tree node now works — including the warrior's steadfastness and second wind, inspiration (a bonus for players nearby), faster bow draw, the mage's ember, scent and forest reading (animals, burrows and wild hives on the map), the hunter's animal friend and pack, and herbalism (food heals more).

### Changed

- New mouse controls: the cursor is always visible. Hold and drag RMB to turn the camera; click RMB on a spot to walk there, or on a creature to target it and approach. LMB attacks and performs actions, turning your character towards the cursor. Clicking a hotbar slot selects the item. First-person view (V) works as before.
- Shield block: X or the side mouse button (in first person also RMB).
- RMB click-to-move takes the shortest path — around trees, bushes, rocks, houses, fences and water — and shows it on the ground (dots from your character to the target, red for creatures) with a destination marker. A fleeing creature is chased until you reach it, with the path updated as it moves. After reaching it your character stays with the creature and follows again when it moves away.
- Experience is now granted in smaller amounts: ore by type (coal least, crystal most), trees by hardness and size, hits in combat, defeated creatures by strength, a lot for bosses (Leszy, Krzaczor), and a little for crafting, building and fishing.
- Ultimates (level 20) can be reached from the end of any branch of your class.

### Fixed

- Felled trees (especially palms and tropical trees) no longer sway in the wind while lying on the ground.
- NPCs no longer walk through each other — they step apart when they overlap.
- Walking into a cave without pressing E no longer throws you straight back to the surface (black screen).
- The cursor no longer disappears after closing a window (F6, inventory, crafting, journal, map).
- Right-clicking a tamed animal (cat, wolf) never makes it an attack target — your character walks up and selects it for the action wheel.
- Sprint (Shift) now also works while moving with a right-click.
- In combat LMB no longer chops trees, mines or gathers by accident — for a few seconds after a hit, a shot, taking damage, or while a monster is close.
- Multiplayer: spell and ability effects (missiles, fire, ice, meteor, storm, recall) are now visible to all players, not only the caster.
- Multiplayer: quiet step and camouflage now work for joined players, not only the host.
- In the character window the special-abilities text no longer overlaps the hint bar.

</details>

[← Wiki](README.md)　·　[GitHub Releases](https://github.com/damian5602/kindlewood/releases)
