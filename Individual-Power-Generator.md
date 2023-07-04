Allows you to insert power cell into any individual power generator, and trigger warden events!

```
{
  // Power generator identifier.
  // Things to note:
  // 1. You cannot index generator that belongs to a generator cluster
  // 2. You can index generator that is linked to a security door (plugging in power cell unlocks the door)
  // 3. Best practice: spawn generators in your level layout and customize them here.
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",
  "InstanceIndex": 0,

  // If set to true, this generator will be able to be plugged in power cell.
  "ForceAllowPowerCellInsertion": false,

  // Execute warden events on inserting power cell.
  "EventsOnInsertCell": [],

  // Change the position and rotation of this power cell. 
  // If you don't want to change it, simply remove the fields, or leave them to be all 0.0
  // Note: you'll still have to roll your Generator to your desired area in level layout,
  //       after which you could move it to the wanted position, precisely.
  "Position": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "Rotation": {
    "x": 0,
    "y": 0,
    "z": 0
  }
}
```