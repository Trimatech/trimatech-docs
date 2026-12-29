---
title: Drawing roads
sidebar_position: 1
description: Draw straight and curved roads, pick a road type, and join roads into junctions.
---

The **Roads** tile of the City Builder dock holds every road tool. **Action** picks the tool, and the card under it shows that tool's options.

| Action | What it does |
| --- | --- |
| **Draw** | Lays new roads. |
| **Junctions** | Lays a premade junction or a whole race track, and sets how a junction is controlled. See [junctions](./junctions.md). |
| **Edit** | Moves and bends roads and junctions, and sets widths and corners. See [editing roads](./editing.md). |
| **Upgrade** | Lays a road again as another road type. |
| **Roadside** | Changes one side of a road: edge, guardrail, lights, curb lane. See [roadside and road items](./roadside-and-items.md). |
| **Details** | Puts crosswalks, bus stops, signs and driveways on a road. |
| **Remove** | Deletes the segment you click. |

The tool you picked last stays outlined while the road builder is stopped, and the start button at the top starts it. While it runs, its tile is filled and shows a green dot.

<img src={require("../img/dock-draw.png").default} alt="The Draw settings cards with the Road, Guardrail, Corners, Height and Level rows" width="380" />

*The card for **Draw**. Every row has an explainer behind its question mark.*

![Roads on terrain: an overpass on piers, a tunnel through a hill, a roundabout and a bridge over a river](../img/roads-network.jpg)

**Draw settings** holds the road type, lanes, guardrail and street furniture. **Curves and corners** holds **Straight roads**, **Corners** and **Show lane paths**. Set **Height** and **Level** in **Road height**. The **Bridges** and **Tunnels** cards below it open independently.

## Draw a road

1. Pick **Draw**.
2. Click where the road starts.
3. Click where it ends for a straight road, or hold the button and drag to bend it into a curve.
4. Keep clicking to continue the chain. Each click ends one road and starts the next.
5. Press **Esc** to end the chain, and **Esc** again to stop the road builder.

<video src={require("../img/draw-roads.mp4").default} poster={require("../img/draw-roads-poster.jpg").default} autoPlay loop muted playsInline controls style={{ width: "100%", borderRadius: 8 }} />

**C** switches between straight and curved roads. While **Straight roads** is on, holding the button lays that one road curved, and the other way round.

In a big city a plain strip follows the mouse while it moves. Hold the mouse still for a moment and the full preview shows, with its junctions, bridges and slope. Clicking works at any time.

## Join roads

Roads snap to the ends and sides of other roads. Start or end a road on another one and the plugin builds a junction there, with crosswalks, stop lines and lane arrows. The road types decide whether the junction gets traffic signals. You can change that afterwards with **Junctions**, in its **Control** mode.

Two roads drawn over each other merge into one. The plugin does not refuse an overlap.

## Road types

**Road** picks what you draw.

- Walkway
- 1 lane, 2 lanes, 3 lanes, 4 lanes, 6 lanes, 8 lanes
- 2-lane side street
- 2-lane, 4-lane, 6-lane and 8-lane boulevards, which have a planted island down the middle
- Race track and Pit lane, covered in [race tracks](./race-tracks.md)

**Street furniture → Auto** adds the bundle’s lights when you draw a road, direction signs on larger roads and reflector posts on eligible bare edges. **Off** leaves them out. These are placed once. Removing one in **Edit** keeps it gone until you add it again.

