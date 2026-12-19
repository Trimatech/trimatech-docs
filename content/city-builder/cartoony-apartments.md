# Cartoony apartments

![Bluebell Court, Mint Walk-up and Maple Rescue Tower](../../assets/cartoony-apartments/Apartments.png)

Open Build → Cartoony apartments. Mint Walk-up and Bluebell Court also appear in medium and high density residential lots in the Cartoony city bundle. Maple Rescue Tower is placed by hand so the right end can face a clear lawn.

Select the building or one of its parts and open **Inspect Buildings**. Change its settings in **Building Settings** or edit the ProceduralModel's attributes in Properties. Both regenerate the building.

For a street of background buildings, select the apartments and click **Exterior only**. This keeps the roof, facade and window trim, tints the glass, closes the entrance with a solid double door and removes the rooms, floors, stairs, furniture and rescue openings. Undo restores the previous settings in one step. You can also switch any feature back on individually.

**Randomize style** picks a different named style for each selected apartment. The choice stays on the building when you resize it or change other settings. Pick a name from **Style** to give the whole selection the same look.

| Building Settings | Studio attribute | Effect |
| --- | --- | --- |
| Style | `Style` | Choose from 18 palettes with coordinated walls, trim, awnings and roof details. The original styles are Maple, Mint and Bluebell. |
| See-through windows | `Windows` | Turn off for opaque blue glass. The recessed frames, awnings, balconies and flower boxes stay in place. |
| Rescue windows | `RescueWindows` | Open the +X end above the ground floor and add yellow frames with invisible collision guards. These openings stay clear even with tinted glass. |
| Open entrance | `Entrance` | Turn off to fit a fixed double door that blocks players. The canopy and lamps stay in place. |
| Interior walls | `Interior` | Divide the space into rooms with connecting doorways. Turn off for an open plan. |
| Floors | `Floors` | Add the ground slab and upper decks. Without them, the building keeps its height, skips stairs and limits rooms and furniture to ground level. |
| Stairs | `Stairs` | Add switchback flights and landings between floors. Turn off for continuous slabs. |
| Furniture | `Furniture` | Place sofas, bookcases, TV cabinets and rugs. They have no collision. |

Size Y selects one to nine whole storeys. Use 10 + 16 × storeys, so a three-floor tower is 58 studs tall in Properties. The generator keeps at least 37 × 29 studs in X and Z. Decorative ledges and canopies project beyond the box. Widening the building adds up to six columns of rooms. Increasing Size.Z adds up to eight rows, with windows on both ends unless a rescue bay takes their place. The second row starts at 43 studs of depth, then another fits every 28 studs. For example, a 107 × 58 × 85 Maple has three rows on each floor.

Corner trim wraps onto both ends, with a downpipe at each rear corner. As the building gets deeper, regular side windows pick up striped shades, flower boxes or Bluebell balconies. The single-row rescue tower has a louvred vent on the solid ground-floor end. The yellow throw openings stay clear.

The stairs stay near the entrance. Rooms behind them open sideways, and doorways connect the main rooms in both directions. On upper floors with an even number of rows, the two rooms beside the rescue opening share a space so the centre of the window stays clear.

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
