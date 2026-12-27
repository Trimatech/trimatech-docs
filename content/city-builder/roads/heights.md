---
title: Heights, bridges and tunnels
sidebar_position: 2
description: Grade a road to the ground, climb at an even slope, hold a height, and let the plugin build decks and tunnels.
---

In **Draw → Road height**, choose how the road follows the ground. The plugin turns a road into a bridge or a tunnel on its own when it runs far enough above or below the ground.

## Height modes

| Mode | What the road does |
| --- | --- |
| **Follow** | Grades to the ground under it, cutting and filling where it has to. Use it for ordinary streets. |
| **Slope** | Climbs evenly to the ground where you click, plus the level. Use it for ramps. |
| **Hold** | Keeps the height the last road ended at, plus the level. Use it to carry a deck across a valley. |

**Level** is how far above or below the ground a Slope ends or a Hold runs, in whole road levels of 48 studs. One level is enough for a road to pass over another. Press **X** to raise it and **Z** to lower it while drawing. Both keys switch Height to Hold. Pick Slope again afterwards to climb to the new level instead.

**Hug ground** sets how much of the ground's rise and fall a Slope keeps between its ends. At 0 it climbs at one even grade, bridging dips and cutting through crests. At 100 it rides the hills like Follow.

Steep roads are allowed. The plugin warns about a steep grade and builds it anyway.

## Bridges

A road far enough above the ground stands on a deck with piers. You do not pick a bridge tool. Draw with **Hold** or **Slope** across a dip, or raise the road with **X**, and the deck appears where the ground falls away.

![A two-lane road crossing a river on a short bridge deck](../img/roads-water-bridge.jpg)

