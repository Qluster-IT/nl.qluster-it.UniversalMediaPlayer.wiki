# Universal Media Player

Have music or a doorbell sound on a network drive? Universal Media Player helps Homey find the file and pass its address to a speaker, television, or another app.

Your files stay on your media server. The app browses its library, finds the current file address, and provides it to your Flow. A separate player app actually plays the sound.

## I want to...

| I want to... | Start here |
| --- | --- |
| Set up my media server | [Getting started](Getting-Started) |
| Add a Media Server to Homey | [Media Server](Devices-Media-Server) |
| Add a speaker or TV that UMP controls directly | [Playback Device](Devices-Playback-Device) |
| Change a device's address or timing | [Media Server settings](Devices-Media-Server-Settings) |
| Configure app-level speaker groups | [App settings](App-Settings) |
| Configure the Media player widget | [Widgets](Widgets) |
| Play my first sound | [A small Advanced Flow example](Examples#play-one-file-with-advanced-flow) |
| Understand the different cards | [All Flow cards](Flows) |
| Play files on Homey's own speaker | [Homey speaker example](Examples#play-on-homeys-own-speaker) |
| Find out why nothing plays | [Troubleshooting](Troubleshooting) |

## Before you start

- Install [Universal Media Player](https://homey.app/a/nl.qluster-it.UniversalMediaPlayer/) on a compatible Homey. Version 1.3.0 requires Homey 12.3.0 or newer.
- Enable a **UPnP/DLNA media server** on your network drive, computer, or router. This is a service that publishes a browsable media library. A shared Windows folder alone is not enough.
- Have a Homey-connected player with a card that accepts a file URL. A **URL** is the address from which the player downloads your sound.
- For the recommended direct-output example, enable **Advanced Flow** on your Homey.

**Current-version note:** the source has a problem with the device-trigger filters. A trigger-based forwarding Flow may not start, even when a file has been selected. The recommended [Advanced Flow example](Examples#play-one-file-with-advanced-flow) uses the action's own **Url** output instead. See [the limitation and alternatives](Troubleshooting#my-url-trigger-flow-does-not-run).

## How the pieces fit together

```text
Media server -> Media Server -> file URL -> direct Playback Device or player app -> sound
```

The Media Server is a library browser and timed playlist controller. A Playback Device is a separate direct target for supported speakers or TVs. Knowing a speaker's IP address does not make every protocol or target controllable.

See [server compatibility and timing](Server-Compatibility-and-Timing) before building long playlists or announcements.

## Help and sources

This manual describes the current 1.3.0 source and requires Homey 12.3.0 or newer. Community examples are checked against the current behavior; they are not a claim that every older setup still works unchanged.

- [Community discussion](https://community.homey.app/t/43450)
- [Report an issue](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer/issues)
- [App source](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer)