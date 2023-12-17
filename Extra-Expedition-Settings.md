# Currently we have the following features implemented:
* Specify allowed gears for a specific level.
* Associate multiple individual generators, making them work as a single Generator Cluster.
  * This is pretty useful when you want to use a geomorph without a generator cluster marker, or to build a (logical) Generator Cluster with generators separated.

***

# Template with detailed explanation
```
{
  // Level specifier
  "MainLevelLayout": 0, 

  // Specify allowed gears for a specific level.
  "ExpeditionGears": { 

    // Acceptable value: "ALLOW", "DISALLOW"
    // Default: "DISALLOW"
    //   - "ALLOW": only gears with IDs being in `GearIds` are allowed
    //   - "DISALLOW": gears with IDs being in `GearIds` are disallowed
    "Mode": "DISALLOW", 
    
    // Gear Ids (PersistentID in PlayerOfflineGearDataBlock). 
    // You can ban tools (Biotracker, C-foamer etc..) as well.
    "GearIds": [
      19
    ]
  },


  // Associate multiple individual generators into group(s), 
  // and make these groups function like Generator Cluster(s).
  "GeneratorGroups": [
    { // Define a generator group
      "Generators": [
        {
          // Generator indexer 
          // NOTE: You can't index Generators that belong to an actual Generator Cluster!
          "DimensionIndex": "Reality",
          "LayerType": "MainLayer",
          "LocalIndex": "Zone_0",
          "InstanceIndex": 0
        }
      ],

      // Play visual & sound effects of Generator Cluster End Sequence?
      "PlayEndSequenceOnGroupComplete": false,

      // Execute events when i-th cell are plugged into this Generator Group.
      "EventsOnInsertCell": [
        [ // Events on plugging in the first cell
          {
            "Type": 0
          }
        ],

        [ // Events on plugging in the second cell
          {
            "Type": 0
          }    
        ],
        [ // etc...

        ]
      ]
    } // end of a Generator Group Definition
  ] // end of all Generator Groups Definition
}

```