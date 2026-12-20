# Exporting to Fallout 4 (Vanilla PyNifly)

1. **Visibility**: Make sure the `Earrings_HavokCloth` collection is enabled and all objects inside it have viewport visibility **on** (hidden collections/objects are skipped silently).
2. **Selection**: Select **`Scene Root`** (you can also select everything).
3. Run **File -> Export -> Export NIF (Nifly)** with:
   - **Target Game**: `Fallout 4`
   - **Rename Bones**: **Unchecked** *(critical—leaving it checked breaks `Cloth_*` and FO4 bone names)*
   - **Use Blender orientation**: **Unchecked**
   *(The template stores these as sticky settings on `Scene Root` and `Earrings_ARMATURE`, so they default automatically.)*

   ![PyNifly NIF export steps and settings](images/export.png)

4. **ESP Setup**:
   - Assign the exported `.nif` to a **root `ARMA` record**. Fallout 4 ignores `BSClothExtraData` on child OMOD attachment NIFs.
   - Always do a **full Fallout 4 restart** after editing any cloth `.nif` (the game caches loaded `BSClothExtraData`).
