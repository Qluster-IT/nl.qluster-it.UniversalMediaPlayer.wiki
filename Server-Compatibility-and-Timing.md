# Server compatibility and timing

[Home](Home) > Server compatibility and timing

Contents: [What the app does](#what-the-app-does) · [Server requirements](#server-requirements) · [Duration](#duration-and-finish-events) · [Security](#keep-your-library-private) · [Advanced details](#advanced-server-details)

## What the app does

Universal Media Player browses the media server and returns the server's file URL. It can also control a discovered Playback Device directly on supported Sonos, Google Cast, and UPnP/DLNA transports. It does not convert audio or claim support for every speaker or TV.

The destination app and device decide which formats can play. Sonos, Chromecast, a television, and Homey's speaker do not necessarily support the same formats or playback actions.

Retrieving a URL is different from commanding a direct transport. A destination needs a compatible protocol and transport capability. A verified destination must still have a reachable URL and supported audio MIME type.

Direct playback preserves the Media Server file's protocol information when the server supplies a matching MIME type and DLNA protocol resource. Otherwise UMP uses a normal HTTP media type description.

## Server requirements

- A working UPnP/DLNA media library, not just a shared filesystem folder.
- HTTP access from Homey to the server's IPv4 address and port.
- Media files and library entries returned in a structure the app can read.
- File URLs reachable by the actual destination, not only by Homey.

Discovery applies a specific [media-server filter](Devices-Media-Server#add-a-player). A phone discovering your server does not prove that this app accepts the same advertisement or server endpoint.

The 2021 community guide mentions Synology and router-based servers. Later posts report discovery and folder issues, and the developer reported a Synology fix. Treat those reports as history, not a guarantee for every model, firmware, or server.

## Duration and finish events

**Duration** is read from the server's media metadata and converted to milliseconds. For example, a two-second sound has a duration of about `2000`.

The app schedules:

```text
estimated duration + extra device delay
```

- Single-file selection schedules a finish timer.
- Multi-file folder modes schedule a next-file timer.
- Missing or unreadable duration becomes 0, so the next event can happen after only the extra delay.
- The app receives no real end-of-track feedback from your speaker.
- Starting another request or stopping the player clears the current timers.

This means a slow player, an unavailable URL, a paused destination, or incorrect server metadata can all make the timing differ from what you hear.

When **Finish** is checked on the Advanced Flow action, its output tags arrive after that estimated wait. Leave it unchecked when the next card needs the URL to start the sound.

## Playback targets

Supported target behavior depends on transport capabilities, not only discovery:

- Sonos: transport, volume, grouping, TV and line-in inputs, and source restoration can be supported.
- Google Cast: compatible receiver media transport can be observed and controlled.
- UPnP/DLNA: compatible renderer transport, volume, stop, and source behavior may be available.
- Samsung TV: supported remote and media inputs can be available after pairing permission is granted.

UMP ownership protects direct playback operations. Other UMP playbacks on the same Homey may not replace or change an input owned by a current playback. This is local UMP state, not a cross-Homey lock.

## TV state and announcement power

Ordinary music playback never turns on a TV.

Automatic announcement power is off by default. UMP can switch on only a confirmed-off TV and switch it off afterward only if UMP switched it on and no UMP playback owns it.

Samsung Frame/TV status can be intermittent or unknown. UMP re-reads state and does not turn unknown status into an assumed off state. A Frame that stays in standby may require repeated confirmed standby reads before one remote power-button press.

## Keep your library private

Keep the media server on your trusted home network. You do not need to expose it to the internet for ordinary local playback.

File URLs may reveal library paths or contain access information. Do not post a private URL, credentials, or an unredacted diagnostic log publicly.

The app logs file and browsing details. If support needs diagnostics, use the app's normal diagnostic-sharing process and explain the symptom separately.

## Advanced server details

The current browsing implementation sends UPnP ContentDirectory requests to:

```text
http://YOUR-IP-AND-PORT/ContentDirectory/control
```

This is a source detail, not a URL to paste into a playback card. A server using a different control path may be discovered but fail when browsing.

The parser expects one usable media resource per returned file. Multiple resource representations or missing URL metadata can lead to unusable results. Artwork and duration are optional server data, not information the app independently measures.

For a failed browse, include your media-server product, software version, and whether discovery or file selection failed when reporting the problem. Do not include credentials.

## Next steps

- [Run one-file playback](Examples#play-one-file-with-advanced-flow)
- [Adjust device delay](Devices-Media-Server-Settings#delay-between-playing-in-ms)
- [Troubleshoot by symptom](Troubleshooting)
