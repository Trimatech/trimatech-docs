---
title: Placing buildings
sidebar_position: 1
description: Pick a building from the shelves, place it, resize it, and join buildings together.
---

The **Buildings** tile holds the catalog. Buildings are grouped on shelves by what they are for, and the search box at the top finds one by name.

<img src={require("../img/dock-buildings.png").default} alt="The Buildings tile with the search box and the Skyscrapers shelf" width="380" />

![Eleven catalog buildings in a row, from glass towers through apartment blocks to houses](../img/buildings-lineup.jpg)

## Place a building

1. Pick the **Buildings** tile.
2. Click a building on a shelf. A ghost follows the mouse.
3. Click to place it. The new building is selected, Studio's Scale tool is picked, and the **Building Settings** pane opens with its settings.
4. Click a building on a shelf again to place another one.

Press **Stop placing**, or **Esc**, to put the ghost away without placing it.

Each ghost rolls its own color theme, so a street built from one entry does not come out in one color. What the ghost shows is what the click places.

Bring the ghost close to a road and it snaps beside it, facing the road. Its base goes level with the sidewalk in front of it, so the door opens onto the sidewalk, even on a hill. On a side with no sidewalk it goes level with the edge of the road. Next to a bridge or a tunnel it stands on the ground under it instead.

## What is on the shelves

| Shelf | Examples |
| --- | --- |
| Residential | Brick apartment blocks, walk-up apartments, houses, cottages, villas, gardens. |
| Commercial | Shopfronts, corner stores, offices, mixed-use blocks. |
| Industrial | Warehouses, sheds, works with roof ducts and tanks. |
| Towers | Glass and stone towers with setbacks. |
| Skyscrapers | Art Deco, brutalist, cylindrical, tiered and more. |
| Modular sets | Buildings assembled from mesh pieces, including the polygon building and plants. |
| Civic buildings | Hospital, fire station, police headquarters, school, library, church, cathedral. |
| Power plants | Coal and solar. |
| Parks & transport | Park, parking lot, parking garage, building site, arch bridge, lift bridge. |
| [Cartoony apartments](../cartoony-apartments.md) | Mint Walk-up, Bluebell Court, Maple Rescue Tower, Corner shop and Skyline tower. |
| Game stops | Gas station, garage, car wash, paint shop, police station, pharmacy, hardware store, supermarket. |

![Cathedral, church, hospital, school, library and fire station](../img/buildings-civic.jpg)

*Civic buildings: cathedral, church, hospital, school, library and fire station.*

What a building is for decides what hangs on its front. A residential building gets window air conditioners, planters, a fire escape and balconies. A commercial one gets a lettered sign over its shopfront. An industrial one gets mostly blank walls, ducts up its sides and more units on the roof.

### Freight yard

In **Industrial**, place a **Flat Wagon** along the track with the bottom of its box level with the tops of the rails. Put the next wagon against it, box to box, and the two look coupled and stay clear of each other in bends. Set **Load** in Properties to **None**, **One long container** or **Two short containers**. **WagonColor** paints the side beams and **ContainerColor** the containers.

Place a **Gantry Crane** across the tracks. **TrolleyPosition** moves the trolley from left (−1) to right (1), and 0 is over the center track. Set **Holding** to **Container** or **None**. **HookHeight** runs from 0, on the ground, to 1, just below the girders. Resizing the wagon or the crane scales all its pieces together.

## Resize

Select a building and use Studio's Scale tool.

- Drag one face and the building grows on that side only. Ctrl-drag grows it from the center.
- The footprint snaps to whole cells. A cell is normally 7.5 studs.
- The building lays itself out again at the new size: more window bays, more floors, a longer roof.

![One brick building at four sizes](../img/buildings-resize.jpg)

Civic buildings do the same. A larger parking lot gets more stalls, and a larger park gets more trees.

**Game stops** start at their smallest working size. Drag a side to widen the frontage or the back to add depth. The plugin places no upper limit on width or depth. Each stop keeps its height. Doors, cars and equipment stay the same size. Once a full section fits, the stop adds it. A wider garage gains lifts, a car wash gains wash lanes, and a supermarket gains aisles and checkouts. A deeper police station gets more patrol parking.

### Resize a game stop

| One wash lane | Three wash lanes |
| :-: | :-: |
| ![A car wash with a single entrance, pay kiosk and gantry](../img/wash-one.jpg) | ![The wider car wash has three entrances with their own kiosks and gantries](../img/wash-three.jpg) |
| 57 × 102 studs | 97 × 126 studs |

Try these sizes on **Buildings → Game stops → Car Wash**. Leave the height at 20 studs. Each new lane gets its own kiosk, gantry and exit.

