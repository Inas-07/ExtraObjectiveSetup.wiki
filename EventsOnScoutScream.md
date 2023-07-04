Works analogously as the corresponding feature in `EEC`.
* Allows you to execute warden events when scout is alerted.
* Suppresses vanilla scout wave, to further customize scout waves, per zone, via `SpawnEnemyWave` events.

```
{
  // apply this `EventsOnScoutScream` setting to a specific zone
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",

  // if set to `true`, expedition scout waves defined in 'RundownDB' -> 'ScoutWaveSettings' + 'ScoutWavePopulation' won't spawn.
  // Default value: `false`. 
  // I usually set it to `true` and instead use warden events to spawn scout waves, which grants me more flexibility.
  "SuppressVanillaScoutWave": false, 

  "EventsOnScoutScream": [
     // warden events to execute
  ]
}
```