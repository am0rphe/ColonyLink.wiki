All gameplay settings live in a single server config file: `colonylink-server.toml`.

Because it is a server config, the server owns it. Values are sent to clients when they join and a player cannot override them locally. The file sits in the `config` folder. A copy placed in a world's `serverconfig` folder overrides it for that world only.

Appearance settings (theme, colours, GUI scale, opacity) are separate and client side. They are covered on [Themes and Appearance](Themes-and-Appearance).

## Changing settings in game

```
/colonylink config list
/colonylink config <key> <value>
```

Changing a value this way applies to the server immediately and is written to disk. Clients that are already connected keep the old value until they reconnect.

Not every option can be changed with the command. The ones that can are listed by `/colonylink config list`. Everything else, including the `[energy]` capacity, `[network]`, `[skills]` and `[loot]` sections, is edited in the file.

If you edit the file by hand while the server is running, the change is picked up on its own within a couple of seconds.

Other commands (all need operator permission):

```
/colonylink info               general status
/colonylink stats              server usage counters
/colonylink stats reset        clear them
/colonylink reload             save the current values to the file
/colonylink debug list         list debug subsystems
/colonylink debug <subsystem>  turn one on or off
```

`/colonylink stats` has nothing to do with the Stats tab of the Clipboard, which cannot be reset.

## [energy]

| Option | Default | Notes |
| --- | --- | --- |
| `wand_rf_capacity` | 160000 | Clipboard energy buffer |
| `wand_rf_transfer_rate` | 2500 | Charge rate |
| `passive_drain_rf` | 1200 | Drain while the GUI is open |
| `send_cost_rf` | 1500 | Cost per send |
| `craft_cost_rf` | 2500 | Cost per craft request |
| `block_actions_if_no_power` | true | Refuse actions at zero charge |
| `low_power_threshold_percent` | 10 | When the bar turns red |

Set the costs to 0 if you want the mod to be free to use.

## [general]

| Option | Default | Notes |
| --- | --- | --- |
| `max_builders_per_wand` | 5 | Range 1 to 10 |
| `ticker_interval_ticks` | 10 | How often the server refreshes an open GUI |
| `wand_range_check` | false | Require the player to be near the colony |
| `locate_glow_duration_seconds` | 8 | Locate highlight duration |
| `locate_cost_rf` | 500 | Cost of Locate |

Raising `ticker_interval_ticks` reduces server work on busy servers at the cost of a slightly less responsive GUI.

## [delivery]

| Option | Default | Notes |
| --- | --- | --- |
| `send_target` | BUILDER | `BUILDER` or `WAREHOUSE` |

Covered in detail on [Delivery Modes](Delivery-Modes).

## [tools]

| Option | Default | Notes |
| --- | --- | --- |
| `enable_tool_upgrade` | true | Master switch |
| `tool_upgrade_send_auto` | true | Send substituted tools automatically |
| `respect_enchant_level_cap` | true | Honour MineColonies enchant caps |
| `tool_substitution_in_list` | false | Substitute in the resource list too |

Covered in detail on [Tool Substitution](Tool-Substitution).

## [interface]

| Option | Default | Notes |
| --- | --- | --- |
| `show_crafting_status` | true | Show crafting state on rows |
| `show_no_pattern_items` | true | Show Domum items with no pattern |
| `max_resources_displayed` | 100 | Cap on list length, 10 to 500 |
| `warehouse_snapshot_validity_ticks` | 400 | How long a Warehouse scan stays fresh |

## [advanced_ae]

| Option | Default | Notes |
| --- | --- | --- |
| `enable_advanced_ae_compat` | true | Quantum computer support |
| `advanced_ae_craft_submission_limit` | 32 | Max jobs submitted at once |

Only relevant if AdvancedAE is installed.

## [network]

| Option | Default | Notes |
| --- | --- | --- |
| `redirector_craft_queue_max` | 64 | Redirector craft queue size |

## [skills]

| Option | Default | Notes |
| --- | --- | --- |
| `enable_skill_books` | true | Turns Skill Tomes on or off |

When false, tomes do nothing and are hidden from JEI and the creative tab. Covered on [Skill Tomes](Skill-Tomes).

## [loot]

| Option | Default | Notes |
| --- | --- | --- |
| `package_in_chests` | true | Packages in village and outpost chests |
| `package_chest_chance` | 0.10 | Chance per eligible chest |
| `package_from_raiders` | true | Packages from MineColonies raiders |
| `package_raider_chance` | 0.15 | Chance per raider killed |

Covered on [Finding Packages](Finding-Packages).
