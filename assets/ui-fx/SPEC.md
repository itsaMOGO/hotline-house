# UI, weapons, blood and corpse sprites

Assets for a single-map Hotline Miami-style house shooter with a pistol-carrying cop.
Run python3 gen_uifx.py to regenerate everything with Pillow. Sprites use exact palette colors, binary transparency and no anti-aliasing.

## Files and conventions

- Native transparent sheets: fx.png, corpses.png, corpse_blood.png, ui_hearts.png, ui_font.png, weapons.png.
- Labelled sheet previews are nearest-neighbor 8x on #0D0221.
- fx_preview.gif: 12 frames at 6x, 120 ms each, slowed for viewing.
- corpse_scene.png and hud_composite.png: native example compositions; corresponding _preview files are 8x.
- atlas.json: exact frame rectangles, anchors, muzzle positions and animation timings.
- Coordinates start at the top-left. Mixed-size sheets begin a new row when the cell size changes. Use atlas.json to extract frames.

## Palette

| Hex | Purpose |
|---|---|
| #0D0221 | Core: void outline, shadows and background. |
| #2B0F54 | Core: deep violet UI panels and brute trousers. |
| #FF2A6D | Core: player, health and UI. |
| #F9F002 | Core: alerts, gunner sunglasses and muzzle flashes. |
| #B3001B | Core: blood and gibs. |
| #F4F1EA | Extra: highlights, muzzle-flash core, hit flash; matches player white. |
| #8A8694 | Extra: light metal for weapons; matches player gunmetal. |
| #4A4656 | Extra: dark metal shading and dust; matches player gunmetal shadow. |
| #8A5230 | Extra: wooden weapon parts and splinters; matches player wood. |
| #C9A36B | Extra: lit wood for shell casings and splinters; matches player trench-coat tan. |
| #E9E4F2 | Extra: Off-white enemy suit and brute tank top. Matches existing enemies. |
| #B3A8CF | Extra: Violet-tinted shadow on white enemy clothing. Matches existing enemies. |
| #34303F | Extra: Gunner black-suit base. Matches existing enemies. |
| #4E495C | Extra: Gunner black-suit highlight. Matches existing enemies. |
| #1C1826 | Extra: Enemy hair, shoes, pistols and pupils. Matches existing enemies. |
| #4A4166 | Extra: Rusher trousers. Matches existing enemies. |
| #E3A878 | Extra: Enemy skin. Matches existing enemies. |
| #B87850 | Extra: Enemy skin shadow. Matches existing enemies. |
| #3B2418 | Extra: Rusher hair. Matches existing enemies. |
| #A9A3BC | Extra: Rusher pipe metal. Matches existing enemies. |
| #6E0012 | Extra: Dark blood around pools and inside wounds. Matches existing enemies. |
| #E23A3A | Extra: Fresh wound red. Matches existing enemies. |

## Blood, effects and corpses

Draw blood pools, splatter decals, trails and drag marks on the floor, below corpses and living characters. Small splatters use 16x16 cells, medium splatters 24x24, and large splatters 32x32. Directional sprays point right (+x). blood_spray_wall is intended for wall surfaces.

The straight drag mark is 32x16 and can repeat horizontally. The blood droplet trail can also repeat horizontally. Door-kick dust and splinters animate through frames 0, 1 and 2; door_splinters_floor is a persistent aftermath decal.

Muzzle flashes and bullet tracers point right. Muzzle flash plays 0, 1, 2 at 35, 45 and 55 ms, then disappears. Align flash anchor (2,7) with the weapon muzzle. Hit sparks contain two frames.

corpses.png contains nine 24x24 sprites. Rows are rusher, gunner and brute; columns are headshot, face-down and slumped against wall. Colors and one-pixel #0D0221 outlines match the existing enemy sheets. Corpses share the enemy pivot (12,22): place a corpse at the same cell origin as the living enemy when it dies. Mirror horizontally if desired.

