# UPnP Player settings

[Home](Home) > [Devices](Devices) > [UPnP Player](Devices-UPnP-Player) > Settings

Open your UPnP Player device in Homey, then open its settings. These are **device settings**, not an app-wide settings screen.

## IP Address

The media server's IPv4 address followed by its port. Pairing normally fills this in automatically.

Example format only:

```text
192.0.2.10:8200
```

Replace both parts with your own server's values. The example address is reserved for documentation and will not connect to your drive.

- Do not add `http://`, a folder path, or a trailing slash.
- A hostname or an IPv6 address does not match the current setting's format.
- The unpaired default is empty.

**After changing the address, save the settings and restart the app.** The current settings-change handler does not rebuild the running server connection. Existing Flows remain attached to the same device, but file selections may need to be chosen again if the new server has a different library.

Consider reserving your media server's address in your router, so it does not change unexpectedly. Your router's instructions explain how.

## Delay between playing in ms

Adds extra waiting time after the duration supplied by the media server. **ms** means milliseconds: 1,000 ms is one second.

- Default: **1000**, or one second.
- Used before advancing a playlist and before reporting a single file finished.
- A value of **0** is treated as the one-second default by the current implementation; it does not remove the gap.
- Changing the value affects newly scheduled timers, not a timer that is already running.

This delay does not tell the app when the speaker really finished. Increase it if your player takes a little time to begin, but read [timing limitations](Server-Compatibility-and-Timing#duration-and-finish-events) before depending on exact synchronization.

## Save and check

Save your changes. If you changed the address, restart the app, then reopen a file selector and run your [small playback test](Examples#play-one-file-with-advanced-flow).

**Expected result:** the library appears, the selected file produces a URL, and the destination can still play it.
