# Media Server settings

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > Settings

Open your Media Server device in Homey, then open its settings. These are **device settings**, not an app-wide settings screen.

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

## Silent audio on Stop and Pause

**Send silent audio on Stop** and **Send silent audio on Pause** are both off by default.

When enabled, UMP can send a short silent clip through **Playback URL changed** as part of its stop or pause behavior. The setting applies even if a matching Flow is configured. Silent audio is a transport workaround, not confirmation that the destination stopped or paused.

## Run Flow triggers during direct playback

Off by default. When enabled, UMP also runs its existing playback Flow triggers during direct playback on a speaker.

The trigger cards remain subject to the [current trigger-filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run).

## Recently played folders

The default maximum is 10. Choose 0 to 100 folders. Use 0 to disable the recently played folder history.

## Sonos announcement settings

The Media Server can define a Sonos announcement mode:

- **Use app default**
- **Play Separately**
- **Play in Sync**

**Temporarily group Sonos rooms** and **Restore previous speaker playback** control announcement behavior where supported. The first temporarily groups compatible rooms and restores previous groups after direct playback. The second attempts to restore the previous source and position.

Restoration is transport-dependent and is not guaranteed for every TV, Sonos model, or network state.

## Save and check

Save your changes. If you changed the address, restart the app, then reopen a file selector and run your [small playback test](Examples#play-one-file-with-advanced-flow).

**Expected result:** the library appears, the selected file produces a URL, and the destination can still play it.
