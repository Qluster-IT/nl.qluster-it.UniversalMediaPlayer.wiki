# Get a UPnP file, with a finish message

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > File with message

**Purpose:** select a file and attach text to its estimated-finish event.

Homey also calls this card **Get a UPnP file**. Choose the variant with **Message on finish**; its formatted label includes **and finish with [message]**.

## Arguments

| Argument | What to enter |
| --- | --- |
| Device | Your Media Server. |
| File | A file selected from its library. |
| Message on finish | Text for the Finished event, such as `Doorbell sound ended`. |

There are no direct output tags. The message appears on the [Finished trigger](Devices-UPnP-Player-Flowcards-Triggers-Finished), not as speech played by this card.

## Behavior

This otherwise works like [Get a UPnP file](Devices-UPnP-Player-Flowcards-Actions-Get-a-UPnP-file): it attempts a URL event and schedules an estimated finish. A non-empty message makes **Has message** true. An empty message produces **Has message** false and **Message** `No message`.

The current [trigger-filter issue](Troubleshooting#my-url-trigger-flow-does-not-run) affects both the URL and finish events. A message is not a destination-player command or a playback acknowledgment.

## Intended example

Start a selected doorbell sound with the message `Doorbell sound ended`. In a separate **Finished** Flow, check **Has message**, then send **Message** to a notification. Confirm the event route works before relying on it.
