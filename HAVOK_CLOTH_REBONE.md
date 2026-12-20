# Adapting / Moving the Setup to Different Bones

You can add *new* child bones to any part of the skeleton to simulate your cloth physics.

The earrings in the example use new bones attached to the `HEAD` bone and use that bone's movement as the basis for simulation, but you can move the setup to any other bone in the skeleton.

I put the entire ZeX Skeleton into the Blender file. You can use any bone in that skeleton as a parent/attachment point for your physics sim.

> **NOTE:** To keep your file clean, you can remove all bones except the ancestor chain of your attachment point from the skeleton. This is what I would usually do, but it is not required.

## Moving the sim to a different bone

To move the template onto another body part (e.g. a collar padlock, wrist charm, or ankle tag), update these **4 places**:

The images below move the ring to one of the breast bones (it's not a flawless setup, but it shows you how it works).

1. **Change the cloth parent bone**:
   - Open the skeleton in `Earrings_ARMATURE` and find the `Cloth_Earring_L` bone in the hierarchy.
   - Re-parent `Cloth_*` to your target bone:
     - In **Bone Properties** (green bone icon) → **Relations** → set **Parent** to your new target bone (e.g. `Neck`, `Chest`, `LArm_ForeArm3_skin`) and leave **Connected** unchecked.

   ![Re-parenting Cloth_Earring_L in Bone Properties](images/ChangeBoneParent.png)

   - Adjust the position of the bone to its new location:
     - Move its **head** to the new hinge pivot, and keep its **tail** pointing along **`+Y`** (`roll = 0`).

   ![Moving the cloth bone to the new target bone](images/ChangeBoneParent2.png)

2. **Move the sim mesh position & hinge axis to the new position**:
   - Open the `BSClothExtraData` Empty in Blender and find `Cloth:EarringSim_L`.

   ![Locating Cloth:EarringSim_L under BSClothExtraData](images/ChangeBoneParent4.png)

   - Move the 3-vertex triangle so `v0` and `v1` straddle the new pivot along the desired hinge axis (`±0.25` to `±0.30`) and `v2` hangs straight down (`-Z`) at the prop's lower center.

   ![Positioning the 3-vertex sim triangle at the new bone](images/ChangeBoneParent3.png)

3. **Sim mesh skin vertex groups**:
   - Replace the `HEAD` vertex group on **all 3 vertices** with the new anchor bone(s) (weights must sum to `1.0`—e.g. `Neck 0.8` + `Chest 0.2` for a collar padlock, or `LArm_ForeArm3_skin 1.0` for a wrist cuff).
4. **`cloth_transfer_bone`**:
   - Update the `cloth_transfer_bone` custom property on the sim mesh to the anchor bone—or a calmer parent bone (`Chest` or `COM`) to reduce fast limb whip.

### Common Fallout 4 Anchor Bones

| Attachment Location | Anchor Bone(s) | Typical `cloth_transfer_bone` |
| :--- | :--- | :--- |
| Earrings / Headwear | `HEAD` | `HEAD` |
| Collar / Necklace | `Neck` *(or `Neck 0.8 / Chest 0.2`)* | `Chest` |
| Chest / Belt / Torso | `Chest` or `SPINE2` | `Chest` or `COM` |
| Wrist Cuff / Forearm | `LArm_ForeArm3_skin` / `RArm_ForeArm3_skin` | `LArm_ForeArm3_skin` *(or `Chest`)* |
| Ankle Cuff / Calf | `LLeg_Calf_Low_skin` / `RLeg_Calf_Low_skin` | `LLeg_Calf_Low_skin` *(or `COM`)* |
