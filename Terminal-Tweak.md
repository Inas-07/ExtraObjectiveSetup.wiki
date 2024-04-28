For now this page only includes feature for:
* For terminal command with command rule 'Normal', reset the chained puzzle attached to it every time the command being executed.

## Template with explanation
```
{
  "MainLevelLayout": 0, 
  "Definitions": [
    {
      // terminal indexer
      "DimensionIndex": "Reality",
      "LayerType": "SecondaryLayer",
      "LocalIndex": "Zone_0",
      "InstanceIndex": 0,

      // For terminal command with `Normal` command rule (the command could be executed for multiple times), 
      // reset its chained puzzle after each execution
      "ResetChainPuzzleForRepeatableCommand": true,

      // If you find your terminal puzzle does not work as expected,
      // Try specifying the following field to true.
      // I've encountered these bugs and help you fix them here. 
      // But the fix may introduce bugs that I can't anticipate,
      // so to avert creating chaos I left the choice to you to whether apply the fix.
      // Nevertheless, in most scenarios, it should be fine :)
      "FixRepeatablePuzzleBugs": true
    }
  ]
}

```

### TODO:
* Randomize puzzle position on reset (reset position without state-sync leads to desync).
