# UPnP Player: actions

[Home](Home) > [Devices](Devices) > [UPnP Player](Devices-UPnP-Player) > [Flowcards](Devices-UPnP-Player-Flowcards) > Actions

| Card | Purpose |
| --- | --- |
| [Get a UPnP file](Devices-UPnP-Player-Flowcards-Actions-Get-a-UPnP-file) | Selects a file and emits its URL event. |
| [Get a UPnP file, with message](Devices-UPnP-Player-Flowcards-Actions-Get-a-UPnP-file-with-message) | Includes a message when the estimated finish is reached. |
| [Start a UPnP folder](Devices-UPnP-Player-Flowcards-Actions-Start-a-UPnP-folder) | Chooses a folder and playlist mode. |
| [Play a UPnP file](Devices-UPnP-Player-Flowcards-Actions-Play-a-UPnP-file) | Returns the file's details directly for Advanced Flow. |

Both **Get a UPnP file** variants have the same title in Homey. The message variant has an additional **Message on finish** field.

For direct-output playback, use **Play a UPnP file** in **Then**, with **Finish** unchecked. The similarly named card under **And** is a condition with different behavior.
