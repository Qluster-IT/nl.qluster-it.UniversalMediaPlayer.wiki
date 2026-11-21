# Report speaker volume or mute state

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > Report speaker volume or mute state

**Purpose:** report a volume or mute state for a Media Server.

## Arguments

| Argument | Purpose |
| --- | --- |
| Device | The Media Server that receives the reported state. |
| Volume | Optional volume from 0 to 1. |
| Muted | Optional text value. Use true or false. |

The card does not discover a speaker or change a physical speaker by itself. It records the provided state through UMP's playback integration.

## Use

Use this in a Flow when another integration supplies a normalized volume or mute state that should be reflected in UMP's player state. Values outside the stated ranges or a muted value other than true/false are invalid.
