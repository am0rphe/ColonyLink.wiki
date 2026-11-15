Since 1.7.0, ColonyLink blocks can live on a **Create: Aeronautics** ship (built on the Sable physics mod). Nothing extra to install, and the mod behaves the same when neither is present.

## What works

* A **Colony Link Redirector** and a **Warehouse Link Terminal** on a ship, serving a colony on the ground.
* Opening both screens on board, including while the ship is flying.
* Encoding Domum patterns and crafting in flight.
* Assembling and disassembling the ship. The Redirector keeps its patterns and card, the Terminal keeps its card, blank pattern and crafting grid, and nothing is dropped or duplicated.
* The Clipboard still finds its Redirector after the ship is rebuilt, even though the block is somewhere else.

The same protection applies to other mods that move blocks around, such as Create contraptions.

## What to know

* **The ME network has to be complete on the ship**, or joined to the ground with a Quantum Network Bridge. A plain cable cannot cross between a ship and the ground.
* **Colony buildings cannot be on a ship.** That is a MineColonies limitation. The colony stays on the ground and the ship visits it.
* A blank Warehouse Link Card inserted on a ship links to the Warehouse closest to **you**, not to the ship's storage area.
* A Clipboard linked before 1.7.0 learns the new, movable link the first time you open it near its loaded Redirector. Do that once before moving the Redirector with a ship.
* When a ship comes back from an unloaded area, give it a moment. Until the Redirector is loaded again the Clipboard reports it as not found.

## If a window closes on its own

It should not. If it does, turn on ColonyLink debug logging (`/colonylink debug list` shows the subsystems, `/colonylink debug <subsystem>` switches one on), reproduce it, and open an issue with the line that starts with `[ColonyLink]` and mentions the menu being closed.
