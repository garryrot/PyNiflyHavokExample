# Settings Reference

To tweak the behavior of the physics, you can change the custom properties of the cloth meshes in `BSClothExtraData`:

![Custom Properties panel on Cloth:EarringSim_L](images/cloth_extra_data.png)

A few common tweaks:

- Tweak `cloth_damping` if the movement is too fast or too slow/stiff.
- Change `cloth_transfer_*` to get more or less cloth-like dragging.
- Change `cloth_mass` in the sim mesh's vertex attributes to adjust wind resistance.

## What `cloth_*` Custom Properties Do

These are explanations for the most common parameters, figured out by trial and error or asking AI.

| Property | What It Does | Proven Range / Notes |
| :--- | :--- | :--- |
| `cloth_driven_bones` | Comma-separated bone names driven by this sim mesh. | Exact armature bone names; must match visual mesh weights. |
| `cloth_transfer_bone` | Bone whose world motion is partially inherited to reduce wild whipping. | Match anchor bone or parent torso bone (`Chest`, `COM`). |
| `cloth_link_stiffness` | Stiffness of `Standard` (`cloth_link = 1`) edge constraints. | `1.0` for rigid hinges; `0.90–0.95` for softer links. |
| `cloth_gravity` | Gravity acceleration vector in game units/s². | `[0, 0, -1500]` for snappy metal props; FO4 vanilla default is `-686.7`. |
| `cloth_damping` | **`globalDampingPerSecond`**: fraction of velocity **removed** per second (`v *= (1 - d)^dt`). | **`0.999–0.99999`** (higher = heavier damping, stops swinging faster). Note Blender's UI rounds floats to 3 decimals—use the Python console (`bpy.data.objects["Cloth:..."]['cloth_damping'] = 0.9999`) for finer values. |
| `cloth_sub_steps` | Physics sub-steps per frame. | `2` is standard and cheap; raise to `4–8` only for unstable multi-link chains. |
| `cloth_adapt_stiffness` | Auto-scales constraint stiffness by velocity (`0` off, `1` on). | `0` for predictable rigid hinges. |
| `cloth_transfer_motion` | Master toggle for inheriting motion from `cloth_transfer_bone`. | `1` on, `0` off. |
| `cloth_transfer_translation` | This is a bit counter-intuitive: it defines how much of the parent bone's movement is passed on to the child bone. At its highest value, every single vertex of the simulated cloth just moves together with the parent, so movement has no effect on deforming the cloth. If set to minimum, the vertices do not move with the parent and are instead dragged by other forces (like non-stretchable bone links), which causes cloth-like behavior. Toggle + `min`/`max` blend (`speeds` = `[minSpd, maxSpd]`) for linear movement inherited from the transfer bone. | `min 0.4`, `max 0.6`, `speeds [0, 10]`. Higher = prop follows body more rigidly (less lag/flail). |
| `cloth_transfer_rotation` | Same as `cloth_transfer_translation`, but for rotation of the parent. Toggle + `min`/`max` blend (`speeds` = `[minDeg, maxDeg]`) for turning motion inherited. | `min 0.0`, `max 0.3`, `speeds [60, 180]`. |

## Mesh Attributes & Vertex Groups

These custom attributes can be seen when selecting the cloth mesh and opening Blender's **Spreadsheet** view. When you select individual vertices in Edit Mode, you can use **Mesh -> Set Attribute** to assign a new value to each vertex.

- **`cloth_mass`**: Particle mass. Gravity acceleration is independent of mass, **but outdoor wind scales as `area / mass`**. Use high mass (`5.0`) + small triangle area so props are not blown sideways outdoors. Set `0.0` for pinned vertices.
- **`cloth_radius`**: Collision sphere radius per particle (keep `0.5` for small props).
- **`cloth_friction`**: Surface friction against colliders/planes (`0.3` default).
- **`cloth_link`** (edge int bitmask): `1` = Standard, `2` = Stretch, `4` = Compressible, `8` = Bend Link. Use `1` for simple rigid hinges (and double-pinned chains).
- **Optional Colliders**: Add meshes under `BSClothExtraData` with `cloth_shape` (`capsule`, `tapered_capsule`, `sphere`) + `cloth_bone`, or a ground plane quad with `cloth_plane_bone = "COM"` *(never `"Root"`, which FO4 does not update)*. For earrings and padlocks, leave collidables empty.