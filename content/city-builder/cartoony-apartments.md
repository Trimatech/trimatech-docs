# Cartoony apartments

![Bluebell Court, Mint Walk-up and Maple Rescue Tower](../../assets/cartoony-apartments/Apartments.png)

Open Build → Cartoony apartments. Mint Walk-up and Bluebell Court also appear in medium and high density residential lots in the Cartoony city bundle. Maple Rescue Tower is placed by hand so the right end can face a clear lawn.

Set the placed ProceduralModel's attributes in Properties. The model regenerates from these values.

| Attribute | Effect |
| --- | --- |
| Style | Maple has terracotta walls and a water tank. Mint has striped shades and twin chimneys. Bluebell has shallow balconies and a stepped crown. |
| Windows | Glaze real openings on the street, rear and ends. Turning this off fills the bays with wall. |
| RescueWindows | Independently open the +X end above the ground floor and add yellow frames with invisible collision guards. The ground end stays solid. |
| Stairs | Add two switchback flights per level, landings and an opening in each intermediate floor. Turn off to make continuous slabs. |
| Furniture | Place sofas, bookcases, TV cabinets and rugs along the back of the rooms. Furniture has no collision. |

Size Y selects one to nine whole storeys. Use 10 + 16 × storeys, so a three-floor tower is 58 studs tall in Properties. The generator keeps at least 37 × 29 studs in X and Z. Decorative ledges and canopies project beyond the box. Widening the building adds rooms, up to six per floor.

## Sample models

Insert [Maple Rescue Tower](../../assets/cartoony-apartments/MapleRescue.rbxm), [Mint Walk-up](../../assets/cartoony-apartments/MintWalkUp.rbxm) or [Bluebell Court](../../assets/cartoony-apartments/BluebellCourt.rbxm) from a file, or place one from the Build shelf. Each file contains a ProceduralModel with its generated parts. Select the root and edit Size or its attributes with City Builder enabled. The saved geometry remains visible without the plugin.

The [corner detail](../../assets/cartoony-apartments/Corner.png), [window detail](../../assets/cartoony-apartments/Reveal.png), [Maple exterior](../../assets/cartoony-apartments/Maple.png) and [ground floor cutaway](../../assets/cartoony-apartments/Cutaway.png) are Blender renders of the generated parts. The floor above and two walls are hidden in the cutaway. The sidewalk is for presentation.

## Throw to Safety

Maple's default size is 107 × 58 × 29. The entry faces −Z. Its front-left wall centre on the ground floor is at (−53, −28.6, −14) relative to the pivot. To align with the rescue layout, place that point at the game's tower origin. Keep X and Z unchanged for the three 30-stud rooms and 16-stud stairwell.

Panes sit 1.19 studs inside the facade. The 16 × 9 rescue openings start 3 studs above the floor, centred at depth 14. The glass, yellow frames and guards carry TowerGlass, RescueWindow and RescueWindowGuard. The generator supplies geometry only. Round logic, interactive doors, camera, fire and people remain in the game.

## Rebuilding the props

Run `blender -b -P scripts/blender/build-cartoony.py` from the plugin root. Add `-- /path/to/ApartmentKit.blend` to save the editable scene. The script writes the Blender object transforms and colors into the shared kit. It requires no uploads.

Compile with `IS_PLUGIN=true pnpm compile` and check with `scripts/shell/lune-test.sh scripts/lune/test-cartoony.luau`.


To regenerate the model files and previews, run these commands from the plugin root after compiling. Review the outputs under `artifacts/cartoony-apartments` before copying the RBXM and PNG files to `assets/cartoony-apartments`.

```sh
scripts/shell/lune-test.sh scripts/lune/export-cartoony.luau
for view in maple all cut; do
    blender -b --python-exit-code 1 -P scripts/blender/render-cartoony.py -- "$view"
done
```
