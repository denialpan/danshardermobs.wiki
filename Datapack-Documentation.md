# About
To pair with the mod scaling system, datapack compatibility is heavily implemented in order to support content from other mods, as well as allow very fine control over individual components of the mod without explicit mod code support.

**At the moment of beta development, some of these datapack individual file properties may change, but the general file structure will ideally remain the same in the long run:**

```
// Quick datapack structure example to register cataclysm:ender_golem from L_Ender's Cataclysm to be scaled. 
// Or Minecraft's vanilla cow if you're feeling rambunctious.

<datapack root>/
 ├── pack.png
 ├── pack.mcmeta
 └── data/
     └── danshardermobs/
         ├── effects/
         ├── enchantments/
         ├── armor/
         ├── weapons/
         └── hostile/
             ├── default.json
             ├── minecraft/
             │   └── cow.json
             └── cataclysm/
                 └── ender_golem.json
```

## Datapack Format
A `default.json` should be present in root directory of each category to aid repetitive values across configurations. If this file is not present, values will default to mod internally set values.

Adding/registering mobs, effects, enchantments, armor, and weapons follow the same method in their respective folder, being `<mod id>/<mod item>.json`. For example, to register the Ender Golem entity from [L_Ender's Cataclysm](https://modrinth.com/mod/l_enders-cataclysm), the mod id is `cataclysm` should be created as a folder in `hostile`, and the entity id `ender_golem` should be created as a `.json` file in `cataclysm`:
```
<datapack root>/
 ├── pack.png
 ├── pack.mcmeta
 └── data/
     └── danshardermobs/
         ├── hostile/                        // type of content to register
         │   ├── default.json
         │   └── cataclysm/                  // mod namespace/id folder
         │       └── ender_golem.json        // entity id
```

There are no deep checks for whether conditions naturally occur in vanilla gameplay allowing a level of freedom that can result in allowing unique situations to happen:
- a skeleton with infinite fire resistance and a Sharpness V sword
- a cow having infinite strength
- a slime dropping a diamond chestplate with Infinity and Mending
- a creeper wearing netherite armor (will not visually show, but will have those armor stats)
- the ender dragon spawning with 10,000 health

With the obvious fact that these 5 scenarios occurring to be unique, `default.json` and specific `*.json` files can be created to alleviate some of these changes, or accentuate them even more so if wanted.

## Default Configuration Properties
The following `default.json` examples for each categorical folder `hostile/`, `effects/`, `enchantments/`, `armor/`, `weapons/` lists all the current available properties respectively. Every subsequent json file defined in `<categorical folder>/<mod id>/<id>.json` will inherit these default values if not explicitly written in its `*.json`. However, values that are defined in its *.json **DO NOT** need to contain all properties. Values that are defined in the entity specific `.json` will override the value just for that entity.

#### Example *.json that will suffice
```
// hostile/minecraft/cow.json
// this will make cow be marked as a boss
// every other property will be from default.json
{
  "is_boss": true
}
```

### `hostile/default.json`
```
{
  "disabled": false,
  "is_boss": false,
  "boss_chance": 0.01,
  "boss_health_multiplier": 2,
  "player_level_percent_min": -1,
  "player_level_percent_max": -1,
  "player_level_scaling_kill_reward": 1.0,
  "mob_min_health": -1,
  "mob_max_health": -1,
  "mob_effect_min_amplifier": -1,
  "mob_effect_max_amplifier": -1,
  "mob_health_increments": 1.0,
  "mob_xp_reward_multiplier": 1.5,
  "mob_can_have_armor": true,
  "mob_can_have_weapons": true,
  "mob_can_have_effects": true,
  "mob_can_have_enchantments": true
}
```
| Property | Type | Default | Description | 
| -------- | ---- | ------- | ----------- |
| disabled | boolean | `false` | Whether entity will be registered and affected by the mod |
| is_boss | boolean | `false` | Whether the entity should be classified as a boss. See calculation |
| boss_health_multiplier | float | `2.0` | Multiplier to final entity health calculation. Requires that entity is boss | 
| player_level_percent_min | float | `-1.0` | Minimum player level % for the entity to begin scaling. [See calculation](https://github.com/denialpan/danshardermobs/wiki/Mod-Mechanics#ppp-chance) | 
| player_level_percent_min | float | `-1.0` | Maximum player level % for the entity to stop scaling. [See calculation](https://github.com/denialpan/danshardermobs/wiki/Mod-Mechanics#ppp-chance) |
| player_level_scaling_kill_reward | float | `1.0` | Multiplier applied to player scaling reward |
| mob_min_health | int | `-1.0` | Minimum amount of health that the mob can spawn with | 
| mob_max_health | int | `-1.0` | Maximum amount of health that the mob can spawn with |
| mob_effect_min_amplifier | int | `-1` | Minimum amplifier value for mob effects |
| mob_effect_max_amplifier | int | `-1` | Maximum amplifier value for mob effects |
| mob_health_increments| int | `1` | Amount of health to increment by per level. [See calculation](https://github.com/denialpan/danshardermobs/wiki/Mod-Mechanics/_edit#healthboss-calculation) |
| mob_xp_reward_multiplier | float | `1.5` | Multiplier towards base XP dropped |
| mob_can_have_armor | boolean | `true` | Whether this entity can spawn with armor |
| mob_can_have_weapons| boolean | `true` | Whether this entity can spawn with weapons. **This does not affect vanilla behavior.** |
| mob_can_have_effects | boolean | `true` | Whether this entity can spawn with effects |
| mob_can_have_enchantments | boolean | `true` | Whether this entity can spawn with enchanted equipment |

### `effects/default.json` AND `enchantments/default.json`
```
{
  "disabled": false,
  "base_roll_chance": 0.25
}
```

| Property | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| disabled | boolean | `false` | Whether effect/enchantment will be registered and affected by the mod |
| base_roll_chance | float | `0.25` | Chance for entity/item to spawn with effect/enchantment respectively |

### `armor/default.json` AND `weapons/default.json`
**Armor and weapon configuration have a slightly different format than registering entities, effects, and enchantments**, in support of creating different variants of the same item. For example, a `minecraft:wooden_sword` can have two variants, one unenchantable with higher roll chance and another enchantable with lower roll chance. This changed format is the same for both `armor/<id>.json` and `weapons/<id>.json`.

```
// weapons/minecraft/wooden_sword.json
{

  "variants": [
    // this variant CANNOT be enchantable and has a higher chance for mob to spawn with
    {
      "tier": 1,
      "base_roll_chance": 0.7
    },
    // this variant CAN be enchantable and has a lower chance for mob to spawn with
    {
      "tier": 1,
      "enchantable": true,
      "base_roll_chance": 0.3
    }
  ]
}
```
**However**, the `default.json` file can still be applied for each variant, if their properties are not specified. The changed format simply supports the adding of multiple variants for the same item.

```
{
  "disabled": false,
  "base_roll_chance": 0.25,
  "drop_rate": 0.1,
  "damage_percentage": 0.9,
  "enchantable": true,
  "player_level_percent_min": -1,
  "player_level_percent_max": -1,
  "enchantment_min_level": -1,
  "enchantment_max_level": -1,
  "ignore_enchantment_compatibility": false,
  "blacklist_enchantments": [],
  "tier": 1
}
```
| Property | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| disabled | boolean | `false` | Whether item will be registered and affected by the mod |
| base_roll_chance | float | `0.25` | Chance for the entity to spawn with this item |
| drop_rate | float | `0.1` | Chance for equipped item to drop on entity death |
| damage_percentage | float | `0.9` | Amount % of damage applied to item dropped on entity death |
| enchantable | boolean | `true` | Whether item can be enchanted |
| player_level_percent_min | float | `-1` | Minimum player level % for the entity to spawn with this item | 
| player_level_percent_max | float | `-1` | Maximum player level % for the entity to spawn with this item |
| enchantment_min_level | int | `-1` | Minimum enchantment level applied to item |
| enchantment_max_level | int | `-1` | Maximum enchantment level applied to item |
| ignore_enchantment_compatibility | boolean | `false` | Whether conflicting enchantmentments can be applied to item. This allows enchantments such as Sharpness applied to chestplates, and Infinity and Mending applied to a bow |
| blacklist_enchantments | array | `[]` | Blacklist of enchantments that cannot be applied to item. The format is `<mod id>:<id>`|
| tier | int | `1` | Tier of item. Higher tiers will replace lower tiers when rolling for items | 