For an existing network, choose **Add street furniture** to fill missing lights, direction signs and posts. The result depends on the bundle. To place individual benches, planters or shelters, see [editing roads](./editing.md#street-furniture).

**One-way traffic** sets the direction of the lanes. Hold **Shift** while drawing to copy the road under the cursor, which is the fast way to carry on an existing street. The new road gets its type and also any widths, sidewalks, guardrail and bridge you changed on it. Change a road setting in the dock and Draw goes back to the dock's settings.

**Lanes each way** shows for two-way roads of three lanes or more. It sets how many lanes run the way you draw and how many come back, such as 3 one way and 1 the other. Give a road more lanes into a busy junction than out of it, and the junction's turn lanes and arrows follow. The default shares the lanes evenly. A 3-lane road then has a shared middle lane and no center line. **Upgrade** with this set lays existing roads with that split, counted the way each was drawn. Left on the default, Upgrade keeps each road's own split.

The City Generator lays a map's streets from this same list, so a road you draw into a generated city matches its streets.

## Change a road's type

Pick **Upgrade**, then pick the new type under **Road**. Point at a segment to preview it. Green means it gets wider and amber means narrower. Click to change it, or drag along a street to change every segment you cross as one undo step.

## Road style

The [bundle](../city-generator/bundles.md) sets how roads look. Press **Change road looks** in **Road settings**, or open **Bundles** and its **Roads** tab. **Style** picks Realistic, Cartoony or Low detail. The pictures below it set the colors and materials of each part: road, sidewalks, islands and their edges, markings, each type of guardrail, and walls and bridges. Colors you pick yourself stay when you change the style.

**Road settings** holds how roads are built, such as the lane width.

### Use a custom material

Open **Bundles → Roads** and choose **Road**, **Sidewalks**, **Islands** or **Island edges**. The button with sliders beside **Look** opens a small editor with three tabs: **Look**, **New material** and **Help**. You can also search the list by material name or base.

To try a wet asphalt finish, click **Road**, press the sliders button and open **New material**.

1. Choose **Asphalt** as the base and give the material a name. Select a textured part, MaterialVariant or SurfaceAppearance and click **Take from selection**. You can also paste Roblox image IDs. The **Help** tab links to the [Asset Manager](https://create.roblox.com/docs/projects/assets/manager) and [PBR map reference](https://create.roblox.com/docs/art/modeling/surface-appearance).
2. Add a seamless color map. A normal map gives the asphalt relief. Darker areas of the roughness map look wetter. Leave metalness empty for asphalt. Leave **Keep the current color** off to preserve the artwork’s colors.
3. Set **Studs per tile**. For mesh roads, enable **Follow road bends (Mesh)**. Adjust **Mesh tile (studs)** and **Rotation (°)** independently of the original material. A junction can have seams where roads meet. Parts and fallback wedges use the variant’s own world mapping.
4. Choose **Create & use**. If the roads use Parts, **Switch roads to Mesh** appears in **Road settings** when alignment is active. **Apply to all roads** updates existing roads. Upload generated meshes before saving.

The **Look** tab changes color, transparency, reflectance and shadow casting. **Find in Explorer** selects the installed material. To resize a variant independently, use **New material → Copy current**, give the copy a new name and adjust its tile size. Rebuild mapped roads after changing their source images.

**Save as preset** on the **Look** tab saves the draft in your plugin settings. Pick a **Saved** entry from any material list. If the place lacks the variant, **Restore** opens a filled-in form. Confirm with **Create & use**. The destination needs access to the images. [Sharing a bundle](../city-generator/bundles.md) can carry the definitions with it.

**Like the selected part** copies a snapshot of the part’s appearance. The sample can be deleted. Keep the MaterialVariant in MaterialService. For child decals or textures, use **New material → Take from selection**. An island look also controls grass verges, unless it is concrete.

**Bridge color** supports the same finishes without road alignment. **Part ground**, **Slab look** and the **Building Designer** use color, material and variant only. Picking a variant directly in Part ground or the Designer keeps the existing tint.

### Markings

**Markings** on Realistic is **Regional**: the roads are painted the way the bundle's sign pack country paints them. That sets the center line's color and pattern on two-lane and wider roads, which edge lines are yellow, how long the lane dashes are, and the crosswalk pattern. With the sign pack on **Automatic**, a generated city follows its map's country, so Oslo gets yellow center lines and Stockholm white ones. Roads you draw yourself get **Classic** until the bundle names a sign pack. Pick another marking style to paint the same everywhere.

| Marking style | What it paints |
| --- | --- |
| **Classic** | A yellow double center line, lane dashes, edge lines and striped crosswalks. |
| **Classic without edge lines** | Classic without the line along each curb. |
| **European** | A white dashed center line. |
| **American** | Classic's lines, with crosswalks drawn as two plain lines. |
| **Single yellow line** | Classic with one solid yellow center line. |
| **Single line, ladder zebras** | A solid white center line, no edge lines, and a bar on each side of the crosswalk stripes. |
| **Center line only** | A white dashed center line and nothing else but crosswalks. |
| **Unmarked** | Nothing. The asphalt stays bare. |

New roads get a new style at once. **Apply to all roads** builds the roads you already have again, so they match.

## Lane width

**Lane width**, in **Road settings**, sets how wide every traffic lane in the place is. The presets follow regional standards:

| Preset | Studs | Lane |
| --- | --- | --- |
| Old town | 10.5 | about 3.0 m, old towns and narrow city streets |
| Japan | 11.5 | about 3.25 m, city streets in Japan, Korea and Taiwan |
| Europe | 12.5 | 3.5 m, most of Europe, Australia and China |
| USA / UK | 13 | 12 ft or 3.65 m, the USA, Canada and the UK |
| Wide | 13.5 | 3.75 m, the German Autobahn and other highways |

**Custom** takes any width from 3 to 240 studs in half-stud steps, for games built at a smaller or bigger scale. No road is narrower than 4 studs or wider than 480, so a road with many lanes stops at 480 and its lanes share the width. Turn arrows are left off lanes too narrow for them. Places made before this setting existed are at 13 studs.

Draw, Upgrade, Junctions and the City Generator lay every road at its lane count times this width, so a 2-lane road in Europe is 25 studs wide. Walkways, race tracks and pit lanes keep their own widths. Island and sidewalk widths don't change either.

Changing the lane width lays every road in the place again when you press **Apply to all roads**, or **Change roads** in the City Generator. A road you resized with the Edit tool keeps its proportion: 30 studs at 13-stud lanes becomes 28.85 at 12.5. A generated city's lots stay where they were, so after a big change, regenerate the city to fit its lots to the new streets.

## Mesh roads

**Build with** picks whether road surfaces are built from parts or as meshes. Meshes use far fewer parts, which matters in a large city.

A mesh made in Studio is lost if you save the place before uploading it. Turn on **Upload meshes automatically**, or press **Upload** before you save. The dock counts the meshes still waiting. If road pieces come back empty after reopening a place, press **Rebuild them**.

### Mesh size

**Mesh size** joins the road surface in squares of 512, 1,024 or 2,048 studs. It shows under **Road settings → Advanced** and in the City Generator while **Build with** is **Mesh**. **Normal**, 512 studs, is the default and the smallest. The setting covers every road in the place. Click **Apply to all roads** to rebuild them at the new size.

Bigger squares make fewer meshes to upload. How many depends on the roads. An open suburb went from 64 meshes to 16 at **Large** and 5 at **Largest**. A dense city block went from 63 to 39 at **Large**, because one mesh holds at most 20,000 triangles.

Stay on **Normal** unless uploads take too long. With a bigger size:

- **Collision can be off.** If Roblox refuses the exact collision, the mesh falls back to a rougher one, and that gets worse as meshes grow. Cars can hit bumps you can't see or sink into the road.
- **Thin edges can look wrong.** Look for flickering, gaps or uneven shading along curbs and paint.
- **Edits are slower.** One small edit rebuilds every mesh it touches. In our test it took two to ten times as long.
- **Each edit uploads more.** The replaced meshes hold more of the road.
- **More gets drawn.** Roblox draws a whole mesh when any part of it is in view.

Drive over the roads after you switch. To go back, pick **Normal** and apply again.

## Undo

Each road edit is one undo step. Removed pieces are kept out of sight until the undo history drops them, so Ctrl+Z brings a deleted road back exactly as it was.
