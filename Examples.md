# Examples

[Home](Home) > Examples

Contents: [One file](#play-one-file-with-advanced-flow) · [Homey's speaker](#play-on-homeys-own-speaker) · [Trigger Flows](#trigger-based-flows) · [Sound before speech](#a-sound-before-a-spoken-announcement)

## Before you start

Add a [Media Server](Getting-Started), publish a short known-good sound on its media server, and prepare a direct [Playback Device](Devices-Playback-Device) or destination app that accepts a file URL.

Use your own library names and destination. `doorbell.mp3` below is a suggested test filename, not a file supplied with this app.

## Play one file with Advanced Flow

You need Advanced Flow enabled on Homey.

1. Create an Advanced Flow with a Start button for manual testing.
2. Add Universal Media Player's **Play a UPnP file** action in **Then**, not the similarly named condition.
3. Choose your Media Server, browse to `doorbell.mp3`, and select the actual file.
4. Leave **Finish unchecked**.
5. Add your destination app's play-from-URL action after it.
6. Connect the first action's success path to the destination action.
7. Drag the first action's **Url** tag into the destination's URL field.
8. Connect error paths to a visible notification, then press Start.

```text
Start
  -> Media Server: Play a UPnP file
       File: your selected doorbell.mp3
       Finish: unchecked
  -> Destination: play from URL
       URL argument <- UPnP action's Url tag
```

**Expected result:** the selected file address is returned immediately and your destination plays the sound.

If the first card fails, reselect the file and check the server. If it succeeds but the destination fails, check the URL's reachability and audio format. This separates a library problem from a speaker problem.

This direct connection does not depend on the app's currently problematic device-trigger filters.

## Play on Homey's own speaker

Use the example above, replacing the destination with Music Url Converter's **Play URL** action. Connect Universal Media Player's **Url** tag to that action's **URL** field.

Before doing so:

- Read [Music Url Converter setup](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound).
- Check [accepted formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits). It requires a Homey with the local speaker feature and accepts specific MP3/WAV response types; a UPnP URL alone does not guarantee compatibility.

Large split MP3 playback in Music Url Converter can continue after its action finishes. Do not equate that card's completion with the end of the whole track.

The integration is also described in [the developer's announcement tutorial](https://community.homey.app/t/43481) and [community advice about larger sounds](https://community.homey.app/t/47219/6).

## Play directly on a discovered speaker

Use **Play a notification sound** when you want UMP to resolve a Media Server file and send it directly to a supported Playback Device.

1. Add and discover the speaker or TV as a **Playback Device**.
2. Add a short test file to the Media Server and wait for it to be published.
3. Create an Advanced Flow with **Play a notification sound** in **Then**.
4. Choose the Media Server, test file, Playback Device, optional volume, Sonos mode, and completion behavior.
5. Use **Continue** for immediate Flow continuation or **Wait for completion** if the transport supports restoration and the next action must wait.
6. Run the Flow without changing a protected speaker or TV state.

**Expected result:** UMP resolves the file and issues a direct transport request. A transport rejection, no audio, or no restoration means the destination or format is outside the verified combination.

Do not use this example for automatic TV power or protected Frame/TV behavior. Automatic power is separate and off by default.

## Use a saved speaker group

Create a named speaker group in **App settings -> Speakers**.

1. Add each available speaker.
2. Set an optional volume adjustment and maximum volume.
3. Set automatic power only for a TV member that you explicitly authorize.
4. Save the group.
5. Select the group in a notification or direct announcement Flow.

Volume adjustments are percentage points, not percentages of an existing maximum. The configured maximum is a cap.

## Choose Sonos behavior

For Sonos targets:

- **Play Separately** changes no existing Sonos groups.
- **Play in Sync** temporarily groups selected rooms and restores the previous groups.
- **Wait for completion** waits for the direct operation and restoration where supported.

The app default follows the Sonos announcement mode saved in App settings.

## Trigger-based Flows

The trigger-based two-Flow approach uses:

1. A requesting Flow that selects a file or folder.
2. A forwarding Flow with **Url trigger** in **When** and the destination's URL action in **Then**.

The forwarding Flow connects **Url** to the destination's file-URL input.

The trigger-based two-Flow connection passes the **Url** tag from a forwarding Flow to the destination. It remains valid only when the forwarding Flow actually starts; the current trigger filter limitation can prevent it.

The [current source limitation](Troubleshooting#my-url-trigger-flow-does-not-run) applies to these trigger-based Flows. If your installation does not run the forwarding Flow, there is no missing hidden setting to enable it. Use direct outputs for a first test and report the trigger issue.

## A sound before a spoken announcement

The original [announcement tutorial](https://community.homey.app/t/43481) and [sequential example](https://community.homey.app/t/65651/163) place a short media sound before a Google Services speech card.

They use waiting conditions plus separate URL-forwarding Flows. Their waits are estimates and the current Universal Media Player trigger limitation must be addressed before that route can play sound.

Google Services' [current sound-before-speech guide](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-a-sound-before-speech) explains those trade-offs and the direct-output alternative.

For a simple first test, play the sound using the direct-output example, then test speech independently using [Google Services' speech-device setup](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Device-Text-to-Speech) and [announcement example](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-an-announcement). Do not assume either card confirms that a listener heard the message.

Avoid overlapping file requests on one Media Server: a new request clears the previous timer. Exact, interruption-safe announcement sequencing needs separate validation on your real destination.

## Next steps

- [Understand duration and finish events](Server-Compatibility-and-Timing#duration-and-finish-events)
- [Compare all file actions](Devices-Media-Server-Flowcards-Actions)
- [Fix a failed test](Troubleshooting)
