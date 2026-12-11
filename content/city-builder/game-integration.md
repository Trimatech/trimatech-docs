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
