Setup generator cluster without WardenObjectiveDB definition.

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

  // Chained puzzle to activate on all generators powered up
  "EndSequenceChainedPuzzle": 0,

  // events on solving the chained puzzle.
  "EventsOnEndSequenceChainedPuzzleComplete": []
}
```