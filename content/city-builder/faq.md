---
title: FAQ and troubleshooting
sidebar_position: 11
description: Common questions about maps, lights, performance, old places and assets.
---

## Before you buy

### Is there a demo or a trial?

There is a playable demo: [City Builder Demos](https://www.roblox.com/games/104065693010388/City-Builder-Demos) on Roblox. You can drive through New York, San Francisco and City Islands, all made with the plugin, and see how they look and run on your own device.

There is no trial version. The demo has the finished cities, not the plugin's tools.

## City Generator

### The map does not load

Studio asks for permission the first time the plugin reaches a map server. If you refused, open **Plugins > Manage Plugins**, find City Builder and allow its HTTP requests. Then press **Retry map**.

If you only want a city and not a real one, set **Source** to **Generated**. It needs no download.

### The build is slow

Build time grows with the number of buildings. The estimate above the build button says how long it will take. Mark fewer tiles or lower **Max count** first. To test a layout, set **Build as** to **Graybox**, then use **Change buildings** once the streets look right.

### Some streets from the map are missing

A city holds at most 4,000 road segments, and tiny networks cut off from the rest are dropped. Where two mapped roads cannot both stand, one of them goes. The city folder's `DroppedRoads` attribute counts them.

### Change buildings left some buildings as they were

You edited those buildings by hand, or drew a road through or right beside them, and the plugin does not overwrite that. The status line counts them and says why. See [editing a finished city](./city-generator/editing-a-city.md#hand-edits-are-protected).

## Roads

### A road will not build where I click

Read the message by the cursor. Most refusals are about room, such as a layout that would cross other roads. Steep roads, and tight or steep rail tracks, warn and build anyway.

Roads reach up to 32,000 studs in every direction from the first road in the place. Past that the message says the road is too far from the place's other roads.

### Roads look wrong after a plugin update

Press **Rebuild all roads** once. It lays every road again with the current code.

### My mesh roads are empty after reopening the place

The place was saved before the meshes were uploaded. Press **Rebuild them** under Road settings, and turn on **Upload meshes automatically** so it does not happen again.

### My mesh roads look white in a playtest

Those meshes are not uploaded yet. A mesh made in Studio lives only in the Studio window you made it in, and Roblox does not copy it into a playtest, so the playtest gets an empty stand-in. Press **Upload** under Road settings and playtest again. Mesh buildings and mesh bridges work the same way.

## Buildings

### Buildings stopped changing when I resize them

With **Generator code** set to **In the plugin**, buildings rebuild only while the plugin is installed and enabled. Pick a copy in ServerStorage or ReplicatedStorage if they have to rebuild without it.

### An old building is missing a new feature

Load it in the Building Designer and press **Update building generator**.

## In the game

### The street lights are off

That is deliberate. Lights are placed switched off and tagged `CityLight`. The code to turn them on is in [using a city in your game](./game-integration.md#lights).

### Output says "Removed invalid attribute" in a playtest

Roblox lets each building keep 1 KB of settings while the game runs, and some buildings have more. The building still looks right, because its parts are saved with the place, and your place in Studio keeps every setting. It only matters if your game changes buildings while it runs. See [buildings at runtime](./game-integration.md#buildings-at-runtime).

### Does the plugin add scripts to my game?

Not for roads, buildings or generated cities. With the default settings those are geometry, tags and attributes. Four things do add scripts, and only when you add them yourself:

- A [train](./rails.md) carries the script that drives it. The same script works the lights and gates of the level crossings on its way.
- A car from **Spawn Car** carries the scripts it needs to drive.
- [Camera shots](./cinematic.md) that play in your game need a player script.
- **Generator code** set to a copy in ServerStorage or ReplicatedStorage stores the code that rebuilds buildings.

### Can I use the cities in a published game?

Yes. Some models and textures come from Roblox's free Creator Store packs: Modular Building Kit - Modern City, Forest Pack, Landscaping Pack - Duvall Drive, City Props Pack, City Road Pack and Realistic Material Variants - Duvall Drive. Roblox owns those. Every asset the plugin ships is open for use in any experience.

### Do I have to credit OpenStreetMap?

Yes, when the city comes from a real place. Its streets and building outlines are OpenStreetMap data, which is free to use under the [Open Database License](https://www.openstreetmap.org/copyright) as long as you name the source. Put this line in your game's description or its credits:

```
© OpenStreetMap contributors
```

The plugin reminds you in the build report, and a city built from a map keeps the line in its `MapCredit` attribute. A city from the **Generated** source uses no map data and needs no credit. Cities with real hills also use open elevation data. The build report lists those sources, and it is good practice to credit them the same way.
