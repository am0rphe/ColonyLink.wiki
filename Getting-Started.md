This page takes you from an empty inventory to a builder pulling materials out of your ME network.

## What you need first

* A working MineColonies colony with at least one Builder's Hut and an assigned builder.
* A working AE2 network with power, some items in storage and a **Wireless Access Point**.

ColonyLink does not replace either mod. It sits between them, so both need to be functional on their own before any of this is useful.

## 1. Craft a Clipboard

The **ColonyLink Clipboard** is the item you carry around. Look it up in JEI or EMI for the recipe.

The Clipboard stores energy and spends a small amount of RF each time you send or craft something. Charge it in an AE2 Charger or in any FE charger.

## 2. Link the Clipboard to your ME network

Put the Clipboard into the slot of a **Wireless Access Point**, the same way you link an AE2 wireless terminal, then take it back. Its tooltip now reads **Linked to AE2 network**.

This has to be done first. An unlinked Clipboard refuses to link a builder.

## 3. Link a builder

Sneak and right click a **Builder's Hut** while holding the Clipboard. The builder is now linked and appears as a tab on the left edge of the Clipboard screen.

You can link several builders to one Clipboard. The default limit is five, and a server can raise it to ten.

## 4. Place and pair a Redirector

The **Colony Link Redirector** is a block that goes on your ME network. It is the piece that moves items from your network to the builder, so it needs to be part of a powered, working grid.

Place it against an ME cable, then sneak and right click it with the Clipboard. It pairs with the builder of the tab you have open, or with the first linked builder that has no Redirector yet.

Each builder needs its own Redirector. More on [Colony Link Redirector](Colony-Link-Redirector).

Open the Clipboard and check the header. The Redirector line should read **Linked** in green.

## 5. Open the Clipboard

Two ways:

* Right click while holding it.
* Bind a key in **Options, Controls, ColonyLink**. The keybind ships unbound so it cannot clash with anything you already use.

The screen shows the builder's name, the building being worked on, its status, and the list of resources they still need. Each row tells you whether the item is available in your network, craftable, already being crafted, or missing entirely.

## 6. Send materials

Click **Send** on a row to push that stack to the builder, or **Send All** to do the lot. **Craft All** queues everything your network can autocraft.

By default materials go directly into the Builder's Hut, which skips the courier entirely. A server can switch this so a courier delivers instead. See [Delivery Modes](Delivery-Modes) for the difference and why it matters.

## 7. Optional: the Warehouse side

A **Warehouse Link Card** in the Redirector lets the Clipboard look into the colony Warehouse, so you stop sending things the colony already has. See [Warehouse Link Card](Warehouse-Link-Card).

The **Warehouse Link Terminal** is an AE2 part that gives you the colony Warehouse and your ME network in one screen, with a crafting grid and a tab for encoding Domum Ornamentum patterns. See [Warehouse Link Terminal](Warehouse-Link-Terminal).

## If something is not working

The header of the Clipboard is the first place to look. It tells you if the Redirector is linked, if the colony was found, and how much power you have left. [FAQ and Troubleshooting](FAQ-and-Troubleshooting) covers the common cases.
