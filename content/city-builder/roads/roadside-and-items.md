---
title: Roadside and road items
sidebar_position: 6
description: Guardrails, street lights, curb lanes, crosswalks, bus stops, signs and driveways.
---

Two tools dress a road after it is drawn. **Roadside** changes a whole side of a road. **Details** puts single things on it.

![A street with parking bays and street lights on both sides, a crosswalk and a speed limit sign](../img/side-street.jpg)

*Parking bays and lights from **Roadside**. The crosswalk and the sign are from **Details**.*

## Roadside

A side of a road has four things you can set: its **Edge**, a **Guardrail**, **Lights**, and the **Curb lane** beside the curb. Race tracks add [race items](./race-tracks.md#race-items). In each row, **None** lays nothing.

The tool has two modes.

- **Select.** Click a side of a road to pick it, or drag along it to pick a stretch. What that stretch holds shows in the dock, and you change it there. Hold **Shift** to add to the pick.
- **Paint.** Pick what to set under **Change**, pick its value in the row below, then click every side that should get it.

<img src={require("../img/dock-roadside.png").default} alt="The Roadside settings card in Paint mode, with Change set to Guardrail and Guardrail set to Steel guardrail" width="380" />

| Curb lanes | Guardrails |
| :-: | :-: |
| ![A bus lane painted red on one side of a road and a bike lane painted green on the other](../img/side-lanes.jpg) | ![A road with a concrete barrier on one side and a steel guardrail on the other](../img/side-guards.jpg) |

*Left, a **Bus lane** and a **Bike lane**. Right, a **Concrete barrier** and a **Steel guardrail** on a road with no sidewalk.*

Guardrails, walls and curb paint close up around bends. Each piece runs on until its outside corner meets the next one's, so no wedge of ground shows between them.

## Details

Pick **Details**, pick the item's button, and click the road. Clicking a placed item removes it. The **Remove** button removes any of them: it outlines the placed item nearest the cursor in red, whatever its kind.

<img src={require("../img/dock-add-items.png").default} alt="The Details settings card with Bus stop picked and Stop set to Bay with shelter" width="380" />

| Item | Where to click | Result |
| --- | --- | --- |
| Crosswalk | A road between junctions | A zebra across it, with dropped curbs. One that would reach into a junction is refused. |
| Bus stop | The side of a road | **Sign only**, **Shelter**, or **Bay with shelter**, which cuts a pocket into the sidewalk. |
| Sign | The side of a road | A sign on the sidewalk, facing the traffic on that side. |
| Driveway | The curb in front of a building or parking lot | A dropped curb with asphalt across the sidewalk. |

To change the shelter model, edit the **Bus shelters** slot in the bundle’s **Street** tab. The **Realistic** bundle uses a large shelter at the curb and a narrow one behind a bus bay. Emptying it leaves the stop sign in place.

The left picture above has a bus stop with **Bay with shelter**. The curb steps back into the sidewalk to make the pocket.

![Three houses beside a street with a pedestrian fence, where two driveways drop the curb and break the fence](../img/side-driveways.jpg)

*Two driveways. Each drops the curb and opens the fence. The far side of the street has a **Grass verge** instead of a sidewalk.*

Crosswalks that a junction laid by itself can be removed the same way. A removed one stays outlined in gray, and a click puts it back. **Remove** also takes a junction's stop and yield lines. A removed line stays outlined in gray while **Remove** is picked, and a click on the outline puts it back. Removing a crosswalk keeps the arm's line but moves it up to the junction's edge.

Junction control is under **Junctions**, and corners and dead ends are changed with **Edit**. Both are covered in [junctions](./junctions.md#change-how-a-junction-is-controlled). The race start and sector lines are covered in [race tracks](./race-tracks.md#start-line-and-sectors).

## Your own models

**Your model** in **Details** stands a model of yours beside the road. Select the model in Studio and press the dock's **Use** button, which names it. The plugin copies it into the roads' bundle as a roadside model, then you click the side of a road to put it there.

If the roads use a built-in bundle, the plugin first makes **My Realistic** (or My Cartoony...) built on it, and switches the roads and the City Generator to it. Plugin updates to Realistic still reach My Realistic. See [bundles](../city-generator/bundles.md#make-your-own).

Three settings say where the model stands. The bundle keeps them, and each copy you place keeps its own:

| Setting | What it does |
| --- | --- |
| **Stands** | The line it is measured from: **By the curb**, **Middle of the sidewalk** or **Back of the sidewalk**. On a side with no sidewalk all three are the road's edge. |
| **Distance (studs)** | How far out from that line. Below 0 moves it toward the road, but never onto it. |
| **Faces** | Which way its front, the pivot's LookVector, looks: **The road**, **Along the road** (the way traffic on that side drives) or **Away from the road**. |

A model can carry its place with it. Give it the attributes `RoadsideAnchor` (`curb`, `walk` or `back`), `RoadsideOffset`, `RoadsideFacing` (`road`, `along` or `away`), `RoadsideEvery` and `RoadsideStreets` (`all`, `main` or `side`, for [generated cities](#in-generated-cities)) before you add it, and the bundle takes those.

**Repeat every** above 0 fills the whole side of the road you click as one row, a model every that many studs. The row grows and shrinks with its road. In **Edit**, click the row's disc to change its gap, its model or where it stands. If you split the road, the row stays with the part its disc is on. Near a junction the row ends a whole gap short of the corner rather than squeezing one more model in. A model can also keep a gap of its own, its **Default spacing** in the bundle's Street tab. **Repeat every** starts there when you pick that model.

### Groups

Select several models and press **Use 3 models as a group** to keep them as one entry. Each spot stands one of them and keeps it when the roads rebuild, so a row of trees is not the same tree over and over. The group stands where its first model says.

Set each model's **Chance**, add models or take them out under **Your models** in the bundle's **Street** tab. Raising one model's chance only changes the spots it takes over. You can name a group there when you add it. The name can't change afterward, because the roads find the group by it.

### When the roads change bundle

Each copy remembers the bundle it came from. Switch the roads to another bundle and press **Apply to all roads**, and a model the new bundle has under the same name takes the old one's place. A model it doesn't have stays as it is. So if your low-poly and your detailed bundle both hold a "Kiosk", switching between them swaps every kiosk, beside roads and tracks alike.

The dock's **Model** list keeps a model that still stands from the old bundle, marked like "Oak group (from My Realistic)". Pick it to place more of it without switching back. The Edit tool's **Your models…** lists it the same way.

Keep a bundle while its models stand beside your roads or tracks. When you delete one, the dock says in how many places they stand. Those copies can go away the next time the roads or tracks are rebuilt.

### In generated cities

On the model's card in the bundle's **Street** tab, **In generated cities** lets the City Generator stand it along the sidewalks by itself: on every street, on main streets or on local streets. It uses the card's **Default spacing**, or 80 studs at 0. It skips streets with no sidewalk, bridges and tunnels, and leaves room for street lights, bus stops, driveways and crossings. A city you already built changes when you regenerate it.

Tracks use the same models. **Your model** in the rail builder's **Add** lists them, and a model you add there goes into the roads' bundle as well. See [rails](../rails.md#things-beside-the-track).

Each copy is built from the model in the bundle's Models folder. To change a model, edit your own copy in Studio, select it and press **Update Kiosk in My Realistic**. That is the **Use** button: it says **Update** when the bundle already holds a model of that name, and keeps where the model stands. The next copies you place are the new model. Press **Apply to all roads and tracks** to change the ones you already have, in one undo step. Changes on a group's card, its odds and its models, work the same way. If you edit the model inside the bundle's Models folder instead, press **Update placed copies** in the bundle's **Street** tab. Roads and tracks from before bundles held these models still find them in `ServerStorage.CityBuilderRoadModels`. The dock lists those as "saved before bundles", and picking one copies it into the bundle.

## Road signs

**Sign** lists about 60 kinds: stop and yield, bans, mandatory turns, warnings, and service signs such as parking, bus stop and gas station. **Speed limit (by road type)** shows the speed for the road the sign stands beside. It is 30 km/h on a side street, 50 on a 2- or 3-lane street, 70 on a 4-lane road and 110 on a 6-lane road, or the nearest value the country posts. **Speed limit 20** to **Speed limit 130** pick a value. A country without that value shows its nearest one.

What a sign looks like comes from the bundle's **Sign pack**, set in the bundle's Road tab. There are 17 country and region packs and a **Simple** set for cartoony cities. A city the City Generator builds from a real place takes the pack of that place's country when the pack is **Automatic**. Drawn roads use the European signs. Some countries have no sign of a kind. The UK has no priority road, for example. A sign of that kind shows the European one, so a sign you place always appears.

A bundle model in a sign slot keeps its own look. Packs only change the plugin's own signs.

## Street lights

Lights placed along a road start switched off and carry the `CityLight` tag. See [using a city in your game](../game-integration.md#lights) for the code that turns them on.
