# Environment art spec — Hotline Miami style house shooter

Pure top-down Hotline Miami style single-map house shooter. The Binding of Isaac drawer-loot concept is dropped: dressers and drawers are plain furniture, with no cyan glints and no looted state.

All art is drawn pixel by pixel with Python + Pillow, with no anti-aliasing:
- `gen_env.py` makes the floors, walls, furniture, and room mockup.
- `gen_doors.py` makes the door set.

Both write into this folder. Grid: **16x16** tiles. Characters use 24x24 cells with a 1px `#0D0221` outline (see `../player`, `../enemies`), and every prop and door here uses the same `#0D0221` outline.

## Files

| File | Size | Contents |
|---|---|---|
| **`doors.png`** | 160x128 | **Door set**: 5 cols x 4 rows of 32x32 cells (layout below) |
| **`doors_preview_x8.png`** | 1376x1224 | Labelled x8 preview; yellow cross = hinge pivot |
| `doors.json` | – | Cell positions, sprite rects, pivots |
| `tiles_floor.png` | 96x32 | 12 floor tiles, 6 columns x 2 rows |
| `tiles_floor_preview_x8.png` | – | Labelled floors x8 |
| `floor_seam_check_x4.png` | – | Each floor variant repeated 3x3 |
| `tiles_wall.png` | 192x64 | 47-tile blob wall set, 12 columns |
| `tiles_wall_preview_x6.png` | – | Wall tiles on carpet patches, labelled `index mMASK` |
| `wall_autotile_diagram_x4.png` | – | Sample layout with the wall index printed on each wall cell |
| `props.png` | 192x66 | Furniture atlas, 1px gaps (rects below and in `tiles.json`) |
| `props_preview_x8.png` | – | Labelled furniture x8 |
| `room_mockup.png` / `room_mockup_x4.png` | 256x176 / 1024x704 | 16x11 tile house: bathroom, kitchen, living room, bedroom |
| `tiles.json` | – | Floor/wall indices, props atlas rects, mask bits, palette |

`props.png` still contains the earlier door tiles in its first row (`door_frame_h/v`, `door_closed`, `door_open`, `door_kicked`, `door_broken`). They are kept only for compatibility; **use `doors.png` for doors.**

## Palette

### Core
| Name | Hex | Use |
|---|---|---|
| void | `#0D0221` | wall core, 1px outlines, preview background |
| violet | `#2B0F54` | deep violet (cell borders in the door preview) |
| magenta | `#FF2A6D` | preview titles; earlier kick streaks |
| cyan | `#05D9E8` | TV screen glow only (no longer a loot signal) |
| yellow | `#F9F002` | TV standby LED, pivot markers in the door preview |
| blood | `#B3001B` | small fleck on carpet variant 2 |

### Supporting (desaturated or violet-shifted)
| Name | Hex | Why |
|---|---|---|
| wall_rim | `#6A3BB5` | 1px wall highlight, readable against the void core |
| wall_rim_d | `#45257F` | inner face of door jambs |
| kit_l / kit_l_s | `#CFC6DC` / `#B3A8C6` | kitchen checker light square and its shade |
| kit_d / kit_d_s | `#3A2266` / `#2E1A52` | kitchen checker dark square and its shade |
| bath_l / bath_l_s | `#A9C2CC` / `#8AA6B2` | bathroom/kitchen small tile and its shade |
| bath_grout | `#3C4A66` | small-tile grout |
| wood / wood_l / wood_d / wood_gap | `#6B4A55` / `#7E5A62` / `#523743` / `#2A1622` | floor planks: base, highlight, grain, gaps |
| carp / carp_d / carp_l / carp_o | `#7A3A62` / `#5E2A4E` / `#944A74` / `#9C5244` | shag carpet: base, shadow, highlight, burnt-orange flecks |
| furn_wood / furn_wood_l / furn_wood_d | `#5A3A44` / `#75505A` / `#3E2630` | furniture wood: body, top, recess |
| door_wood / door_wood_l / door_wood_d | `#7A4E4A` / `#94625A` / `#55332F` | door leaves, table tops, splinters |
| metal / metal_l / metal_d | `#8C86A3` / `#B4AEC6` / `#5E5878` | fridge, sink, hinges, counter base |
| couch / couch_l / couch_d | `#5B3A86` / `#74509F` / `#3F2662` | couch upholstery |
| porc / porc_s | `#D6D2E2` / `#A8A3BE` | porcelain and countertops |
| water / water_l | `#1E7F9C` / `#3FB3C8` | bath, sink and toilet water; shower glass edge |
| screen / glow / glow_d | `#1A1240` / `#7DF3FA` / `#0B6E80` | TV bezel, screen highlight, glow falloff |
| brass | `#C9A24A` | door knobs, drawer handles |
| inside | `#120626` | recessed drawer fronts |
| sheet / sheet_s | `#D8D2E4` / `#A9A2C0` | bed sheets and pillow shading |
| blanket / blanket_l / blanket_d | `#8E3A5E` / `#A84C70` / `#652845` | single-bed blanket, muted rose |
| blanket2 / blanket2_l / blanket2_d | `#3E5C86` / `#52749E` / `#2C4266` | double-bed blanket, muted blue |
| stove / stove_l / burner | `#2A2636` / `#454056` / `#15111F` | stove body, cooktop, burners |
| leaf / leaf_l / leaf_d | `#3E7A4E` / `#5C9E62` / `#28543A` | plant foliage, muted so it stays below the neon accents |
| pot / pot_l | `#8A4E3C` / `#A8644C` | plant pot |

