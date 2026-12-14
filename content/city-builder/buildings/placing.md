---
title: Placing buildings
sidebar_position: 1
description: Pick a building from the shelves, place it, resize it, and join buildings together.
---

The **Buildings** tile holds the catalog. Buildings are grouped on shelves by what they are for, and the search box at the top finds one by name.

<img src={require("../img/dock-buildings.png").default} alt="The Buildings tile with the search box and the Skyscrapers and Modular sets shelves" width="380" />

![Eleven catalog buildings in a row, from glass towers through apartment blocks to houses](../img/buildings-lineup.jpg)

## Place a building

1. Pick the **Buildings** tile.
2. Click a building on a shelf. A ghost follows the mouse.
3. Click to place it. Keep clicking to place more.
4. Press **Stop placing**, or **Esc**.

Each ghost rolls its own color theme, so a street built from one entry does not come out in one color. What the ghost shows is what the click places.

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
| Parks & transport | Park, parking lot, arch bridge. |
| Game stops | Gas station, garage, car wash, paint shop, pharmacy, hardware store, supermarket. |

![Cathedral, church, hospital, school, library and fire station](../img/buildings-civic.jpg)

*Civic buildings: cathedral, church, hospital, school, library and fire station.*

What a building is for decides what hangs on its front. A residential building gets window air conditioners, planters, a fire escape and balconies. A commercial one gets a lettered sign over its shopfront. An industrial one gets mostly blank walls, ducts up its sides and more units on the roof.

## Resize

Select a building and use Studio's Scale tool.

- Drag one face and the building grows on that side only. Ctrl-drag grows it from the center.
- The footprint snaps to whole cells. A cell is normally 7.5 studs.
- The building lays itself out again at the new size: more window bays, more floors, a longer roof.

![One brick building at four sizes](../img/buildings-resize.jpg)

Civic buildings do the same. A larger parking lot gets more stalls, and a larger park gets more trees.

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
