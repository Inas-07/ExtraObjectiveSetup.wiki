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
For example: `R4C1` datasphere injection, `R3D1` neonate awakening, `R5B3` unsealer.

## Uplink terminal (including corrupted uplink).
Setup uplink terminal with `any` of the terminals in level, with `different` uplink definitions.
What's more:
* Customize time required for uplink verification for `each round`.
* Add `Chained Puzzle` to verification round (verification won't start without completing the scan).
* Execute warden events on verification round.
* Execute warden events on uplink start, end.

## Modify terminal position.
Get rid of nightmarish terminal marker seed reroll!
Things to note:
* You'll still have to roll your terminal to your desired area, or things would break.
* You'll probably need to roll your `MarkerSeedOffset` to spawn desired terminal prefab.

## Events On Zone Scout Scream.
Works analogously as the corresponding feature in `EEC`.
* Allows you to execute warden events when scout is alerted.
* Suppresses vanilla scout wave, to further customize scout waves, per zone, via `SpawnEnemyWave` events.

## Events On Zone Boss Death.
Works analogously as the corresponding feature in `EEC`.
* Allows you to execute warden events when certain _hibernate_ enemies in zone are killed.

***

On the other hand, the following objectives `WON'T` be implemented:
* Survival - Highly replaceable by AWO.
* Gather terminal - Highly replaceable by terminal unique commands
* Special Terminal Command - Ditto.
* Gather small item - the vanilla one is not bad, as long as you know how to set it up properly.
* Retrieve big item - highly replaceable by plugin `ExtraChainedPuzzleCustomization`.
* Clear a path - Highly replaceable by a `Force Win` event.
