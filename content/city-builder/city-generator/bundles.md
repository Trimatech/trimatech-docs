---
title: Bundles
sidebar_position: 4
description: A bundle is what a generated city is made of. Change a built-in one to make your own, and keep getting its updates.
---

A bundle is the kit a city is built from. It holds:

- the buildings for each zone at each density, with their odds
- trees, bushes and rocks, and how thickly they grow
- street lamps and road items
- the road style and the terrain materials
- the lot base, and the city wall

## Built-in bundles

| Bundle | Look |
| --- | --- |
| **Realistic** | Houses, blocks and towers with kit facades, service buildings, forest trees, gardens around the houses, graded lots. |
| **Cartoony** | Part-built buildings in bright themes, low-poly gardens, round trees, plinths. |
| **Low detail** | Plain part-built buildings, sparse trees, no gardens or street furniture. |
| **Breakable** | Realistic, with its buildings baked to be knocked down: hollow, cut into chunks of stories and wall panels, each part marked for a game to read. Only polygon buildings break this way. See [breakable buildings](../game-integration.md#breakable-buildings). |

| Realistic | Cartoony | Low detail |
| :-: | :-: | :-: |
| ![A city in the Realistic bundle](../img/bundle-realistic.jpg) | ![The same layout in the Cartoony bundle](../img/bundle-cartoony.jpg) | ![The same layout in the Low detail bundle](../img/bundle-low-detail.jpg) |

*One layout and one seed in each built-in bundle.*

## Find what you want to change

Open **Bundles** in the Roads, Rails or City Generator dock. Pictures show what the bundle holds, sorted into five tabs:

| Tab | What is in it |
| --- | --- |
| **Roads** | The look of the road, sidewalks, islands, markings and guardrails, plus zebra crossings and the sign pack |
| **Street** | Lights, traffic signals, signs, bus stops, benches, parked cars, and your own roadside models |
| **Rails** | Track pieces, signals, fences, masts and crossings |
| **Buildings** | Buildings for each kind of area, lots, parking lots, rooftop units and the city wall |
| **Plants** | Trees, bushes, rocks and the ground |

Click a picture to change that thing. A number on a picture says how many models it can pick from.

You can also start from the world. Select a guardrail, a street light or a tree in Studio, and press **Show** in the Bundles section to open its picture. A bridge built with **Mesh** is one piece, so it has no **Show**. Its rails still have their own pictures in the Roads tab.

### Change a color

1. In the **Roads** tab, click the part, such as **Road** or **Sidewalks**.
2. Click the color box beside **Look** and pick a color. You can also type `51, 102, 153` or `#336699`. It saves by itself, and new roads get it at once.
3. To change the roads you already have too, press **Apply to all roads** under the color. When they all match, it says **All your roads have this look.**

The color goes on top of the material, so asphalt stays asphalt. The round arrow beside the box puts the first color back.

A small palette marks each picture you changed. Your changes stay when you pick another **Style**. To go back to the plain style, press **Remove my changes**.

| To color | Open |
| --- | --- |
| Lines, zebra crossings and lane arrows | **Markings → White lines** or **Yellow lines** |
| Bike lanes and bus lanes | **Markings → Bike lanes** or **Bus lanes** |
| The curb between road and sidewalk | **Sidewalks** |
| The curb around islands and roundabouts | **Island edges** |
| Walls, tunnels, bridge decks and pillars | **Walls and bridges** |
| The steel of one bridge | the **Edit** tool, on that bridge |
| A street light, sign, bench or tree | the palette button on its card |

### Recolor a model

Press the palette button on a model's card. Each box is one color of the model. Click a box to swap that color everywhere on the model. The lamps of traffic lights keep their colors. A model that gets its colors from pictures has none to change. Track pieces and track signals have no palette button yet.

The next one you place gets the new colors. The ones you already have keep theirs until you press **Apply to all roads**. For the trees, benches and buildings of a city, press **Apply to your city**.

### Change the guardrail color

1. In the **Roads** tab, click **Steel guardrails**, **Concrete barriers** or **Fences**.
2. Pick a color under **Look**, or click the color box beside it for any other color.
3. To change the roads you already have too, press **Apply to all roads** under the color.

Each type has its own color. **Concrete barriers** also covers the concrete edges of bridges. In **Draw**, the palette button beside **Guardrail** opens the type you picked there.

## Put changes on your roads

Every change saves by itself. The next road, track, street light or model you place gets it. What you already have stays as it is until you press the button above the tabs. In the **Roads** tab the button is under the part you changed.

| You changed | Press | What it does |
| --- | --- | --- |
| A road color, material or style | **Apply to all roads** | Builds every road again. In a big city that takes a while. |
| Street lights, signs, furniture or your own models | **Apply to all roads** | Changes only those things. |
| Anything in the **Rails** tab | **Apply to all tracks** | Changes the tracks and what stands beside them. |
| Buildings or plants of a generated city | **Apply to your city** | Puts the city's buildings, or its plants and street furniture, down again. |

When both roads and tracks wait, the button in the Roads and Street tabs says **Apply to all roads and tracks**. Lots, parking lots and ground change when you press **Regenerate** in the City Generator. The wall changes with **Update walls** there.

One undo puts the old looks back. Where a new road joins or crosses an old one, the old road keeps its own colors, lines and models, and so does the junction. A new street light beside an old road gets the new look. Switching between **Parts** and **Mesh**, or changing the lane width, keeps every road's look too.

Picking another bundle works the same way. So does deleting one: the roads that use it keep their look until you apply another. For this the plugin keeps a copy of the old bundle in `ServerStorage.CityBuilderBundles`, in a folder named **Older versions**. It removes the copy once nothing uses it.

If your roads use another bundle, the dock says which one. Press **Apply to all roads** to switch them.

## Make your own

Pick a built-in bundle and change anything in it. The plugin saves your change in your own copy, **My Realistic** for example, and switches to it. Your bundle is saved in the place under `ServerStorage.CityBuilderBundles`.

Your bundle is **based on** the one you started from. It holds everything Realistic holds, with your changes on top. When a plugin update changes Realistic, your bundle gets those changes too, and keeps yours:

- An item you removed stays removed. **Bring back** under its list returns it.
- An item you changed keeps your change. It says **Changed**.
- An item you added says **Yours**.
- An item Realistic adds later shows up in your bundle.

The gear beside the bundle's name opens its settings:

- **Name** renames it.
- **Based on** picks the bundle yours follows. It can be a built-in bundle or one of your own. Pick **Nothing** to stop getting updates. Your bundle then keeps what it holds now.
- The buttons copy it, share it, import a shared one, show it in the Explorer and delete it. Bundles based on a deleted bundle keep everything they held.

### Your roadside models

In the **Street** tab, **Your models** lists the models you put beside roads with **Your model** in the Details tool. You can set where each one stands, which way it faces and how far apart copies go (**Default spacing**). **In generated cities** has the City Generator place a model along the sidewalks too. Select several models to add them as a group, where each spot picks one by its chance. If you change a model by hand in the bundle's Models folder, press **Update placed copies**. See [your own models](../roads/roadside-and-items.md#your-own-models).

### Buildings

Homes, shops, industry and civic buildings each have a list for low, mid and high density. **Add** offers the plugin's buildings and your own styles. The button under it copies the model you have selected in Studio into the bundle.

When a list holds two or more models, each has a **Chance**. A model with 2 is picked twice as often as one with 1, and 0 is never picked.

An empty list borrows from the next density, then from the next kind of area.

### Plants and props

The **Plants** tab adds plants of the plugin's or copies in the model you have selected. **How many** sets how thickly they grow in parks, in woods and elsewhere. A kind with an empty list does not grow in the city.

Street furniture is in the **Street** tab, a picture for each kind, such as benches and trash cans. Each spot picks among the models by their chance. A model you add stands with its pivot's LookVector as its front. Add an Attachment named Ground where it touches the ground.

The generator puts one or two hydrants along longer streets with a paved sidewalk at least four studs wide. **Cartoony** uses a bright red hydrant with yellow caps. **Realistic** and **Breakable** use a detailed metal hydrant. **Low detail** leaves them out. In **Fire hydrants**, choose **Add** to mix styles or use the City Props pack’s red and yellow hydrants. Empty the slot to leave hydrants out.

Every bundle can also take the City Props pack's mailbox, newspaper stands, planters, wooden utility pole and dumpster from a slot's **Add** list. Realistic places all of them except the dumpster. Utility poles line one side of every local street, and of the bigger streets in about a third of the neighborhoods. Each pole carries three power lines, two low-voltage lines and two telephone and cable lines to the next. The pack's two traffic signals and its glass bus shelter are in the Street tab, under **Add**.

Some of Realistic's trees are kept to parks and woods: the big beech and the redwoods grow only where there is room for their crowns, shrunk a little where a lot or a road is near. Stumps and large boulders lie in parks and woods, fallen trees only in woods.

Street lights, bus stops, traffic signals and road signs stand on the roads and are in the Street tab. The Roads tool takes its items from the same bundle.

**Style** in the Roads tab sets how the bundle's roads look. Click a part under it to change just that part: choose an installed MaterialVariant or pick **Like the selected part** to copy a part’s finish onto the road, sidewalks, guardrails, islands or their edges. See [custom materials](../roads/drawing.md#use-a-custom-material).

A shared bundle includes referenced MaterialVariants in the bundle’s **Materials** folder. Select the bundle and choose **Select shared materials** to inspect them. Import adds missing definitions to MaterialService. If an existing variant has the same name and base but different maps or tiling, the local version stays in use and the import lists the conflict.

The destination place needs access to the image assets. A **Missing** label means the definition could not be found. Pick it in the list to add it back with the same name and base, or pick another material. The [material guide](../roads/drawing.md#use-a-custom-material) covers creating and saving a new finish.

When a list of road items holds more than one, each spot on a road keeps the item it picked. Add an item and only the spots the new item takes change. Remove one and only that item's spots change. Roads made with an older version of the plugin keep their old way of picking, so their items stay where they are.

**Sign pack** in the Roads tab picks the faces of the plugin's road signs. **Automatic** uses the country of the place a city is built from, and European signs elsewhere. The Realistic bundle is Automatic. Cartoony and Low Detail use the **Simple** set. On a road style whose **Markings** is **Regional**, as Realistic's is, the sign pack also picks the road paint: the US pack paints double yellow center lines, the Europe pack white dashed ones. A generated city also puts a speed limit sign at the start of each long road where it meets a road of another type, showing that road's speed. A bundle with an empty speed limit slot gets none.

### Rails

In the **Rails** tab, **Track pieces** changes the rails, sleepers, ballast and crossing decks. Pick **Rail kit**, **Low-poly rail kit**, **City Simulator kit** or **Plain parts**. New tracks get it. **Apply to all tracks** rebuilds the ones you have. Each track keeps its own single or double layout, bed, sleeper choice and overhead wires.

| Rail kit | Plain parts |
| :-: | :-: |
| ![A shaped steel rail with a narrow middle and a wide foot on the ballast](../img/rail-profile.jpg) | ![A rectangular rail resting flat on the same bed](../img/rail-plain-parts.jpg) |

Choose **Plain parts** for straight-sided rectangular rails. The **Low detail** bundle already uses them. Both examples use [**Rails only**](../rails.md#track-profile) to hide sleepers on that track. You can also use rectangular rails with physical sleepers or a [repeating image](../rails.md#repeat-a-sleeper-image).

Click a picture to see its models. You can change signals, sign boards, lamps, buffers, masts, crossing barriers, switch machines and fencing. Empty a list to leave that item out. Fences leave gaps at platforms, crossings, bridges and tunnels. The crossing sign is also in this tab.

These choices apply to drawn tracks and generated railways. To put a train on a line you draw, see [Run a train](../rails.md#run-a-train).

### Lots

**Under buildings** sets what each building stands on.

| Option | Result |
| --- | --- |
| **Shape the ground** | The terrain under each lot is leveled and banked. **Base depth (studs)** is how far a building's base reaches below the lowest ground beside it. |
| **Slab under each lot** | A flat slab under each lot. **Slab look** offers gray concrete, cream, installed variants and **Like the selected part** to copy a part's look. |
| **Leave the ground** | Each building sinks into its uphill side. |

On **Shape the ground**, a polygon building stands on a plinth of its own: its **Plinth depth (studs)** setting, in Concrete of the building's own slab color. Change it or set it to 0 for one building in the **Building Settings** pane. Square buildings and kit models still stand on plinths in the bundle's look.

### Wall

In the Buildings tab, **City wall** is one of the plugin's own, or the model you have selected. The model is one segment, and the plugin lays it end to end around the city. A part that runs the model's whole length is stretched and joined around corners. Shorter parts, such as posts, repeat with each segment.

## Share a bundle

Click the gear beside the bundle's name, then the share button. It puts a copy in the Workspace that you can save to a file or publish as a model. To bring one in, select it and press the import button there.

The copy holds the whole bundle and every model it uses, the ones it takes from a bundle of yours it is based on included. Import it in another place and it works there with the City Generator and the road tools as it did at home.

A bundle based on one of the plugin's bundles, such as My Realistic, stays based on it when imported. Items you hid stay hidden, and later plugin updates to Realistic still reach it. A bundle based on a bundle of your own arrives standing alone, since the other place may have a different bundle by that name.
