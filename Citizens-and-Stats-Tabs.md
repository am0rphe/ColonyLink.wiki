The Clipboard has two tabs that are not tied to a builder. Both sit at the bottom of the tab bar: **Citizens**, then **Stats** under it.

## Citizens tab

This tab lists every open request from citizens who are not builders: the cook who is out of food to prepare, the guard who wants armor, the miner who needs a pickaxe.

### What each line tells you

Next to the item, the tab shows what the colony is already doing about the request, so you do not send something a courier is about to deliver anyway:

| State | Meaning |
| --- | --- |
| Waiting for a player | Nobody in the colony can solve it. This one is for you |
| Waiting for a player (retrying) | Same, but the colony checks again now and then |
| In Warehouse | The Warehouse has it and is handling the request |
| Delivering | A courier is on the way |
| Colony crafting | A colony crafter is making it |
| Crafting | A ColonyLink AE2 craft is running for it |

Hovering a line shows the citizen, their job, how many of the item the Warehouse holds, and who sent or started a craft when someone already did.

If a request disappears or gets picked up by the colony while you are looking at it, the mod tells you instead of sending anything.

### Sending and crafting

**Send** takes the item from your ME network and puts it in the Warehouse, where a courier picks it up. **Craft** starts an AE2 craft. The crafted item lands in your network, then you send it.

Because these deliveries go through the Warehouse, the Redirector needs a [Warehouse Link Card](Warehouse-Link-Card).

A line you have already served reads **Sent** with a small arrow. Clicking it again crafts and sends a second time, for the cases where the first delivery went missing.

### Packages

Actions in this tab are paid with **ColonyLink Packages**, not only RF.

* Click the Package slot in the tab to load Packages from your inventory. The Clipboard holds up to 64.
* Each Send or Craft uses 1 Package.
* Sending again on a **Sent** line uses 2, because it crafts and sends.
* If the action fails, the Package is refunded.

Packages are cheap to craft and can also be found while exploring. See [Finding Packages](Finding-Packages).

## Stats tab

Added in 1.8.0. Click the tab to load the numbers. They are read once when you open it. To refresh, switch to another tab and come back.

### ColonyLink Activity

Four counters, kept per colony and saved with the world:

* **Items sent to Warehouse**
* **AE2 Crafts launched**
* **Domum blocks crafted**
* **Tomes used**

They only go up. There is no reset button. They start at zero in 1.8.0, so anything done with an older version is not counted.

### Colony Overview

A snapshot of the colony at the moment you open the tab:

* **Citizens**, current and maximum
* **Guards** and **Builders**
* **Happiness**, as an average across all citizens
* **Avg. bed-to-work**, the average distance in blocks between a citizen's home and workplace. A dash means no citizen has both yet

The distance is a good hint that housing is too far from the workshops: long walks mean less time working.

You need hut access in the colony to see this tab's data.

### Not the same as /colonylink stats

The `/colonylink stats` command shows server usage counters for administrators and can be reset. It is unrelated to this tab.
