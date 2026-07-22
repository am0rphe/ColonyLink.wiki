
<p>The <strong>ColonyLink Package</strong> is a cheap item used by the mod. The recipe is trivial and always available, so nothing here is required to play. Look it up in JEI or EMI.</p>
<p>Since 1.6.5 packages can also turn up while exploring. This is a complement to the recipe, not a replacement. The idea is that someone playing a modpack stumbles across one, wonders what it is, and finds the mod in the list.</p>
<h2>Where they appear</h2>
<p><strong>Chests.</strong> Village chests and pillager outpost chests. Roughly a 10 percent chance per eligible chest, so an average village yields about one.</p>
<p>Zombie villages use the same loot tables as normal villages, so packages appear in both.</p>
<p><strong>MineColonies raiders.</strong> Barbarians, pirates, mummies, amazons, norsemen and the rest of the raid types have a chance to drop one when killed. Roughly 15 percent per raider, so a small raid usually gives you one and a large one gives you a handful.</p>
<p>Camp mobs are not included. They have no loot table, so there is nothing to hook into.</p>
<h2>Turning it off or tuning it</h2>
<p>Everything is in the <code>[loot]</code> section of the server config:</p>

Option | Default
-- | --
package_in_chests | true
package_chest_chance | 0.10
package_from_raiders | true
package_raider_chance | 0.15


<p>Set either boolean to <code>false</code> to disable that source completely, or lower the chances if you find packages too common on your server.</p>
<h2>For pack authors</h2>
<p>This is implemented as a global loot modifier, and every modifier is scoped to an explicit list of loot table IDs. No existing loot table is replaced or edited, and no other chest in the game is touched.</p>
<p>If you want to add your own targets, or remove the ones the mod ships with, a datapack can override the modifier files. The recipe is untouched either way.</p></body></html><!--EndFragment-->
</body>
</html>