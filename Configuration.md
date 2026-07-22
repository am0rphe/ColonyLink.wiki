
<p>All gameplay settings live in a single server config file: <code>colonylink-server.toml</code>.</p>
<p>Because it is a server config, the server owns it. Values are sent to clients when they join and a player cannot override them locally. In single player, the file lives in the world's <code>serverconfig</code> folder, so each world has its own copy.</p>
<p>Appearance settings (colours, GUI scale, opacity) are separate and client side. They are stored in <code>colonylink_gui.json</code> and are not covered here.</p>
<h2>Changing settings in game</h2>
<pre><code>/colonylink config list
/colonylink config set &lt;key&gt; &lt;value&gt;
</code></pre>
<p>A <code>config set</code> applies to the server immediately and is written to disk. Clients that are already connected keep the old value until they reconnect.</p>
<p>Other commands:</p>
<pre><code>/colonylink info          general status
/colonylink stats         usage counters
/colonylink stats reset   clear them
/colonylink reload        reload config from disk
/colonylink debug list    list debug subsystems
</code></pre>
<h2>[energy]</h2>

Option | Default | Notes
-- | -- | --
wand_rf_capacity | 160000 | Clipboard energy buffer
wand_rf_transfer_rate | 2500 | Charge rate
passive_drain_rf | 1200 | Drain while the GUI is open
send_cost_rf | 1500 | Cost per send
craft_cost_rf | 2500 | Cost per craft request
block_actions_if_no_power | true | Refuse actions at zero charge
low_power_threshold_percent | 10 | When the bar turns red


<p>Covered on <a href="https://github.com/am0rphe/ColonyLink/wiki/Finding-Packages">Finding Packages</a>.</p></body></html><!--EndFragment-->
</body>
</html># Configuration

All gameplay settings live in a single server config file: `colonylink-server.toml`.

Because it is a server config, the server owns it. Values are sent to clients when they join and a player cannot override them locally. In single player, the file lives in the world's `serverconfig` folder, so each world has its own copy.

Appearance settings (colours, GUI scale, opacity) are separate and client side. They are stored in `colonylink_gui.json` and are not covered here.

## Changing settings in game

```
/colonylink config list
/colonylink config set <key> <value>
```

A `config set` applies to the server immediately and is written to disk. Clients that are already connected keep the old value until they reconnect.

Other commands:

```
/colonylink info          general status
/colonylink stats         usage counters
/colonylink stats reset   clear them
/colonylink reload        reload config from disk
/colonylink debug list    list debug subsystems
```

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

Covered in detail on [[Delivery Modes](https://github.com/am0rphe/ColonyLink/wiki/Delivery-Modes)](Delivery-Modes).

## [tools]

| Option | Default | Notes |
| --- | --- | --- |
| `enable_tool_upgrade` | true | Master switch |
| `tool_upgrade_send_auto` | true | Send substituted tools automatically |
| `respect_enchant_level_cap` | true | Honour MineColonies enchant caps |
| `tool_substitution_in_list` | false | Substitute in the resource list too |

Covered in detail on [[Tool Substitution](https://github.com/am0rphe/ColonyLink/wiki/Tool-Substitution)](Tool-Substitution).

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

## [loot]

| Option | Default | Notes |
| --- | --- | --- |
| `package_in_chests` | true | Packages in village and outpost chests |
| `package_chest_chance` | 0.10 | Chance per eligible chest |
| `package_from_raiders` | true | Packages from MineColonies raiders |
| `package_raider_chance` | 0.15 | Chance per raider killed |

Covered on [[Finding Packages](https://github.com/am0rphe/ColonyLink/wiki/Finding-Packages)](Finding-Packages).