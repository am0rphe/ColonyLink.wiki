

ColonyLink is free to include in any modpack, public or private. No permission needed, no notification needed. If you do use it, a link back is appreciated but not required.

## Shipping your own defaults

Put a `colonylink-server.toml` in your pack's `defaultconfigs` folder. New worlds will generate from it instead of the mod defaults.

Everything gameplay related is in that one file. There is no common config to worry about, and the client side file only holds colours and GUI scale.

## Settings worth thinking about

**`[delivery] send_target`** is the big one. `BUILDER` (the default) inserts materials straight into the hut and skips couriers entirely, which is fast and convenient. `WAREHOUSE` routes through the Warehouse so a courier still does the delivery, which keeps the colony logistics loop meaningful.

If your pack is built around MineColonies as a progression system rather than a convenience, `WAREHOUSE` is probably the better fit. See [[Delivery Modes](https://github.com/am0rphe/ColonyLink/wiki/Delivery-Modes)](Delivery-Modes).

**`[energy]` costs** control how much the mod costs to use. Raising `send_cost_rf` and `craft_cost_rf` makes it a power sink rather than a free convenience. Setting them to 0 makes it purely quality of life.

**`[general] max_builders_per_wand`** gates how much a player can manage from one Clipboard. Lowering it to 2 or 3 makes scaling up feel like progression.

**`[general] ticker_interval_ticks`** is your lever if you are worried about server load with a lot of players. Raising it means fewer refreshes of an open GUI.

**`[loot]`** controls whether ColonyLink Packages appear in village chests and raider drops. Both sources can be disabled. See [[Finding Packages](https://github.com/am0rphe/ColonyLink/wiki/Finding-Packages)](Finding-Packages).

**`[tools] tool_substitution_in_list`** decides whether tool upgrades apply to the whole resource list or only the priority request. The default keeps it to the priority line, which is less surprising for players.

## Server behaviour

The config is `SERVER` type, so it is authoritative and synced to clients on join. Players cannot override your settings locally.

Runtime changes with `/colonylink config set` apply to the server immediately and persist to disk. Already connected clients pick up new values on reconnect.

## Loot integration

Package loot is implemented with global loot modifiers, each scoped to an explicit list of loot table IDs. Nothing is replaced or edited, so it will not conflict with other mods touching the same chests. If you want different targets, a datapack can override the modifier files.

## Compatibility notes

Required: MineColonies and Applied Energistics 2.

Optional and supported when present: Domum Ornamentum, AdvancedAE, Curios, Jade.

If you find a conflict with another mod, please open an issue. Compatibility reports from pack authors are genuinely useful, since I cannot test against every combination myself.

## Translations

The mod ships in English, French, Spanish, Russian and Chinese. If your pack targets a language that is missing or badly translated, corrections via pull request are welcome.