Open **Draw → Bridges**. **Bridge** picks the bridge type for the road, and **Bridge color** its paint. Choose an installed MaterialVariant directly, or select a part in Studio and pick **Like the selected part** to copy its tint, material, variant, transparency, reflectance and shadow setting. The bridge’s Edit card offers both options and your saved presets. The sliders button beside **Bridge color** [edits the look](drawing.md#use-a-custom-material) and saves a finish. **Guardrail**, in the Draw settings card, sets the railing a deck gets.

**Auto, by span** is the default. A road raised over land stays a deck on piers, however long it runs: over flat ground, across a dry valley or over another road. Arches, cable-stayed and suspension bridges only go up where the road crosses water. There Auto measures the span as the water plus 24 studs of each bank and picks by its length: a beam under 100 studs, an arch to 260, cable-stayed to 700, suspension past that. On a long raised road that crosses a stream, only the stream gets the bridge, and the rest of the road stays on piers. Pick a type yourself and the road builds it over land too. The [Edit](./editing.md) tool's violet bridge disc changes the type of a road you already drew.

### Light bridges

Big bridges take a lot of parts. A long steel arch can take over 300. Each of these types has a light version built from far fewer:

| Type | Light version | Parts over a 240-stud gap |
| --- | --- | --- |
| Steel arch | **Light arch**: 8 straight pieces per arch and a few hangers | about 160 → about 50 |
| Steel truss | **Light truss**: a zigzag truss with no upright posts | about 90 → about 50 |
| Cable-stayed | **Light cable-stayed**: 3 parallel cables each way | about 50 → about 30 |

A plain **Beam on piers** is lightest of all, at around a dozen.

**Auto, fewer parts** picks by the span the same way Auto does, but from the light types: a light arch up to 260 studs and light cable-stayed up to 700.

While you draw a road onto a bridge, the tip by the cursor names the bridge it builds and about how many parts it takes. Press **B** to switch to the next type. The tip names the type for a moment, and the number changes. The count covers piers, beams, railings and steelwork, not the road surface on the deck, which is the same for every type.

### Mesh bridges

Tick **Mesh bridge** before you draw, and the bridge is built as a few meshes instead of a part per block. It makes one mesh for each color and material, and keeps the parts you can walk on apart from the parts you can't. Cables, hangers and the beams that cross over the road don't collide, so nothing can block the way under them. Each beam or cable runs as one piece through its joints, and faces hidden inside another block or under the ground are left out. That cuts the triangles by about a third. The tip by the cursor then shows the mesh count and about how many triangles they hold.

To switch a bridge you already built, click the disc over its deck with the Edit tool and pick **Mesh bridge**. This works in a Parts road network too, so you can keep roads as parts and only make the bridges meshes.

A mesh made in Studio has to be uploaded before you save the place, the same as a mesh road. While some wait, an **Upload** button shows under the **Mesh bridge** box. See [mesh roads](./drawing.md#mesh-roads). If Roblox refuses a mesh, the bridge is built from parts and counted under **Road settings** as needing a rebuild, which tries the meshes again.

With **Bridge over water** on, a road drawn across water climbs to a bridge deck and comes back down by itself. With it off, the road is refused until you raise it with Level.

## Tunnels

A road far enough below the ground bores a tunnel. On terrain the plugin cuts the bore, lines the walls and builds a portal that fits the hillside at each end. The quickest way to make one is to draw with **Hold** straight into a hill.

![A four-lane road entering a tunnel through a grass hill](../img/roads-tunnel.jpg)

Open **Draw → Tunnels**. Pick a shape and lighting independently.

- **Tunnel** sets the shape of the ceiling and both entrances. Choose **Box, flat roof**, **Arched roof** or **Round bore**.
- **Tunnel lights** offers **Ceiling lamps**, **Wall lamps**, **Light strip** and **No lights**. The strip runs along the roof.

**Extra width per side** moves each wall out by 0 to 12 studs. **Extra height** raises the roof by 0 to 24 studs. Both openings match the wider, taller tunnel. A taller portal moves deeper into the hill if the roof needs more cover. If the hill is too low, the road stays in a cutting.

| Box tunnel at the original size | Arched roof, 8 studs more on each side and 10 overhead |
| :-: | :-: |
| ![Two lanes pass through a flat-roofed portal with ceiling lamps](../img/road-tunnel-box.jpg) | ![The same two lanes pass through a taller arched portal with wall lamps and more room on both sides](../img/road-tunnel-enlarged.jpg) |

### Tunnel details

Under **Extra height**, turn on any combination of these options. They start off, so existing roads keep their appearance.

- **Safety stripes** paint a yellow band along each wall.
- **Reflectors** add white markers in dark frames at regular intervals. They work with or without the stripes and cast no light.
- **Utility pipes** run red pipes along both walls and turn into the wall beside doorways.
- **Maintenance doors** add green service doors with vents and handles.
- **Access hatches** add round, bolted covers on the opposite wall.
- **Fire extinguisher cabinets** add red cabinets beside the doors or on their own.
- **Ceiling fans** hang pairs of jet fans in tunnels at least 120 studs long. They leave the center clear for lights.

Doors, hatches and cabinets appear in stretches of 20 studs or more. Each fixture uses one mesh with the small details painted onto it. The doors stay closed and the fan blades are stationary. Only the cabinets have marker lights. Select **No lights** to switch off the markers along with the main lights.

![A road tunnel with wall lamps, utility pipes, safety stripes, service doors and ceiling fans](../img/road-tunnel-details.jpg)

| Maintenance door and extinguisher cabinet | Access hatch |
| :-: | :-: |
| ![A vented green door beside a red fire extinguisher cabinet](../img/tunnel-service-door.jpg) | ![A bolted access hatch between two sections of safety stripe](../img/tunnel-access-hatch.jpg) |

![A close look at the two jet fans above a road tunnel](../img/tunnel-jet-fans.jpg)

### Resize an existing road tunnel

In **Edit**, click the road between its ends and open **Tunnels**. The card shows that segment’s current settings. Change any setting to apply it immediately. Click another segment to switch. Your **Draw** settings stay the same.

To apply the same settings to several segments at once, use **Upgrade**.

1. Choose **Upgrade → Tunnels only**.
2. Set the shape, lighting, wall details, width and height. For the wider opening above, enter **8** for **Extra width per side** and **10** for **Extra height**. The opening gets 16 studs wider overall.
3. Click one road or drag across several segments. The lanes, sidewalks, road type and bridge settings stay the same.

Set both numbers to zero and apply again to restore the usual dimensions. For a railway, see [editing rail tunnels](../rails.md#tunnels-and-bridges). The [video](../rails.md#track-options) shows rail tunnels at **0:36**, road tunnels at **0:51** and tunnel details at **0:57**.

## Roads over roads

Two roads at different levels cross without making a junction. Draw the first road, press **X**, and draw the second across it. The upper road gets a deck over the lower one and returns to the ground past it.

![A road on a deck with piers passing over a four-lane road](../img/roads-overpass.jpg)

For a full interchange with ramps, use a premade one from the [Junctions](./junctions.md) tool.

## Where the height is measured

Heights are the ground's drawn surface. Terrain draws its surface about 2 studs above the level its voxels are filled to, and the plugin accounts for that, so a road meets the grass beside it with no step.
