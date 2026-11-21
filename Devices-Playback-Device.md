# Playback Device

[Home](Home) > [Devices](Devices) > Playback Device

A Playback Device is a directly controllable speaker or TV paired to Universal Media Player. It may represent Sonos, Google Cast, or a compatible UPnP/DLNA renderer.

## What it controls

The available controls depend on the discovered device and its transport capabilities:

- Play, pause, stop, previous, and next when supported.
- Shuffle and repeat where the transport exposes those actions.
- Volume, mute, volume up, and volume down.
- Track, artist, album, duration, position, and artwork where available.
- Media input on devices that expose TV, line-in, queue, or HDMI inputs.
- Samsung TV power and selected HDMI/TV inputs where pairing and permissions allow it.

Speaker input writes are protected by UMP playback ownership. A different UMP playback cannot change the same input; a widget that owns the room may still switch its input while that source is suspended.

## TV and Frame behavior

Automatic power is announcement-only and off by default. UMP never turns on a TV for ordinary music playback.

For a Samsung TV, a manual On/Off control sends one remote power-button press and restores the displayed On/Off value. UMP does not present a permanently guessed power state.

Unknown Frame or TV power state is not claimed as on or off. An intermittent art-mode result is re-read rather than cached. A Frame that remains in standby after a wake may require repeated confirmed standby reads before any one manual or automatic power press is attempted.

Do not use the Wiki procedures to power or change protected TV/Frame devices. No captured examples should imply that all TVs behave identically.

## Next steps

- [Playback Device settings](Devices-Playback-Device-Settings)
- [Media player widget](Widgets-Media-Player)
- [Notification Flow action](Devices-Media-Server-Flowcards-Actions-Play-notification-sound)
