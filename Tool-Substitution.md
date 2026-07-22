<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tool Substitution</h1>
<p>MineColonies builders ask for tools by tier, and the tier they ask for is not always the tier they can use. A level five builder with an empty toolbox will happily put a wooden pickaxe on their request list. Sending them exactly that is technically correct and practically useless.</p>
<p>ColonyLink can substitute a better tool from your network, picked to match the builder's level.</p>
<h2>What it does</h2>
<p>When a builder requests a tool or a piece of armor, the mod looks at what your ME network has, checks the builder's level, and sends the best item they can actually use rather than the literal item on the list.</p>
<p>Enchantments are taken into account. By default the mod respects the level cap MineColonies applies to enchanted gear, so it will not hand a level one builder something they are not allowed to equip.</p>
<h2>Where it applies</h2>
<p>As of 1.6.4, substitution applies to the <strong>Priority Request line only</strong>. The resource list shows and sends the exact item that was requested.</p>
<p>This is controlled by <code>[tools] tool_substitution_in_list</code>, which defaults to <code>false</code>. Set it to <code>true</code> if you want the old behaviour where the list substitutes too.</p>
<p>The reasoning is that the Priority Request line is where the "builder asked for a wooden pickaxe again" problem actually shows up. In the resource list, seeing one item and receiving another is more confusing than helpful.</p>
<h2>Related settings</h2>
<p>All of these live in the <code>[tools]</code> section:</p>

Option | Default | What it does
-- | -- | --
enable_tool_upgrade | true | Master switch for substitution
tool_upgrade_send_auto | true | Send the substituted tool automatically
respect_enchant_level_cap | true | Do not send enchanted gear above the builder's allowed level
tool_substitution_in_list | false | Also substitute in the resource list, not just the priority line


<p>Substitution is disabled entirely in <code>WAREHOUSE</code> delivery mode. See <a href="https://claude.ai/chat/Delivery-Modes">Delivery Modes</a> for why.</p>
<h2>A known limitation</h2>
<p>Some building schematics require an exact tool tier rather than "this or better". A mine upgrade might specifically want an iron pickaxe. Substitution optimises upward, so it will offer something better, and the schematic will not accept it.</p>
<p>This is not currently handled. If you hit it, send the exact tool manually. Turning <code>enable_tool_upgrade</code> off is the heavier option if it bothers you often.</p></body></html><!--EndFragment-->
</body>
</html># Tool Substitution

MineColonies builders ask for tools by tier, and the tier they ask for is not always the tier they can use. A level five builder with an empty toolbox will happily put a wooden pickaxe on their request list. Sending them exactly that is technically correct and practically useless.

ColonyLink can substitute a better tool from your network, picked to match the builder's level.

## What it does

When a builder requests a tool or a piece of armor, the mod looks at what your ME network has, checks the builder's level, and sends the best item they can actually use rather than the literal item on the list.

Enchantments are taken into account. By default the mod respects the level cap MineColonies applies to enchanted gear, so it will not hand a level one builder something they are not allowed to equip.

## Where it applies

As of 1.6.4, substitution applies to the **Priority Request line only**. The resource list shows and sends the exact item that was requested.

This is controlled by `[tools] tool_substitution_in_list`, which defaults to `false`. Set it to `true` if you want the old behaviour where the list substitutes too.

The reasoning is that the Priority Request line is where the "builder asked for a wooden pickaxe again" problem actually shows up. In the resource list, seeing one item and receiving another is more confusing than helpful.

## Related settings

All of these live in the `[tools]` section:

| Option | Default | What it does |
| --- | --- | --- |
| `enable_tool_upgrade` | `true` | Master switch for substitution |
| `tool_upgrade_send_auto` | `true` | Send the substituted tool automatically |
| `respect_enchant_level_cap` | `true` | Do not send enchanted gear above the builder's allowed level |
| `tool_substitution_in_list` | `false` | Also substitute in the resource list, not just the priority line |

Substitution is disabled entirely in `WAREHOUSE` delivery mode. See [[Delivery Modes](https://claude.ai/chat/Delivery-Modes)](Delivery-Modes) for why.

## A known limitation

Some building schematics require an exact tool tier rather than "this or better". A mine upgrade might specifically want an iron pickaxe. Substitution optimises upward, so it will offer something better, and the schematic will not accept it.

This is not currently handled. If you hit it, send the exact tool manually. Turning `enable_tool_upgrade` off is the heavier option if it bothers you often.