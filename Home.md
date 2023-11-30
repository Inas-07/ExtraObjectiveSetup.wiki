This plugin allows you to add more warden objectives.

It works analogously as the unfinished vanilla `ChainedObjective`. 

Find documentation for each objective setup here----------------------------------------------------->>>>>>>>>>>>>>>>

***

Implemented objectives / tweaks:

# Tweaks:
## [ Modify terminal position ]
Get rid of nightmarish terminal marker seed reroll!

## [ Events On Zone Scout Scream ]
Execute Warden events when scout is alerted (so you can make your scout wave more customized).

## [ Events On Zone Boss Death ]
Execute Warden events when a specified enemy (mostly a boss) is killed.

## Extra Expedition Settings
Further customize your level in the following aspects

### [ Ban gears ]
Specify allowed, banned gears for each level. You can ban specific tools (biotracker, c-foamer etc..) as well.

### [ Generator Group ]
Associate Individual Generators () into a group, making them logically function as a Generator Cluster.

### [ EMP, Persistent EMP ]
Make EMPAbility in `EEC` Warden-Event-based. Create constantly-EMP-ed regions.
View more in __Extra Expedition Settings__ -------------------->>>>>>>>>>


***


# Objectives:
## [ Distribute power cell ]
Allows you to insert power cell into any individual power generator, and trigger warden events!

## [ Power up generator cluster ]
Setup generator cluster without WardenObjectiveDB definition.

## [ Activate small HSU ]
Setup HSU activator, execute events on activation, and optionally, activating _Chained Puzzle_ on activation, in order to extract the item! 

## [ Uplink terminal (including corrupted uplink) ]
Setup uplink terminal with `any` of the terminals in level, with `different` uplink definitions.

***

On the other hand, the following objectives `WON'T` be implemented:
* Survival - Highly replaceable by AWO.
* Gather terminal - Highly replaceable by terminal unique commands
* Special Terminal Command - Ditto.
* Gather small item - the vanilla one is not bad, as long as you know how to set it up properly.
* Retrieve big item - highly replaceable by plugin `ExtraChainedPuzzleCustomization`.
* Clear a path - Highly replaceable by a `Force Win` event.
