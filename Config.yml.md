## General

`contest-disabled-worlds: []`

The list of worlds where players can't participate the contest.

**Example for using this:**
```Yaml
contest-disabled-worlds:
- 'world_nether'
- 'world_the_end'
```

`save-records: false`

Keeps a record of all-time best catches for each user.  
You must type '/mf clear alltime' to clear all-time records.

## Contest Prizes

Configures prizes which will be given to rank owners when fishing contest ends.  
The type of this property is similar to a map. Keys infer range of rank numbers, and Values are lists of commands to be sent for prizing.

**Example:**
```Yaml
contest-prizes: 
  1:
    - "say @p is 1st"
  2~3:
    - "say @p is 2nd~3rd"
  4~:
    - "say @p is 4th~"
```

## Auto-running

`enable: false`

Toggles auto-running feature. Using it, fishing contest starts periodically with predetermined timer.

`required-players: 5`

The minimum amount of players required to start contest.

`timer: 300`

Time limit of the contest measured in seconds.

`reminder-timings`

The list of amount of time a reminder is broadcast to the players.

`start-time`

The list of time when contest will start automatically.

`start-time` and `reminder-timings` are formatted as HH:mm (H: 0-23, m: 0-59).

`period: 3600`

Seconds for the period between each starts of contest.

## Fish Bag Upgrades
This version of MoreFish gives players the ability to store their caught fish in a separate bag.

Sets the maximum amount of bags and how many each bag will cost.

Example
```Yaml
fish-bag-upgrades:
  1: 1000
  2: 2000
```

## Fish Shop

`enable: true`

Enables the Fish Shop feature.

`multiplier: 0.1`

The multiplier to be used for calculating prices of fish.  
(Price = (Length × Multiplier) + Additional Price From Rarity)

## Messages

`contest-bar-color: 'blue'`

The color of boss bar for contest.  
For color list, visit https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html

`top-number: 3`

The number of top records that would be displayed in the ranking.  
When it's set to '5', '/morefish top' command will show the ranking by 5th record.
