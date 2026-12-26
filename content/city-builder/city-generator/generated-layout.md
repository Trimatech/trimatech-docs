---
title: Generated layouts
sidebar_position: 2
description: Build a city from a seed with no map download. Set the street pattern, district, blocks, parks, river and land shape.
---

Set **Source** to **Generated** and the City Generator makes its own street layout. It needs no map server, and the same settings always give the same city.

The whole layout is one step, **Lay out city**. The map in the dock redraws on every change.

<img src={require("../img/dock-generated-layout.png").default} alt="The City Generator dock with Source set to Generated, showing the layout map and the Land and Blocks groups" width="360" />

## Start from a preset

**Presets**, above the map, has six cities to start from. Click one and the map shows its streets. Nothing is built until you press **Generate city**, and a city that already stands is left alone.

| Preset | What you get |
| --- | --- |
| **Small town** | Bent streets and buildings of up to four stories on low hills, with a walkable old town. |
| **Downtown** | A tight grid of towers with a wide avenue every second street. |
| **Suburb** | Houses with yards on bent streets, with parks and ponds. |
| **Industrial coast** | Big factory blocks by the sea, inside a ring road. |
| **Island city** | Towers on a hill, houses by the shore and sea all round. The largest of the six, and the slowest to build. |
| **Main street** | The cartoony shopping street described below. |

A preset sets the whole layout, the land and **Max stories**. Your bundle, building style, ground and road settings stay as they are, with two exceptions:

- A preset with a sea needs ground that can show water, so **On the surface** changes to **Part ground**.
- **Main street** brings its own bundle, ground and roads. Pick another preset or street style and your own settings come back, except any you changed in the meantime.

**Go back to my settings** puts the dock back to how it was before you picked a preset.

### Save and share your own

Open **My presets** under the cards. Type a name and press **Save my settings** to keep the layout, the land and **Max stories** as they are now.

- The check mark uses a preset.
- The copy button shows the preset as text. Click the text, copy it and send it to a friend.
- The trash button deletes a preset. **Bring it back** undoes that.

To add a friend's preset, paste its text into **Preset text** and press **Add from text**. Text that is not a preset changes nothing.

## Generate Main Street

