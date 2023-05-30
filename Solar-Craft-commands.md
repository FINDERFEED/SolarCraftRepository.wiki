1) `/solarcraft fillLexicon` - fills lexicon with every fragment in the mod.

2) `/solarcraft fragments <argument>`:{

 `refresh` - removes all fragment data from player.

 `unlockall` - gives all fragment to player.

 `revoke <player_target> <fragment_id>` - revokes a fragment from a specified player. All fragment id's can be found in AncientFragment.java class.

 `unlock <player_target> <fragment_id>` - gives a fragment to a specified player. All fragment id's can be found in AncientFragment.java class.

 }

3) `/solarcraft progressions`:{

 `help` - writes every progression id in chat.

 `revoke <progression_id>` - revokes a progression from a player.

 `unlock <progression_id>` - gives a progression to a player.

 }

4) `/solarcraft runicEnergy set <energy_type> <player_target> <amount>` - sets the runic energy for the player. Cannot exceed the maximum amount 
 (default max amount: 10000). <energy_type> can be one of the following: ardo,tera,fira,zeta,kelda,urba,ultima,giro.

5) `/solarcraft structure construct <structure_id>` - constructs one of the Solar Craft multiblocks. All their id's are self-explanatory.