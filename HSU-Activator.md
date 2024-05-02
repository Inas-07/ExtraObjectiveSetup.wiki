Setup HSU activator, execute events on activation, and optionally, activating _Chained Puzzle_ on activation, in order to extract the item! 

For example: `R4C1` datasphere injection, `R3D1` neonate awakening, `R5B3` unsealer.

```
{
  // HSU activator indexer.
  // Generally speaking, there's only 1 HSU activator in a zone, so `InstanceIndex` could usually be set to 0.
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",
  "InstanceIndex": 0,

  // Execute warden events on plugging in item
  "EventsOnHSUActivation": [],

  // ItemID in `ItemDatablock`. Item received by this HSU activator.  
  // NOTE: This specifies which type of item will this HSU activator receives but won't spawn the item. 
  //       You need to spawn the item yourself in your level.
  //       Not all items are acceptable, for example, HSUActivator does not accept sedative-case.
  "ItemFromStart": 0,

  // ItemID in `ItemDatablock`. Item to be extracted from this HSU activator.
  // Must be set to a valid item.
  "ItemAfterActivation": 0,

  // If set to true, automatically register the extracted item to the level extraction scan.
  "RequireItemAfterActivationInExitScan": false,

  // Allow picking up the extracted item?
  "TakeOutItemAfterActivation": true,

  // Chained puzzle activates on inserting item.
  // Solving the puzzle is required to extract item from the HSU activator.
  "ChainedPuzzleOnActivation": 0,

  // Chained puzzle start position. 
  // Since in vanilla HSU activator there's no setup for chained puzzle,
  // you'll have to manually specify the start position.
  // This, of course, could be configured via plugin `ExtraChainedPuzzleCustomization` as well.
  "ChainedPuzzleStartPosition": {
    "x": 0,
    "y": 0,
    "z": 0
  },

  // Events to be executed on solving the activation scan.
  // Will only work when activation scan is properly built.
  "EventsOnActivationScanSolved": []
}
```