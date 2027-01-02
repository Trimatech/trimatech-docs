---
title: Building from a real place
sidebar_position: 1
description: Find a place on the map, pick an area, load its streets and buildings, and generate the city.
---

The City Generator builds a city in three steps: pick a place, pick an area, build. Set **Source** to **Real place** at the top of the dock.

<video src={require("../img/tallinn-orbit.mp4").default} poster={require("../img/tallinn-orbit-poster.jpg").default} autoPlay loop muted playsInline controls style={{ width: "100%", borderRadius: 8 }} />

*Tallinn's Old Town, 520 metres across, built from its map with the Realistic bundle.*

| From above | From the street |
| :-: | :-: |
| ![Midtown Manhattan seen from above, with the Empire State Building in the middle](../img/new-york-aerial.jpg) | ![A Manhattan avenue between towers, with crosswalks and traffic signals](../img/new-york-street.jpg) |

*Midtown Manhattan, built from its map. Towers take their outlines and heights from the map.*

| From above | From the street |
| :-: | :-: |
| ![A district of houses around a large park, seen from above](../img/liberty-park-aerial.jpg) | ![An avenue meeting a side street lined with parked cars and low apartment blocks](../img/liberty-park-street.jpg) |

*Liberty Park, a district of houses and low blocks around a park.*

Cities built this way use OpenStreetMap data. If you publish one, put "© OpenStreetMap contributors" in your game's description. The [FAQ](../faq.md#do-i-have-to-credit-openstreetmap) says more.

## Step 1: Select place

Find the place one of three ways.

- Type a name and press **Find place**.
- Type a latitude and longitude.
- Find the spot on openstreetmap.org, center it there, and paste the page's URL. This is the quickest way to land on an exact block.

Six quick picks under the search skip the typing: Amsterdam, Tallinn, Paris, New York, Pärnu and Malé.

The dock draws a map of the place's main roads, water and parks. The same map is laid on the ground, and the 3D view zooms to it.

## Step 2: Select area

A city is built from square or hexagon tiles, so it can have any outline.

A new place opens with nine squares, or seven hexagons, marked in its middle. Keep them or change them. When their streets have loaded and most run the same way, the tiles turn once to line up with them, and a notification says by how much. Tiles you have already changed stay as they are, and so do tiles over a tangle of streets. Press **0°** to turn them back.

1. Press a **Quick select** number to mark that many tiles at once, all with buildings. They go round the tiles you have marked, or in the middle of the map when there are none.
2. The map also lies on the ground in the 3D view, with the same tiles drawn over it. You can mark tiles on either map as soon as the place has loaded.
3. Click a tile to turn it on, and click it again to turn it off. Drag to do the same to several. On the dock's map, drag with the right mouse button to look around and scroll to zoom.

Picking another tool, such as Studio's Select or Move, stops the marking in the 3D view. To go on, press **Mark tiles in the 3D view** or click a tile on the dock's map. After a build, marking goes on by itself, with the map laid out beside the city you have.

| Setting | What it does |
| --- | --- |
| **Quick select** | Marks 1, 9, 25, 49 or 81 squares, or 1, 7, 19, 37 or 61 hexagons. A red number is bigger than any city we have timed, and Studio may run out of memory. |
| **Tile shape**, **Tile size** | The grid the tiles lie on. Changing either clears the marks. |
| **Rotation** | Turns the tiles on the map about their own middle. The city is built with the tiles square to the world, so roads along them come out along X and Z. |
| **Rotate to roads** | Finds the main road direction under the tiles and turns them to match. |

The shape, size and rotation are fixed for a city once it is built.

**What this city costs** shows what the marked tiles need: memory, build time and mesh uploads. A bigger city needs more of each. Yellow means a lot, and red means the city may be too big. Roads built with **Parts** need no uploads but take more memory than **Mesh** roads. The upload count is the least to expect, because bridges and dense streets add more.

**A click gives** picks what a tile gets when you turn it on. To change a tile that is already on, use its squares. New tiles and tiles that get more are hatched, and tiles you take away turn red.

Each marked tile has three squares when you are close enough to see them.

