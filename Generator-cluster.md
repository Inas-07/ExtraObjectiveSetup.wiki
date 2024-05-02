Setup generator cluster without WardenObjectiveDB definition.

BAD NEWS: you'll still have to spawn a GenCluster, by the nightmarish seed-rerolling ;\

```
{
  // Generator cluster indexer
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",
  "InstanceIndex": 0,

  "NumberOfGenerators": 0,

  "EventsOnInsertCell": [
    [], // events on first generator powered up
    [], // events on second generator powered up
    []  // etc. 
    
  ],

  // Chained puzzle to activate upon all generators being powered up
  "EndSequenceChainedPuzzle": 0,

  // events on solving the chained puzzle.
  "EventsOnEndSequenceChainedPuzzleComplete": []
}
```