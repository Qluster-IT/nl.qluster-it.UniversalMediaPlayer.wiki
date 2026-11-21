# Mute change requested

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Triggers](Devices-Media-Server-Flowcards-Triggers) > Mute change requested

**Purpose:** supply the mute state requested for a Media Server.

## Arguments and output

| Item | Purpose |
| --- | --- |
| Device | The Media Server used as the trigger owner. |
| Muted | Boolean output: true means muted, false means not muted. |

This trigger reports a requested state through UMP. It is not independent verification that a destination speaker changed its hardware mute state.

The current trigger filter limitation can prevent forwarding Flows from matching.
