# Game Requirements
 
## Player Class

* The Player should be able to store Items
* The Player should be able to use said stored Items
* The Player must have a "Health" and "stamina/mana" (In our case: 
  "Imagination") variable which should store an integer
* The health value must be stored and continued past the end of one singular fight
* The Player's Health and Imagination must be mutable by Creature 
  attacks
* The Player must be able to add Items through a 'shop' feature and through Creature drops
* The Player should move on the Over-world Map - staying on the guidelines

## Creature Class

* Creatures should be able to hold Item data
* Creatures should be able to use said stored Item
* Creatures should drop relevant Items for the Player to store upon defeat
* Creatures must be sorted into tiers and allocated to the respective encounter tile.
* Creatures must be randomly generated upon choosing an encounter tile
* Creatures should disappear once their health goes down to "0" at the end of the turn
* Creatures can appear in "hordes" the closer you get to the boss.
* Creatures that appear after you defeat at least 2 "Boss" Creatures must have the ability to move twice on occasion.  

## Item Class

* Items must contain an effect (whether positive or negative)
* A number of Items must be able to inflict damage upon the target 
* A number of Items must be able to apply a "buff" (positive effect) on the user or target
* A number of Items must be able to apply a "debuff" (negative effect) on the user or target
* A number of Items can only be used once per encounter
* A number of Items should be passive and not "usable" (It will always be in use)
* Items can be used multiple times in a row as long as you have enough "Imagination" to spare
* Items must have an "Imagination" cost 
* Items can be used on both the target and user regardless of the item type