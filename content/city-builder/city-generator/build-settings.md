---
title: Build settings
sidebar_position: 3
description: Terrain, building detail, roads, props, walls and optional details in the City Generator's build step.
---

The build step is the same for a real place and a generated layout. Each heading below is a group in the dock.

## Presets

**Presets** is the first group. Pick one from the **Preset** menu and it sets the groups below, and the Roads and Rails tools to match. Nothing is built until you press the build button. Each preset has a picture of the same small city built with it. Point at one in the menu to see it bigger. Once a place is loaded, the menu also shows how long the city would take. The menu says **Custom** when your settings match none of the presets.

The pictures show which ground each preset uses. Rough grass is terrain, with hills where the preset has them. Large blocks are part ground, and checkers are a base plate. The block lines and checkers are only in the pictures: the ground you get is plain green. The hills are an example, because yours come from the real place. Prop scatter is left out.

| Preset | What you get |
| --- | --- |
| **Full quality** | Everything on: the Realistic bundle's detailed buildings with yards, real hills, painted ground, footpaths, cars, props and game stops. The slowest build, with the most parts. |
| **High** | Facade buildings in mapped colors, real hills, painted ground, parked cars and street details. |
| **Standard** | What a new dock starts with. Facade buildings on flat terrain, with trees, cars and street furniture. |
| **Driving** | Smooth curves, real hills and clean curbs with no parked cars. Has game stops, such as gas stations and garages. |
| **Cartoony** | The Cartoony bundle with simple facades in flat colors, on flat part ground. |
| **Mobile** | Facade buildings from the Low detail bundle on a base plate, with a few trees and no small props. |
| **Low poly** | Graybox buildings in mapped colors on a base plate, with a few trees. |
| **Base plate** | Gray graybox buildings and plain roads on a base plate. No plants, props or sports fields. The fastest build. |

Buildings follow the map's outlines in all of them. On a generated layout the presets leave the land alone, because you pick it in Step 1. They never change **Build with**, **Max count**, **Max stories**, the lane width or the walls.

**Go back to my settings** undoes the preset and keeps anything you changed after it. Roads that already stand keep their look until you press **Apply to all roads** in the Roads dock.

### Save your own settings

Open **My saved settings**, type a name and press **Save my settings**. This keeps every setting of the City Generator, the Roads tool and the Rails tool. It leaves out the place, the tiles, where the city goes and the auto-upload switches. You can copy saved settings as text and send them to a friend, who pastes the text into **Preset text**.

If your settings use a bundle you made yourself, the other place needs that bundle too. Without it, the dock keeps the bundle it had and tells you.

## The estimate

Above the build button the dock shows an estimate: how many buildings and parts the city will have, and how long it takes to build. When the numbers are large it marks the build as a **Big build** and lists ways to lighten it:

- **Facade** or **Graybox** buildings
- **Mesh** roads, which use far fewer parts
- fewer tiles, fewer blocks, or a lower **Max count**

The time beside **Roads** includes shaping the ground under the streets. Untick **Roads** to see how much time that saves. **Ground paint** has a separate estimate. After a build, the plugin uses measured times to improve later estimates for the same settings.

## Terrain

| Setting | Options |
| --- | --- |
| **Ground** | The same three kinds as the road tools' [ground](../roads/ground.md), and a base plate. **Terrain** paints voxel terrain over the whole area, with water where the map or the layout has it. **Part ground** lays one plate under a flat city, or blocks and wedges under hills, with water as flat blue parts where the map or the layout has it. It moves with the city. **Base plate** is one flat slab under the whole city, with water as flat blue parts. Roads do not cut into it, so it builds the fastest, but tunnels and underpasses are hidden under it. **On the surface (baseplate)** lays no ground at all: the city stands flat at its build height and whatever is already there shows between the lots. |
| **Ground material** | Appears for **Part ground** and **Base plate**. **Bundle** follows **Bundles → Plants → Ground**. Choose a material here to override it for this city. |
| **Ground color** and **Presets** | Click a preset, enter RGB values or click the color chip to open the picker. The first preset restores the original green. Color tints the material you chose. When editing a city on Part ground, the color and material update in place. Undo restores the previous appearance. |
| **Land** | **Flat**, **Hills** from noise, or **Real**, which reads the place's real elevation. Real needs Terrain ground and a real place. A base plate and On the surface are always flat. |
| **Hill height**, **Hill spacing** | How far the hills rise and about how far apart they are. |
| **Exaggerate** | Multiplies real elevation differences. 1 keeps the map's scale. |