Slumped corpses assume a wall along the north/top edge, with the body sitting just below it. Rotate in quarter turns for other walls. Face-down corpses show the back of the head and torso.

corpse_blood.png contains independent pools. Draw the pool first, then any corpse on top. The 24x24 pools align directly with the corpse cell. Offset the 32x32 large pool by (-4,-4) relative to that cell. pool_head is concentrated on the left for headshot corpses; pool_slumped is concentrated toward the bottom.

## UI

Health icons are 11x10: full, half and empty magenta hearts with void outlines, plus white hit-flash and cracked-heart frames. Damage playback: 80 ms white flash, 80 ms crack, then updated health.

Ammo glyphs are 3x5 white pixels with a 4-pixel advance. Replace white to recolor them. Combo and score glyphs are bold 14x18 characters with a 14-pixel advance. Combo is white/magenta; score is yellow/magenta.

The magenta crosshair has two 16x16 pulse frames and cursor hotspot (7,7). Alternate every 300 ms. The alert is a yellow exclamation mark.

## Weapons

Pistol, pipe and optional shotgun each have a 16x16 held sprite and a 16x16 floor-drop sprite. Floor drops have plain void outlines, with no cyan glints or glow. All face right.

Held-weapon anchors identify the grip; muzzle identifies the barrel end or pipe tip. Suggested hand position on the right-facing 24x24 cop is (16,16). Subtract the grip anchor from the hand position to place the weapon. Disable Canvas image smoothing before drawing or rotating sprites.

~~~js
ctx.imageSmoothingEnabled = false;
const f = atlas.weapons.frames.held_pistol;
ctx.drawImage(weaponsImage, f.x, f.y, f.w, f.h,
  handX - f.anchor[0], handY - f.anchor[1], f.w, f.h);
~~~

## Frame tables

### fx.png (128x120)

| # | Frame | x | y | Size | Anchor | Extra |
|---:|---|---:|---:|---|---|---|
| 0 | blood_small_0 | 0 | 0 | 16x16 | (8, 8) | floor |
| 1 | blood_small_1 | 16 | 0 | 16x16 | (8, 8) | floor |
| 2 | blood_spray_small | 32 | 0 | 16x16 | (4, 8) | faces right, floor |
| 3 | blood_trail_drops | 48 | 0 | 16x16 | (8, 8) | floor |
| 4 | blood_trail_footprints | 64 | 0 | 16x16 | (8, 8) | floor |
| 5 | blood_trail_smear | 80 | 0 | 16x16 | (8, 8) | floor |
| 6 | blood_trail_drips_diagonal | 96 | 0 | 16x16 | (8, 8) | floor |
| 7 | gib_0 | 112 | 0 | 16x16 | (8, 8) |  |
| 8 | gib_1 | 0 | 16 | 16x16 | (8, 8) |  |
| 9 | gib_2 | 16 | 16 | 16x16 | (8, 8) |  |
| 10 | gib_bone | 32 | 16 | 16x16 | (8, 8) |  |
| 11 | gib_small | 48 | 16 | 16x16 | (8, 8) |  |
| 12 | muzzle_0 | 64 | 16 | 16x16 | (2, 7) | 35 ms, faces right |
| 13 | muzzle_1 | 80 | 16 | 16x16 | (2, 7) | 45 ms, faces right |
| 14 | muzzle_2 | 96 | 16 | 16x16 | (2, 7) | 55 ms, faces right |
| 15 | bullet_tracer | 112 | 16 | 16x16 | (13, 7) | faces right |
| 16 | shell_casing | 0 | 32 | 16x16 | (8, 8) |  |
| 17 | shell_casing_side | 16 | 32 | 16x16 | (8, 8) |  |
| 18 | hit_spark_0 | 32 | 32 | 16x16 | (7, 7) | 45 ms |
| 19 | hit_spark_1 | 48 | 32 | 16x16 | (7, 7) | 65 ms |
| 20 | door_dust_0 | 64 | 32 | 16x16 | (8, 8) | 50 ms |
| 21 | door_dust_1 | 80 | 32 | 16x16 | (8, 8) | 80 ms |
| 22 | door_dust_2 | 96 | 32 | 16x16 | (8, 8) | 110 ms |
| 23 | door_splinters_floor | 112 | 32 | 16x16 | (8, 8) | floor |
| 24 | blood_drag_straight | 0 | 48 | 32x16 | (16, 8) | floor |
| 25 | blood_drag_curved | 32 | 48 | 32x16 | (16, 8) | floor |
| 26 | blood_medium_0 | 0 | 64 | 24x24 | (12, 12) | floor |
| 27 | blood_medium_1 | 24 | 64 | 24x24 | (12, 12) | floor |
| 28 | blood_spray_large | 0 | 88 | 32x32 | (9, 16) | faces right, floor |
| 29 | blood_large_0 | 32 | 88 | 32x32 | (16, 16) | floor |
| 30 | blood_large_1 | 64 | 88 | 32x32 | (16, 16) | floor |
| 31 | blood_spray_wall | 96 | 88 | 32x32 | (16, 8) | wall |

