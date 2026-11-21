# Play a notification sound

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > Play a notification sound

**Purpose:** play one selected file directly on a chosen playback target.

## Arguments

| Argument | Purpose |
| --- | --- |
| Device | The Media Server that resolves the file. |
| File | The file from the Media Server library. |
| Speaker | Optional direct target: Sonos, Google Cast, compatible UPnP/DLNA speaker, or saved target context. |
| Speaker volume (%) | Optional target volume from 0 to 100. |
| Sonos mode | Use the app default, Play Separately, or Play in Sync. |
| Completion | Continue immediately or wait for completion and restoration. |

## Sonos behavior

- **Play Separately** plays only in selected rooms and does not change existing Sonos groups.
- **Play in Sync** temporarily groups selected rooms and restores their previous groups.
- **Wait for completion** continues the Flow after playback and restoration.

## Automatic TV power

Automatic power is off by default. It is an announcement-only feature. Direct Playback Devices, saved group members, and **All speakers** can each use their own setting. UMP only switches off a TV it switched on for that announcement and when no UMP playback owns it.

Unknown or intermittent TV state must not be assumed. Frame behavior and standby claims require repeated, verified reads; no automatic power action is safe from a one-time unknown result.
