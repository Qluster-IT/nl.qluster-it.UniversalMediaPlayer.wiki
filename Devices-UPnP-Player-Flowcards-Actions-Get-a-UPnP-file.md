# Get a UPnP file

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > Get a UPnP file

**Purpose:** select a file and request playback through a URL event. The formatted label is **Start playing file [file]**.

## Arguments

| Argument | What to choose |
| --- | --- |
| Device | Your Media Server. |
| File | A file selected from that device's media-server library. |

There are no direct output tags.

## Behavior

The app resolves the saved library path again, chooses the file, and attempts **Url trigger** with its address, duration, and name. A separate Flow must deliver that URL to the destination.

The action returns after this request, not after the physical sound finishes. A finish event is timed separately. An invalid or unresolved selection may return false.

The current [trigger-filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run) can prevent the destination Flow from starting. Prefer [Play a UPnP file in Advanced Flow](Devices-UPnP-Player-Flowcards-Actions-Play-a-UPnP-file) for direct output.

## Intended example

**When:** your doorbell is pressed.<br>
**Then:** this card, using **Music library** and a selected `doorbell.mp3`.

With a working forwarding Flow, its **Url** tag is sent to the speaker's URL action. Without that second connection, this app alone does not command the speaker.
