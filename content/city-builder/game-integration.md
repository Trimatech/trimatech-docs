---
title: Using a city in your game
sidebar_position: 9
description: The tags and attributes the plugin leaves on lights, parking spaces, props, walls, game stops and race tracks.
---

The plugin adds no scripts to your place. It marks what it builds with CollectionService tags and attributes, and your game reads them.

## Lights

Every light the plugin places starts with `Enabled = false`. The Light instances carry the `CityLight` tag, and street lamp models also carry `CityProp:Lamp`. Brightness, color and range are already set.

This turns on every placed light, including ones added later:

```lua
local CollectionService = game:GetService("CollectionService")

local function turnOn(light)
    if light:IsA("Light") and light:IsDescendantOf(workspace) then
        light.Enabled = true
    end
end

CollectionService:GetInstanceAddedSignal("CityLight"):Connect(turnOn)
for _, light in CollectionService:GetTagged("CityLight") do
    turnOn(light)
end
```

For a day and night cycle, call the same loop with `false` at sunrise.

![A city street at night with its street lamps switched on](./img/night-street-lights.jpg)

*The Night lighting preset with every `CityLight` switched on.*

## Tags

| Tag | On | Notes |
| --- | --- | --- |
| `CityLight` | Every Light instance | Off by default. |
| `CityProp:Lamp` | Street lamp models | Other props carry `CityProp:` tags of their own kind. |
| `ParkingSpot` | An invisible box on every marked stall | Also `ParkingSpot:Public`, `ParkingSpot:Accessible`, `ParkingSpot:Police` or `ParkingSpot:Vacuum`. |
| `FlagSpot` | An invisible box on each flagpole | Hang your own flag there. |
| `CityWall` | Each run of the city wall | Also `CityWall:<Look>`. |

### Parking spots

The box's LookVector is the way a parked car faces. Its `ParkingSpotTaken` attribute says whether the plugin parked a car there.

### Flag spots

The box is the size of a flag. Its RightVector points out from the pole, and its `FlagColor` attribute holds a suggested color.

## Game stops

Game stops are plain Models in the city's `Stops` folder.

| Tag | On |
| --- | --- |
| `SpotFixture` | The stop's fixture, with a `SpotKind` attribute. |
| `SpotPrompt` | Each part that should take a prompt, with a `SpotActions` attribute. |
| `SpotBay` | A car service's invisible bay over the curb lane. |
| `CitySpot`, `CitySpot:<Kind>` | The building behind the stop. |

Doors on stop buildings are shut. Your game opens them.

![A police station stop with two patrol cars parked in its yard](./img/stop-police.jpg)

*A police station stop. Its patrol bays are tagged `ParkingSpot:Police`.*

## Race tracks

| Tag | On | Attribute |
| --- | --- | --- |
| `RaceGridSlot` | Each invisible `GridSlot` part behind the start line | `GridPosition` |
| `RaceTimingGate` | The invisible `FinishLine` gate and each sector gate | `Checkpoint`. The start line is 0 and ends the lap. |

## Prop Scatter

Each item [Prop Scatter](./set-dressing.md) places is one Model.

| Tag | On |
| --- | --- |
| `CityDressing` | Every placed item. |
| `CityDressing:<Kind>` | Every placed item, by kind. The built-in kinds are `Suitcase`, `Cart`, `Stroller`, `Paper`, `Sandbag`, `SandbagWall`, `Tent`, `Dumpster`, `Wreck`, `PoliceCar`, `Cone`, `Barricade`, `Barrier` and `Ramp`. Your own models use their **Tag kind**. |
| `CityDressing:Loose` | Loose items. |
| `CityProp`, `CityProp:<Kind>` | Passable items, which a walk grid looks through. Solid items don't carry them. |

A loose item is unanchored, and its parts are welded to one part. Its parts sit in the rule's collision group, `CityDressingLoose` by default.

