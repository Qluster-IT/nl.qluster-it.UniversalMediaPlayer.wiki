# Playback Device settings

[Home](Home) > [Devices](Devices) > [Playback Device](Devices-Playback-Device) > Settings

Open the Playback Device in Homey and choose Settings.

## Turn on and off automatically

Default: off.

This setting applies to announcements sent to this Playback Device. If UMP confirms the device is off, it may switch it on before the announcement and switch it off afterward only if UMP switched it on and no UMP playback now owns it.

The setting is intended for devices that can really switch on and off, such as supported Samsung TVs. It does not make ordinary music playback turn on a TV.

If TV state is unknown or cannot be read reliably, do not infer an off state from a missing answer. Frame art-mode status can be intermittent; UMP deliberately re-reads it and must not cache an unreadable state as powered off.

When one confirmed power press is needed for a Frame that remains in standby, UMP requires repeated standby reads before pressing. This documentation only describes the setting; it does not authorize testing or changing protected devices.
