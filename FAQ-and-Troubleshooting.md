## The Redirector says it is not linked

Two things have to be true.

The Redirector has to be part of a powered, working ME network. Check that the network has power and that the block is actually connected to a cable rather than sitting next to one.

It also has to be paired with the builder: sneak and right click it with the Clipboard. Each builder needs its own Redirector. See [Colony Link Redirector](Colony-Link-Redirector).

## The Clipboard refuses to link a Builder's Hut

It has to be linked to your ME network first. Put it into the slot of a Wireless Access Point, then take it back.

## Check Warehouse does nothing

The Redirector of that builder needs a [Warehouse Link Card](Warehouse-Link-Card) in its card slot.

## Nothing happens when I press the keybind

The keybind ships unbound so it does not clash with other mods on a fresh install. Set it yourself under **Options, Controls, ColonyLink**.

## The Clipboard says I have no power

Charge it in any RF charger, or let it pull from your ME network through a Wireless Access Point. If you would rather the mod cost nothing, set the RF options in `[energy]` to 0.

## The Priority Request line stays greyed out as Sent

That is expected, and it clears itself.

The line is fed by the MineColonies request system, which resolves requests on the builder's own work tick. Sometimes that happens immediately, sometimes it takes a while, depending on what the builder is doing. Until it resolves, the mod holds the line in a Sent state so repeated clicks cannot drain your network into a request the colony has not registered yet.

If it bothers you, the red button on the line cancels the request outright.

## A builder wants a specific tool tier and never accepts what I send

Some schematics require an exact tier rather than that tier or better. Substitution optimises upward, so it offers something better and the schematic refuses it.

Send the exact tool manually, or turn off `enable_tool_upgrade` if it comes up often. This is a known limitation.

## The RF bar looks wrong after I changed the capacity

If you lower `wand_rf_capacity` below what a Clipboard is currently holding, the display clamps to 100 percent instead of showing something nonsensical. The stored value corrects itself the next time the Clipboard gains or spends energy.

## A Domum block shows No Pattern

Your network has no pattern for that specific Domum variant. Click **No Pattern** to add it to the queue, then encode it in the Cutter tab of a [Warehouse Link Terminal](Warehouse-Link-Terminal).

## Two terminals show different Domum queues

They should not, as long as they are on the same ME network. The queue is shared per network. If they genuinely differ, the two terminals are probably on separate grids that are not actually joined.

## I changed a config value and nothing happened

`colonylink-server.toml` is a server config. Changes apply to the server straight away, but clients that are already connected keep the old values until they reconnect.

If you edited the file by hand while the world was loaded, the server picks the change up on its own after a couple of seconds. If it does not, quit to the menu and load the world again.

## Does this work on a dedicated server?

Yes. The mod is built for it. All logic is validated server side and the config is authoritative on the server.

## Do I need the mod on the client as well?

Yes. Client and server have to run the same version. A 1.8.0 client cannot join a 1.7.0 server, or the other way around.

## Can I use it without AE2?

No. The entire point of the mod is the AE2 bridge, so Applied Energistics 2 is a hard requirement alongside MineColonies.

## My Skill Tome does nothing

Check these in order:

* The tome has to be in your main hand.
* The citizen may already be at level 99 in that skill. The tome is kept in that case.
* Tavern visitors cannot be trained.
* You need hut access in that colony.
* The server may have turned tomes off with `enable_skill_books`. The normal citizen window opens instead.

More on [Skill Tomes](Skill-Tomes).

## I cannot find the tomes in JEI

They are hidden when the server has `enable_skill_books` set to `false`.

## The Stats counters are all at zero

They start counting in 1.8.0. What you did with an earlier version is not included. The numbers are also read once when you open the tab, so switch to another tab and back to refresh them.

## A request in the Citizens tab says it is already being handled

The colony picked it up between the moment the list was loaded and your click. Nothing was sent and no Package was used.

## Something else is broken

Open an issue on [GitHub](https://github.com/am0rphe/ColonyLink/issues) with your MineColonies, AE2 and ColonyLink versions, and a log if the game crashed.
