---
title: Editing a finished city
sidebar_position: 5
description: Reopen a city later, change its buildings, props and roads, and edit it by hand.
---

A city saves its lot plan and build settings inside its own folder. You can close the place, come back, and keep working on it.

## Pick the city up again

Select anything inside the city, or the city's folder. The City Generator shows a button named **Edit** plus the city's name. Press it and the dock loads the settings the city was built with. A note at the top of the dock names the city your changes go to.

## Change the ground color or material

For a city built on **Part ground**, open **Terrain** and choose **Ground material** or **Ground color**. Presets and material choices apply immediately. The picker applies your color after a short pause. Undo restores the previous look. The city keeps its buildings, roads, water, exposed road cuts and ground pieces you recolored by hand.

If the city has no part plate, choosing **Part ground** sets up the next build. Changing the ground type or hill shape still requires a build.

## Change one layer

| Button | What it rebuilds |
| --- | --- |
| **Change buildings** | Every building, on the saved lots and seeds. Use it to switch between Bundle, Facade and Graybox. |
| **Change props** | Plants, parked cars and street furniture. |
| **Change roads** | The road style of the city's streets. |
| **Add details** | Door paths, ground variation and footpaths you ticked after the build. |
| **Regenerate** | Only the stages you tick. Everything else is kept. |

A button appears once a setting in its group differs from what the city was built with. Each is one undo step.

<video src={require("../img/change-buildings.mp4").default} poster={require("../img/change-buildings-poster.jpg").default} autoPlay loop muted playsInline controls style={{ width: "100%", borderRadius: 8 }} />

***Change buildings** on one city: Graybox, then Facade, then Bundle.*

## Edit by hand

A generated city is made of the same things you place by hand.

- Its streets are ordinary roads. The Roads tool's **Edit**, **Upgrade**, **Roadside** and **Details** all work on them.
- A road you draw, lay with **Junctions** or widen takes the city's trees, bushes and stumps off its asphalt and sidewalks, and its street furniture off the asphalt. Transformer kiosks and rows of waste containers go from its sidewalks too. Other street furniture on a sidewalk stays. Undo brings them back with the road. Removing the road later does not plant them again.
- A road you draw through a building takes the building, its yard and its door path away. The status line says how many went, and one undo brings the road and the buildings back to how they were. The empty ground beside the new road gets no new buildings by itself.
- Its buildings are ordinary buildings. Move, resize or restyle them, or open one in the Building Designer.
- A **Hole** model cuts a city building the same way it cuts any other.

## Hand edits are protected

**Change buildings** works around what you did by hand:

- A building you moved, resized or restyled stays as it is.
- A lot you emptied stays empty.
- A lot under or right against a new road is left alone. So is a lot whose street you removed.

Every other building changes. The status line counts what was left and says why. To give a building you edited the new look too, undo your edit first.

**Add details** needs the roads and buildings the city was built with. If you changed them, the status line says what blocks it. When it offers **Select in Workspace**, click it to highlight those buildings. A deleted building has nothing left to select.

The plugin does not plan the city again around your edits. So do the city-wide passes first: settle on a bundle and a building mode, then start editing by hand.

## Checking a city

The city folder records counts as attributes, for example `Seed`, `DroppedRoads`, `UnfilledLots`, `UnreachableEntrances`, `GeneratedInstances` and `RenderedParts`. Select the folder and read them in the Properties panel. `RenderedParts` is the number to watch if the city has to run on phones.
