Subareas are smaller areas inside a land.

> This page describes the latest plugin version. If these commands don't work on your server, it
> may still be running an older version where land commands took an explicit `/land <land> ...`
> argument instead of acting on your edit land automatically.

Unlike normal claims, subareas are based on blocks, not chunks. This means a subarea can cover only part of a chunk and can have its own height range.

Each land also has a default area. The default area is everything in the land that is not inside a subarea. Menus call it "Default" (the name depends on the server language).

# What Subareas Are For

Use subareas when different parts of your land need different members or permissions.

For example, you can make:

- a private storage room
- a farm that only some players can use
- a shop area
- a rented room
- a town plot

# Create or Assign a Subarea

1. Use `/lands selection`.
2. Select the two corners of the area.
3. Use `/lands area <area> assign` (or `/assign <area>`).

If the area does not exist yet, Lands creates it. If it already exists, Lands assigns your selection as its new shape. You can also create an empty area first with `/lands area <name> create` and assign a selection to it later.

Use `/lands selection expand` if you want the area to use the full height. If your selection is very short, Lands may ask you to confirm or expand it.

# Open a Subarea Menu

Open the areas list from `/lands`, or directly with `/lands menu areas`, and choose the area there.

If you're trusted in more than one land, stand inside the subarea and run `/lands edit here` first, so the areas list is for the right land.

# Trust Players in a Subarea

Use `/trust <player> <area>` (or `/lands area <area> member trust <player>`) to give the player access only to that area.

`/trust <player>` without an area only trusts them in the default area, not in subareas. Use `/trust <player> all` to trust them in every area.

To remove them from that area, use `/untrust <player> <area>`.

In commands, type an area name without spaces: an area named "My Farm" is `MyFarm`. This also applies to the default area, whose name depends on the server language (e.g. `Pardéfaut` for "Par défaut"). Tab completion shows the names this way.

# Area Roles and Flags

Each subarea can have its own roles and flags. Open the area menu to decide what players can do there.

A new subarea starts with the roles of the default area. After that, its roles, natural flags and taxes are its own: changing them in the land menu doesn't change them in the subarea.

This is useful when one player should build in a farm but not open storage, or when a tenant should only control their rented room.

# Enter Message

A subarea can have its own message for players who enter it. Open the area menu, choose **Area Settings** and then **Enter Message**. Left click sets the message, right click removes it.

Players see the name of the subarea with the message below it. You can use these placeholders:

| Placeholder | Value |
|---|---|
| `%owner%` | The owner of the subarea. If it's rented or sold, that's the tenant or buyer. |
| `%player%` | The player who enters. |
| `%level%` | The level of the land. |
| `%nation%` | The nation of the land. |

For example, `%owner%'s base` shows whose base it is.

Without its own message, a subarea uses the message of the land. That one is only shown when a player enters the land, not when they walk between its areas. If the land hides its enter message, those of its subareas are hidden too.

The message can't be changed while the subarea is rented or sold.

# Rentals

Subareas can be rented or sold if your server has rentals enabled.

See [Rent & Sell System](Rental.md) for details.