| Square | What the tile gets |
| --- | --- |
| **T** | Terrain only. |
| **R** | Terrain and roads. |
| **B** | Terrain, roads, buildings, plants and props. |

A click on the highest marked square takes the tile down one level. The round **+** on the outline adds a ring of tiles all the way round.

Once the map detail of a marked tile has loaded, it also says how many buildings and how much road the map has there. Under the buttons, **Tiles** adds these up for all marked tiles, and shows how much of the roads one city can hold you have used. Past that limit the smallest streets are left out.

| Key | What it does |
| --- | --- |
| **1**, **2**, **3** | Picks the level a click gives. |
| **Shift** + drag | Takes tiles off. |
| **G** | Adds a ring. |
| **Backspace** | Undoes the last marks. |
| **Esc** | Stops marking in the 3D view. |

Streets and buildings load by themselves when you pause. Tiles that are still loading say so.

To make a built city bigger, mark more tiles, or raise ones you have, and press **Add the new tiles**. Only those are built. The tiles you already have stay as they are, with everything you changed by hand.

- Land runs about 100 m past the tiles and streets up to 90 m, to the next junction they meet. The next tile carries on from those ends, so the streets you have stay as they are.
- A building on the edge of a tile is built whole, with whichever of its tiles you build first.
- New tiles use the bundle and settings the city was built with.
- One undo takes the new tiles away again.

Tiles you lower or take away stay as they are until you press **Regenerate**. That builds the whole city again, so changes you made by hand are lost.

Tiles only line up with the city where it was built. If the map has moved, press **Put the map back**.

Cities made of tiles have no city walls and no road round the city. The map opens 1.6 km from the place in each direction. Mark tiles near its edge and more of it loads on that side, up to 8 km out.

Under **Position**, **Set from camera** puts the map under the middle of the view. **Show map on the ground** lays it flat where the city will be built, at build size.

#### Cities from earlier versions

A city that an earlier version built from a rectangle opens as square tiles that cover it. Their size is fitted to the rectangle, so it can be an odd number of meters.

- With the tiles left as they are, everything works as before. **Regenerate** builds the same rectangle again, walls and the road round the city included.
- Mark more tiles and press **Add the new tiles** to make it bigger. New streets carry on from where the old ones stop. City walls are taken away, since they stand where the new tiles go. Ground you shaped by hand within 64 studs of the old edge can be laid again there.
- **Regenerate** with tiles added or taken away builds the whole city from tiles, so its land runs on past them.
- Cities from before October 9, 2026 lie the other way round on the map. Regenerate one before you add tiles to it.

### Load the detail

Under **Map detail**, press **Load detail**. The plugin fetches every street, building outline, land use and mapped tree under your tiles, and the map redraws with buildings colored by zone.

Start small, and read the estimate in Step 3 before you build. A city holds at most 4,000 road segments. Over that, the plugin keeps the main roads and the streets that branch off them.

## Step 3: Build

The build step's settings are covered in [build settings](./build-settings.md). The defaults give a detailed city on flat Terrain.

Press **Generate city**. The dock folds its settings away and opens **Build progress**, which lists each step with its time and shows how long is left. When the build ends, its report is there too. Open **Step 3** again to change settings.

The generator works in this order.

1. Shapes the land: flat, hills, or the place's real elevation.
2. Lays the streets as the same road network the Roads tool draws.
3. Cuts lots, one per mapped building outline, then along streets where nothing is mapped.
4. Lays the ground and builds the roads.
5. Stands a building on each lot, sized to the lot and to the storeys the map gives.
6. Plants trees, fills parks and woods, and lines the streets with lamps.

![The built Tallinn seen from straight above, its streets and blocks matching the map](../img/tallinn-plan.jpg)

*The same build from above. Streets, block shapes and building outlines come from the map.*

## Traffic from the map

Where OpenStreetMap provides enough detail, the generator places traffic signals, stop and yield signs on the relevant approaches, crosswalks, speed limits and speed bumps. It also reads supported traffic sign codes. Directions to an airport or city center can appear on overhead signs when the destination is known.

