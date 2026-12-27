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

## Make your own

Pick a built-in bundle and change anything in it. The plugin saves your change in a new bundle, **My Realistic** for example, and switches to it. Your bundle is saved in the place under `ServerStorage.CityBuilderBundles`.

Your bundle is **built on** the one you started from. It holds everything Realistic holds, with your changes on top. When a plugin update changes Realistic, your bundle gets those changes too, and keeps yours:

- An item you removed stays removed, even if Realistic changes it later. Each list that has items you removed shows a **Show hidden** button that brings them back.
- An item you changed, such as its odds, keeps your change.
- An item Realistic adds later shows up in your bundle.

Each item says where it comes from: **From Realistic**, **Changed from Realistic**, or nothing when you added it.

**Built on** picks the bundle yours follows. It can be a built-in bundle or one of your own, so you can build a bundle on a bundle. Pick **Nothing** to stop following any bundle. Your bundle then keeps what it holds now, and later updates no longer reach it.

The **Road** tab's **Your roadside models** lists the models you put beside roads with **Your model** in the Details tool, with where each one stands, which way it faces and how far apart copies go by default (**Default spacing**). **Update copies on roads and tracks** shows a model you changed by hand in the bundle's Models folder on every copy. **In generated cities** has the City Generator stand a model along the sidewalks too. Select several models to add them as a group, where each spot picks one by the odds. See [your own models](../roads/roadside-and-items.md#your-own-models).

**Duplicate** makes a copy built on the same bundle as the one you copy. **Delete** removes a bundle. Bundles built on a deleted bundle keep everything they held.

### Buildings

Buildings are sorted by **Zone** and **Density**. Each one has odds and a **Max count**.

- **Add the plugin's own** adds a catalog building or one of your styles.
- **Add building** copies the model you have selected in Studio into the bundle.

A zone with nothing in it borrows from the next density, then from the next zone.

### Plants and props

**Add plant** copies the selected model in as a tree, bush or rock. Sliders set how thickly each kind grows in parks, woods and yards. A kind set to **None** does not grow in the city.

Street furniture goes in slots, such as bench, trash can and electrical box. Each slot picks among its entries by their odds. A model you add stands with its pivot's LookVector as its front. Add an Attachment named Ground where it touches the ground.

The generator puts one or two hydrants along longer streets with a paved sidewalk at least four studs wide. **Cartoony** uses a bright red hydrant with yellow caps. **Realistic** and **Breakable** use a detailed metal hydrant. **Low detail** leaves them out. In **Fire hydrants**, choose **Add** to mix styles or use the City Props pack’s red and yellow hydrants. Empty the slot to leave hydrants out.

Every bundle can also take the City Props pack's mailbox, newspaper stands, planters, wooden utility pole and dumpster from a slot's **Add** list. Realistic places all of them except the dumpster. Utility poles line one side of every local street, and of the bigger streets in about a third of the neighborhoods. Each pole carries three power lines, two low-voltage lines and two telephone and cable lines to the next. The pack's two traffic signals and its glass bus shelter are in the Road tab, under **Add from the City Props pack**.

Some of Realistic's trees are kept to parks and woods: the big beech and the redwoods grow only where there is room for their crowns, shrunk a little where a lot or a road is near. Stumps and large boulders lie in parks and woods, fallen trees only in woods.

Street lights, bus stops, traffic signals and road signs stand on the roads, so they are in the Road tab. The Roads tool takes its items from the same bundle.

**Style** in the Road tab sets how the bundle's roads look. Under **Road parts**, choose an installed MaterialVariant or pick **Like the selected part** to copy a part’s finish onto the road, sidewalks, curbs or islands. See [custom materials](../roads/drawing.md#use-a-custom-material).

**Put in Workspace** includes referenced MaterialVariants in the bundle’s **Materials** folder. Select the bundle and choose **Select shared materials** to inspect them. Import adds missing definitions to MaterialService. If an existing variant has the same name and base but different maps or tiling, the local version stays in use and the import lists the conflict.

The destination place needs access to the image assets. A **Missing** label means the definition could not be found. Pick it in the list to add it back with the same name and base, or pick another material. The [material guide](../roads/drawing.md#use-a-custom-material) covers creating and saving a new finish.

When a Road tab slot holds more than one item, each spot on a road keeps the item it picked. Add an item to the slot and only the spots the new item takes change. Remove one and only that item's spots change. Roads made with an older version of the plugin keep their old way of picking, so their items stay where they are.

**Sign pack** in the Road tab picks the faces of the plugin's road signs. **Automatic** uses the country of the place a city is built from, and European signs elsewhere. The Realistic bundle is Automatic. Cartoony and Low Detail use the **Simple** set. On a road style whose **Markings** is **Regional**, as Realistic's is, the sign pack also picks the road paint: the US pack paints double yellow center lines, the Europe pack white dashed ones. A generated city also puts a speed limit sign at the start of each long road where it meets a road of another type, showing that road's speed. A bundle with an empty speed limit slot gets none.

### Rails

In the **Rails** tab, **Track pieces** changes the rails, sleepers, ballast and crossing decks. Pick **Rail kit**, **Low-poly rail kit**, **City Simulator kit** or **Plain parts**. This rebuilds drawn tracks. Each track keeps its own single or double layout, bed, sleeper choice and overhead wires.

| Rail kit | Plain parts |
| :-: | :-: |
| ![A shaped steel rail with a narrow middle and a wide foot on the ballast](../img/rail-profile.jpg) | ![A rectangular rail resting flat on the same bed](../img/rail-plain-parts.jpg) |

Choose **Plain parts** for straight-sided rectangular rails. The **Low detail** bundle already uses them. Both examples use [**Rails only**](../rails.md#track-profile) to hide sleepers on that track. You can also use rectangular rails with physical sleepers or a [repeating image](../rails.md#repeat-a-sleeper-image).

Under **Track items**, choose an **Item** to see its models. You can change signals, sign boards, lamps, buffers, masts, crossing barriers, switch machines and fencing. Empty a slot to leave that item out. Fences leave gaps at platforms, crossings, bridges and tunnels. The crossing sign is also in this tab.

These choices apply to drawn tracks and generated railways. To put a train on a line you draw, see [Run a train](../rails.md#run-a-train).

### Lot base

| Option | Result |
| --- | --- |
| **Grade** | The terrain under each lot is levelled and banked. |
| **Plinth** | A solid base under each building. **Plinth depth (studs)** is how far it reaches below the lowest ground beside it. **Plinth look** offers gray concrete, cream, installed variants and **Like the selected part** to copy a part's look. |
| **Straight on the ground** | Each building sinks into its uphill side. |

On **Grade**, a polygon building stands on a plinth of its own: its **Plinth depth (studs)** setting, in Concrete of the building's own slab color. Change it or set it to 0 for one building in the **Building Settings** pane. Square buildings and kit models still stand on plinths in the bundle's look.

### Wall

In the Road tab, the wall is one of the plugin's own, or **Wall is** the model you have selected. The model is one segment, and the plugin lays it end to end around the city. A part that runs the model's whole length is stretched and joined around corners. Shorter parts, such as posts, repeat with each segment.

## Share a bundle

The **Share** section packs a bundle into a Folder you can copy into another place or publish as a model.

The Folder holds the whole bundle and every model it uses, the ones it takes from a bundle of yours it is built on included. Import it in another place and it works there with the City Generator and the road tools as it did at home.

A bundle built on one of the plugin's bundles, such as My Realistic, stays built on it when imported. Items you hid stay hidden, and later plugin updates to Realistic still reach it. A bundle built on a bundle of your own arrives standing alone, since the other place may have a different bundle by that name.