The plugin places the equipment and marks the doors. See [game stops](../game-integration.md#game-stops) to connect those models to your game.

## Building Settings

To open **Building Settings**, select a building and press **Edit this building** in the City Builder dock. Placing a building or pressing **Inspect Buildings** on the toolbar opens it too. Select a building or one of its parts. The pane follows your selection and clears when you deselect. The search box searches the attribute names shown in Studio. On [cartoony apartments](../cartoony-apartments.md), it also searches labels and tooltips. Search for `windows` on Bluebell Court to see **See-through windows** and **Rescue windows**. Changing a setting regenerates the building. Undo reverses the edit.

Tiled and polygon buildings keep their [Building Designer controls](./building-designer.md#inspect). Expand **Attributes** to see the underlying values. Other buildings show their generator settings directly. Identifiers such as `CatalogId` are read-only.

When you select a group, the pane shows the first building's values. Edits apply to the selected buildings that use the same generator, up to 100 buildings.

The buttons at the top depend on the selection. Cartoony apartments have [style and exterior controls](../cartoony-apartments.md#apartment-presets). Other actions include the following.

- **Rebuild** builds buildings of a generated city again with that city's settings. Use it on a city building that lost its settings or came from an older version of the plugin.
- **Flatten** keeps only the outside walls of a Facade tower made of parts.
- **Mesh** turns Facade buildings into about two meshes each. A mesh building can't be resized and its settings stop applying. **Rebuild** turns a city's buildings back into parts. For a building you placed, use Undo.

A mesh made in Studio is lost if you save the place before uploading it. Press the **Upload** button in the pane before you save, or turn on **Auto-upload building meshes** in the City Generator so new building meshes upload by themselves.

## Lift bridge

The **Lift Bridge** opens in the middle for boats. It is 188 studs long, and its road is 26 studs wide between raised sidewalks. The bottom of the model is the foot of its piers, and the road is 26.6 studs above that. Stand it on a river bed, or lower it with the Move tool until the roads line up. Resizing scales the whole bridge.

To open it, select it and set `OpenAngle` in **Building Settings**, from 0 (shut) to 70.

A game script can raise it too. `SideA` and `SideB` each hold a `Leaf` and four aprons, `Apron1` to `Apron4`. Each of those pivots on its own hinge.

## Parking garage

A car can drive up the **Parking Garage** to its roof. The ramps are along one side and all climb from front to back. On each floor you turn at the back, drive past the stalls to the front, and turn again to reach the next ramp.

These are in **Building Settings**:

- `Floors` is the number of decks above the ground, with the roof as the last one. A story is never lower than 10 studs, so a low garage gets fewer decks.
- `Occupancy` is the share of stalls with a parked car, from 0 to 1.
- `RoofGaps` leaves an opening in the wall around the roof. Type `Front`, `Back` or `Right`, or several with commas between them.
- `Style` changes the colors.

Every stall has a [marker a game script can find](../game-integration.md), like the stalls of a parking lot.

## Building site

The **Building Site** is a house going up: steel columns, beams and floors behind a fence, with scaffolding along the front. These are in **Building Settings**:

- `Floors` is how many floors the finished house has.
- `Built` is how far the work has come, from 0 to 1. The steel is ahead of the floors, and the floors are ahead of the walls.
- `Style` is the color of the finished walls.
- `Scaffold`, `Crane` and `Fence` can each be turned off. The crane needs a plot at least 70 studs wide and 50 high.

Columns, beams and floor slabs are parts named `Column`, `Beam` and `Slab`, so a game script can find them and knock them down.

## Smokestack

The **Smokestack** is the brick chimney of an old factory: eight sides that taper, a plinth with an iron door, and a flared top. Make it taller or wider like any other building. These are in **Building Settings**:

- `BrickColor` is the color of the brick. The top quarter is darker, as if from soot.
- `TrimColor` is the color of the ledge above the plinth and of the band around the top.
- `Taper` is how wide the shaft is at the top, as a share of its foot, from 0.35 to 1. A 1 makes it straight.
- `Straps` is the number of iron straps around the shaft, from 0 to 24.
- `Ladder` and `Emissions` turn off the ladder and the smoke.

## Join buildings

Buildings of the tiled kind join when they overlap or touch. Stack one on a roof, or push a smaller extension against a side, and the covered walls are trimmed. Set a building's `JoinBuildings` attribute to false to keep it separate.

Their roof edges only meet when both roofs are at the same height, which is hard to hit by dragging. So when you move or resize a building and its roof ends up within 0.4 of a story of a building it touches, it snaps level with that roof once you let go:

- A building you moved goes up or down onto the other roof.
- A building on **Pillars to the ground** that you resized has its top face moved, so its floors and roof go level and its pillars keep their feet.
- A building standing on the ground that you resized is left alone. Its roof only moves a whole story at a time.

The snap is a separate undo step. Press Ctrl+Z once to undo the snap and keep your move.

## Shape the ground under a building

A building you place levels the Terrain under it, at the height you placed it, so no hill pokes through its floor and no gap shows under its walls. One Ctrl+Z takes away the building and its leveled ground together. Gardens, holes, parks and parking lots leave the ground as it is, and so does a building placed where there is no Terrain.

To change how the ground fits, select the building and use **Ground** in the **Building Settings** pane:

- **Level the ground** flattens the Terrain under the building and slopes it back to the hill around it.
- **Stand on a plinth** cuts away only the ground above the base. A stone plinth fills down to the lowest ground under the building.
- **Leave as is** puts the ground back the way it was.

**Height** moves the building onto the ground first: its **Lowest ground**, the **Middle of the ground** or its **Highest ground**. **Where it stands** keeps the height you placed it at. **Slope width** sets how wide the slope back to the hill is; 0 makes a sharp step.

Each choice reshapes the ground at once, so try them in turn to see which looks best. Every change starts from the ground as it was and is one undo step. Move or resize the building and its ground follows, as an undo step of its own. Deleting a building leaves its ground shaped.

## Color themes

A building takes its wall colors from a theme: red brick, terracotta, sandstone, ochre, oxblood, moss, seafoam, powder blue, limestone, whitewash, slate or charcoal. The default, Random, lets the building's seed pick. Pin a theme in the [Building Designer](./building-designer.md).

![The same apartment block in six color themes](../img/buildings-themes.jpg)

## Your own styles

The pencil on a building's tile places one where the camera looks and opens it in the Building Designer. What you change there is saved as a style of your own, and the style shows up on the same shelf with a green name strip.
