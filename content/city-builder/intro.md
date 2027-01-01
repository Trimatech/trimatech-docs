---
slug: /
title: City Builder
sidebar_label: Overview
sidebar_position: 1
description: A Roblox Studio plugin that draws roads and rails, places buildings that resize, and generates whole cities.
---

<img src={require("./img/icon.png").default} alt="" width="96" height="96" className="plugin-icon" />

City Builder is a Roblox Studio plugin for making cities. You can draw one road at a time, place one building at a time, or generate a whole city from a real map and then keep editing it by hand.

[Get City Builder on the Creator Store](https://create.roblox.com/store/asset/136382184501618).

[Play the demo on Roblox](https://www.roblox.com/games/104065693010388/City-Builder-Demos) to drive around cities made with the plugin. The plugin's own tools are not in the demo.

<video src={require("./img/hero-orbit.mp4").default} poster={require("./img/hero-orbit-poster.jpg").default} autoPlay loop muted playsInline controls style={{ width: "100%", borderRadius: 8 }} />

*A generated city: 35 blocks with a river, a coast and roundabouts where the avenues cross.*

| Roads | Buildings | Cities |
| :-: | :-: | :-: |
| ![Roads on terrain with an overpass, a tunnel, a roundabout and a river bridge](./img/roads-network.jpg) | ![A row of buildings from glass towers down to houses](./img/buildings-lineup.jpg) | ![Tallinn's Old Town built from its map](./img/tallinn-aerial.jpg) |
| Draw roads that bridge, tunnel and join by themselves. | Place buildings that lay themselves out at any size. | Generate a city from a real map or from a seed. |

## Things to try

- [Build a four-block Cartoony city](./city-generator/generated-layout.md#try-a-small-cartoony-city) from a seed, then [turn an apartment into a shop](./cartoony-apartments.md#turn-an-apartment-into-a-shop).
- [Run a passenger train](./rails.md#run-a-train), name a station and board at an open door.
- [Add street furniture and speed bumps](./roads/editing.md#items-on-the-road) or [widen a car wash](./buildings/placing.md#resize-a-game-stop) to add two lanes.

## Whole cities

![Midtown Manhattan seen from above, with the Empire State Building in the middle](./img/new-york-aerial.jpg)

*Midtown Manhattan, built from its map. The building outlines and heights come from OpenStreetMap.*

| Liberty Park | A generated island |
| :-: | :-: |
| ![A district of houses around a large park, seen from above](./img/liberty-park-aerial.jpg) | ![A city on an island with towers in the middle and houses at the rim](./img/island-city-aerial.jpg) |
| A whole district around its park. | A layout made from a seed, ringed by sea. |

## What is in it

The plugin adds one toolbar with these buttons.

| Button | What it opens |
| --- | --- |
| **City Builder** | The main dock. Its tool tiles are Roads, Rails, Buildings and Polygon building. |
| **City Generator** | Builds a city from OpenStreetMap or from a layout made by a seed. |
| **Building Designer** | Turns a placed building into your own style: pieces, colors, materials, roof. |
| **Inspect Buildings** | Select a building to edit its settings in the pane on the left. Hover over a cell to change its piece. |
| **Lighting** | Lighting presets and one section per effect: sun, atmosphere, clouds, color grading. |
| **Prop Scatter** | Scatters small props over a city by rules, such as litter, sandbags, roadblocks or stunt ramps. See [Prop Scatter](./set-dressing.md). |
| **Cinematic** | Camera shots for trailers and intros, made from presets and played in Studio or when a player joins. See [Cinematic](./cinematic.md). |
| **Spawn Car** | Puts every drivable car on the ground in front of the camera. Press Play and walk up to one to drive. |

## At street level

<video src={require("./img/street-drive.mp4").default} poster={require("./img/street-drive-poster.jpg").default} autoPlay loop muted playsInline controls style={{ width: "100%", borderRadius: 8 }} />

*The same city from the road. Every street, crosswalk, signal and building here was generated.*

## Where to start

- New to the plugin? Follow the [quick start](./quick-start.md). It draws a road, places a building and generates a small city.
- Building a road network by hand? Start with [drawing roads](./roads/drawing.md).
- Want a city in a few minutes? Go to the [City Generator](./city-generator/real-place.md).
- Filming a trailer or a game intro? Open the [Cinematic](./cinematic.md) dock.
- Making a game on top of a generated city? Read [using a city in your game](./game-integration.md) for the tags the plugin leaves on lights, parking spaces and props.

## How the plugin treats your place

A few rules hold everywhere in the plugin, and knowing them makes the rest of the docs shorter.

- Every edit is one undo step. A whole generated city is one undo step too.
- Everything the plugin builds goes under `CityBuilderOutput`. A place has one road network and one rail network, so any two roads can meet.
- Buildings are generated from settings, not stored as fixed meshes. Resize one with Studio's Scale tool and it lays itself out again at the new size. The exception is a building you turn into a mesh, which stays the shape it was. See [facade buildings as meshes](./city-generator/build-settings.md#facade-buildings-as-meshes).
- Lights the plugin places start switched off, so a city does not light itself in the editor. Your game turns them on. The snippet is in [using a city in your game](./game-integration.md#lights).
