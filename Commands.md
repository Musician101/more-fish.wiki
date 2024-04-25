All commands must start with /morefish, /mf, or /fish.

# Player Commands

No permission needs to be set for these commands.

## Contraband

Allows players to reclaim non-fish items that ended up in their fish bags.

**Usage:** /mf contraband

## Fishing Logs

Shows the player the fish they have caught.

**Usage:** /mf fishinglogs [\<page>[\<sort>]]

**Example:** /mf fishinglogs 5 length

## Scoreboard

View the scoreboard for the competition.

**Usage:** /mf scoreboard

## Shop

Opens the Fish Shop.

**Usage:** /mf shop

## Top

Shows the current rankings for the current competition or all time. Default is current.

**Usage:** /mf top [alltime [\<sort>]|competition]

**Examples:**  
/mf top  
/mf top alltime  
/mf top alltime length  
/mf top competition

# Admin Commands

morefish.admin or OP needs to be given for these commands.

## Clear

Clears the records of the current or all-time rankings.

**Usage:** /mf clear [alltime|competition [\<player>]]

**Examples:** /mf clear alltime Musician101

## End

Ends the current competition.

**Usage:** /mf end

## Give

Gives a fish to a player.

**Usage:** /mf give \<player> \<fish> [\<length> \[\<amount>]]

**Examples:**  
/mf give Musician101 Trout  
/mf give Musician101 Trout 20.0  
/mf give Musician101 Trout 20.0 5

## Shop

Forces a player to open the Fish Shop.

**Usage:** /mf shop [\<player>]

**Example:** /mf shop Musician101

## Start

Starts a competition.

**Usage:** /mf start [\<seconds>]

## Suspend

Suspends a competition.

**Usage:** /mf suspend

## Reload

Reloads config.yml, fish.json, and rarity.json.

**Usage:** /mf reload
