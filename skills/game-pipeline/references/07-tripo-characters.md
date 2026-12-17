# Tripo AI characters and weapons on the procedural rig

When the procedural (Blender-code) characters look too crude, keep their rig and animations and give them
Tripo AI bodies and weapons through the Tripo MCP server. The game code does not change: node, bone and
animation names stay the same. Worked example: Alchemists of Prague (6 fighters + 10 weapons, one session).

## 1. Generate (Tripo MCP)

- **Body**: `tripo_text_to_model`, family `hd`, `v3.5-…`, `texture: true`, `pbr: true`, `face_limit` 12–20k
  (hero up to 20k, crowds 12–14k). Prompt: full-body game character, the design-doc description, and
  **"Standing in an A-pose: arms straight, angled about 35 degrees away from the body, empty open hands, feet
  shoulder-width apart"**. Negative: every weapon/prop the character holds, `T-pose, pedestal, base, multiple characters`.
  Held items must be separate meshes so the game can swap them; never let them fuse into the body.
- **Rig**: `tripo_rig_model` with `topology: biped`, `spec: mixamo` → 66 `mixamorig:*` bones, weights fitted to the mesh.
- **Weapons**: one `text_to_model` per prop, `face_limit` 2–3k, "standing perfectly vertical, point/head up,
  pommel at the bottom, flat side facing the camera, single object, no stand". Negative `broken, separate pieces`.
  Held items (basket, bowl, book, purse, doll, pole): same, "standing upright … single object, no stand".
  Tripo may still lay a book flat or tilt a pole: `weapons.json` takes `{"file": "p_book", "rot": [90, 0, 0]}`, and the
  script stands a diagonal long prop up by itself. Very thin poles come back in dozens of pieces with a flat backdrop
  card; the script keeps only the thin parts on the pole's axis (old prop elongation > 20).
  Look at every weapon before using it: Tripo sometimes makes a snapped blade or odd proportions — regenerate with
  explicit proportions ("blade three quarters of the length, short one-hand grip").
- **Export**: `tripo_export_model` glb (`texture_size` 2048 hero / 1024 others), then `tripo_get_model_export` and
  `curl` the signed URL into `blender/tripo/` (`<name>_rigged.glb`, `weapons/<w>.glb`). The GLB uses
  EXT_meshopt_compression; Blender 4.2+ imports it. Tripo bodies and props face **+X** in Blender.
- Tasks take ~1 min (bodies), ~20 s (rig), ~10 s (export). Submit a few at once, poll `tripo_get_model_task`.

## 2. Reskin in Blender: `scripts/tripo_reskin.py`

```
blender -b --factory-startup -P tripo_reskin.py -- <name> <name>_rigged.glb --height 1.80 --tex 2048 --preview
```

Copy it into the game's `blender/scripts/`, adjust `BONES` if your rig differs. What it does:

1. Copies the procedural `assets/characters/<name>.gltf` to `assets/characters_orig/` (with `.gdignore`)
   whenever the current file is not a Tripo one yet; that copy is the source of the rig, animations and props.
2. Imports the Tripo body, turns it to face −Y, scales it to `--height`, feet on the ground.
3. Folds the Mixamo bones into the game rig: Spine→spine, Spine1 merged into spine, Spine2→chest, fingers→hand,
   toes→foot, …; vertex weights of removed bones are added to their owner; a `root` bone is added under hips.
4. Aims upper arm/forearm/hand/thigh/shin along the game rig's rest directions (feet kept flat), applies that
   pose to the mesh and as the new rest pose — so an A- or T-pose body gets the game's arms-down rest.
5. Retargets every action: per bone, armature-space rotation delta from rest (`R_src_pose · R_src_rest⁻¹`) applied
   to the new rest; root/hips translation scaled by the hip-height ratio. Pushed to NLA tracks with the old names.
6. Props from `blender/tripo/weapons.json` (`{"<character>": {"WEAPON_sword": "w_sword", …}}`) replace the old
   `WEAPON_*`/`HELD_*` meshes: long items get the old one's length, PCA axis, tip direction (end farther from the
   grip bone) and grip at the same fraction of the length; axe/halberd edge side matched by skewness;
   shields get the old centre, outward normal, size and world-up. Compact items (old elongation < 2.2: basket,
   bowl, book, purse) are fitted in the first idle frame, where the character holds them upright — in the rest pose
   they are turned with the hand — taking the old item's box centre and size, then moved back with the hand.
   Textures go to 512 px.
7. Exports glTF separate (textures `<name>_tripo_*.jpg` in `assets/textures/`), saves
   `blender/tripo/<name>_reskin.blend` (gitignore it) and, with `--preview`, a strip
   `renders/previews/char_<name>_tripo.png` (rest, idle, walk, run, attack, hit, death).

## 3. Check

- Look at the preview strip of every character: deformation in walk/run/attack, the weapon in the hand,
  the shield on the forearm, death on the ground. Render each swappable weapon in the hand too.
- `godot --headless --path . --import`, then the autotest. Godot `generate_lods` handles the higher poly counts.
- Document the step in the README rebuild order: after `build_characters.py`, which writes the procedural ones.

## 4. Portraits and crowds

- Pre-rendered portraits of the old models (dialog, trade windows) must be redone too: `scripts/tripo_portraits.py`
  opens `<name>_reskin.blend` and renders the first idle frame with the game's preview scene (it uses the project's
  `lib_geo`/`lib_render`; adapt the imports). Search the game code for `portraits/` to find them.
- Crowds (townsfolk, children): same pipeline, `face_limit` 10–12k, textures 1K. Children work with the same rig:
  give the real height (`--height 1.32`) and "child proportions" in the prompt.
