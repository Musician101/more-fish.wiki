## Item Format

```JSON
{
    "item-format": {
        "display-name": {
            "text": "%rarity_color%%fish%"
        },
        "lore": [
            {
                "text": "%length%cm",
                "color": "gray"
            },
            {
                "text": "Caught by %player%",
                "color": "gray"
            }
        ]
    }
}
```

`display-name` is the display name of fish item as JSON text.

`lore` is lines of JSON text for the lore of the fish.

Refer to https://minecraft.wiki/w/Raw_JSON_text_format

Currently, to help with backwards compatibility, %rarity_color% needs to be in the "text" portion of the JSON.

**Variables for both properties:**
* %player% - The name of the player
* %rarity% - The rarity of fish
* %rarity_color% - The color of rarity
* %length% - The length of fish
* %fish% - The name of fish

## Luck of the Sea

The base settings for how the Luck of the Sea functions during a competition.  
The key should be the level of the enchantment, the value is the chance of getting an additional fish.  
The higher the enchantment, the more fish the player can get.

```JSON
{
  "luck-of-the-sea": {
    "1": 0.5,
    "2": 0.1,
    "3": 0.05
  }
}
```

## Rarity List

```JSON
{
    "rarity-list": {
        "rarity_name": {
            "display-name": "Display name of the rarity",
            "default": false,
            "chance": 70,
            "color": "white",
            "catch-announce": 0,
            "skip-item-format": false,
            "no-display": true,
            "firework": false,
            "additional-price": 0.0,
            "commands": [],
            "conditions": {}
        }
    }
}
```

`rarity_name` is the internal name of rarity.

`display-name` is the name shown when the fishing message was sent.

`default` marks the rarity as the default chance. (100% - [sum of other rarity chances])

`chance` means the odds of appearing. Type of this value is double. Make sure that the sum of all chances is 100.  
**REMEMBER: Total chance for all rarities must be under 100%**

`color` is the color of display text. See https://minecraft.wiki/w/Raw_JSON_text_format

`commands` is the list of commands which will be sent by server when the fish was caught. This value isn't always required.

`conditions` is the list of conditions that must be met in order to catch a fish of this rarity. See https://github.com/Musician101/more-fish/wiki/Conditions

`catch-announce` set the way to send catching messages. This property is optional.  
'-1' means server broadcast, '0' is only for the catcher, and the positive number means the radius of announcing messages.
When this number is set to '100', the players in 100 blocks will receive the message.

`skip-item-format` makes your fish do not have the fish-item-format. (No display name, no lore.) Default value is `false`.

`no-display` toggles showing the display name on fishing messages.  
When this value is true, %fish_with_rarity% variable will return only the fish's name with color, without the rarity. Refer to https://github.com/Musician101/more-fish/wiki/Config.yml#messages

`firework` launches blue firework on catcher.

`additional-price` is bonus price to be used for Fish Shop.  
(Price = (Length × Multiplier) + Additional Price From Rarity + Additional Price From Fish Type)

`luck-of-the-sea` overrides the base settings for the rarity.
