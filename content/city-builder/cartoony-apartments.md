---
title: Cartoony apartments, shops and towers
sidebar_label: Cartoony apartments
sidebar_position: 6.5
description: Turn an apartment into a shop, furnish rooms, open rescue windows or make a lightweight skyline.
---

In **Buildings → Cartoony apartments**, pick a preset and click beside a road. Select the building or any of its parts and open **Inspect Buildings**. Changes in **Building Settings** or the model’s attributes in Properties regenerate the building.

![Corner Market in a generated Cartoony neighborhood, with a sign above the striped awning and a fixed double door](./img/corner-market.jpg)

## Turn an apartment into a shop

1. Place **Corner shop** to start with a storefront, or select an existing apartment.
2. Enter a **Shop name**. The ground floor gets a sign, a striped awning and a taller display window. Try **Bluebell** under **Style** for balconies above the shop.
3. Clear **Shop name** to restore the apartment windows. This leaves the door and interior settings alone.

<video src={require("./img/shop-styles.mp4").default} poster={require("./img/shop-styles.jpg").default} controls muted loop playsInline aria-label="The same building changes from flats to Corner Market, Bluebell Books and Mint Café, then back to flats" style={{ width: "100%", borderRadius: 8 }} />

*The same building with different names and styles. Clearing the name brings back the smaller ground-floor window.*

### Choose a sign

**Sign style** changes how the shop sign is built. **Auto** looks at the name first, so a hotel gets neon and a bank gets thick raised letters. Other names get a style picked from the name and the building's **Style**. The same pair always gives the same sign, also after you resize the building.

| Sign style | What you get |
| --- | --- |
| Painted wood | Gold capitals on a dark wooden board, under a ledge with lamps |
| Light box | A white lit box with a bold name and a colored band |
| Raised letters | Thick letters standing off a pale stone board |
| Hanging sign | A cream board over the window and a round sign on an iron bracket beside the door |
| Neon lights | Glowing letters and tubes on a dark panel |
| Movie lights | A yellow frame with light bulbs, as on a cinema |

**Small sign text** adds a second line, such as "Fresh bread" or a street number. Long names get smaller letters so they stay on the board. The colors come from the building's **Style**.

Corner shop starts with opaque glass, a closed entrance and no upper floors inside. For a shop players can enter, enable **Open entrance**, **Floors** and **See-through windows**. Add **Stairs** for access upstairs. Transparent door panes alone leave the doorway blocked.

## Skyline tower

![Recessed blue windows and projecting columns below the stepped roof and red beacon of a Skyline tower](./img/skyline-crown.jpg)

Use **Skyline tower** for distant offices. Drag the sides to add window bays or the roof to add storeys. **Style** sets the colors. **Spire** trades some of the facade height for a crown and beacon while keeping the overall height. There are no rooms inside.

In the [Cartoony bundle](./city-generator/bundles.md), low-density commercial lots can get Corner shop and high-density ones can get Skyline tower. Choose **Build as → Bundle** and turn off **Polygon buildings** to use the catalog models. The tower starts at 72 × 42 studs. On smaller lots it drops window bays to fit, leaving room for the cornice. It needs at least 24.6 × 20.6 studs.

## Apartment presets

![Bluebell Court, Mint Walk-up and Maple Rescue Tower in a row](./img/apartments.jpg)

*Blender preview of the generated parts. Mint Walk-up and Bluebell Court can also appear on medium- and high-density residential lots. Place Maple Rescue Tower by hand with a clear lawn on its right.*

For a street of background buildings, select the apartments and click **Exterior only**. This keeps the roof, facade and window trim, tints the glass, closes the entrance with a solid double door and removes the rooms, floors, stairs, furniture and rescue openings. Undo restores the previous settings in one step. You can also switch any feature back on individually.

**Randomize style** picks a different named style for each selected apartment. The choice stays on the building when you resize it or change other settings. Pick a name from **Style** to give the whole selection the same look.

| Building Settings | Studio attribute | Effect |
| --- | --- | --- |
| Style | `Style` | Choose from 18 palettes with coordinated walls, trim, awnings and roof details. The original styles are Maple, Mint and Bluebell. |
| Shop name | `ShopName` | Text for the shop sign. Leave blank for a residential entrance. |
| Sign style | `SignStyle` | How the shop sign is built: `Auto`, `Painted`, `LightBox`, `Letters`, `Hanging`, `Neon` or `Marquee`. Used only with a shop name. |
| Small sign text | `SignLine` | A short second line on the shop sign. Leave blank for the name alone. |
| See-through windows | `Windows` | Controls the glass in both windows and fixed doors. Turn off for opaque blue glass. The recessed frames, awnings, balconies and flower boxes stay in place. |
| Rescue windows | `RescueWindows` | Open the +X end above the ground floor and add yellow frames with invisible collision guards. These openings stay clear even with tinted glass. |
| Open entrance | `Entrance` | Turn off to fit a fixed double door with recessed panes and handles mounted on the solid centre stiles. The door blocks players even with clear glass. The canopy and lamps stay in place. |
| Interior walls | `Interior` | Divide the space into rooms with connecting doorways. Turn off for an open plan. |
| Floors | `Floors` | Add the ground slab and upper decks. Without them, the building keeps its height, skips stairs and limits rooms and furniture to ground level. |
| Stairs | `Stairs` | Add switchback flights and landings between floors. Turn off for continuous slabs. |
| Furniture | `Furniture` | Place sofas, bookcases, TV cabinets and rugs. They have no collision. |

## Resize an apartment

Size Y selects one to nine whole storeys. Use 10 + 16 × storeys, so a three-floor tower is 58 studs tall in Properties. The generator keeps at least 37 × 29 studs in X and Z. Decorative ledges and canopies project beyond the box. Widening the building adds up to six columns of rooms. Increasing Size.Z adds up to eight rows, with windows on both ends unless a rescue bay takes their place. The second row starts at 43 studs of depth, then another fits every 28 studs. For example, a 107 × 58 × 85 Maple has three rows on each floor.

Corner trim wraps onto both ends, with a downpipe at each rear corner. As the building gets deeper, regular side windows pick up striped shades, flower boxes or Bluebell balconies. The single-row rescue tower has a louvred vent on the solid ground-floor end. The yellow throw openings stay clear.

The stairs stay near the entrance. Rooms behind them open sideways, and doorways connect the main rooms in both directions. On upper floors with an even number of rows, the two rooms beside the rescue opening share a space so the centre of the window stays clear.

![Maple Rescue Tower with the upper storeys and two walls hidden to show its stairs and ground-floor rooms](./img/apartment-cutaway.jpg)

*Blender cutaway of Maple Rescue Tower. The sidewalk is for presentation.*

## Throw to Safety

Maple's default size is 107 × 58 × 29. The entry faces −Z. Its front-left wall centre on the ground floor is at (−53, −28.6, −14) relative to the pivot. To align with the rescue layout, place that point at the game's tower origin. Keep X and Z unchanged for the three 30-stud rooms and 16-stud stairwell.

Panes sit 1.19 studs inside the facade. The 16 × 9 rescue openings start 3 studs above the floor, centred at depth 14. The glass, yellow frames and guards carry TowerGlass, RescueWindow and RescueWindowGuard. The generator supplies geometry only. Round logic, interactive doors, camera, fire and people remain in the game.
