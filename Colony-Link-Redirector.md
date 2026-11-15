The **Colony Link Redirector** is the block that sits on your ME network and delivers items to one builder. The Clipboard decides what to send, the Redirector is what actually moves it.

## Recipe

Iron ingots in the corners, fluix crystals top and bottom, an Architect's Cutter on each side and an ME Pattern Provider in the middle. JEI or EMI shows the exact layout.

## Placing and pairing

1. Place it against an ME cable on a powered network.
2. Link your Clipboard to a Builder's Hut if you have not already.
3. Sneak and right click the Redirector with the Clipboard.

The Redirector pairs with the builder of the tab you have open. If that builder already has one, it goes to the first linked builder that does not.

**One Redirector serves one builder.** Five builders means five Redirectors. A Redirector that is already paired refuses a second pairing and tells you which builder it belongs to.

You need hut access in the builder's colony to pair, and the Redirector has to be in the same dimension as the Builder's Hut.

## The Redirector screen

Right click the block to open it.

* **Warehouse Link Card slot.** A card here enables Check Warehouse in the Clipboard and lets Send pull from the Warehouse racks. See [Warehouse Link Card](Warehouse-Link-Card).
* **Pattern slots.** Domum Patterns go here. The Redirector is the machine that crafts Domum Ornamentum blocks for your network, so without patterns it only delivers. Encoding patterns is covered on [Warehouse Link Terminal](Warehouse-Link-Terminal).
* **Clipboard: Linked / Unlinked**, which tells you if a Clipboard is paired with this block.

Hover a Domum Pattern to see what it crafts. Hold Shift for the materials.

## Reading its state

With Jade installed, looking at the block shows the same information without opening it:

| State | Meaning |
| --- | --- |
| Not linked | No Clipboard has paired it with a builder yet |
| Linked and Operational | Everything is in place |
| Standby | The Builder's Hut inventory is full. Deliveries resume once there is room |
| Not connected to AE2 | The block is not part of a working ME network |

The block also changes appearance while it is working on a craft.

## Moving or breaking it

Breaking the Redirector drops what it holds. The link stored in the Clipboard follows the Redirector itself, not its position, so a Redirector that gets moved by a ship or a contraption keeps working. See [Create Aeronautics](Create-Aeronautics).

Unlinking a builder from the Clipboard does not touch the Redirector.
