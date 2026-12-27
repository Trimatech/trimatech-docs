---
title: Rails
sidebar_position: 5
description: Lay single and double tracks, build switches and crossings, name stations and ride a passenger train.
---

Use **Rails** to draw tracks and place trains. For a first route, draw a straight line about 400 studs long and [add a train and a platform](#run-a-train).

![A railway that crosses a street, bends, and ends at buffer stops, with a short siding beside it](./img/rails-overview.jpg)

## Draw a track

1. Pick the **Rails** tile and start the rail builder.
2. Click where the track starts.
3. Click the next end. Drag to bend the track.
4. Keep clicking to continue the chain. Press **Esc** to end it.

<img src={require("./img/rail-actions.png").default} alt="The City Builder dock with the Rails tile picked, the Draw, Edit, Style, Add and Remove actions, and the Track panel" width="380" />

**Straight tracks** decides what a plain click lays, as **Straight roads** does for roads. When it is on, the track first curves off the end of the last one, as gently as a train likes, then runs straight to your click. A click too close for that gets one curve instead. When it is off, the track curves on from the last one. Press **C** to switch it. Hold still before releasing to reverse it for one track.

Ends snap to the ends of existing tracks. Start or end a track on the middle of another one to branch off it. The other track is cut in two there, so the three tracks meet at one point. A track gets sleepers, fasteners and ballast. An end that joins nothing gets a buffer stop. Where a track meets a surface road, the plugin lays crossing panels and a pair of crossing signals.

![A level crossing with crossing signals on both sides of the street and buffer stops on the tracks behind](./img/rails-crossing.jpg)

## Branches and crossings

| Branch | Crossing |
| :-: | :-: |
| ![A curved branch leaves the straight track through a switch with a machine beside the sleepers](./img/rail-turnout.jpg) | ![Two tracks cross at the same height with gaps for the wheel flanges](./img/rail-diamond.jpg) |

- **To join tracks**, start or end the branch on the through track. On double track, point at the line you want to join. Leave space for the rails to separate. A double branch off a single line starts on one lead before it spreads into two.
- **To split a double track**, join one single track to each line at its end. Any unconnected line keeps its buffer stop.
- **To cross without joining**, continue through the other track and click beyond it. At the same height, the rails form a diamond. The train stays on its route. Avoid nearly parallel crossings and leave room between switches.
- **To cross a road**, run the track through a surface street. The road can rise to meet the rails. When there is too little room for a ramp before a nearby junction, that junction can rise too. Check the approaches from street level.

## Height

**Follow** uses the surface under the track. Over water it runs straight from bank to bank and stays at least 6 studs above the water. **Slope** grades between its ends. **Hold** keeps the start height. Ends that join another track keep that track's height.

**Level** is how many studs the track runs above or below the surface. **X** raises it by 48 studs and **Z** lowers it while drawing.

## Track options

In **Draw**, the **Track** panel sets how the next track looks. Choose **Style** to apply those settings to each track you click. Press **Shift** over a track to copy its settings. In **Edit**, open the **paint bucket** to change individual settings on one track.

**Track preset** changes the bed, heights, sleeper spacing and detail. Try **Low profile** if the rails look too tall next to a car, or **Lightweight** to use fewer parts on long routes. A preset keeps your single or double layout, sleeper material, wires, bridge and tunnel settings.

| Preset | Bed above ground | Rail above bed | Sleepers |
| --- | ---: | ---: | --- |
| Realistic | 0.9 studs | 2.1 studs | Detailed, every 10 studs |
| Low profile | 0.4 studs | 1.4 studs | Simple, every 10 studs |
| Lightweight | 0.5 studs | 1.5 studs | Simple, every 16 studs |
| Embedded tram | 0.2 studs | 0.15 studs | Hidden in a concrete slab |

Open **Track profile** to set **Bed height**, **Rail height** and **Sleeper spacing** individually. The height of the rail above flat ground is the two heights added together. For example, the tram rail stands 0.35 studs above the ground. Connected ends keep their running height. Trains keep the same size and gauge.

**Detail** controls the pieces along an ordinary stretch of track. **Simple sleepers** leaves out the fasteners. **Rails only** seats the rails directly on the bed. Lower **Rail height** to sink them farther into it. Switching back to physical sleepers restores the previous height unless you adjusted it. For **Sleeper image**, enter a Roblox image ID your place can use. Use a tile with one sleeper across its width. The image repeats once per sleeper spacing and once across each line. Switches keep their own working geometry.

With a **Sleeper image**, the bed starts 0.2 studs above ground and the rails rise 0.35 studs above the image. Adjust **Rail height** up to 1.2 studs to keep the rail feet on the bed. Clearing the image brings back simple sleepers and your previous heights.

While drawing, the cursor shows an approximate part count for the track itself. Bridges, tunnels, fences, stations and other fixtures can add more.

- **Tracks**: one line, or two lines side by side on one wide bed.
- **Bed**: ballast, a concrete slab or grass.
- **Sleepers**: wood or concrete.
- **Overhead wires**: masts and a wire over each line.

Open **Bridges and tunnels** at the bottom of the panel for the rest:

- **Bridge**: what holds the track up where it stands high. It has the same types as roads. Press **B** while drawing for the next type.
- **Tunnel** and **Tunnel lights** set the shape and lighting.
- **Extra width per side** moves each wall out by 0 to 12 studs. **Extra height** raises the roof by 0 to 24 studs. Leave both at zero for the original size. A taller tunnel needs more ground above the track.

To change an existing tunnel, set its dimensions, shape and lights in **Draw**. In **Edit**, open the track’s paint bucket and choose **Apply tunnel settings**. The track keeps its layout, bed, wires and bridge. You can also pick a **Track preset** directly in the paint bucket.

To reuse a track’s look, choose **Copy to Draw** in its paint bucket or press **Shift** over it while drawing. To apply the full look to another track, open that track’s paint bucket and choose **Use Draw settings**.

## Tunnels and bridges

Use **Hold** or **Slope** to run a track into a hill. Tracks dig into hills the same way roads do. Where the hill is tall enough, the track digs a tunnel with a portal at each end, and walls run along the way in until the ground is low again. Where the hill is lower, the track cuts through it with smooth sloped sides.

Where the track runs more than 3 studs above the ground, it gets a bridge. Lower than that, it stands on a bank of earth that slopes down into the ground, like a road's.

Before you click, the preview shows the tunnel's walls and portals and the bridge. The tip says whether the track digs a tunnel, digs a cutting or bridges the drop.

Only Terrain is dug or built up. Ground made of parts is not. The rail network remembers what the ground looked like before a track first dug into it. When you remove or move a track, that ground comes back.

Rail and road tunnels start at the same height. Inside one, the overhead wire hangs lower so it fits under the roof, and no masts stand there.

## Tight turns and steep slopes

You decide how a track runs. A bend with a radius under 120 studs, a sharp corner where two tracks meet, or a slope over 8% still builds. The tip by the cursor turns amber and says what is hard for a train. A track is refused only when its bed would fold over itself.

## Edit and remove

Choose **Edit** and point at a track. Move the pointer to another segment to show its controls. Blue handles mark its ends and orange handles control the curves. Drag one to reshape the track. Dragging an end where several tracks meet moves all of them. Drop an end on another track's end to join the two. **Shift-click** a track to cut it in two there.

You can also work directly on the selected track.

- Click a **plus** and choose an item to place it immediately on that side. You can also choose **Add** in the dock, pick the item and click where you want it.
- Click the **paint bucket** to change one property, such as the bed or bridge type. The other properties and your Draw settings stay the same.
- Drag a **green disc** to move an item along the track, across to the other side or onto another track. Press **Esc** during the drag to cancel. Click the disc to edit settings. Click **Apply** to keep your changes or **Remove** to take the item away.

Press **Esc** or click outside a menu to close it and discard any pending changes. If the discs overlap, open **Visual indicators** and hide the ones you don't need.

**Rebuild tracks** lays every track again. To replace a model everywhere it appears, select the updated model in Studio and choose **Update** in the **Your model** menu. See [your own models](roads/roadside-and-items.md#your-own-models).

**Remove** deletes the track you click, with everything that stands beside it.

## Run a train

![Three Northline cars stopped at Market Street with yellow doors open along the platform](./img/train-market-street.jpg)

1. In **Rails → Edit**, click **+** and choose **Train**, or choose **Rails → Add → Train** and click the track. On double track, pick the side you want the train to follow.
2. Drag the green disc to move the train. Click the disc to set **Wagons** (0–8 extra cars), **Speed (studs/s)** from 1 to 120, **Wagon type** or **Reverse direction**, then click **Apply**.
3. Press **Play**. Allow script insertion if Studio asks.

New trains get one of eight color schemes. The swatch beside **Shuffle colors** shows the main paint. Click it to change the cab, body stripe, accent line and doors together across all cars. Click **Apply** to keep the result. Editing the track or changing the wagon count keeps the same colors.

The default train has three cars and needs 156 studs of connected track. A single car needs 64 studs. Each extra passenger car needs another 46. If the line is too short, the train uses the wagons that fit and adds the rest when you extend the track.

Each car follows the bends and slopes on its own wheels. The rubber folds between cars open on the outside of a bend and close on the inside. The train takes the straightest route through switches. It circles loops and reverses at the ends of an open line. It waits three seconds at a buffer without a station. It runs on its own scripts, even with the plugin closed.

### Pull freight wagons

**Wagon type** decides what the train pulls. Each click on it moves to the next choice, and the track shows the outline.

- **Passenger car** is the default.
- **Flat wagon** is an empty wagon.
- **Long container** loads one container on every wagon.
- **Two short containers** loads two on every wagon.

A freight train has one Northline car as its engine, with a cab at both ends. The engine leads when the train sets off. At the end of an open line it reverses and pushes the wagons back. The wagons take the main paint of the color scheme and every container gets a different color.

Each freight wagon needs 48 studs of track, 2 more than a passenger car. This keeps the square ends clear of each other on bends down to a radius of 64 studs. At platforms the engine stops alongside so people can board it. The wagons have no seats.

For older trains, click **Rebuild tracks** once to refresh the cars and their scripts.

### Add a station stop

1. In **Rails → Edit**, use **+ → Platform** beside the line the train runs on. On double track, the platform serves the nearest line.
2. Click the green disc. Set **Length (studs)** between 20 and 400. The platform extends along the track from its placement point. For three cars, try 140 studs on a straight stretch.
3. Enter a **Station name** such as Market Street and click **Apply**. The name appears on the station board when the bundle includes one. Drag the disc to reposition the platform.

Press **Play**. The train brakes at each platform on its route in both directions. Each stop lasts ten seconds. The doors take one second to open, stay open for eight seconds and take one second to close before departure. Only doors alongside the platform open. Short platforms may serve just one car.

<video src={require("./img/train-doors.mp4").default} poster={require("./img/train-doors.jpg").default} controls muted loop playsInline aria-label="Two yellow train doors lift outward, slide apart on the platform side and close again" style={{ width: "100%", borderRadius: 8 }} />

*The doors lift away from the car before they slide apart. This Studio preview shortens the wait between opening and closing.*

### Ride as a passenger

Stand beside an open door and use **Board train** (press **E**, tap the prompt, or use the displayed controller button). You take the nearest available seat in that car. Each car seats 12 players, one per pair of cushions. When a car fills up, try another open door on a different car.

**Jump** while the doors are open to get off at the nearest open doorway, even if the new platform is on the other side. Wait for a stop before jumping. A jump between stations can leave you beside the tracks.

If the route has no usable platforms, you can still board from either side as the train passes and jump off beside the track.

## Things beside the track

In **Edit**, click the **+** on the side where you want a signal, platform, sign board, lamp post or your own model. The item appears as soon as you choose it. Signals and signs face approaching trains.

- Set **Repeat every** above 0 to line that whole side of the track, one item every that many studs.
- Drag a platform by its middle. Set **Length** to change how far it runs along the track.
- **Your model** uses the same models as roads, kept in the roads' bundle. Select a model in Studio and click **Use**, or pick one you already added for roads. See [your own models](roads/roadside-and-items.md#your-own-models). **Distance** counts from the edge of the track's stones, at least 1 stud. **Faces** turns its front to the track, along it or away from it. **Stands** applies to roads only.

Items move with the track when you reshape it. In **Edit** or **Add**, **Shift-click** the green disc to remove the item.

## What to know

- A place has one rail network, so any two tracks can meet. It is saved in the place under `CityBuilderOutput`, supports undo and redo, and can be edited after reopening the place.
- Set the look of the rails, ballast, switches and fences in the [bundle’s Rails tab](./city-generator/bundles.md#rails). Tunnels, cuttings and banks can change the terrain.
- Railways that the City Generator lays from a map are separate from the tracks you draw here.
