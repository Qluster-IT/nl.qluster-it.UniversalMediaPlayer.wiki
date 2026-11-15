# Play a UPnP file: condition

[Home](Home) > [Devices](Devices) > [UPnP Player](Devices-UPnP-Player) > [Flowcards](Devices-UPnP-Player-Flowcards) > [Conditions](Devices-UPnP-Player-Flowcards-Conditions) > Play a UPnP file

**Purpose:** select a file and wait for its estimated duration before allowing the Flow to continue. The formatted label is **Playing [file] and finish**.

## Arguments

| Argument | What to choose |
| --- | --- |
| Device | Your UPnP Player. |
| File | A real file selected from its browsable library. |

There are no output tags. A completed wait resolves the condition as true; an invalid selection can return false, and other failures can reject the card.

## It starts something; it is not a status check

This condition calls the file-selection process and attempts the **Url trigger** event. A separate forwarding Flow must send that URL to your speaker. It then waits for the server-reported duration plus the device's extra delay.

The current [trigger-filter problem](Troubleshooting#my-url-trigger-flow-does-not-run) can prevent the forwarding Flow from starting. A true result does not prove any sound played.

If another file starts or the player is stopped during the wait, the finish timer is cleared. The waiting card may remain unfinished until Homey's own timeout; avoid overlapping requests.

## Historical sound-before-speech example

The developer used this condition before a waiting Google Services speech card to put a short sound before an announcement. See [the original example](https://community.homey.app/t/65651/163).

That example relies on a working separate URL-forwarding Flow. Test the route and timing first. For a direct first test without that trigger dependency, use [the Advanced Flow action](Devices-UPnP-Player-Flowcards-Actions-Play-a-UPnP-file) instead.