### corpses.png (72x72)

| # | Frame | x | y | Size | Anchor | Extra |
|---:|---|---:|---:|---|---|---|
| 0 | rusher_headshot | 0 | 0 | 24x24 | (12, 22) |  |
| 1 | rusher_facedown | 24 | 0 | 24x24 | (12, 22) |  |
| 2 | rusher_slumped | 48 | 0 | 24x24 | (12, 22) | wall to north |
| 3 | gunner_headshot | 0 | 24 | 24x24 | (12, 22) |  |
| 4 | gunner_facedown | 24 | 24 | 24x24 | (12, 22) |  |
| 5 | gunner_slumped | 48 | 24 | 24x24 | (12, 22) | wall to north |
| 6 | brute_headshot | 0 | 48 | 24x24 | (12, 22) |  |
| 7 | brute_facedown | 24 | 48 | 24x24 | (12, 22) |  |
| 8 | brute_slumped | 48 | 48 | 24x24 | (12, 22) | wall to north |

### corpse_blood.png (72x80)

| # | Frame | x | y | Size | Anchor | Extra |
|---:|---|---:|---:|---|---|---|
| 0 | pool_small | 0 | 0 | 24x24 | (12, 22) | floor |
| 1 | pool_medium | 24 | 0 | 24x24 | (12, 22) | floor |
| 2 | pool_head | 48 | 0 | 24x24 | (12, 22) | floor |
| 3 | pool_slumped | 0 | 24 | 24x24 | (12, 22) | floor |
| 4 | pool_large | 0 | 48 | 32x32 | (16, 26) | floor |

### ui_hearts.png (44x20)

| # | Frame | x | y | Size | Anchor | Extra |
|---:|---|---:|---:|---|---|---|
| 0 | heart_full | 0 | 0 | 11x10 | (5, 5) |  |
| 1 | heart_half | 11 | 0 | 11x10 | (5, 5) |  |
| 2 | heart_empty | 22 | 0 | 11x10 | (5, 5) |  |
| 3 | heart_hit_flash | 33 | 0 | 11x10 | (5, 5) | 80 ms |
| 4 | heart_hit_crack | 0 | 10 | 11x10 | (5, 5) | 80 ms |

### ui_font.png (140x80)

