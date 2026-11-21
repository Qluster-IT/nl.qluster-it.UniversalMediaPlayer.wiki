# Finished

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Triggers](Devices-Media-Server-Flowcards-Triggers) > Finished

**Purpose:** report that a single file's estimated duration, plus the configured extra delay, has elapsed. The formatted label is **Finished: Duration done**.

## Input

Choose the Media Server device.

## Output tags

| Tag | Meaning |
| --- | --- |
| **Has message** | A boolean: true when the file was started with a non-empty finish message. |
| **Message** | The supplied text, or the literal text `No message` when none was supplied. |

## Behavior and limitations

The app schedules this event for **single** and **random single** playback. Folder modes that advance through multiple files use a different next-item timer.

The time comes from the media server's metadata, not the speaker's real playback state. A missing duration can make the event happen after only the extra delay.

The current [trigger-filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run) also applies. Starting another file or stopping the player clears the previous finish timer.

## Intended example

Select the [file action with a message](Devices-UPnP-Player-Flowcards-Actions-Get-a-UPnP-file-with-message), enter a message such as `Doorbell sound ended`, then use **Has message** before forwarding **Message** to a notification.

Do not treat this event as a guarantee that an important announcement was heard.
