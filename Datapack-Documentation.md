# About
To pair with the mod scaling system, datapack compatibility is heavily implemented in order to support content from other mods, as well as allow very fine control over individual components of the mod without explicit mod code support.

At the moment of beta development, some of these datapack individual file properties may change, but the general file structure will ideally remain the same in the long run:

```
// Quick datapack structure example to register cataclysm:ender_golem from L_Ender's Cataclysm to be scaled. 
// Or Minecraft's vanilla cow if you're feeling rambunctious.

<datapack root>/
 ├── pack.png/
 ├── pack.mcmeta/
 └── data/
     └── danshardermobs/
         ├── hostile/
         │   ├── default.json
         │   ├── minecraft/
         │   │   └── cow.json
         │   └── cataclysm/
         │       └── ender_golem.json
         ├── effects/
         ├── enchantments/
         ├── armor/
         └── weapons/
```

## Global Format
A `default.json` should be present in root directory of each category to aid in repetition if values across configuration are the same. If this file is not present, values will default to mod values. Adding/registering mobs, effects, enchantments, armor, and weapons follow the same method in their respective folder, being <mod id>/<mod item>.json. 

For example, to register the Ender Golem entity from [L_Ender's Cataclysm](https://modrinth.com/mod/l_enders-cataclysm), the mod id is `cataclysm` should be created as a folder in `hostile`, and the entity id `ender_golem` should be created as a `.json` file:
```
<datapack root>/
 ├── pack.png/
 ├── pack.mcmeta/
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
- the ender dragon spawning with 10k health

With the obvious fact that these 5 scenarios occurring to be unique, `default.json` and specific `*.json` files can be created to alleviate some of these changes, or accentuate them even more so if wanted.