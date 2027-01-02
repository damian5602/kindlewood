[Kindlewood](../README.md)　·　[Changelog](../CHANGELOG.md)　·　[Polski](controls.pl.md)　·　[Download](https://github.com/damian5602/kindlewood/releases/latest)

# Controls and settings

![Controls and settings](../screenshots/hud.png)

## Controls

| Key | Action |
|---|---|
| W A S D | move (relative to the camera) · Shift — sprint · Space — jump / swim up · Alt (or a side mouse button) — dodge · Ctrl — crouch (dive in water) |
| Mouse | turn the camera · wheel — zoom · aim with the crosshair in the middle of the screen |
| V | first-person view ↔ over the shoulder (hands and held item visible in first person) |
| Left mouse | attack (hold — heavy attack) · use the item in your hand (chop, mine, fish, plant, eat, shoot) |
| Right mouse | block with a weapon or shield. Press just before a hit to parry, then LMB to counter |
| Hammer in hand | Q or hold RMB — build wheel · LMB — place, drag — plan · X — dismantle · G — move · Ctrl+Z / Ctrl+Y — undo / redo |
| E | interact (pick up, drink, talk, open, add wood to the fire, repair the statue) · hold E — action wheel (pets) |
| 1–8 | hotbar · T — torch · Q — shield (left hand) · Tab — target lock |
| I · C · K · M · F1 | inventory · crafting · character and skill tree · map · journal |
| Z · F · B · R | class abilities · H — house mode (rooms and residents) · R at a campfire — cooking |
| Enter | chat (multiplayer) · G (hold) — emotes |
| F2 · F5 · F8 · F9 · Esc | photo mode · performance info · save · load last save · pause |

Mouse sensitivity, invert Y, first person as the default view and its field of view are in the settings. An arc around the crosshair warns about an enemy attacking from outside your view (white — block, red — dodge).

When a chest stands beside a workbench, **E** opens the closer one. Turn off **Show E prompt for cats** in Settings to hide the hint and keep the action wheel.

## Languages and translations

The game uses your system language (Polish or English). You can change it in
*Settings → Gameplay → Language*.

Translations are plain text files in `Assets/StreamingAssets/lang` (next to `Kindlewood.exe`):
`pl.lang`, `en.lang` and `example.lang` — a template with a short description of the format.
To add a language, copy `example.lang`, name it with a language code (for example `de.lang`),
set `"Lang"` to the language name and translate the texts on the right side.

```json
{
  "Lang": "Deutsch",
  "New_game": "Neues Spiel",
  "Load_game": "Spiel laden"
}
```

Missing texts fall back to English. The translation is still in progress — some parts of the game are only in Polish for now.

**F6 → Building** lets solo players and hosts build without materials. Hold **E** at a [ballista or gate hammer](defenses.md) to prepare it.

---

[← Creature Studio](studio.md)　·　[Player wiki](../README.md)　·　[The first two days →](first-days.md)
