## Fish Format

The JSON file containing your fish should have the same name as the rarity of the fish (i.e. A Rare fish can be found in rare.json).

```JSON
{
    "fish_name": {
        "display-name": "Display Name",
        "length-max": 20,
        "length-min": 4,
        "catch-announce":  0,
        "skip-item-format": false,
        "no-display": true,
        "firework": false,
        "additional-price": 0,
        "conditions": {
          "time": "night"
        },
        "commands": [
            "whisper @p Quack \\_o<"
        ],
        "icon": {
            "lore": [
                "first line",
                "second line"
            ],
            "id": "minecraft:wooden_axe",
            "amount": 1,
            "durability": 0,
            "enchantments": [
                "minecraft:silk_touch|1"
            ],
            "custom-model-data": 0
        }
    }
}
```
`fish_name` is the internal name of the fish.

`length-min` is the minimum length of a fish. (Must be between 0 and `length-max`)

`length-max` is the maximum length of a fish. (Must be greater than `length-min`)

`catch-announce` is the setting to announce the catching of this fish. Default value set in [Fish.json](https://github.com/Musician101/more-fish/wiki/Fish.json)

`skip-item-format` makes your fish do not have the fish-item-format. (No display name, no lore.) Default value is set in [Fish.json](https://github.com/Musician101/more-fish/wiki/Fish.json).

`no-display` toggles showing the display name on fishing messages.  
When this value is true, %fish_with_rarity% variable will return only the fish's name with color, without the rarity. Refer to https://github.com/Musician101/more-fish/wiki/Config.yml#messages

`firework` launches blue firework on catcher. Default value is set in [Fish.json](https://github.com/Musician101/more-fish/wiki/Fish.json)

`additional-price` is bonus price to be used for Fish Shop.  
(Price = (Length × Multiplier) + Additional Price From Rarity + Additional Price From Fish Type)

`conditions` is the list of conditions that must be met in order to catch a fish of this fish. See https://github.com/Musician101/more-fish/wiki/Conditions  
These conditions **do not** override the conditions listed in [Fish.json](https://github.com/Musician101/more-fish/wiki/Fish.json)

`commands` is the list of commands which will be sent by server when the fish was caught.  
These commands **do not** override the commands listed in [Fish.json](https://github.com/Musician101/more-fish/wiki/Fish.json)

`luck-of-the-sea` overrides the [rarity](https://github.com/Musician101/more-fish/wiki/Fish.json) settings for the fish.

***Icon***  
This section dedicated to what the fish will appear as when in the player's inventory.

`id` is the minecraft ID of the item and is the only mandatory option in this section.

`amount` is how many will appear in the stack.

`durability` is how many uses is on the item.

`lore` is lines of JSON text for the lore of the fish.  
This will be added in addition to what is defined in https://github.com/Musician101/more-fish/wiki/Rarity.json#Item-Format

`enchantments` is a list of enchantments that will be applied to the item.
Enchantments here will ignore vanilla restrictions. If the item is `minecraft:enchanted_book` it will be properly applied so the book's enchants can be placed on a tool, weapon, or armor.  
See https://minecraft.wiki/w/Java_Edition_data_values#Enchantments

`unbreakable` is the option to make the item unbreakable.

`skull-id` is only valid for `minecraft:player_head` and is the UUID of a player. 

`skull-texture` is only valid for `minecraft:player_head` and is a Base64 texture value for a custom texture.

`custom-model-data` overrides the model used for the item with one in a Resourcepack.
