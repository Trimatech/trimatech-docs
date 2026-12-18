---
title: Rails
sidebar_position: 5
description: Draw railway tracks with the same gestures as roads, with sleepers, ballast, buffers and level crossings.
---

The **Rails** tile draws railways. The gestures are the ones the Roads tool uses.

![A railway that crosses a street, bends, and ends at buffer stops, with a short siding beside it](./img/rails-overview.jpg)

## Draw a track

1. Pick the **Rails** tile and start the rail builder.
2. Click where the track starts.
3. Click the next end. Drag to bend the track.
4. Keep clicking to continue the chain. Press **Esc** to end it.

<img src={require("./img/dock-rails.png").default} alt="The City Builder dock with the Rails tile picked, its Draw, Edit and Remove actions, and the Straight tracks, Height and Level rows" width="380" />

**Straight tracks** decides what a plain click lays, as **Straight roads** does for roads. When it is on, the track first curves off the end of the last one, as gently as a train likes, then runs straight to your click. A click too close for that gets one curve instead. When it is off, the track curves on from the last one. Press **C** to switch it. Hold still before releasing to reverse it for one track.

Ends snap to the ends of existing tracks. Start or end a track on the middle of another one to branch off it. The other track is cut in two there, so the three tracks meet at one point. A track gets sleepers, fasteners and ballast. An end that joins nothing gets a buffer stop. Where a track meets a surface road, the plugin lays crossing panels and a pair of crossing signals.

![A level crossing with crossing signals on both sides of the street and buffer stops on the tracks behind](./img/rails-crossing.jpg)

## Height

**Follow** uses the surface under the track. Over water it runs straight from bank to bank and stays at least 6 studs above the water. **Slope** grades between its ends. **Hold** keeps the start height. Ends that join another track keep that track's height.

**Level** is how many studs the track runs above or below the surface. **X** raises it by 48 studs and **Z** lowers it while drawing.

## Track options

The **Track** panel sets how the next track looks. **Restyle** gives a track you click the panel's settings.

- **Tracks**: one line, or two lines side by side on one wide bed.
- **Bed**: ballast, a concrete slab or grass.
- **Sleepers**: wood or concrete.
- **Overhead wires**: masts and a wire over each line.
- **Bridge**: what holds the track up where it stands high. It has the same types as roads. Press **B** while drawing for the next type.
- **Tunnel** and **Tunnel lights**: the shape and lights of any tunnel the track digs.

Press **Shift** over a track in **Draw** or **Restyle** to copy its settings into the panel.

## Tunnels and bridges

Use **Hold** or **Slope** to run a track into a hill. Tracks dig into hills the same way roads do. Where the hill is tall enough, the track digs a tunnel with a portal at each end, and walls run along the way in until the ground is low again. Where the hill is lower, the track cuts through it with smooth sloped sides.

Where the track runs more than 3 studs above the ground, it gets a bridge. Lower than that, it stands on a bank of earth that slopes down into the ground, like a road's.

Before you click, the preview shows the tunnel's walls and portals and the bridge. The tip says whether the track digs a tunnel, digs a cutting or bridges the drop.

Only Terrain is dug or built up. Ground made of parts is not. The rail network remembers what the ground looked like before a track first dug into it. When you remove or move a track, that ground comes back.

Tunnels are as tall as road tunnels. Inside one, the overhead wire hangs lower so it fits under the roof, and no masts stand there.

## Tight turns and steep slopes

You decide how a track runs. A bend with a radius under 120 studs, a sharp corner where two tracks meet, or a slope over 8% still builds. The tip by the cursor turns amber and says what is hard for a train. A track is refused only when its bed would fold over itself.

## Edit and remove

**Edit** shows blue handles on track ends and orange handles on curves. Drag one to reshape the track. Dragging an end where several tracks meet moves all of them. Drop an end on another track's end to join the two. **Shift-click** a track to cut it in two there.

Once you click a track, a green disc marks each thing beside it. Click a disc to change that item in the dock: its model, distance and facing, its **Repeat every** or **Length**, and which side of the track it stands on. **Remove** in the same panel takes it away. The tracks themselves are not rebuilt.

**Rebuild tracks** lays every track again. Your own models don't need it: **Update** in the dock changes them beside every track. See [your own models](roads/roadside-and-items.md#your-own-models).

**Remove** deletes the track you click, with everything that stands beside it.

## Things beside the track

**Add** puts things beside a track: a signal, a platform, a sign board, a lamp post, or your own model. Click on the side of the track where the item goes. A signal and a sign face trains coming toward them.

- Set **Repeat every** above 0 to line that whole side of the track, one item every that many studs.
- A platform runs **Length** studs along the track from where you click.
- **Your model** uses the same models as roads, kept in the roads' bundle. Select a model in Studio and click **Use**, or pick one you already added for roads. See [your own models](roads/roadside-and-items.md#your-own-models). **Distance** counts from the edge of the track's stones, at least 1 stud. **Faces** turns its front to the track, along it or away from it. **Stands** applies to roads only, so the track dock hides it.

Items stay where they are along the track. When you edit the track they move with it. To remove one, **Shift-click** it with **Add**, or use its disc in **Edit**. You can't drag an item along the track. Remove it and add it where you want it.

## What to know

- A place has one rail network, so any two tracks can meet. It is saved in the place under `CityBuilderOutput`, supports undo and redo, and can be edited after reopening the place.
- Ballast is built from parts. Only tunnels, cuttings and banks change the terrain.
- Railways that the City Generator lays from a map are separate from the tracks you draw here.
