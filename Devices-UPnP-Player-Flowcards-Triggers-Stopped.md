# Stopped

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Triggers](Devices-Media-Server-Flowcards-Triggers) > Stopped

**Purpose:** report that this app stopped its playlist.

## Input and output

Choose the Media Server device. This card has no output tags.

## Behavior

The app attempts this event when its Stop method runs, including when an ordered playlist runs out of files. It clears its playlist and finish timers and marks its own playing state false.

This is not confirmation that your physical speaker stopped. Send a stop command through the destination's app if you need to stop the actual sound.

The current [trigger-filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run) also applies to this card.

## Intended example

Use this event to update a Homey notification or a variable indicating that the app's playlist is no longer active. If you use it to stop a destination, choose that destination's own stop action and test the event separately first.
