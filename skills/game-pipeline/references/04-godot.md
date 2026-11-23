# 04 — Godot 4: the game

The Godot project lives in the repo root; Blender output is used in place (`res://assets/...`).

## Architecture

- **The level is built at runtime from JSON** (`world.gd` reads `*_layout.json` and
  `*_population.json`): instances glTF scenes, wires `INT_*`/`MARK_*` nodes to gameplay, spawns
  NPCs and opponents by schedule or trigger. A rebuilt level in Blender appears in the game with no
  scene editing. Show a loading screen.
- Scripts (all GDScript), adapt names to the game:

| Script | Role |
|---|---|
| `game.gd` (autoload) | state, item/upgrade tables, save/load, settings, input map built in code |
| `sfx.gd` (autoload) | sounds, music, ambience per mood |
| `world.gd` | level build, schedules/waves, interactables, UI flow, debug flags |
| `mood.gd` (e.g. `day_night.gd`) | sun/sky/fog/lights from the Task 3 lighting presets |
| `player.gd` | controller, camera, the player's verbs |
| `enemy.gd`, `npc.gd` (+ `vehicle.gd`...) | opponent AI per type, background NPCs |
| `ui/ui_kit.gd` + `ui/*.gd` | UI built in code from one kit |
| `ui/touch_controls.gd` | phone controls (floating stick, look drag, action buttons) |
| `quests.gd` (autoload) + `ui/dialog_ui.gd` | named NPCs, quest data and state, dialogue window |
| `autotest.gd`, `quest_probe.gd`, `shot_tour.gd` | self-test, all-quests playthrough, screenshot tours |

- **UI as code, not .tscn**: one `UiKit` (theme, panel and frame styles, heading and body fonts) used
  by every screen. The title screen can be the painted concept art itself with invisible buttons over
  the painted menu items. Check that fonts cover every UI language.
- **Animations** from glTF via AnimationPlayer; loop flags set in code; playback speed scaled to
  movement speed so feet don't slide.
- **Stream characters** in a radius around the player (e.g. spawn < 105 m, despawn > 150 m) to keep
  big levels fast, especially on web/mobile.
- Simple AI without a navmesh is enough at first: move toward the target, slide sideways around
  obstacles; add NavigationRegion3D when opponents get stuck or levels get complex.
- Water: a plane with a procedural shader (normals only, no screen reads) works on all renderers.
- **Quests as data** (`quests.gd` autoload): named NPCs take the place of ordinary population entries
  (`replaces: "<population id>"`, keeping route, role and stall, so a trader still trades), and each quest is a list
  of stages — `talk`, `deliver` (topic appears only while you carry the items), `kill` (by kind/district, or the
  stage's own `spawn` outdoors or inside a `house`), `pickup`, plus a counter like "throw 3 enemies". The current
  stage drives everything the player sees: the HUD tracker with progress and distance, a gold marker on the
  compass, quest markers on the map, `!`/`?` Label3D over heads, the journal page, the dialogue topics.
  Dialogue is one window (lines one by one, then numbered topics, keys 1–9 + click/tap), Gothic style, text only.
- **Validate every quest position against the reachability grid** (the `--reach` probe's `reach.bin`) before using
  it: doors, river banks and NPCs exported on unreachable cells are common; pick the nearest open cell.
- **A quest playthrough probe** (`-- --quest-run`, headless): teleports to every giver and target, picks the topics
  through the same API the dialogue window uses, enters houses, kills the stage's foes, picks up items, and checks
  each spawned foe stands on the ground. It catches wrong ids and unreachable spots that the normal autotest never
  touches. It is slow (streaming at every jump), give it 30+ minutes of timeout for ~20 quests.
- Map screen: an image plus the world X/Z rectangle it covers (`map.rect` in the layout JSON); the
  player marker is placed with that mapping and rotated to the player's facing. See 05 for repainting
  the map from the real layout.

## Debug flags (pass after `--`)

- `--autotest`: plays through the core loop and every system — movement, the main verbs, each
  interactable kind, UI screens, progression/shop, mood switch, save/load, failure, pause, settings,
  menu — and writes `renders/game/*.png` and `autotest.log` (lines prefixed `AUTOTEST`). Run after
  every gameplay change; make it work in exported builds too.
- `--tour x,z,yaw[,pitch[,y]] ...`: screenshots at given spots; `cam,px,py,pz,tx,ty,tz` for a free
  camera; `map,x,z,yaw[,y]` shoots the map screen with the player marker at that spot.
- `--touch`: force phone controls on desktop. `--layout <level>`: load a single level or area.
- Optional: `--perf`, `--reach` (reachability grid), `--cinematic` (scripted trailer camera recorded with
  `--write-movie`).

Run: `godot --path . scenes/game.tscn -- --autotest` (keep `--quit-after N` on long runs so a script
error can't leave it running). After adding new image files run `godot --headless --path . --import`
before testing, or `load()` returns null.

## Exports

Presets in `export_presets.cfg`: `Windows Desktop`, `Web`, `Android`.
- Web and Android use the **Compatibility** renderer; textures S3TC + ETC2; APK arm64, debug-signed.
- Include only the JSON the game loads (`include_filter`).
- Touch controls switch on automatically on phones and after the first touch.

```
godot --headless --path . --export-release "Windows Desktop" build/windows/<Game>.exe
godot --headless --path . --export-release "Web" build/web/index.html
godot --headless --path . --export-debug "Android" build/android/<Game>.apk
```

## Known traps

- `--check-only` reports false errors about autoloads; the real check is the autotest.
- Lambdas holding freed NPCs flood errors: disconnect or check `is_instance_valid`.
- Imported light energy far too high → fix the Blender export (RAW, 1/30), not Godot.
- Screen-space AA isn't available in Compatibility: a harmless warning on web.
