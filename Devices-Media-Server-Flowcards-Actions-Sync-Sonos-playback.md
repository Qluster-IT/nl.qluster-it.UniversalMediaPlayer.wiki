# Sync playback from a Sonos speaker

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > Sync playback from a Sonos speaker

**Purpose:** synchronize UMP playback state from a Sonos speaker address.

## Arguments

| Argument | Purpose |
| --- | --- |
| Device | The Media Server that receives the synchronized state. |
| Speaker IP address | IPv4 address of the Sonos speaker. |

The action reads Sonos transport state and can restore UMP's synchronized local playback context. Reserve the Sonos IP if the network gives devices changing addresses.

This card does not add or remove Sonos group membership by itself. For a notification announcement that needs a temporary group, use **Play a notification sound** and choose Play in Sync.
