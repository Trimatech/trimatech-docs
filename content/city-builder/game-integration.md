---
title: Using a city in your game
sidebar_position: 9
description: Make a lighter copy of a city to publish, and read the tags and attributes on lights, parking spaces, props, walls, game stops and race tracks.
---

Roads, buildings and generated cities add no scripts to your place. Trains, drivable cars and camera shots do, see [the FAQ](./faq.md#does-the-plugin-add-scripts-to-my-game). The plugin marks what it builds with CollectionService tags and attributes, and your game reads them.

## Prepare for game

The City Generator dock has a **Prepare for game** section near the bottom. Use it before you publish.

1. Upload any road or building meshes that are still waiting. The button refuses until you do.
2. Press **Prepare for game**. A lighter copy takes the place of everything the plugin built.
3. Playtest and publish.
4. To change the city later, press **Go back to editing**.

Your editable city waits in `ServerStorage.CityBuilderEditable` with its tags switched off, so `GetTagged` finds only the copy. It is still saved in the place file, and the server loads it. To leave it out, publish from a second copy of the place file and delete that folder there. That copy can no longer be edited with the plugin.

What the copy leaves out or changes:

- The `Data` folders, which hold the road network and the city plan.
- The plugin's own attributes and tags. Everything named on this page stays, and so do attributes and tags you added.
- Building settings. Buildings become plain Models. A building stays as it was if its generator code is copied into the place.
- Shadows on road tops.
- The red `RoadWarnings` markers.
- The folders inside a building, one for each bay. Parts that carry on from each other and look the same become one part, such as a mullion that was cut at every floor. Parts with a MaterialVariant, a tag, an attribute of yours or anything inside them stay as they are. So do breakable buildings.
- Buildings and props stream as whole Models (`ModelStreamingMode` is `Atomic`). With the default mode, Roblox sends every Model to each player who joins, however far away it is. In a LocalScript, a prop may therefore not be there yet. Use `CollectionService:GetInstanceAddedSignal`, as the scripts on this page do.
- Raycasts hit a building's invisible collision blocks. In the editable city they hit the detailed parts instead. Tagged parts and breakable buildings still take raycasts.

The dock lists instances, parts, shadow casters, attributes and saved data before and after. Terrain is shared by both and does not change.

Changes you make to the copy itself are lost when you go back. Things you build beside it are kept.

### Settings that save memory

Set these once in the properties of `Workspace`:

| Property | Value | Why |
| --- | --- | --- |
| `StreamingEnabled` | On | Players load only the part of the city near them. This saves far more than anything else here. |
| `ModelStreamingBehavior` | `Improved` | Models left on the default mode are sent only when they are near. |
| `StreamOutBehavior` | `Opportunistic` | Devices drop parts that are out of range, and not only when memory is already short. |

If your game never rebuilds a building while it runs, you can also delete `ServerStorage.ProceduralSources` and `ServerStorage.CitySimulatorKit` from the copy of the place you publish. They hold the models buildings are made from, and only the server loads them. Keep them in the place you edit.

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

In generated cities, game stops are tagged Models on building lots. When you place one from the catalog, the tagged Model is inside the resizable building. Find it by tag so your game works with both.

| Tag | On |
| --- | --- |
| `SpotFixture` | The stop's fixture, with a `SpotKind` attribute. |
| `SpotPrompt` | Each part that should take a prompt, with a `SpotActions` attribute. |
| `SpotBay` | An invisible service area under the fuel canopy or in a repair, wash or paint bay. A wider stop can have several. Check each one. |
| `SpotLoot` | An invisible part named `LootSpot` in front of the stop's door, where a car stands to load up, on the sidewalk short of the curb, with nothing of the stop's standing in it. Every stop has one. |
| `CitySpot`, `CitySpot:<Kind>` | The building behind the stop. |

Shop doors start shut and overhead bay doors start open. Your game moves them. See [Doors](#doors).

![A police station stop with two patrol cars parked in its yard](./img/stop-police.jpg)

*A police station stop. Its patrol bays are tagged `ParkingSpot:Police`.*

## Doors

The doors of game stops, and the front and roof doors of a building with a [walkable interior](./buildings/polygon-buildings.md#walkable-interiors), are Models tagged `SpotDoor`. The plugin never moves them. Your game does.

| On the door Model | Holds |
| --- | --- |
| `PrimaryPart` | An invisible part named `Hinge`. The door's pivot is its hinge. |
| `DoorKind` | `Swing`, `Slide` or `Overhead`. Interior doors are always `Swing`. |
| `DoorOpen` | A CFrame: how the pivot moves to open. Open pivot = shut pivot * `DoorOpen`. |
| `DoorIsOpen` | Whether the door was built standing open. |

This opens a door that is shut:

```lua
local function open(door)
    if door:GetAttribute("DoorIsOpen") then return end
    door:PivotTo(door:GetPivot() * door:GetAttribute("DoorOpen"))
    door:SetAttribute("DoorIsOpen", true)
end
```

To shut it again, use `door:GetAttribute("DoorOpen"):Inverse()` instead.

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

By default the code that bakes buildings stays in the plugin, so a published game holds only geometry. If your game resizes or rebuilds buildings while it runs, set **Generator code** to a copy in ServerStorage or ReplicatedStorage. See [generator code](./buildings/building-designer.md#generator-code).

In a running game Roblox keeps at most 1 KB of attributes on each building and drops the rest as the place loads, with a "Removed invalid attribute" warning for each. A building with many hand edits, or a polygon building with many corners, can lose settings this way. Its parts stay as they were, but if your game then resizes it, it is rebuilt without the lost settings. Test each building your game changes in a playtest first.

## Breakable buildings

A polygon building with **Breakable** on is baked for a game that knocks it down. The **Breakable** bundle turns it on for the city's buildings. Only polygon buildings come apart this way, so kit models and square buildings in that bundle stay whole.

A breakable building is hollow. Its walls are one stud thick and split into panels no longer than **Longest wall panel** (the `BreakablePanel` attribute), on whole window bays. A floor slab sits at every chunk of **Stories per chunk** stories (`BreakableStoreys`; 0 picks about 60 studs). No part reaches across a chunk, so a building that falls lands as floors and wall panels.

The bake marks what a game needs to cut it and dress the holes, so the game does not have to guess. The marks are version 1.

On the bake's `Facade` folder:

| Attribute | Meaning |
| --- | --- |
| `BreakVersion` | `1`. |
| `StoreyHeight` | Studs per story. |
| `GroundY` | World height of the ground story's floor. Story `n` starts `n` stories above it. |
| `ChunkStoreys` | Stories per chunk. |
| `BayWidth` | Studs per window bay along a wall. |

On each part:

| Attribute | On | Meaning |
| --- | --- | --- |
| `Role` | Every part | `wall`, `floor`, `roof` or `trim`. |
| `Floor` | Every part | The chunk it belongs to, counted from 0 at the ground. |
| `StoreyFrom`, `StoreyTo` | Walls | The stories it covers, `StoreyTo` not included. |
| `BayOffset` | Walls | Where its first window bay starts, in bays from its -X end. Cut a wall there and every `BayWidth` studs on, and the windows stay in step. |
| `Section`, `Panel` | Walls | The outline edge it stands on, and its place along that edge. |
| `Storey` | Floors and roofs | The story the slab is the floor of. A roof's is the story it would carry. |

A wall's `LookVector` points out of the building, so its back face is inside. The window texture is on every face of a wall, the inside too. A game that opens a hole sees it from inside, and can cover the back face where the hole shows.

Floor slabs and roofs end inside the walls, at least 0.15 studs behind their outside faces. Two faces closer than that flicker through each other from a distance, so a part a game adds against a wall should keep as far off its face.

## Where things are stored

| Location | Holds |
| --- | --- |
| `CityBuilderOutput` | The road network, the rail network and generated cities. |
| `ServerStorage.CityBuilderEditable` | The editable city while the place shows the [game copy](#prepare-for-game). |
| `ServerStorage.ProceduralSources` | The piece sets buildings are made from. |
| `ServerStorage.CityBuilderStyles` | Your building styles. |
| `ServerStorage.CityBuilderBundles` | Your bundles. |
| `ServerStorage.CityBuilderDressing` | Your Prop Scatter presets and models. |
| `MaterialService.CityBuilder` | Material variants the buildings use. |

## Drivable cars

**Spawn Car** on the toolbar puts every drivable car on the ground in front of the camera, each in a random color. Press Play and walk up to one to drive it.