## Doors — `doors.png` (top priority)

Cell size **32x32**, 5 columns. The door leaf is **16px long** and **4px thick** seen from above, with a metal hinge plate at the hinge end, panel grooves, and a brass knob near the free end.

The swing frames are pre-rendered rotations around the hinge, so the engine can step through them for a physics swing. Each angle is rasterised directly by inverse-rotating pixel centres, so there is no resampling blur.

**Hinge pivot:** in every swing cell the hinge pixel is at **(8, 16)** from the cell's top-left. At angle 0 the leaf runs from the hinge to the right (+x), occupying x 8..23 and y 14..17 of the cell. Positive angles turn clockwise on screen.

| Cell (col,row) | Name | Description |
|---|---|---|
| (0,0) | swing_a_0 | closed, 0° (leaf pointing right) |
| (1,0) | swing_a_22 | swing A, 22° clockwise |
| (2,0) | swing_a_45 | swing A, 45° |
| (3,0) | swing_a_67 | swing A, 67° |
| (4,0) | swing_a_90 | swing A, 90°, leaf pointing down |
| (0,1) | swing_b_0 | closed, 0° (same as swing_a_0) |
| (1,1) | swing_b_22 | swing B, 22° counter-clockwise |
| (2,1) | swing_b_45 | swing B, 45° |
| (3,1) | swing_b_67 | swing B, 67° |
| (4,1) | swing_b_90 | swing B, 90°, leaf pointing up |
| (0,2) | burst_0 | detached leaf flying, rotated ~10° about its centre |
| (1,2) | burst_1 | burst, ~55° |
| (2,2) | burst_2 | burst, ~100°, split crack |
| (3,2) | burst_3 | burst, ~150°, split crack |
| (4,2) | splinters_0 | splinter debris cluster A (16x16, centred in cell) |
| (0,3) | splinters_1 | splinter debris cluster B |
| (1,3) | frame_h | frame for an opening in a horizontal wall: 20x16 = 2px jamb + 16px opening + 2px jamb, hinge plates on the left jamb |
| (2,3) | frame_v | same frame rotated for a vertical wall (16x20) |
| (3,3) | frame_broken_h | frame after a burst: torn hinge plates, splinters on the jambs |
| (4,3) | leaf_single | standalone leaf, 18x6 including outline; hinge pivot at **(1, 3)** in the sprite, for engines that rotate the leaf at runtime |

Alternative runtime approach: draw `leaf_single` and rotate it around its pivot (1, 3). Use nearest-neighbour rotation, or snap to the baked angles to avoid blur.

Placement:
- Horizontal wall: put `frame_h` so its 16px opening lines up with the opening cell, offset 2px left. Put the swing cell so its hinge (8, 16) lands on the hinge pixel: the left jamb's inner edge, at the vertical middle of the wall.
- Vertical wall: use `frame_v`. The closed leaf points down (90°), so add 90° to the swing angle, or rotate the cell.
- Mirroring: to hinge on the right jamb instead, mirror the swing cell horizontally and mirror the angle.

Burst animation: spawn `burst_0..3` in sequence (loop or hold the last frame), moving away from the doorway along the kick direction, and scatter `splinters_0/1` at the frame. Swap the frame to `frame_broken_h`.

Collision:
- Closed door: blocks movement, bullets and sight. It can be opened, or kicked open by the player or by a shot.
- Swinging door: the leaf blocks movement along its current angle. Bullets pass or are stopped depending on the game's door rules; in Hotline Miami a door knocks down whoever it hits.
- Open door (90°): the passage is clear. The leaf along the wall can stay non-blocking.
- Burst door: the doorway is passable. The flying leaf is a projectile, and debris on the floor is decorative and non-blocking.

## Floors — `tiles_floor.png`

6 columns. Index = row * 6 + column. Tiles are seamless, and variants of one floor can be mixed freely.

