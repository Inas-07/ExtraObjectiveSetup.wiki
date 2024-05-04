## Set Terminal Command
Toggle terminal command visibility.

```
{
    "Type": 600,

    // Terminal indexer
    // NOTE: by proper indexing, SecurityDoorTerminal and Reactor Terminal could be indexed as well.
    "DimensionIndex": 0,
    "Layer": 0,
    "LocalIndex": 0,
    "Count": 0, // terminal instance index, same as the one in Changing terminal position

    "Enabled": true, // true: visible, false: invisible(unusable)
    "TerminalCommand": "UniqueCommand1" // TERM_Command enum; This could be set to any available terminal commands, 
                                        // you just need to specify the correct enum type
}
```

## Toggle Terminal State
Toggle terminal availability.
```
{
  "Type": 601,

  // terminal indexer
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Count": 0, // terminal index

  "Enabled": true // true: terminal goes to normal state,
                  // false: terminal goes down, will be unusable
}
```

If a terminal is set to go down, it will look like this:

![](https://github.com/Inas-07/ExtraObjectiveSetup/blob/main/thunderstore/images/terminal_goes_down.png)

### TERM_Command enum list

For convenience I copy-pasted it here. They are all acceptable value for `"TerminalCommand"` in the event.

Keep in mind that some enum are unused and there're also some enum that seems to represent the same actual command.

```
        None,
        Help,
        Commands,
        Cls,
        Exit,
        Open,
        Close,
        Activate,
        Deactivate,
        EmptyLine,
        InvalidCommand,
        DownloadData,
        ViewSecurityLog,
        Override,
        DisableAlarm,
        Locate,
        ActivateBeacon,
        Find,
        ShowList,
        Query,
        Ping,
        ReactorStartup,
        ReactorVerify,
        ReactorShutdown,
        WardenObjectiveSpecialCommand,
        TerminalUplinkConnect,
        TerminalUplinkVerify,
        TerminalUplinkConfirm,
        ListLogs,
        ReadLog,
        Start,
        TryUnlockingTerminal,
        WardenObjectiveGatherCommand,
        TerminalCorruptedUplinkConnect,
        TerminalCorruptedUplinkVerify,
        TimedConnectionSend,
        TimedConnectionVerify,
        UsedCommand,
        UniqueCommand1,
        UniqueCommand2,
        UniqueCommand3,
        UniqueCommand4,
        UniqueCommand5,
        Info,
```

