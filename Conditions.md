## Conditions

This is a section of both [Rarity.json](https://github.com/Musician101/more-fish/wiki/Rarity.json) and [Fish.json](https://github.com/Musician101/more-fish/wiki/Fish.json) that is used to determine if a player can actually catch a fish or rarity of fish.

`biomes` is a list of biome IDs. See https://minecraft.wiki/w/Java_Edition_data_values#Biomes

`enchantment` is set of enchantments that are required to be on the fishing rod. See https://minecraft.wiki/w/Java_Edition_data_values#Enchantments  
Example: 
```Json
{
    "enchantments": {
        "minecraft:luck" : 3
    }
}
```

`level` is the minimum XP level the player needs.

`location-y` is minimum y coordinate.

`mcmmo-skills` is the set of skills in the McMMO plugin that are required. See https://wiki.mcmmo.org/skills

`potion-effects` is the set of potion effects that are required. See https://minecraft.wiki/w/Java_Edition_data_values#Effects

`raining` is whether it should be raining or not.

`time` is the time range required.  
The values are the same as if you used the vanilla time command `/time set #t` where # is the number of ticks.
```
ANY   | 0 - 24,000 (default when condition is missing or fails to parse)
DAY   | 1,000 - 13,000
NIGHT | 0 - 1,000 and 13,000-24,000 
```

`thundering` is whether it should be thundering or not.