Each item Model carries these attributes:

| Attribute | Holds |
| --- | --- |
| `DressingRule` | The id of the rule that placed it. |
| `DressingItem` | The item's id, or `model:<name>` for one of your own models. |
| `DressingVariant` | Which car a wreck or police car was made from. |
| `DressingLoose` | Whether it is loose. |
| `DressingGroup` | Items of one group, line, row set or ring share a value. |

A part with the `DressingPlaceholder` attribute is a box standing in for a model the place's set doesn't have.

The props go in a `Dressing` folder under the city, or under `CityBuilderOutput` for **Roads only (no city)**, split into 512-stud `Chunk_<x>_<z>` folders. The folder's `DressingPreset`, `DressingSeed` and `DressingCounts` attributes hold the preset, the seed and each rule's count from the run. An add-mode preset such as **Stunt jumps** fills its own folder inside `Dressing`, named after the preset and marked with a `DressingLayer` attribute.

## Buildings at runtime

By default the code that bakes buildings stays in the plugin, so a published game holds only geometry. If your game resizes or re-bakes buildings while it runs, set **Generator code** to a copy in ServerStorage or ReplicatedStorage. See [generator code](./buildings/building-designer.md#generator-code).

## Breakable buildings

A polygon building with **Breakable** on (every generated building in the Breakable bundle) is baked for a game that knocks it down. It is hollow. Its walls are one stud thick and split into panels of at most **BreakablePanel** studs, on whole window bays. Floor slabs sit at every chunk of **BreakableStoreys** storeys (about 60 studs when it is 0), and no part reaches across a chunk, so a building that falls lands as floors and wall panels.

The bake marks what a game needs to cut it and dress the holes, so the game does not have to guess. The marks are version 1.

On the bake's `Facade` folder:

| Attribute | Meaning |
| --- | --- |
| `BreakVersion` | `1`. |
| `StoreyHeight` | Studs per storey. |
| `GroundY` | World height of the ground storey's floor. Storey `n` starts `n` storeys above it. |
| `ChunkStoreys` | Storeys per chunk. |
| `BayWidth` | Studs per window bay along a wall. |

On each part:

| Attribute | On | Meaning |
| --- | --- | --- |
| `Role` | Every part | `wall`, `floor`, `roof` or `trim`. |
| `Floor` | Every part | The chunk it belongs to, counted from 0 at the ground. |
| `StoreyFrom`, `StoreyTo` | Walls | The storeys it covers, `StoreyTo` not included. |
| `BayOffset` | Walls | Where its first window bay starts, in bays from its -X end. Cut a wall there and every `BayWidth` studs on, and the windows stay in step. |
| `Section`, `Panel` | Walls | The outline edge it stands on, and its place along that edge. |
| `Storey` | Floors and roofs | The storey the slab is the floor of. A roof's is the storey it would carry. |

A wall's `LookVector` points out of the building, so its back face is inside. The window texture is on every face of a wall, the inside too. A game that opens a hole sees it from inside, and can cover the back face where the hole shows.

Floor slabs and roofs end inside the walls, at least 0.15 studs behind their outside faces. Two faces closer than that flicker through each other from a distance, so a part a game adds against a wall should keep as far off its face.

## Where things are stored

| Location | Holds |
| --- | --- |
| `CityBuilderOutput` | The road network, the rail network and generated cities. |
| `ServerStorage.ProceduralSources` | The piece sets buildings are made from. |
| `ServerStorage.CityBuilderStyles` | Your building styles. |
| `ServerStorage.CityBuilderBundles` | Your bundles. |
| `ServerStorage.CityBuilderDressing` | Your Prop Scatter presets and models. |
| `MaterialService.CityBuilder` | Material variants the buildings use. |

## Drivable cars

**Spawn Car** on the toolbar puts every drivable car on the ground in front of the camera, each in a random color. Press Play and walk up to one to drive it.