A generated layout has **Land shape** here instead. See [generated layouts](./generated-layout.md#land-shape).

## Buildings

**Build as** chooses what stands on the lots.

| Option | Result | Use it for |
| --- | --- | --- |
| **Bundle** | Detailed buildings and yards from the bundle. | Streets players walk. |
| **Facade** | Simple shapes that follow outlines, with repeating windows that look flat close up. | Skylines and background blocks. |
| **Graybox** | Plain blocks. The quickest build. | Blocking out a map and test builds. |

<video src={require("../img/change-buildings.mp4").default} poster={require("../img/change-buildings-poster.jpg").default} autoPlay loop muted playsInline controls style={{ width: "100%", borderRadius: 8 }} />

| Bundle | Facade | Graybox |
| :-: | :-: | :-: |
| ![Detailed buildings](../img/mode-bundle.jpg) | ![Simple shapes with window panels](../img/mode-facade.jpg) | ![Plain blocks](../img/mode-graybox.jpg) |

*One layout built three ways. The roads, lots and seeds are the same in all three.*

In every mode the [bundle](./bundles.md) still picks building types, plants, street furniture and lot bases.

| Setting | What it does |
| --- | --- |
| **Bundle** | The bundle the city is made from. |
| **Color style** | **Realistic** is light stone, concrete, gray, charcoal and muted blue. **Cartoony** is brighter pastel walls and colorful glass. |
| **Mapped colors** | On, Graybox blocks and Facade walls take the color the map gives each building. A generated layout has none. |
| **Rooftop units** | On, flat roofs get AC units, vents and stair huts. Turn it off for a game where nobody sees the roofs. |
| **Polygon buildings** | On, buildings stand on the map's real outlines where they clear roads and neighbors. Off, outlines round to rectangles. |
| **Max count** | Lots past this many, counted out from the middle, stay empty. |
| **Max stories** | Caps building height. Ready-made models keep their own height. |
| **Game stops** | On, ten stop buildings stand near the middle of the city: two gas stations, two garages, a car wash, a paint shop, a police station, a pharmacy, a hardware store and a supermarket. See [using a city in your game](../game-integration.md#game-stops). |

![A gas station stop with its canopy, pumps and price sign on a street corner](../img/stop-gas-station.jpg)

### Facade buildings as meshes

With **Build as** on **Facade**, two more rows show:

- **Build with** picks **Parts** or **Mesh**. Parts keep each building editable. Mesh joins each building's outside faces into about two meshes, which is far fewer parts and triangles. Switch it after a build and **Change buildings** turns the city's buildings into meshes, or back into parts, where they stand.
- **Auto-upload building meshes** uploads new building meshes to your Roblox account as they are made, from the City Generator and from the **Building Settings** pane.

Start with **Parts**, and switch to **Mesh** only when the city has too many triangles. A mesh building is no longer generated from settings. It can't be resized with the Scale tool, and its settings in the **Building Settings** pane stop applying. **Change buildings** turns a city's mesh buildings back into parts, so you can switch back at any time.

Each building needs about two mesh uploads, so a city of a few thousand buildings means thousands of uploads to your Roblox account.

A mesh made in Studio is lost if you save the place before uploading it. With auto-upload off, an **Upload** button shows at the end of the **Buildings** group while some wait. To make only some buildings meshes, select them and press **Mesh** in the [Building Settings pane](../buildings/placing.md#building-settings).

*A gas station from **Game stops**, with its driveways cut into the curb.*

### Change buildings

After a build, change one of these settings and **Change buildings** appears at the end of the group. It applies the new setting on the same lots and seeds as one undo step. A graybox city turns into a detailed one this way, and back.

## Roads

**Lane width** sets how wide the lanes are, and **Build with** picks parts or meshes. The colors and materials of the streets are in the bundle: press **Change road looks** to open them. After a build, **Change roads** applies a new look to the city.

Roads built as meshes have to be uploaded before the place is saved. See [mesh roads](../roads/drawing.md#mesh-roads).

**Road round the city** lays a road all the way round a city from the map, just inside its edge. Every street that leaves the city ends on it in a junction, so they all join up instead of stopping at the edge. Pick its size, from **2 lanes** to a **4-lane boulevard**, or **Auto** to match the widest street that leaves the city, up to 4 lanes. No buildings go outside it, and a wall from **Walls** can still stand round it. A [generated layout](./generated-layout.md) doesn't have this row. Its own **Ring road** option makes the outer streets four-lane avenues instead.

## Props

| Setting | What it does |
| --- | --- |
| **Parked cars** | On, cars stand in the curbside parking bays, picked from the bundle's list. Turn it off for a game with its own traffic. |
| **Courtyard props** | On, apartment blocks get waste containers behind the sidewalk and transformer kiosks in their courtyards. |
| **Trees and bushes** | On, parks, yards and streets get the bundle's trees, bushes and rocks. Off, none are planted. Trees in road medians stay, since they belong to the road. |
| **Sports fields and playgrounds** | On, the map's or the layout's pitches get goals and lines, and its playgrounds get swings. Off, that ground stays open and nothing is built on it. |
| **Road details** | On, the roads get manholes down the lanes, patched and worn asphalt, and utility covers in the sidewalks. Off, the roads stay clean. |
| **Prop scatter** | On, small props such as luggage, carts, paper, sandbags or tents are scattered once the street furniture is down. **Preset** picks which [Prop Scatter](../set-dressing.md) preset places them. |

**Change props** lays the plants and props again on a finished city.

## Walls

Turn on **Enable walls** to keep players and vehicles inside the city. Choose a **Wall style** and turn on **Preview walls** to see how it fits. The preview follows the ground of an existing city and uses flat ground before generation.

| Setting | What it does |
| --- | --- |
| **Wall style** | **Bundle** uses the wall chosen in the bundle's Buildings tab. You can also pick concrete, chain-link fence, shipping containers, a quarantine wall, a landscape or an invisible barrier. Hover over a built-in style to see a sample. |
| **Height** | How high the wall stands above the highest ground under each section. |
| **Thickness** | For the concrete and invisible walls. A thin wall lets a fast car through, so keep it to a stud or more. |
| **Distance from edge** | At 0 the boundary sits at the edge of the ground. Increase it to move the boundary toward the city. |
| **Below ground** | Extends the wall downward to close gaps on uneven ground. Its top stays in place. |

For a landscape, choose **Rolling hills** for open grassland, **Wooded hills** for trees and boulders, or **Mountains** for rocky peaks with snow caps. **Cartoony hills** and **Cartoony mountains** use bright, faceted slopes and low-poly trees.

| Landscape setting | What it does |
| --- | --- |
| **Full height** | Maximum height before sinking. Try 80 studs for hills or 160 for mountains. |
| **Sink below ground** | Lowers the scenery by 0–80% of its full height. The default 10% hides the straight base. At 160 studs and 25%, the landscape drops 40 studs, leaving peaks up to 120 studs above ground. |
| **Barrier depth** | Extends the invisible barrier underground to close gaps. This leaves the slopes and trees in place. |

| Cartoony hills at 80 studs | Cartoony mountains at 160 studs |
| :-: | :-: |
| ![Blender preview of green hills with low-poly trees](../img/walls-cartoony-hills.png) | ![Blender preview of snow-capped peaks with pines](../img/walls-cartoony-mountains.png) |

The slopes extend outward from the invisible barrier. Sinking them leaves the barrier at the city boundary. The city seed sets the skyline and tree placement. Changing **Plants and props** leaves this scenery alone.

On an existing city, choose **Add walls** or **Update walls** to apply your settings. Turning off **Enable walls** keeps any walls already built. Use **Remove walls** to take them away.

![A small city on its block of ground with a wall around the edge](../img/walls-city.jpg)

| Quarantine wall | Shipping containers |
| :-: | :-: |
| ![Concrete panels with a hazard band, razor wire and floodlights](../img/walls-quarantine.jpg) | ![Stacked shipping containers in mixed colors](../img/walls-containers.jpg) |

## Optional details

Tick the details you want and **Generate city** lays them. Tick more after a build and **Add details** lays them on that city.

- **Door paths.** A path from every building's door to its street. Paint on terrain, paving slabs on part ground.
- **Ground.** Grass variation, sandy shores and mapped ground materials. Terrain only.
- **Footpaths.** Paths that connect streets across open blocks. Plants and props along the new paths are cleared.

Ground and footpaths take longer on large areas.

## Build

**Generate city** builds the city. Once a city exists the button splits in two.

- **Regenerate** replaces the selected stages of the city you are editing, as one undo step.
- **Generate new** builds a second city and leaves the first one standing. Move **Position** first, or the new city lands on top of the old one.

The **Stages to build** group picks the stages: ground, roads, buildings, and plants and props. With a stage unticked, Regenerate keeps what the city already has for it. **Road warnings** adds red markers where a road is missing or disconnected.
