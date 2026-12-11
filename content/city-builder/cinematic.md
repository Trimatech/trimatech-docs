---
title: Cinematic
sidebar_position: 8.6
description: Camera shots for trailers and intros, edited in the viewport and played in Studio or in your game.
---

Press **Cinematic** on the toolbar. The dock makes camera shots that fly along a path. Play a shot in Studio to record a trailer, or install the player so it runs when someone joins your game.

The dock is marked experimental. It may change between versions.

## Shots

A shot is a path the camera flies along, plus keys that change the camera at spots on the path. Each shot is one blue ball in **Workspace.Cinematics**, at the start of its path. Move or turn the ball with Studio's tools and the whole flight moves with it. Select the ball and the dock opens that shot.

The buttons at the top of the dock, under the **Shot** picker:

- The path button hides or shows the path in the viewport.
- **+** starts a new shot where your camera is.
- The copy button duplicates the shot.
- The trash button deletes the shot. Undo brings it back.

The **Shot** section lower down holds the shot's **Name**, **Slow start (seconds)** and **Slow stop (seconds)**. Your game scripts use the name to play the shot. If another shot has that name already, the dock adds a number to it.

## Make a shot from a preset

**Make a new shot** lists the kinds of shot. Pick one and it shows in the viewport before anything is made.

| Preset | What the camera does |
| --- | --- |
| **Orbit** | Flies in a circle and keeps looking at the middle. |
| **Spiral reveal** | Starts close and low, then circles out and up. |
| **Crane up** | Rises from the street and tilts down to look at the area. |
| **Flyover** | Flies straight over the area, the way your camera faces. |
| **Top-down pass** | Looks straight down and slides over the area like a map. |
| **Push in** | Starts far away and high, then moves in close to the middle. |
| **Street tour** | Drives back and forth across the city on its streets, row by row. |
| **Street drive** | Drives the streets near your camera, like a car. |

The first six work anywhere. **Look at** picks what they frame. The choices are **The whole city**, **What you selected** and **Where your camera looks**. **Street tour** and **Street drive** need roads in the place.

### Drag the dots

The preset draws its flight with three dots to drag:

- **Start** is where the camera starts.
- **End** is where it ends. On an **Orbit** or **Spiral reveal**, drag it around the circle to change how far the camera goes around and which way. On **Crane up** it only moves up and down.
- **Looks here** is what the camera looks at.

Hold Shift while you drag to move a dot up or down. **Street drive** has only a **Start** dot, for where the drive begins. **Street tour** has none.

The dock keeps only what you can't drag. Every preset but **Street tour** has **Length (seconds)**. **Flyover** adds **Look down (degrees)**. The street presets have **Height (studs)**, **Speed (studs/s)**, **Look down (degrees)** and **Lean in turns (degrees)**. **Street tour** adds **Rows** and **Direction**. **Street drive** adds **Turn chance (%)** and a **Seed** for a different route.

The buttons under the fields:

- **Create shot** makes the shot from what is drawn.
- The play button watches the flight before you make it.
- The refresh button starts again from where your camera is now.
- The cancel button drops the preset and puts your camera back.

A preset only gives a starting point. Once made, the shot is a plain path to edit like any other.

## Start a shot by hand

Press **+** at the top of the dock. The new shot has one dot, where your camera is. Fly the camera somewhere else and press **+** under **Path** to add a dot there. With two dots the shot has a path and can play.

## Edit the path

While a shot is open, the viewport shows its path. The color shows the camera's speed, blue for slow and red for fast. A white dot with its time marks every few seconds, so the dots bunch up where the camera slows down.

- Drag a blue dot to move it across the ground at its height. Hold Shift to move it up or down.
- Click the path to add a dot there.
- Drag the path to bend it.
- Click or drag the **+** past either open end to add a dot past it.
- Click a dot to select it. Its handles show. Drag a handle to bend the path through that dot. Hold Alt while you drag a handle to make a sharp corner.

A selected dot gets a card in the viewport. It shows the dot's height, with buttons to move it down or up 5 studs. Its other buttons move the dot to your camera, make the path smooth through it again, make a sharp corner, look through the camera there and delete the dot. The dock shows the same dot under **Dot 2 of 5**, with a **Height (studs)** field.

The **Path** section in the dock counts the dots and keys. Its **+** adds a dot where your camera is. **Loop** joins the end to the start, so the shot plays again and again.

## Keys

A key is a yellow diamond on the path. It changes the camera from that spot on:

| Value | What it does |
| --- | --- |
| **Turn** | Turns the camera left or right, in degrees. |
| **Tilt** | Tilts the camera up or down, in degrees. |
| **Zoom** | Sets the field of view. Smaller numbers zoom in. 70 is normal. |
| **Speed** | Sets how fast the camera goes, in studs a second. |
| **Lean** | Sets how many degrees the camera leans in turns. |
| **Stop for** | Stops the camera here for that many seconds. |