| Index | Name | Description |
|---|---|---|
| 0–2 | kitchen_0..2 | 8x8 checker in violet-tinted off-white and deep violet; variants add a crack, or a chip and scuff. Also usable as kitchen tile. |
| 3–5 | carpet_0..2 | violet-pink 80s shag with fibre noise, diagonal tufts and burnt-orange flecks; variant 2 has a blood fleck |
| 6–8 | wood_0..2 | 4 horizontal planks per tile with staggered joints; variants add a knot, or nails and a scratch |
| 9–11 | bath_0..2 | 4x4 small tiles with grout; variants add a crack, or a dirty tile and a water speck |

Floors are walkable.

## Walls — `tiles_wall.png`, 47-tile blob

The core is `#0D0221` with a **1px `#6A3BB5` highlight** on every edge facing a non-wall cell, plus one highlight pixel in each inner corner. Each wall cell is a full 16x16 block.

Mask bits, where a set bit means that neighbour is a wall: N=1, E=2, S=4, W=8, NE=16, SE=32, SW=64, NW=128. A diagonal bit counts only if both adjacent cardinals are walls. Sheet position: x = (index % 12) * 16, y = (index // 12) * 16.

| Index | Mask | Index | Mask | Index | Mask | Index | Mask |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 12 | 12 | 24 | 55 | 36 | 141 |
| 1 | 1 | 13 | 13 | 25 | 63 | 37 | 143 |
| 2 | 2 | 14 | 14 | 26 | 76 | 38 | 155 |
| 3 | 3 | 15 | 15 | 27 | 77 | 39 | 159 |
| 4 | 4 | 16 | 19 | 28 | 78 | 40 | 175 |
| 5 | 5 | 17 | 23 | 29 | 79 | 41 | 191 |
| 6 | 6 | 18 | 27 | 30 | 95 | 42 | 205 |
| 7 | 7 | 19 | 31 | 31 | 110 | 43 | 207 |
| 8 | 8 | 20 | 38 | 32 | 111 | 44 | 223 |
| 9 | 9 | 21 | 39 | 33 | 127 | 45 | 239 |
| 10 | 10 | 22 | 46 | 34 | 137 | 46 | 255 |
| 11 | 11 | 23 | 47 | 35 | 139 | | |

The set covers straight runs, outer corners, inner corners, T-junctions, end caps and crossings. See `wall_autotile_diagram_x4.png`.

Walls are solid: they block movement, bullets and sight.

## Furniture — `props.png`

| Name | Rect (x,y,w,h) | Size | Description | Blocks movement | Blocks bullets |
|---|---|---|---|---|---|
| dresser | 102,0,32,16 | 32x16 | plain two-drawer dresser, brass handles | yes | yes |
| drawer | 135,0,16,16 | 16x16 | plain single nightstand/drawer | yes | yes |
| couch | 152,0,32,16 | 32x16 | violet couch, backrest, arms, two cushions | yes | no (low cover) |
| bed_single | 0,17,16,32 | 16x32 | single bed, headboard, pillow, rose blanket | yes | no (low cover) |
| bed_double | 17,17,32,32 | 32x32 | double bed, two pillows, blue blanket | yes | no (low cover) |
| table | 50,17,16,16 | 16x16 | round wooden table | yes | no |
| chair | 67,17,16,16 | 16x16 | wooden chair, backrest at top | yes | no |
| toilet | 84,17,16,16 | 16x16 | porcelain toilet, tank at top | yes | no |
| sink | 101,17,16,16 | 16x16 | bathroom sink basin | yes | no |
| bathtub | 118,17,32,16 | 32x16 | tub with water | yes | no |
| shower | 151,17,16,16 | 16x16 | shower tray, drain, head, glass edge | yes | no |
| counter | 0,50,32,16 | 32x16 | kitchen counter with cutting board | yes | yes |
| sink_counter | 33,50,32,16 | 32x16 | kitchen counter with sink | yes | yes |
| stove | 66,50,16,16 | 16x16 | stove, four burners, front knobs | yes | yes |
| fridge | 83,50,16,16 | 16x16 | fridge, lit top, handle | yes | yes (tall, blocks sight) |
| tv | 100,50,16,16 | 16x16 | CRT with cyan glow | yes | yes |
| plant | 117,50,16,16 | 16x16 | potted plant | yes | no |

"Low cover" means the prop blocks movement but bullets can pass over it. Make that choice in the game code; the table gives the suggested default. All props have transparent surroundings and a 1px `#0D0221` outline.

## Sample room

`room_mockup.png` is a 16x11 tile house:
- **Bathroom** (top-left, small tile): bathtub, toilet, sink, and a door swung about 67°.
- **Kitchen** (bottom-left, checker): fridge, stove, sink counter, table and chairs, and a door swung 45°.
- **Living room** (centre, carpet): couch, TV, dresser, plant, table, chair and drawer. The south entrance door is closed.
- **Bedroom** (right, wood): double bed, single bed, drawer and plant. The bedroom door is burst off its frame, with the flying leaf and splinters.
- Thick black walls with the violet highlight are placed by the blob autotile.
