## About

The scaling system of the mod and subsequent datapack creations relies mainly on these three ideas
- `Player level cap`: maximum level the player can attain.
- `Player scaling range`: range of levels that the player can gain/lose.
- **Player level** is functionally equivalent to **mob level** for mob calculation, and may be used interchangeably.

Much of the granularity in the scaling system is not calculated in discrete stages like traditional systems. It is more akin to the percentage that the player is close to reaching the level cap. With this design system in mind, it is slightly more difficult to specifically define attributes that rely on a player's specific level. For example, specifically setting a mob base starting level through datapacks is difficult to be compatible across different instances, as the integer value may conflict with the `Player level cap`, if it were out of bounds or proportionally incorrect for proper gameplay flow.

**Alternatively** to implement "stages" of the game, there are properties available to simulate min/max player % level requirements and relatively maintain its gameplay intention by the datapack author even with varying `Player level cap` values.

**In summary, the percentage of** `Player level` divided by `Player level cap` **dictates the progression of the player, and much of the following values and overall configuration rely HEAVILY on this percentage.**