Added in 1.8.0. **Skill Tomes** are books that raise a MineColonies citizen's skill by one level. There are eleven, one per skill.

## Using a tome

Hold the tome in your main hand and right click a citizen. The citizen gains **+1 level** in that skill, you hear the level up sound, and the tome is used up.

A few rules:

* The skill cap is **99**. If the citizen is already there, nothing happens and you keep the tome.
* You need hut access in the citizen's colony.
* Tavern visitors cannot be trained. Recruit them first.
* The tome has to be in your main hand. In the off hand it does nothing.
* In creative mode the tome is not used up.

Tomes ignore the housing limit. Normally a citizen stops gaining skill once it reaches a level tied to the level of their house. A tome goes past that, the same way MineColonies quest rewards do.

## Recipes

Every tome uses the same shape:

```
Paper    Potion   Paper
Paper    Item     Paper
Leather  Leather  Leather
```

The potion is a regular drinkable potion. Splash and lingering potions do not work. Any leather from the common leather tag is accepted.

| Tome | Potion | Item in the middle |
| --- | --- | --- |
| Athletics | Swiftness | Pufferfish |
| Dexterity | Slow Falling | Popped Chorus Fruit |
| Strength | Strength | Netherite Ingot |
| Agility | Leaping | Rabbit's Foot |
| Stamina | Healing | Golden Apple |
| Mana | Regeneration | Echo Shard |
| Adaptability | Water Breathing | Bucket of Axolotl |
| Focus | Night Vision | Spyglass |
| Creativity | Invisibility | Amethyst Shard |
| Knowledge | Fire Resistance | Dragon's Breath |
| Intelligence | Turtle Master | Enchanted Book (any) |

Tomes stack to 16.

They are meant to be expensive. One level is a small step, and a citizen needs a lot of them to go from average to expert.

## Autocrafting

These are ordinary crafting recipes, so an AE2 crafting pattern and a Molecular Assembler handle them like anything else. The only thing to watch is the potion, which your network has to brew or stock.

Each tome used shows up in the **Tomes used** counter of the [Stats tab](Citizens-and-Stats-Tabs).

## Turning tomes off

Server owners and pack makers can disable the feature in `colonylink-server.toml`:

```
[skills]
enable_skill_books = false
```

When it is off:

* right clicking a citizen with a tome opens the normal MineColonies window and the tome is kept;
* the tomes and their recipes are hidden from JEI;
* the tomes are removed from the ColonyLink creative tab.

JEI and the creative tab read the setting when you join the world. If it is changed while you are playing, rejoin to see the difference.
