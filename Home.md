This plugin allows you to add more warden objectives, beyond your imagination.

It works analogously as the unfinished vanilla `ChainedObjective`. 

Find documentation for each objective setup here----------------------------------------------------->>>>>>>>>>>>>>>>

***
# Implemented objectives / tweaks:

Currently, the following objectives are supported and _extended_:

## Distribute power cell. 
Allows you to insert power cell into any individual power generator, and trigger warden events!

## Power up generator cluster. 
Setup generator cluster without WardenObjectiveDB definition.

## Activate small HSU.
Setup HSU activator, execute events on activation, and optionally, activating _Chained Puzzle_ on activation, in order to extract the item! 

## Uplink terminal (including corrupted uplink).
Setup uplink terminal with `any` of the terminals in level, with `different` uplink definitions.

## Modify terminal position.
Get rid of nightmarish terminal marker seed reroll!
Things to note:
* You'll still have to roll your terminal to your desired area, or things would break.
* You'll probably need to roll your `MarkerSeedOffset` to spawn desired terminal prefab.

## Events On Zone Scout Scream.

## Events On Zone Boss Death.

***

On the other hand, the following objectives `WON'T` be implemented:
* Survival - Highly replaceable by AWO.
* Gather terminal - Highly replaceable by terminal unique commands
* Special Terminal Command - Ditto.
* Gather small item - the vanilla one is not bad, as long as you know how to set it up properly.
* Retrieve big item - highly replaceable by plugin `ExtraChainedPuzzleCustomization`.
* Clear a path - Highly replaceable by a `Force Win` event.
