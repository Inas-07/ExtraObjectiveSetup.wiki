Setup uplink terminal with `any` of the terminals in level, with `different` uplink definitions.

What's more:
* Customize time required for uplink verification for `each round`.
* Add `Chained Puzzle` to verification round (verification won't start / resume without completing the scan).
* Execute warden events on verification round.
* Execute warden events on uplink start, end.

# Text Datablock for uplink address text (Optional).
```
{
    "SkipLocalization": false,
    "MachineTranslation": false,
    "English": "Available uplink address for TERMINAL_{0}: {1}",
    "Description": "",
    "CharacterMetaData": 5,

    // add translation as you like

    "Chinese_Simplified": {
        "Translation": "终端TERMINAL_{0}可用的UPLINK链路地址：{1}",
        "ShouldTranslate": false
    },
    "ExportVersion": 1,
    "ImportVersion": 1,
    "name": "InGame.UplinkTerminal.UplinkAddrLog", // do not change name of the block
    "internalEnabled": true,
    "persistentID": 0 // assign a unique id to this block
},
```

# Text Datablock for displaying uplink alarm text on uplink terminal (Optional).
```
{
    "SkipLocalization": false,
    "MachineTranslation": false,
    "English": "Uplink Verification: <color=orange>Security Scan</color> required to progress!!",
    "Description": "",
    "CharacterMetaData": 5,

    // add translation as you like

    "Chinese_Simplified": {
        "Translation": "上行链路验证：需要完成<color=orange>安全扫描</color>!!",
        "ShouldTranslate": false
    },
    "ExportVersion": 1,
    "ImportVersion": 1,
    "name": "InGame.UplinkTerminal.ScanRequiredToProgress", // do not change name of the block
    "internalEnabled": true,
    "persistentID": 0 // assign a unique id to this block
}
```

# Full Template / explanation
```
{
  // Terminal indexer; specify which terminal you want to setup with this uplink definition 
  // (Indexing Security door terminal, reactor terminal is also possible)
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_0",
  "InstanceIndex": 0,

  // so far this is kinda not working.
  "DisplayUplinkWarning": true,

  // Setup as corrupted uplink
  "SetupAsCorruptedUplink": false,

  // If to setup as corrupted uplink, specify the corrupted uplink receiver.
  // Note: you cannot specify a terminal both as sender and receiver in the meantime.
  "CorruptedUplinkReceiver": {
    "DimensionIndex": "Reality",
    "LayerType": "MainLayer",
    "LocalIndex": "Zone_0",
    "InstanceIndex": 0
  },

  // Since we are not defining uplink objective via warden objective DB, the uplink address won't show up in the warden objective description,
  // To remedy this, the uplink address is instead put into terminal log file. 
  // Besides, uplink address could be set unrequired, in which by inputting uplink connect command, the uplink starts without checking the uplink address.
  "UseUplinkAddress": true,
  
  // If uplink address is required, put the log file onto specified terminal.
  "UplinkAddressLogPosition": {
    "DimensionIndex": "Reality",
    "LayerType": "MainLayer",
    "LocalIndex": "Zone_0",
    "InstanceIndex": 0
  },

  // Chained puzzle after uplink connect
  "ChainedPuzzleToStartUplink": 0,

  "NumberOfVerificationRounds": 1,

  // time setting for uplink verification
  // The default value is same as the setting in vanilla
  // NOTE: do not specify negative value, or things will break.
  "DefaultTimeSettings": {
    "TimeToStartVerify": 5.0,
    "TimeToCompleteVerify": 6.0,
    "TimeToRestoreFromFail": 6.0
  },

  // uplink round customization
  "RoundOverrides": [

    {
      // Round to override. Valid value: [0, NumberOfVerificationRounds), with 0 denoting the first round
      "RoundIndex": -1,

      // Chained puzzle that is required to complete, in order to proceed to next uplink round
      // The chained puzzle will only be activated upon correct verification.
      "ChainedPuzzleToEndRound": 0,

      // Only work on corrupted uplink. 
      // Build `ChainedPuzzleToEndRound` on either corrupted uplink sender or receiver
      // Acceptable value: "SENDER", "RECEIVER",
      // Default: "SENDER"
      "BuildChainedPuzzleOn": "SENDER",

      // Override the default time settings for this round
      // If specified with negative value, the default time settings will be applied instead.
      // If customization is not desired, simply remove this field.
      "OverrideTimeSettings": {
        "TimeToStartVerify": -1,
        "TimeToCompleteVerify": -1,
        "TimeToRestoreFromFail": -1
      },

      // Execute warden events on this verification round.
      // IMPORTANT NOTE: `Trigger` is required!
      // `Trigger`: 1 - events to be executed upon the beginning of this verification round
      // `Trigger`: 2 - events to be executed after inputting the correct verification code.
      "EventsOnRound": []
    }
  ],

  // Events to be executed when uplink sequence starts
  "EventsOnCommence": [],

  // Events to be executed when uplink sequence end
  "EventsOnComplete": []
}
```

In addition: Use warden event to start / stop uplink enemy waves.

