---
title: Ground
sidebar_position: 3
description: Choose whether roads carve terrain, reshape a plate of parts, or lie on a baseplate.
---

Roads need ground to lie on. The **Terrain** section of the Roads tool picks one of three kinds for the place's road network under **Ground**, before the first road. After that the section folds away and shows the kind the roads were started on, so every tool that draws, edits or removes roads works on the same ground.

## Terrain

Roads cut and fill the place's Terrain. A road through a hill gets banks, lined cuts and tunnel bores, and a road across a dip gets fill under it.

![Roads on Terrain with banks cut into green hills](../img/roads-network.jpg)

Before the plugin first writes to a patch of terrain it saves what was there. Removing a road puts the hill back voxel for voxel.

Ground under paving is painted as Ground material instead of Grass, because terrain grass decoration grows through parts.

## Part ground

A square plate of parts that roads reshape the same way they reshape terrain. Before drawing the first road, set **Plate size**, **Hill height**, **Ground material** and **Ground color**. Pick a preset, enter RGB values or click the color chip for the picker. Choose an installed MaterialVariant under **Ground material** to keep your current tint, or pick **Like the selected part** to copy a part’s color, material and variant together. Changing the color later keeps the variant. [Create material](drawing.md#use-a-custom-material) and **Edit appearance** are in the same list. The first preset restores the original green. After drawing roads, you can still change the color and material here. Each change updates the road plate in place. Use the City Generator to change a generated city’s own plate.

The plate uses as few parts as it can. Flat ground is one part per 2048 studs, so a flat plate with level roads on it is a single part. Hills are triangles up to 64 studs across, split only where they would miss the graded ground or stand over a road. A road's banks are long strips beside it.

A road deep enough under a hill bores a tunnel, the same as on Terrain. The hill stays over the bore and steps up to it at each headwall.

Buildings and parking lots leave the lawn at its natural height where the foundation or asphalt already reaches it. Where a gap would show, the support follows the footprint, including driveway edges and passages through buildings.

Low roads use their own slab first. Where the slab falls short, the support follows the pavement. Above a rise of 4 studs, the ground gradually banks up to the road.

For an existing city, use **Roads → Terrain → Shape ground across map** to rebuild Part ground from the saved roads and lot outlines.

A city built on Part ground lays its rivers, lakes and sea as flat blue parts on the plate. Nothing is dug, so a flat city stays flat. Roads drawn across the water later still bridge it. A plate made in the Roads tool has no water.

Use it when your game does not use Terrain, or when you want the low-poly look.

![Two streets across a plate of low-poly hills, with brown banks where the roads cut in](../img/ground-parts.jpg)

*Part ground with **Hill height** at 70. The brown parts are banks the roads cut.*

## On the surface

Roads lie on whatever is under them, such as a baseplate, and nothing is reshaped. This is the fastest kind and the right one for a flat map.

Where a road climbs off the floor, such as the ramp to a bridge, concrete walls hold it up until its deck starts. Terrain and Part ground bank earth up to the road instead. Roads built before this version get their walls the next time you edit them.

![A small road network lying flat on a green plate](../img/roads-drawn.jpg)

## Which to pick

| You want | Pick |
| --- | --- |
| Hills, cuts, tunnels and rivers you can swim in | Terrain |
| Hills, cuts, tunnels and water with no Terrain in the place | Part ground |
| A flat map, or the fastest edits | On the surface |

The City Generator has the same three choices under **Terrain > Ground** in its build step, and builds its roads on the ground it lays. Each city keeps its own ground: a road drawn into a Part ground city reshapes its plate, and a road drawn into a city built On the surface reshapes nothing.

## Keeping the ground up

After a road edit, the roads are built first and the ground follows a moment later, as its own undo step named **Shape Ground Behind Roads**. The status line says **Shaping the ground behind the roads** until it is done. On a hill this can take most of a minute in a big city, and until then a road laid into a slope is still inside the hill: a roundabout dropped on a road through a hillside shows only the old road's stretch until its cutting is dug.

Once roads are built, the Terrain section also holds the ground's upkeep. It is hidden when every road lies on the surface, since nothing is reshaped.

- **Shape ground for N road edits** shapes the ground that recent edits left.
- **Manual ground** makes road edits leave the ground alone until you shape it, which makes them much faster.
- **Shape ground across map** lays the ground again under every road. It is slow on a big map.
