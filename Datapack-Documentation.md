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