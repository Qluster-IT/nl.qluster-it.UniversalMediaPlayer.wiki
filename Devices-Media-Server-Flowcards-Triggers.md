# Media Server: triggers

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > Triggers

| Card | Purpose |
| --- | --- |
| [Url trigger](Devices-UPnP-Player-Flowcards-Triggers-Url-trigger) | Supplies the selected file's Url, Duration, and Name. |
| [Stopped](Devices-UPnP-Player-Flowcards-Triggers-Stopped) | Reports that the app stopped its playlist. |
| [Finished](Devices-UPnP-Player-Flowcards-Triggers-Finished) | Reports an estimated finish, optionally with a message. |
| [Playback paused](Devices-Media-Server-Flowcards-Triggers-Playback-paused) | Reports a pause event. |
| [Mute change requested](Devices-Media-Server-Flowcards-Triggers-Mute-change-requested) | Supplies the muted state requested by this app. |

These events are attempted by the playlist manager, but the current trigger listeners require an extra identifier that the cards do not expose. A matching Flow may therefore never run. See [the current-version limitation](Troubleshooting#my-url-trigger-flow-does-not-run) before using a trigger-based example.
