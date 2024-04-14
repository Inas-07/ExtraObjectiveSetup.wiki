# Template with explanation
```
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "WorldEventObjectFilter": "", // name of this counter
      "StartingCount": 0, // the starting number of this counter, could be negative
      "OnReached": [
        {
          "Count": -1, // events that will be executed if the counter number reaches
                       // NOTE: it could be executed more than once
                       // the value could be negative

          "EventsOnReached": []  // the events
        }
      ]
    }
  ]
}

```

# Predefined warden events
You'll use the following events to increment / decrement a counter.

```
{
   "Type": 500,
   "WorldEventObjectFilter": "", // name of this counter
   "Count": -1 // the number to increment / decrement. A positive value would increment the counter, and vice versa
}
```
