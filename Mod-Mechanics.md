# About

Much of the granularity in the scaling system is NOT calculated in discrete stages like traditional systems. It is more akin to the percentage that the player is close to reaching the level cap. With this design system in mind, it is slightly more difficult to specifically define attributes that rely on a player's specific level. For example, specifically setting a mob base starting level through datapacks is difficult to be compatible across different instances, as the integer value may conflict with the global config `Player level cap`, if it were out of bounds or proportionally incorrect for proper gameplay flow.

**Alternatively** to implement "stages" of the game, there are properties available to simulate min/max player level % requirements and relatively maintain its gameplay intention by the datapack author even with varying `Player level cap` values.

## Global Configuration
The following config values are located in `danshardermobs-common.toml`. These config options affect overall gameplay, thus having the **HIGHEST** priority and over any relevant datapack values that branch from these options. For finer control on a per mob basis and their attributes, refer to [Datapack Documentation](https://github.com/denialpan/danshardermobs/wiki/Datapack-Documentation).

_Note: `???` indicates uncertainty in setting a proper default value for out-of-the-box balancing at the current moment of development._

| Config | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| Enable mob health scaling | boolean | `true` | Whether to modify mob health. | 
| Enable mob armor | boolean | `true` | Whether mobs can spawn with armor. |
| Enable mob effects | boolean | `true` | Whether mobs can spawn with effects. | 
| Enable mob weapons | boolean | `true` | Whether mobs can spawn with weapons. This does not affect vanilla behavior. |
| Enable mob enchantments | boolean | `true` | Whether mobs can spawn with enchanted equipment. This does not affect vanilla behavior. |
| Enable mob illegal enchantments | boolean | `false` | Whether mobs can spawn with enchanted equipment that have vanilla conflicts, (i.e. Sharpness on a chestplate, or Infinity and Mending on a bow). **This option does NOT affect whether the player can enchant with conflicts.**
| Random % chance mob weaker | double | `0.2` | Chance for mob to randomly spawn slightly weaker |
| Random % amount mob weaker | double | `0.8` | Ranged amount % weaker when mob spawns weaker |
| Enable always level up on boss kill | boolean | `true` | Whether to always level up on boss kill. This effectively skips the check of time-to-kill. |
| Player level cap | int| `???` | Max level a player can attain (similarly, the max level a mob can attain). |
| Player scaling range | int | `???` | Amount of levels a player can gain/lose through normal gameplay. **This option is not used for player death losing levels**
| Player % lose levels death | double | `???` | Percent of current level amount of levels to lose on death. |
| Player lose levels death cap | int | `???` | Maximum amount of levels to lose on death. This effectively clamps the `Player % lose levels death` after its calculation.|
| Player lose levels multiplier | double | `???` | Multiplier of towards the losing of levels. Often times the base losing level may be small, so a multiplier may help in decreasing larger levels. | 
| Player lose levels cap | int | `???` | Maximum amount of levels to lose when scaling naturally. |
| Minimum % mob level to player | double | `???` | Minimum % mob level to count towards scaling upon kill. This helps to mitigate farming low level thus weaker mobs to scale faster |
| Minimum mob level to player cap | int | `???` | Maximum amount of level difference that a mob can be below the player to count towards scaling upon kill |


On a technical level, the scaling system uses EWMA to normalize the average time-to-kill based on player performance, then applying a bounded z-score feedback function to adjust as more datapoints are introduced. Those familiar with EWMA and Gaussian formulas may recognize the extreme simplification for the following configuration options. Modifying these values will drastically change how the game feels and adapts to the player, making it entirely possible to achieve any sort of scaling system desired.

_Note: no datapack property branches from these values; this purely mathematical as if plugging different values into an equation._

| Advanced Config | Type | Default | Description | 
| --------------- | ---- | ------- | ----------- |
| Z clamp | double | `2.0` | Clamps the strength of gaining/losing levels upon kills |
| Z bias | double | `0.4` | Shifts the central point of the scaling curve, either in favor of gaining/losing levels | 
| EWMA samples | int | `7` | Number of recent datapoints to account for in determining the average scaling calculation |
| Z curve exponent | double | `0.85` | Sets the aggressiveness of scaling as player performance deviates |
| Variance floor | double | `0.25` | Prevents scaling overreaction to outliers if recent performance has been consistent |

## Specific Calculations

Properties that can be changed through datapacks are denoted in `markdown code`.

### PPP Chance
Nearly all chanced-based occurrences are multiplied by the **Player Percent Progression**. Chance based occurrences are often denoted as `base_roll_chance`. PPP is calculated by the player's integer level divided by the player level cap:

$$\frac{playerLevel}{playerLevelCap} = PPP$$

Provided is the list of properties that utilize this value by multipling its chance against **PPP**. Note that the chance for a boss to appear is NOT affected by PPP, in favor of always occurring for some entities, like the Ender Dragon.

- Effect chance of appearing
- Effect amplifier
- Weapon chance of appearing
- Armor chance of appearing
- Enchantment chance of appearing
- Enchantment level

Property values that of similar denotion `player_level_percent_min/max` use PPP to determine bounds of whether the specified condition should occur. This helps simulate stages of the game, if a datapack specifies its property.

While **PPP** itself will never be greater than 1, there is no limit to what `base_roll_chance` and other chance based properties can be set at. This in itself can allow chances/levels to occur all the time or greater than vanilla. For example, an enchantment with `"base_roll_chance": 1000` with an item's `"enchantment_min_level": 100` with a PPP of 1% will make an item ALWAYS spawn with an enchantment level attribute greater than vanilla bounds.

### Health/Boss calculation
Entity health calculation is performed by taking the player's current level and multiplying it by `mob_health_increments`, then adding to the vanilla base health of the entity:

$$(playerLevel * mobHealthIncrements) + vanillaBaseHealth$$

If a mob spawns as a boss, its final calculation is multiplied by `boss_health_multiplier`.

$$((playerLevel * mobHealthIncrements) + vanillaBaseHealth) * bossHealthMultiplier$$

Clamping of health occurs after all these calculations, specified through the properties of `mob_min/max_health`.