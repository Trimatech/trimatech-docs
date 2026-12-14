---
title: Polygon buildings
sidebar_position: 2
description: Draw a building on any outline, reshape it by its corners, and cut holes through it.
---

A polygon building stands on any outline you draw, convex or not. It borrows its walls, story height and roof from one of the catalog's buildings.

![Tallinn's Old Town, where every building stands on its mapped outline](../img/tallinn-aerial.jpg)

*Polygon buildings on real outlines. The City Generator uses them for every mapped building.*

## Draw one

1. Pick the **Polygon building** tile.
2. Set **Stories**, then click a style tile. Drawing starts right away. You don't need to press **Start drawing polygon buildings**.
3. Click the corners on the ground.
4. Click the first corner again, or press **Enter** or **Space**, to build it.

To change gutters, satellite dishes, an arcade or pillars, draw the building first. Then select it and change them in the **Building Settings** pane, which **Inspect Buildings** on the toolbar opens.

<img src={require("../img/dock-polygon.png").default} alt="The Polygon building tile with the Style and Stories rows and the shelves the style is picked from" width="380" />

**Backspace** takes back a corner. **Esc** clears the outline. The longest side gets the door.

The **Style** list also holds parks, parking lots and gardens. Those fill the outline instead of standing a building on it. A parking lot drawn beside a road gets a driveway onto it.

## Reshape one

Select a placed polygon building. Discs appear on its corners and on the middle of each side.

- Drag a corner disc to move that corner.
- Drag a side's middle disc to add a corner there.
- Select a corner disc and press **Delete** to remove that corner.

When the handle settles the building re-bakes as one undo step. An outline that crosses itself is refused. Studio's Scale tool stretches the whole outline.

To change a placed building's gutters, dish, arcade or pillars, select it and use the **Building Settings** pane. The building inspector has the same switches: hover any wall of the building, open its card and pick **Pillars, arcade and gutters**.

## How it is built

Each side gets a run of wall pieces, stretched a little along the wall so whole pieces close it. Corners close to square get the style's corner pieces, and other corners get a seam column. The building uses the style's wide and multi-story windows, balconies, window addons and fire escapes.

## Gutters, downpipes and dishes

A pitched roof gets a gutter along every eave. The gutter stops where a neighbor's wall stands against the roof, as between two parts of a mapped building.

Each corner of the roof may get a downpipe a little in from it, running from the ground up to the gutter. Under a flat roof the pipe ends in a rainwater head at the top of the walls. A corner gets no pipe when a door, a window or an addon is within the pipe's width plus 10 cm of it. Flat-roofed buildings over five stories get none, because towers drain inside.

Some buildings get a satellite dish, high on the top floor's wall between the windows or standing on a flat roof.

Turn them on or off for one building in the **Building Settings** pane, or on the inspector card. Set how often each appears under **Gutters, pipes and dishes** in the Building Designer. **Fixture detail** picks how they are drawn. **Low detail** uses one or two parts each. The City Generator sets it from the bundle.

## Overhangs and pillars

A building can stand on pillars in four ways:

- Lift it, or rest it on a smaller building so it sticks out past it, and turn on **Pillars to the ground**.
- Extend a cell out with the inspector (see below).
- Punch a hole under a floor with the inspector's **Punch a hole here**, or place a **Hole** model there. The floors over the hole get pillars or corbels.
- Turn on an arcade. The ground floor steps back and the floors above it stand on pillars.

### Pillars to the ground

Move a building up with Studio's Move tool, or set it on top of a smaller building, and turn on **Pillars to the ground**. Pillars go all round its base, at the corners and no more than two wall widths apart. Each one reaches down to whatever is under it: the ground, a road or another building's roof. A building re-bakes when you move it, so its pillars follow it. No pillar is drawn where the base already sits on something, or where a pillar would straddle the edge of the building below. The inspector card says how high the building stands above what is under it.

The pillars look down when the building bakes. If you move the building underneath, move the lifted one a little so it re-bakes and its pillars find the new roof.

With **Pillars to the ground** on, the floors hang from the top of the model's box rather than stand on its bottom. Drag the bottom face down with the Scale tool and the floors and roof stay where they are; the space under them is open, and the pillars run through it to the ground, or to the bottom of the box if nothing is under it. Set **Stories** so the extra height never becomes another floor. Extensions set it for you. Tiled buildings have **Pillars to the ground** and **Stories** too, in the Building Designer's **Grid and slabs** group.

### Extend a cell

Hover a wall cell with the building inspector and open its card. **Extend this floor out** builds a new building against that cell, with its floor level with the host's. **Extend from here to the roof** builds it from that floor up to the host's top floor. The extension has the host's piece sets, theme and seed. One built off an upper floor has no ground floor pieces and stands on **Pillars to the ground**. Its box ends where the host's cornice starts, and its floors hang from there, so you can drag its bottom down for longer pillars and its roof edge stays level with the host's.

What it builds depends on the host:

- On a tiled building, the extension is a tiled building too, the same kind you get when you duplicate the host. It joins the host the way a duplicate pushed against it does: the walls between them drop out and the roof edges meet. A tiled building is at least two cells each way, so the extension covers the hovered cell and the next one toward the middle of that wall, and stands two cells out. No pillar stands against the host's wall.
- On a polygon building, the extension is a polygon building one cell wide and one cell deep. Polygon buildings don't join, so its side against the host is a blank party wall instead. It has no corner pieces, so each of its sides keeps a window. Select it to reshape it with its corner discs, change its stories, or turn its pillars off.

### Arcades

**Arcade** in the Building Designer sets the ground floor back from the outline on the front, on the front and street sides, or all round. **Arcade depth (studs)** sets how far. The floors above stand on pillars along the old wall line, about two wall widths apart at most and lined up with the joints between the wall pieces above. Sides against a neighbor never get an arcade. The door moves to the arcade's back wall.

### Overhangs over a hole

Floors that stand out over a hole cut into a wall below are held up too. **Overhang supports** in the Building Designer or on the inspector card picks how:

- **Auto** puts corbels under an overhang up to 1.5 m deep and pillars under a deeper one.
- **Corbels** uses corbels up to 3 m.
- **Pillars** always uses pillars.
- **None** leaves the overhang unsupported.

A pillar only stands where its whole base is clear of the floor below. It stands on whatever is under it, the ground or a lower floor's roof. An arcade always stands on pillars unless supports are **None**. Pillars collide; corbels don't.

## Walkable interiors

**Walkable interior** in the Building Designer's **Outline and entrance** group hollows a polygon building out so players can go in. It works in piece, facade and graybox mode.

- Every story gets a floor that runs out to the building's own walls. Inside, you see the backs of the wall pieces or the facade.
- A stair core runs up through the floors: two flights per story with a landing between them, open to the room on each floor. It goes against a wall of the top story, as far from the front door as it fits.
- Under a flat roof the stair carries on up through a small bulkhead with a door out onto the roof. Under a pitched roof it stops at the top floor, which gets a ceiling. **Stairs up to the roof** turns the bulkhead off for a flat roof too. The house buildings, whose top row is a sloped roof, come with it off.
- The front door opens. In piece mode it is the entrance piece's own door, hinged at its outer edge, when the set's door parts can be told apart; otherwise a plain door stands just behind the piece.

The front and roof doors are tagged **SpotDoor**, the same tag the game stops use, for a game to swing. **Doors shut** builds them closed, so players stay out until the game opens them. **Doors open** builds them standing open. The plugin never moves them.

A footprint too small for the stair core opens the ground floor only and leaves the stories above solid. The core is about 13 studs wide and 17 to 27 long, depending on the story height, with 3 studs clear in front of it. A building that a passage or a hole model runs through stays solid. The Output window says which of the two happened.

## Breakable buildings

**Breakable**, in the Building Designer's **Graybox and flat facade** group, builds a polygon building that a game can knock down. It turns **Flat facade** on by itself. The building is hollow and comes apart in floors and wall panels:

- **Stories per chunk** sets how many stories break off together. 0 picks about 60 studs' worth.
- **Longest wall panel (studs)** sets the longest piece a wall splits into. The cuts fall between windows.

Each part carries `Role` and `Floor` attributes, so your game knows what it is and which chunk it belongs to. See [breakable buildings](../game-integration.md#breakable-buildings) for the full list.

A breakable building has no walkable interior, even with **Walkable interior** on, since it is hollow in its own way. In graybox mode **Breakable** does nothing. The City Generator's **Breakable** bundle turns it on for the city's buildings.

## Holes

A **Hole** model subtracts its box from the buildings it touches. Place one on a building, or move one into it, and the building re-bakes with the opening.

| Before | With a Hole model |
| :-: | :-: |
| ![A five-story brick building](../img/hole-before.jpg) | ![The same building with a two-story passage cut through it](../img/hole-after.jpg) |

*The red box is the Hole model. The building re-bakes around it and lines the passage with walls.*

What the building does depends on where the box stands.

- **A hole through an outside wall, above the ground floor.** The stories it crosses stand on a smaller outline. They get new walls along the cut from the same style, with corner pieces where the cut turns. The story under the cut keeps its cap row along the edge and gets a roof terrace. A hole through the top story takes the roof with it, so the roof follows the smaller outline. Cut a corner off the top floors and the building steps down there.
- **A balcony-sized hole in a wall.** This works the same way. The hole's back wall gets wall pieces, the story below gives it a ledge and a low parapet, and the story above gets a slab over it.
- **A shop recess.** A hole across the ground floor that reaches at most a wall and a half in reshapes the ground floor the same way. Its back wall gets the style's ground-floor pieces, and the floors above it get corbels or pillars (see above).
- **A passage or tunnel.** A deeper hole across the ground floor, or one inside the outline, leaves out the cells it covers. A hole that reaches deep inside is lined with walls and a ceiling.
- On a facade building, the walls step back around the hole the same way, with facade on its sides. On a graybox building the opening is cut exactly where the box stands.
- Move, resize or delete the hole and the building closes up or opens to match.

The sides of a hole move to the nearest joint between wall pieces, at most half a piece, so the new walls line up with the stories under them. Some styles use windows three stories tall for their middle floors, Brick Shopfront among them. If a hole cuts through only one or two stories, those windows don't fit, so the new walls get the style's plain one-story pieces.

Use a hole for a gateway to a courtyard or a street-level passage. Generated cities do this themselves: where a block's buildings close in its courtyard, one or two of them get a passage named Tunnel.

## Gardens and parks

![Three houses, each inside a hedged garden with a path to its door](../img/gardens.jpg)

The **Garden** entry is a model that goes around a house: a lawn, a hedge around the parcel, a path from the front door, and plants along the walls. Hover a house while placing a garden and the ghost fits itself to the house. Selecting a placed garden shows corner handles on the ground for reshaping it, the same way a polygon building does.

**Low Poly Garden** lays out the same lot from a few dozen plain parts.
