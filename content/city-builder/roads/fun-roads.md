---
title: Fun roads
sidebar_position: 8
description: Lay loops, jumps, wall rides and other stunt roads for cars, and size them for how fast your cars go.
---

![Fourteen fun roads, each with its name](../img/fun-roads.jpg)

*Computer renders of the plugin's own parts. Colors in Studio follow your road look.*

## Lay one

1. Pick **Junctions** under **Action**.
2. Set **Click to** to **Fun** and pick a **Fun road**.
3. Set the road and, where there is one, the car speed.
4. Click open ground to place it.

Each one comes with ordinary roads at its ends, so **Draw** can carry on from them.

## What there is

| Fun road | What it does | Speed cars need, as first set |
| --- | --- | --- |
| Vertical loop | Upside down over the top, and out beside where you went in | 300 |
| Jump gap | A ramp, a gap and a ramp to land on, from either side | 150 |
| Corkscrew | The road rolls right over once and comes out further to the side | 220 |
| Loop crossroads | A loop on a bridge, with another road through underneath | 210 |
| Jump crossroads | One road jumps over another | 175 |
| Wall ride | A bend that leans up to 66 degrees, so you drive on the wall | 100 |
| Roller coaster road | Three hills with a swerve each way | Any. Over 150, wheels leave the road |
| Half-pipe road | A flat road with curved sides to swing up on | Any |
| Spiral tower | Winds up a tower and leaves on a high road | Any |
| Funnel | Up a ramp, round and down inside a funnel, and out underneath | Any |
| Bowl | A roundabout with a crater to drive into | Any |
| Stepping stones | Six short bits of road on posts over water | 120 |
| Figure eight | A race track that crosses itself | Any |
| Pretzel knot | A one-way ring that goes over and under itself three times | Any |

Speeds are in studs per second, for Roblox's normal gravity of 196.2.

## Set the speed

**Car speed** sets the size. Faster cars get a bigger loop, a wider gap or longer hills. A wide road needs a bigger loop too, because the road has to come down beside itself.

The message in the dock says how fast cars must go for the one you are about to place. Loops and corkscrews include 10% for what a car loses on the way up. Test with your own car, because a weak engine loses more.

Give cars room to speed up. New roads at the ends are 200 studs long, which is too short for most loops and jumps. The dock then says how much straight road cars need first. Raise **New road length (studs)**, or draw a longer road in front.

The plugin's own car gets this fast from a stand:

| Straight road | Speed |
| --- | --- |
| 200 studs | 110 |
| 400 studs | 150 |
| 500 studs | 175 |
| 1,000 studs | 235 |

At 240 that car got round a loop set for 300 in all 10 tries, though the dock asks for 300. The dock's number is for a car with Roblox's full gravity. The plugin's car has lighter gravity of its own, so it needs less.

## Good to know

- In a loop and a corkscrew, a car that goes in straight stays in its lane without steering.
- A wall ride needs steering, like any bend. Come in much faster than its speed and the car runs wide into the outer wall.
- A short bend or a wide road leans less in a wall ride. That gives cars room to lean over and back without being thrown off.
- A long car scrapes in a small loop. If yours does, raise **Car speed** to get a bigger one.
- The two roads of a **Loop crossroads** and a **Jump crossroads** do not meet. To join them, draw a road between them.
- The bowl and the funnel stand on the ground instead of being dug into it, so they also work on a baseplate.
- Nothing joins the bowl to its ring road. Cars drive over the grass and up its side from anywhere.
- The figure eight has no lights and no signs on purpose.

## Change it later

- **Remove** takes the fun part out and leaves its roads. Point at the ground under it, not at the part in the air.
- To change its speed or road, remove it and place it again.
- One road meets each end, and it must run in straight. Another road can pass through a jump's gap or under a bridge if there is room. Anywhere else the tool refuses it.

Loops, jumps and the other stunts follow the network's **Build with** choice. With **Parts**, short blocks follow the bends. A spiral tower with three turns is about 3,200 parts and a jump about 150. With **Mesh**, one smooth mesh covers the road, its rails and its paint. Wheels roll on invisible blocks underneath, so the part count stays high there too.

The plugin does not add traffic. If your game has its own, a script can ask `stuntPath` for the line a car follows through each stunt.
