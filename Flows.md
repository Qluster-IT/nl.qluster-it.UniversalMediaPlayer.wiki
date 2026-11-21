# Flows

[Home](Home) > Flows

The custom Flow cards belong to the Media Server and Playback Device scopes. Homey's standard speaker-capability cards may also appear; they are not additional custom cards supplied by this app.

## Device flowcards

### Media Server

[Device](Devices-Media-Server) · [Flowcards overview](Devices-Media-Server-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Url trigger](Devices-UPnP-Player-Flowcards-Triggers-Url-trigger) | Intended to provide a newly selected file's address and details. |
| [Stopped](Devices-UPnP-Player-Flowcards-Triggers-Stopped) | Intended to report that this app stopped its playlist. |
| [Finished](Devices-UPnP-Player-Flowcards-Triggers-Finished) | Intended to report that a single file's estimated duration elapsed. |
| [Playback paused](Devices-Media-Server-Flowcards-Triggers-Playback-paused) | Reports a pause event. |
| [Mute change requested](Devices-Media-Server-Flowcards-Triggers-Mute-change-requested) | Supplies a boolean muted state. |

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
| [Report speaker volume or mute state](Devices-Media-Server-Flowcards-Actions-Report-speaker-volume) | Reports a normalized volume or mute state. |
| [Sync playback from a Sonos speaker](Devices-Media-Server-Flowcards-Actions-Sync-Sonos-playback) | Synchronizes playback from a Sonos IP address. |
| [Play a notification sound](Devices-Media-Server-Flowcards-Actions-Play-notification-sound) | Directly plays a notification on a selected speaker. |

The trigger cards currently have a [filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run). Prefer the direct-output action for a first playback test.

## Related guides

- [Step-by-step examples](Examples)
- [Timing, formats, and server compatibility](Server-Compatibility-and-Timing)
- [Troubleshooting](Troubleshooting)
