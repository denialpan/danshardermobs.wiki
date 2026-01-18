## About

The scaling system of the mod and subsequent datapack creations relies mainly on these three ideas
- `Player level cap`: maximum level the player can attain.
- `Player scaling range`: range of levels that the player can gain/lose.
- **Player level** is functionally equivalent to **mob level** for mob calculation, and may be used interchangeably.

Much of the granularity in the scaling system is not calculated in discrete stages like traditional systems. It is more akin to the percentage that the player is close to reaching the level cap. With this design system in mind, it is slightly more difficult to specifically define attributes that rely on a player's specific level. For example, specifically setting a mob base starting level through datapacks is difficult to be compatible across different instances, as the integer value may conflict with the `Player level cap`, if it were out of bounds or proportionally incorrect for proper gameplay flow.

**Alternatively** to implement "stages" of the game, there are properties available to simulate min/max player level % requirements and relatively maintain its gameplay intention by the datapack author even with varying `Player level cap` values.

**In summary, the percentage of** `Player level` divided by `Player level cap` **dictates the progression of the player, and much of the following values and overall configuration rely HEAVILY on this percentage.**

### Global Configuration
The following config values are able to be edited in-game through the mod's appropriate mod menu. These config options by their nature affect overall gameplay, thus having the **HIGHEST** priority and any relevant datapack values that branch from these options. For finer control on a per mob basis and their attributes, refer to [Datapack Documentation](https://github.com/denialpan/danshardermobs/wiki/Datapack-Documentation).

| Config Option | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| Enable mob health scaling | boolean | `true` | Whether to modify mob health. | 
| Enable mob armor | boolean | `true` | Whether mobs can spawn with armor. |
| Enable mob effects | boolean | `true` | Whether mobs can spawn with effects. | 
| Enable mob weapons | boolean | `true` | Whether mobs can spawn with weapons. This does not affect vanilla behavior. |
| Enable mob enchantments | boolean | `true` | Whether mobs can spawn with enchanted equipment. This does not affect vanilla behavior. |
| Enable mob illegal enchantments | boolean | `false` | Whether mobs can spawn with enchanted equipment that have vanilla conflicts, (i.e. Sharpness on a chestplate, or Infinity and Mending on a bow). **This option does NOT affect whether the player can enchant with conflicts.**
| Enable always level up on boss kill | boolean | `true` | Whether to always level up on boss kill. This effectively skips the check of time-to-kill. |
| Player level cap | int| `figuring it out` | Max level a player can attain (similarly, the max level a mob can attain). |
| Player scaling range | int | `figuring it out` | Amount of levels a player can gain/lose through normal gameplay. **This option is not used for player death losing levels**
| Player % lose levels on death | double | `figuring it out` | Percent of current level amount of levels to lose on death. |
| Player max lose levels on death | int | `figuring it out` | Maximum amount of levels to lose. This effectively clamps the `Player % lose levels on death` after its calculation.|
| Player 
