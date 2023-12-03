# Currently we have the following features implemented:
* Specify allowed gears for a specific level.
* Associate multiple individual generators, making them work as a single Generator Cluster.
  * This is pretty useful when you want to use a geomorph without a generator cluster marker, or to build a (logical) Generator Cluster with generators separated.
* Persistent EMP (Define EMP-ed regions) in a level.
  * NOTE: implementation is based on `EEC.CustomAbility.EMP` in `EEC`.
  * https://github.com/GTFO-Modding/ExtraEnemyCustomization/tree/master/ExtraEnemyCustomization/CustomAbilities/EMP

***
# Predefined EMP event
## EMP Instant Shock
Perform an instant EMP shock (like the one in EEC).
All EMP-able targets will be EMP-ed if being in the specified range.
```
{
  "Trigger": 0,
  "Type": 300, // EMP Instant Shock
  "Delay": 0.0, 

  "Position": { // world position of this EMP shock
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },

  "FogTransitionDuration": 16.0, // range of this EMP shock

  "Duration": 16.0 // EMP effect duration 
},
```

## Toggle Persistent EMP state
Turn on/off pEMP.
```
{
  "Trigger": 0,
  "Type": 301, // Toggle pEMP state
  "Count": 0, // pEMPIndex
  "Enabled": true, // enable / disable this pEMP
  "Delay": 0.0 
},
```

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
      ],
    } // end of a Generator Group Definition
  ], // end of all Generator Groups Definition

  // Persistent EMP: define constantly EMP-ed region.
  // pEMP's initial state is 'Disabled', 
  // meaning that you'll have to activate it later, by predefined warden events.
  "PersistentEMPs": [
    {
      // non-negative pEMPIndex
      "pEMPIndex": 0, 
      
      // World position of this pEMP,
      // origin coordinate of this pEMP sphere.
      "Position": { 
        "x": 255.9319,
        "y": 0.1161,
        "z": 382.1424
      },

      // Radius of this pEMP sphere
      "Range": 32.0,

      // When player is in the pEMP sphere,
      // EMP the following items 
      "ItemToDisable": {
        "BioTracker": true, // If true, BioTracker will be unavailable.
        "PlayerHUD": true, // If true, player will not be able to see his/her HP, AMMO, stamina, etc...
        "PlayerFlashLight": true, // If true, player's flashlight will be turned off.
        "EnvLight": true, // If true, all environment lights (LG_Light) in this pEMP sphere will be turned off.
        "GunSight": true, // If true, Gear sight will be disabled (will disable thermal sight as well)
        "Sentry": true // If true, sentry will be undeployable, deployed sentry will be turned offline.
      }
    }
  ]
}

```