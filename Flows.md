# Flows

[Home](Home) > Flows

All eight custom cards belong to the UPnP Player device. Homey's standard speaker-capability cards may also appear; they are not additional custom cards supplied by this app.

## Device flowcards

### UPnP Player

[Device](Devices-UPnP-Player) · [Flowcards overview](Devices-UPnP-Player-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Url trigger](Devices-UPnP-Player-Flowcards-Triggers-Url-trigger) | Intended to provide a newly selected file's address and details. |
| [Stopped](Devices-UPnP-Player-Flowcards-Triggers-Stopped) | Intended to report that this app stopped its playlist. |
| [Finished](Devices-UPnP-Player-Flowcards-Triggers-Finished) | Intended to report that a single file's estimated duration elapsed. |

#### Conditions

| Card | Purpose |
| --- | --- |
| [Play a UPnP file](Devices-UPnP-Player-Flowcards-Conditions-Play-a-UPnP-file) | Selects a file and waits for its estimated duration; it is not a passive status check. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Get a UPnP file](Devices-UPnP-Player-Flowcards-Actions-Get-a-UPnP-file) | Selects one file and sends its URL event. |
| [Get a UPnP file, with message](Devices-UPnP-Player-Flowcards-Actions-Get-a-UPnP-file-with-message) | Also attaches a message to the estimated-finish event. |
| [Start a UPnP folder](Devices-UPnP-Player-Flowcards-Actions-Start-a-UPnP-folder) | Selects a folder and manages ordered, random, or repeating playback requests. |
| [Play a UPnP file](Devices-UPnP-Player-Flowcards-Actions-Play-a-UPnP-file) | Provides Url, Duration, and Name directly to Advanced Flow. |

The three triggers currently have a [filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run). Prefer the last action's direct output for a first playback test.

## Related guides

- [Step-by-step examples](Examples)
- [Timing, formats, and server compatibility](Server-Compatibility-and-Timing)
- [Troubleshooting](Troubleshooting)