Bus lanes and bus stops come from the map too. A bus lane is painted beside the curb it runs along, on roads that keep a lane for cars. A bus lane in the middle of a road, or one that runs against a one-way street, is left out. A bus stop stands on its own side of the street, moved a little where a junction, crosswalk or driveway is in the way. It gets a shelter when the map says it has one and no lot is in the way. Where the map has no bus stop within 500 m, big roads get made-up ones. Bus lanes have "BUS" painted in them, and bike lanes have a bike symbol.

Bike lanes painted on the real road are painted on yours, and the road is laid wider so cars keep their lanes. Bike tracks behind the curb are left out. Parking follows the map as well: parking spaces on the sides it lists, and none on a street where it says parking is not allowed. A narrow street with parking on both sides gets it on one, so cars can still pass. Side streets the map says nothing about get a made-up row of parked cars.

Turn lanes follow the map too. Where it says which way each lane goes at a junction, the arrows on the road say the same, and a two-way road may give more of its lanes to the side that needs them. Where the lanes or streets in your city do not match the map, the junction keeps the arrows City Builder picks. Change any of them in **Roads → Edit**.

Where the map shows more lanes at a junction than the street has, City Builder makes the end of the street wider and adds the missing turn lanes. A short street gets wider all the way along. The street stays as it is when there is no room, on bridges and in tunnels, and on most roads with an island in the middle.

The bundle’s [sign pack](./bundles.md#plants-and-props) chooses local sign faces and speed units. Map coverage varies. Check the junction in **Roads → Edit** and use the [road controls](../roads/editing.md#items-on-the-road) to move a crossing or add missing signs and speed bumps.

## Squares and walking paths from the map

Squares on the map are paved and kept open. Only buildings that are really there stand on them. Tick **Footpaths** to lay the real walking paths from the map, including paths through parks and between buildings. A path stops at buildings and water, and joins the sidewalk where it meets a street. If the map shows no path through an open block, City Builder makes one up.

## Benches, hedges and fences from the map

Benches, trash cans, fire hydrants and mailboxes stand where the map has them, using the models in your bundle. Bike racks stand there too, as a row of City Builder's own bike stands, one for every two bikes the map gives and 8 at most. One that would stand in a road or a building moves up to 3 m, or is left out. Within 150 m of a real one, the plugin does not make up more of the same kind. Lights in parks and squares come from the map too, if your bundle has street lights from the plugin's own set.

Hedges, fences and walls follow the map and the ground. They stop at roads, sidewalks, building lots, driveways, water and train tracks, and leave a gap where a path goes through. A fence is made of rails, wooden boards or wire mesh, as the map says, and of rails when it does not. Hedges need a bush in your bundle, and go away when **Trees and bushes** is off.

## Gas stations from the map

A gas station on the map gets City Builder’s own gas station model, within 60 m of the real spot. It needs a straight, level street with about 30 m of free curb, so on short blocks it is left out. It stands even when **Game stops** is off, but not in a graybox city. With **Game stops** on, no other gas stations are made up once a real one stands.

## Tram tracks from the map

If the place has trams, the city gets their tracks. In a street, the rails sit in the road and follow its lanes. Away from streets, they run on a bed of their own, and no buildings or trees are put on it. A track is left out where it can't fit, such as over water. Overhead wires hang above the tracks from poles on the sidewalks, unless the map says the trams run without wires. Tram stops from the map stand on the sidewalk beside the track. If a bus stops at the same spot, they share one stop. You'll find the tracks in the city's `Tramways` folder, and you can delete any you don't want. The wires and poles are in `Props`. If you move a road later, its tram tracks stay where they were.

## Freeways

Mapped freeways keep each direction as its own road without sidewalks. Slip roads join their carriageway. Freeways pass other roads in open trenches or on bridge decks, and stacked freeway ways stay at separate heights through interchanges.

A freeway keeps its slope through bends and slip-road junctions. Sharp corners remain level.

## Scale

A city is built at 280 mm per stud, about 3.57 studs per metre. This matches the building kits and the drivable cars. A saved city keeps its own scale.

## What the city is

The city is a Folder, so nothing groups it into one object. Its buildings, plants and props are Models, filed in folders by map chunk. The whole city is one undo step.

What could not be built is counted on the city folder as attributes, such as `DroppedRoads` and `UnfilledLots`.