| # | Frame | x | y | Size | Anchor | Extra |
|---:|---|---:|---:|---|---|---|
| 0 | ammo_0 | 0 | 0 | 3x5 | - | advance 4 |
| 1 | ammo_1 | 3 | 0 | 3x5 | - | advance 4 |
| 2 | ammo_2 | 6 | 0 | 3x5 | - | advance 4 |
| 3 | ammo_3 | 9 | 0 | 3x5 | - | advance 4 |
| 4 | ammo_4 | 12 | 0 | 3x5 | - | advance 4 |
| 5 | ammo_5 | 15 | 0 | 3x5 | - | advance 4 |
| 6 | ammo_6 | 18 | 0 | 3x5 | - | advance 4 |
| 7 | ammo_7 | 21 | 0 | 3x5 | - | advance 4 |
| 8 | ammo_8 | 24 | 0 | 3x5 | - | advance 4 |
| 9 | ammo_9 | 27 | 0 | 3x5 | - | advance 4 |
| 10 | ammo_slash | 0 | 5 | 3x5 | - | advance 4 |
| 11 | ammo_minus | 3 | 5 | 3x5 | - | advance 4 |
| 12 | ammo_colon | 6 | 5 | 3x5 | - | advance 4 |
| 13 | ammo_exclaim | 9 | 5 | 3x5 | - | advance 4 |
| 14 | ammo_multiply | 12 | 5 | 3x5 | - | advance 4 |
| 15 | ammo_plus | 15 | 5 | 3x5 | - | advance 4 |
| 16 | combo_0 | 0 | 10 | 14x18 | - | advance 14 |
| 17 | combo_1 | 14 | 10 | 14x18 | - | advance 14 |
| 18 | combo_2 | 28 | 10 | 14x18 | - | advance 14 |
| 19 | combo_3 | 42 | 10 | 14x18 | - | advance 14 |
| 20 | combo_4 | 56 | 10 | 14x18 | - | advance 14 |
| 21 | combo_5 | 70 | 10 | 14x18 | - | advance 14 |
| 22 | combo_6 | 84 | 10 | 14x18 | - | advance 14 |
| 23 | combo_7 | 98 | 10 | 14x18 | - | advance 14 |
| 24 | combo_8 | 112 | 10 | 14x18 | - | advance 14 |
| 25 | combo_9 | 126 | 10 | 14x18 | - | advance 14 |
| 26 | score_0 | 0 | 28 | 14x18 | - | advance 14 |
| 27 | score_1 | 14 | 28 | 14x18 | - | advance 14 |
| 28 | score_2 | 28 | 28 | 14x18 | - | advance 14 |
| 29 | score_3 | 42 | 28 | 14x18 | - | advance 14 |
| 30 | score_4 | 56 | 28 | 14x18 | - | advance 14 |
| 31 | score_5 | 70 | 28 | 14x18 | - | advance 14 |
| 32 | score_6 | 84 | 28 | 14x18 | - | advance 14 |
| 33 | score_7 | 98 | 28 | 14x18 | - | advance 14 |
| 34 | score_8 | 112 | 28 | 14x18 | - | advance 14 |
| 35 | score_9 | 126 | 28 | 14x18 | - | advance 14 |
| 36 | combo_multiply | 0 | 46 | 14x18 | - | advance 14 |
| 37 | combo_plus | 14 | 46 | 14x18 | - | advance 14 |
| 38 | combo_exclaim | 28 | 46 | 14x18 | - | advance 14 |
| 39 | crosshair_0 | 0 | 64 | 16x16 | (7, 7) | 300 ms |
| 40 | crosshair_1 | 16 | 64 | 16x16 | (7, 7) | 300 ms |
| 41 | alert | 32 | 64 | 16x16 | (5, 14) |  |
| 42 | ammo_icon | 48 | 64 | 16x16 | (8, 8) |  |

### weapons.png (96x16)

| # | Frame | x | y | Size | Anchor | Extra |
|---:|---|---:|---:|---|---|---|
| 0 | held_pistol | 0 | 0 | 16x16 | (4, 9) | muzzle (12, 6), faces right |
| 1 | held_pipe | 16 | 0 | 16x16 | (2, 7) | muzzle (13, 7), faces right |
| 2 | held_shotgun | 32 | 0 | 16x16 | (5, 7) | muzzle (14, 6), faces right |
| 3 | drop_pistol | 48 | 0 | 16x16 | (8, 12) | faces right |
| 4 | drop_pipe | 64 | 0 | 16x16 | (8, 12) | faces right |
| 5 | drop_shotgun | 80 | 0 | 16x16 | (8, 12) | faces right |
