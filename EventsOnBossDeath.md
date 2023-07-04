Works analogously as the corresponding feature in `EEC`.
* Allows you to execute warden events when certain _hibernate_ enemies in zone are killed.

```
{
  // apply this events on boss death setting to a specific zone.
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",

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