1. Choose **Generated → Lay out city → Streets → Main Street**. This selects the **Cartoony** bundle, flat part ground, part roads and catalog buildings. Choosing another street style brings your own settings back.
2. Set **Open field width** from 120 to 440 studs. The default field is 320 by 120 studs. Relative to the build origin it runs from X −70 to 250 and Z 0 to 120. The street runs along X at Z −44.
3. Use **Shuffle** for different building sizes, colors, heights, shop signs and roof spires. Keep **Max count** at 82 or higher for the full street and skyline. A lower **Max stories** still limits tower heights.
4. Set **Park swings** and **Ponds in parks**, then enable **Plants and props** to place one editable **Low Poly Park**.
5. For an optional backdrop, open [**Build → Walls**](./build-settings.md#walls), turn on **Enable walls** and choose **Cartoony hills** or **Cartoony mountains** under **Wall style**. Use **Preview walls** to adjust **Full height** and **Sink below ground** before generating.

To place the same park anywhere, choose **Buildings → Cartoony park → Low Poly Park**. Resize its footprint to grow the pond, extend the paths and fence, and add trees, seating and play areas. Small plots shrink the furniture to fit. In **Inspect Buildings**, turn off **Duck pond** for a picnic lawn, set the duck count from 0 to 12, or toggle the swings, sandbox, picnic tables, benches, arch, fence and boulder groups. Set **Tree density (%)** to 0 for an open lawn or change **Seed** for a different mix of trees. Regenerating **Plants and props** replaces the park using the city settings.

The 32 street buildings include eight named shops and 24 apartments. The 50 skyline towers stand behind them. The street buildings start with recessed opaque windows and closed entrances. Select one in the Building inspector to change its settings. The crossing, shelter, benches and curbside hydrants are road items.

The open field leaves room for your own playable building and equipment. Add game-specific vehicles, signs, interactions and spawn points in your game.

## Try a small Cartoony city

![A four-block Cartoony city with apartments, shops and a library around the central crossing](../img/cartoony-grid.jpg)

1. Choose **Grid**, **Whole city** and **2** blocks in each direction. Set the block width to **180** and depth to **150**, **Avenue every** to **3**, **Parks (%)** to **0** and the seed to **41**. Leave the river and other extras off.
2. In [build settings](./build-settings.md), choose **Part ground**, **Flat** land and **Parts** for roads. Set **Build as** to **Bundle** and choose **Cartoony**. Set **Max count** to **100** and **Max stories** to **8**. Turn off **Polygon buildings**, **Door paths** and **Game stops**.
3. Build the city. In the example above, all 42 lots filled. Lowering **Max count** to **32** left ten empty lots. If you see gaps, check the build report before changing the layout.

## Streets and districts

| Setting | Options |
| --- | --- |
| **Streets** | **Grid** is straight. **Organic** nudges the crossings and leaves a few side streets out. **Main Street** puts a shopping street, open field and park in front of a skyline. |
| **District** | **Whole city** runs from towers in the middle through mid-rise blocks to houses at the rim, with factories in one corner. **Downtown**, **Apartments**, **Suburb** and **Industrial** zone every block as one kind, which suits a few blocks added to a place. |

## Blocks

- **Blocks across** and **Blocks deep** set the size of the city. One block is a valid layout.
- **Block width** and **Block depth** set each block's street frontage in studs.
- **Avenue every**, in the **Avenues** group, sets how often a street is a four-lane avenue, counted from the middle. 0 builds two-lane streets only.
- **Parks (%)**, in the **Zoning** group, sets the share of blocks left as parks.

## Extras

| Setting | What it does |
| --- | --- |
| **River** | A river down a column of its own, green on both banks, bridged where an avenue crosses it. Needs at least three blocks across. |
| **Sea** | **Coast** lays the sea along the south side. **Square island** rings the city with sea. **Island** does too, in a shape the seed picks. |
| **Ponds in parks** | Most parks big enough get a pond in the middle. |
| **Ring road** | The streets around the edge of the city are four-lane avenues, so traffic can go around it. |
| **Old town** | The side streets around the middle blocks are walkways closed to traffic, and those blocks hold mid-rise shops and apartments instead of towers. |
| **Uneven blocks** | On for a new city. Lots get mixed widths and depths, some buildings stand back from the sidewalk, and shops line the avenues. In an **Organic** layout the side streets bend too. Turn it off for blocks that all match. |
| **Roundabouts where avenues cross** | Each crossing of two avenues becomes a two-lane roundabout. The four blocks around it lose their corner lots. |

Signs over the avenues point to the city center and show how far it is by road. **Suburb** and **Industrial** layouts have their center outside, to the north. An avenue with no way to the center straight ahead gets no overhead sign.

**River** and **Sea** are in the **Land** group. **Ring road** and **Roundabouts where avenues cross** are in **Avenues**. **Old town** and **Ponds in parks** are in **Zoning**. **Uneven blocks** is in **Variation**, under the seed.

Rivers and seas are dug as water on Terrain ground. Part ground lays them as flat water parts on the plate, with nothing dug. On the surface leaves a river as a green strip and the shore dry.

| From above | With a coast |
| :-: | :-: |
| ![A generated layout from straight above: a grid of blocks split by a river, with roundabouts and ponds](../img/city-plan.jpg) | ![The same city seen from the sea](../img/city-coast.jpg) |

*An organic layout of 7 by 5 blocks with a river, a coast, ponds and roundabouts.*

| Island | On its streets |
| :-: | :-: |
| ![A city on an island with towers in the middle and houses at the rim](../img/island-city-aerial.jpg) | ![A signalized junction on the island with the downtown towers behind it](../img/island-city-street.jpg) |

*A generated city with sea all round it: towers in the middle and houses at the rim.*

## Land shape

With **Land** set to **Hills**, **Land shape** picks the hills.

| Shape | Result |
| --- | --- |
| **Rolling** | Hills anywhere, from noise. |
| **Valley** | A low middle with the ground rising toward the edges. |
| **Hilltop** | A crowned middle with the edges falling away. It suits an island. |
| **Hillside** | The whole city tilted one way. With a coast, it climbs away from the water. |
| **Ridge** | A spine across the city with slopes down both sides. |
| **Terraces** | Level shelves joined by short climbs. |

**Hill height** sets how far the shape rises.

## Seed

Both are in the **Variation** card. **Seed** fixes every random choice. **Shuffle** rolls a new one. Write the seed down to get the same city again in another place.

## How lots are cut

Each block is ringed with lots from junction to junction. The block's longer sides take the corners, and corner lots are rounded off where the curb is. Each corner's sidewalk is sized to the building on it, so the pavement runs right up to the wall.

After the layout, the build step is the same as for a real place. See [build settings](./build-settings.md).
