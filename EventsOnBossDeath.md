Works analogously as the corresponding feature in `EEC`.
* Allows you to execute warden events when certain enemies in zone are killed.
* Boss death events will, by default, only be applied to __hibernate__ enemies spawned in the zone. 
* ___Advanced options___ for you to apply the events also to wave bosses, and some tweaks. __HOWEVER__, it's a kinda dangerous behavior, and thus requires you to take more care on your level design!!


## 2023.07.08 update
* Updated advanced options: `ApplyToHibernate`, `ApplyToWave`.

```
{
  // apply this events on boss death setting to a specific zone.
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",

  // Apply the events to hibernate bosses spawned in zone.
  // Default: true
  "ApplyToHibernate": true, 

  // How many hibernate bosses would you like to apply the death events to.
  // In most scenarios: Simply drop this field, or leave it to its default value, 
  //                    to make events simply applied to all hibernate bosses spawned in the zone, 
  //                    which should satisfy most level designs.
  // This is an advanced option: Death events will be RANDOMLY applied to hibernate bosses, 
  //                             depending on their spawning order, which might lead to issues that are too long to write it down here.
  //                             Take more care to this option, if you want to use it.
  // Default value: 2147483647, (by which, means 'unlimited')
  "ApplyToHibernateCount": 2147483647, 
   
  // Apply the events to wave bosses spawned in zone.
  // This is an advanced option.
  // Default: false
  "ApplyToWave": false,

  // How many wave bosses would you like to apply the death events to. 
  // This is an advanced option: With `ApplyToWave` set to true and set `ApplyToWaveCount` to a proper number, 
  //                             and using `ExtraSurvivalWaveSettings` to spawn wave bosses to the exact zone,
  //                             you will be able to create some interesting scenarios.
  // HOWEVER: If another wave, which spawns bosses, spawned one in the zone, by chance, unintended;
  //          Then when the boss got killed, BossDeathEvents will be executed, which could be in breach of your level design
  // BEST PRACTICE: Take more care when using this feature. :)
  // Default value: 2147483647, (by which, means 'unlimited')
  "ApplyToWaveCount": 2147483647,

  // Enemy id (persistentID in EnemyDataBlock) of bosses.
  // Theoretically speaking, you can add id of strikers to create chaos :)
  // Default value: set to vanilla tank, birther, boss birther
  "BossIDs": [
    29, // vanilla tank
    36, // vanilla birther
    37  // vanilla boss birther
  ],

  "EventsOnBossDeath": [
    // execute events when the boss got killed.
  ]
}
```