Between two keys that set the same value, the camera eases from one to the other. With no key setting **Turn** or **Tilt**, the camera looks along the path with the horizon level. A turn or tilt follows the path, so a camera turned 30 degrees right stays 30 degrees right of the way it is going.

The path always starts with a key called **Start**. It holds the starting **Zoom**, **Speed** and **Lean**. You can't delete or move it.

### Change a key

Click a diamond to select it. A card opens beside it with each value, a minus and a plus button, and a button to undo a value you set. The mouse wheel over a value steps it too. The plus and minus land on round numbers. The card's other buttons go to the key before or after, look through the camera there, play from there and delete the key.

Drag a diamond to move the key along the path. Each diamond shows a small label with what the key changes.

The dock shows the same values under the timeline. Change one there and it goes on the key at the playhead. Between keys, the title reads **At 0:12.3** and a change makes a new key there.

When a change makes the shot longer or shorter, a note under the timeline says by how much.

### Delete keys

Select the key and press its trash button, in the dock or on the card. When other keys sit too close to tell apart on the timeline, the dock offers **Delete the key next to it**, or **Delete the 3 keys next to it** for more. The key you picked stays.

## Timeline

The **Timeline** section shows the shot as a stripe, with the time at the top and the playhead as a thin blue line. Its title shows where the playhead is and how long the shot lasts.

- Press or drag anywhere on the stripe to move the playhead.
- Click a diamond to go to that key. The key the playhead is on turns white.
- Keys too close to click apart show as one marker with a count. Each click on it goes to the next key in it.

Under the stripe:

- **Play** runs the shot on Studio's camera from the start. The camera goes back where it was after.
- **Pause** stops it partway. **Play from 0:12.3** goes on from the playhead.
- The arrows beside it step to the key before or after.
- The play button below plays from the start.
- The eye button looks through the camera at the playhead.
- The diamond button adds a key at the playhead.

Scrubbing while the shot plays pauses it there.

## Look through the camera

The eye button puts Studio's camera on the path at the playhead. Thirds lines show over the picture, and two bars show at the foot of the viewport.

The lower bar has play from here, the steps to the key before and after, and a timeline to drag. Its diamonds are keys. Click one to go there. The close button puts the camera back where it was.

The upper bar shows the key you are on, with minus and plus for **Zoom**, **Speed**, **Lean in turns** and **Stop for**. It also has buttons to look ahead again and delete the key.

To set where the camera looks, hold the right mouse button and move the mouse. When you stop, the dock saves that look as a key at that spot, or changes the key that is there. Fly the camera more than a few studs off the path and the view closes.

## Play shots in your game

Open **Play in game** and press **Install player**. It adds three things to the place:

- **CityBuilderCinematic**, the player module, in ReplicatedStorage.
- **CityBuilderCinematicServer**, a script in ServerScriptService. When the game starts, it moves the Cinematics folder out of Workspace, so the shot balls never show or collide.
- **CityBuilderCinematicClient**, a LocalScript in StarterPlayerScripts that plays the shots marked **Play on join**.

Press Play in Studio to try it. When the plugin has a newer player than the place, the section says the player is out of date and the button reads **Update player**. The trash button removes all three.

Each shot has three settings here:

- **Play on join** plays the shot when someone joins.
- **Can skip** lets the player skip it. Any key, click, tap or gamepad input skips the shot. It is on by default.
- **Play order** sets the order. Lower numbers play first. Shots with the same number play in name order.

A shot with **Loop** on never ends by itself. Leave **Can skip** on for it, or the shots after it never play.

In a place with streaming on, the player loads the area around the camera before the shot starts and ahead of it as it flies.

### Play a shot from a script

Your own LocalScript can play any shot by its name:

```lua
local cinematic = require(game:GetService("ReplicatedStorage"):WaitForChild("CityBuilderCinematic"))

-- Waits until the shot ends or the player skips it.
-- Returns false when there is no shot with that name.
local played = cinematic.playShot("Orbit")

-- Pass false to stop the player from skipping it.
cinematic.playShot("Orbit", false)
```

To stop a shot from code, play it with `play`. It returns at once with a handle:

```lua
local shot = cinematic.findShot("Orbit")
local track = shot and cinematic.compileShot(shot)
if track then
	local handle = cinematic.play(track, { from = 0, rate = 1 })
	task.wait(5)
	if handle.isPlaying() then
		handle.stop()
	end
end
```

The handle's `finished` event fires when the shot ends or stops. `play` also takes `onTime`, a function called with the seconds played on every frame. In a place with streaming on, `play` waits up to 5 seconds for the start of the shot to load, so call it from code that can wait.
