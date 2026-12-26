---
title: Prop Scatter
sidebar_position: 8.3
description: Scatter small props over a city by rules, with a live preview and one undo step per run.
---

Press **Prop Scatter** on the toolbar. The dock fills a city with small props so its streets look lived in. Shopping carts, dumpsters, luggage, paper, sandbags, wrecked cars, roadblocks and stunt ramps all come built in, and you can add your own models.

A preset decides what goes where. It holds a list of rules, one per kind of prop or group of props.

The City Generator can run a preset as part of a build. Turn on **Prop scatter** under [Props](./city-generator/build-settings.md#props) and pick a **Preset** there.

## Scatter props on a city

1. Pick a **City**. The list holds every city the City Generator built, and **Roads only (no city)** for a place with drawn roads and no generated city.
2. Set **Area** to **Everywhere**, or to **Selected area** to scatter only in the rectangle your selected parts and models cover.
3. Pick a **Preset**.
4. Press **Scatter**.

The status line under the button counts what was placed. Items that would stand over water or where nothing is built are left out, and the line says how many. **Stop** ends a run that is still going and puts the last props back.

**Seed** starts at the city's own seed. The same city, preset and seed always place the same props. Change it for a new mix.

## Undo and running again

A run is one undo step.

Most presets replace the city's last scatter. Pressing **Scatter** again takes the old props out and places a fresh set. This holds with **Selected area** too, so a run on a selected area also takes out the props outside it.

A preset in add mode keeps what is there. Its props keep clear of the existing scatter, and running it again replaces only what it added. **Stunt jumps** is the built-in add preset. Hover the info icon next to **Scatter** to see which kind the current preset is.

The trash button next to **Scatter** clears the city's props. That is one undo step too.

## Built-in presets

**Everyday street** is the default. The list shows the everyday presets first, then the disaster ones, then your own.

| Preset | What it places |
| --- | --- |
| **Everyday street** | Dumpsters beside shops and industry, a few carts near supermarkets and shops, small groups of traffic cones at the curb, and a little paper. |
| **Litter only** | Loose sheets and paper drifts, with more near intersections and bus stops. |
| **Stunt jumps** | The six ramps on road lanes. Adds to the city's scatter instead of replacing it. |
| **Evacuation** | Luggage at doors and dropped along the street, a spilled case, carts near supermarkets, shops and parking, strollers, paper, abandoned and crashed cars, and dumpsters. |
| **Police roadblocks** | Police cars parked across the road near intersections behind a row of police barricades, cones around them, lines of concrete barriers, and rows of red and white plastic barriers near junctions. |
| **Flood defense** | Sandbag walls across doorways and along building fronts, sandbag lines across the road, and spare bags near those lines. |
| **Relief camp** | Rows of tents in parks, a sandbag ring around them with two openings, and clutter and paper among the tents. |
| **Burned-out street** | Burned and crashed cars, smoking dumpsters and paper. |
| **All models** | Every built-in model, one rule per family, each where it would stand. |

## Preview

While the dock is open, the preset shows in the world as ghosts. Nothing is placed until you press **Scatter**. The ghosts never save, never go in an undo step and carry no tags. Inside the preview area, the city's real scatter is hidden so you see the preview alone.

**Shows** sets how much of the city the preview covers:

- **Camera area** shows props where the camera looks, and adds more as you look around.
- **Entire world** shows the whole city, or the selected area, wherever the camera is. It is slower on a big city.

The **Preview** group lists each item with a count. The arrows on a row move the camera to the previous or next ghost of that item. The beam button stands an upright beam on every ghost of the item, so you can see where they all land at once.

Press the refresh button after you change roads or buildings, so the preview reads the place again. The eye button turns the preview off.

## Your own presets

A built-in preset can't be changed. In the **Preset** group, press the copy button to make a copy you can edit, or the plus button to start a new preset with no rules. Rename it in **Name**. Your presets save in the place, in `ServerStorage.CityBuilderDressing`.

To share a preset, press **Put in Workspace**. It lays out the preset's items in front of the camera in a folder named "Prop Scatter - " and the preset's name. Save that folder as a model. The folder holds the preset and copies of your own models it uses. To bring one in, select the shared folder in the Workspace and press **Import**.

## Rules

The **Rules** group lists the preset's rules. Rules run top to bottom, and a later rule keeps clear of what an earlier one placed. The eye icon on a rule turns it off without deleting it.

To add a rule, pick an item in **New rule** and press the plus button. The new rule is named after the item and starts on sidewalks. Open a rule to rename it, move it up or down, duplicate it or delete it.

Each rule has four tabs: **Place**, **Spacing**, **Pose** and **Game**. A tab shows only the fields the rule's pattern and items use.

### Place

**Pattern** sets how the items stand:

- **Scatter** drops groups of items on the surfaces you pick. **Group size** sets how many items each spot gets, and **Group spread (studs)** how far apart they lie.
- **Line** sets whole items end to end. **Lies** runs it **Along** a surface, such as a building front or a curb, or **Across** it, curb to curb or across a doorway. **Length (studs)** at 0 takes the site's own length. **Gap (studs)** leaves a stretch open, and **Gap sits** puts it **In the middle** or **Anywhere**. **End piece** is a shorter item that fills what a whole one leaves over. **Every other piece** lays a second item in every second place, such as a white barrier between red ones.
- **Rows in parks** fills each park with rows. **Filled (%)** is the chance each spot is taken, **Aisle (studs)** the space between rows, and **Most in a park** a limit per park.
- **Ring** walls in each group another rule placed, such as a group of tents. **Around** picks that rule, which must come earlier in the list. **Out from them (studs)** sets the margin, and **Openings** and **Opening width (studs)** set the gaps.
- **Roadblock** parks vehicles across a road, nose to nose. **Turned up to (degrees)** sets their angle, and a narrow road turns them less. **Barrier row** adds a row of barriers in front, placed by **Barriers ahead (studs)** and **Between barriers (studs)**.

**Items, and the odds of each** lists what the rule places. With several items, each spot picks one by its odds. An item with odds 3 shows three times as often as one with odds 1.

**Where, and how many** lists the surfaces the rule uses and how much of each. Scatter, Line and Roadblock rules use it.

| Surface | Amount |
| --- | --- |
| **Road lane**, **Gutter**, **Sidewalk**, **Building front** | Items per 100 studs. |
| **Entrance**, **Intersection corner**, **Bus stop**, **Parking space** | The chance at each one, as a percent. |
| **Park**, **Anywhere** | Items per 1,000 square studs. |

**Limit how many** caps what the rule places in one run.

### Spacing

**Near** places items only near something, or more or fewer near it. Pick **Only near**, **More near** or **Fewer near**, then what to measure from. The list holds **Intersection**, **Bus stop**, **Entrance**, **Parking**, **Park**, **Homes**, **Shops** and **Industry**, each kind of game stop, and the preset's other rules. **Within (studs)** sets the distance. **More by (times)** and **Fewer by (times)** set how strong the effect is.

**Gap between items (studs)** is the room between two items of this rule. **Gap to other rules (studs)** is the room to anything another rule placed.

**Keep off, and by how many studs** keeps the rule's items away from:

- **Intersections**
- **Crosswalks**
- **Driveways**
- **Doors**
- **Other props**
- **Lane centers**
- **Buildings**

Turn each one on and give it a distance. A new rule starts clear of crosswalks by 2, driveways by 1, doors by 2 and other props by 1. Items never stand on a building or across a curb.

### Pose

For a Scatter rule:

- **Facing** turns items **Along road**, **To building**, **From building** or **Any way**. **Turn either way (degrees)** lets them turn off that facing.
- **Lying down (%)**, **On its side (%)** and **On its roof (%)** are the chances an item lies over. The last two show only for items that can tip that way, such as cars, dumpsters and strollers.
- **Stacked (%)** is the chance a flat case is set on another one.
- **Scale** sizes each item somewhere between two values.
- **Tints** takes hex colors, such as `#2e969c, #deb234`, for tintable items. Empty uses each item's own colors.

Line, Rows in parks, Ring and Roadblock rules stand items in formation, so most of these fields don't apply. A line has **Front faces** instead, toward or away from the building.

### Game

The **Game** tab sets how items behave when the game runs.

- **Loose (a car sends it flying)** makes the items unanchored and light, so a car knocks them away. With it off, they are anchored set pieces.
- **Density** sets how heavy loose items are. 0 keeps the material's own.
- **Collision group** puts loose items in a group, `CityDressingLoose` by default. The plugin registers the group if the place doesn't have it. Your game sets which groups collide.
- **Walk grid** is **Auto**, **Passable** or **Solid**. Passable items carry the `CityProp` tag, which a walk grid looks through. Solid items bake as walls. Auto makes loose items passable and anchored ones solid.

See [Using a city in your game](./game-integration.md#prop-scatter) for the tags each item gets.

## Built-in items

Open **Models**, then **Built in**, to see every item with its size and whether it starts loose or anchored. The item's default only sets how a new rule for it starts. The rule's **Loose** box decides.

| Kind | Items | Default |
| --- | --- | --- |
| Luggage | Roller suitcase; Hard suitcase; Open suitcase | Loose |
| Carts and strollers | Shopping cart; Stroller | Loose |
| Paper | Loose sheet; Loose form; Run-over sheet; Paper drift | Loose |
| Sandbags | Sandbag; Half sandbag | Loose |
| Sandbag wall | Sandbag wall | Anchored |
| Tent | Evacuation tent | Anchored |
| Dumpsters | Dumpster; Dumpster, smoking | Anchored |
| Wrecks | Abandoned car; Crashed car; Car, engine smoking; Burned-out car; Burned-out car, smoking | Anchored |
| Police | Police car; Police barricade; Traffic cone | Car anchored, barricade and cone loose |
| Barrier | Concrete barrier; Plastic barrier, red; Plastic barrier, white | Concrete anchored; the built-in rules leave the plastic ones loose and as heavy as water |
| Ramps | Steel kicker ramp; Plank ramp; Concrete kicker; Dirt mound; Broken road slab; Container jump | Anchored |

Each wreck is one of the Realistic bundle's cars, picked at random. Everyday cars come up three times as often as sports cars.

The police barricade is the barrier row a new **Roadblock** rule starts with. It is loose by default, but the built-in roadblock rules anchor it with the cars.

### Ramps

The six ramps are jumps that cars can drive over from either end. A car drives on invisible plates laid along each ramp's driving surface, and the visible mesh doesn't collide. The **Container jump** is a shipping container with a ramp up to its roof. It has a ramp at each end, so a car drives up one, along the roof and down the other.

**Stunt jumps** places them on road lanes, facing along the road and anchored. It keeps them 45 studs from intersections, 10 from crosswalks, 3 from driveways and 4 from other props, at least 250 studs apart, and at most 40 a run. **All models** ends with the same rule.

## Your own models

Select models in the Workspace, open **Models** and press the add button. It counts your selection, such as **Add 2 selected models**. The plugin copies each one into the place. A model stands the way up it stood when you added it and faces its pivot's front. It stands on the bottom of its box, or on an Attachment named `Ground` if it has one.

Each model you add has these fields:

- **Tag kind** names its `CityDressing:<Kind>` tag.
- **Loose by default** sets how a new rule for it starts.
- **Tintable** lets a rule's **Tints** color it.
- **Width (studs)**, **Height (studs)** and **Depth (studs)** set the size placement uses.

The plus button on a model adds a rule that places it. Built-in presets take no new rules, so make a copy or a new preset first. The trash button takes the model out of the place, and rules that place it then leave it out.

Your models lead every item list in the dock. If a rule names a model the place no longer has, the status line lists it as missing after a run.
