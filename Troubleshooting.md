# Troubleshooting

[Home](Home) > Troubleshooting

Contents: [Not found](#my-media-server-is-not-found) · [Empty library](#the-file-list-is-empty-or-shows-invalid_results) · [No sound](#the-card-runs-but-no-sound-plays) · [Trigger does not run](#my-url-trigger-flow-does-not-run) · [Timing](#finished-happens-too-soon-or-files-overlap) · [Folder issues](#folder-playback-stops-or-repeats-unexpectedly) · [Controls](#play-or-previous-does-not-work)

## My media server is not found

1. Confirm the server's UPnP/DLNA media service is enabled.
2. Retry discovery once; the current source collects results after about nine seconds.
3. Check that Homey and the server can communicate without guest-network isolation or blocked discovery traffic.
4. Remember that the list contains media servers, not every UPnP speaker.
5. Check [the current discovery filter](Devices-UPnP-Player#add-a-player). HTTPS locations, hostnames, IPv6, or another advertised device type can be rejected.

**Confirm the fix:** your server appears in the pairing list and can be added. Another phone app finding it is helpful evidence, but not proof of this app's compatibility.

The [community reports](https://community.homey.app/t/43450/30) show why checking only a router's generic UPnP switch is not always enough.

## The file list is empty or shows invalid_results

1. Verify that the server has scanned and published the folder.
2. Try one small folder with a single ordinary MP3 file.
3. Check **IP Address**, including the port. Restart the app after changing it.
4. Check that you selected the actual file, or **Play this folder** inside the intended folder.
5. Reselect entries after renaming folders or rebuilding the server's library.
6. Review [server endpoint and metadata compatibility](Server-Compatibility-and-Timing#advanced-server-details).

**Confirm the fix:** the file selector offers your test sound and the direct-output action returns a usable **Url**.

Folder-selection mistakes and server-specific browsing errors appear in [the community discussion](https://community.homey.app/t/43450/8); they do not all have the same cause.

## The card runs but no sound plays

1. Check whether the card returned a **Url**, or only attempted a trigger event.
2. For the direct-output action, keep **Finish unchecked**.
3. Connect **Url** to the destination action's URL field and connect the execution path too.
4. Make sure the destination can download that URL on its own network.
5. Check the destination's supported audio format and response type.
6. For a trigger-based Flow, see the next section.

**Confirm the fix:** the destination plays one short sound from [the direct-output example](Examples#play-one-file-with-advanced-flow).

A successful library request does not confirm playback. The app does not command a speaker solely by its IP address.

## My Url trigger Flow does not run

The current source registers all three device triggers with a filter that expects an extra `id` argument and matching state. The published cards expose only the device argument, and the playlist manager does not supply that matching state.

A local check of the actual listener confirms that the advertised device-only arguments do not match. This affects **Url trigger**, **Stopped**, and **Finished**. It is a source limitation, not a missing setting you should search for.

For a file-playback test:

1. Use **Play a UPnP file** in Advanced Flow's **Then** section.
2. Leave **Finish unchecked**.
3. Connect its own **Url** output directly to the destination.

**Confirm the alternative:** the destination receives the URL and starts playback without a separate trigger Flow.

Trigger-based examples remain available with this limitation clearly marked. This manual does not change the app's runtime code; [report the trigger issue](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer/issues) if it affects your installation.

## Finished happens too soon or files overlap

1. Check the returned **Duration**. Its unit is milliseconds.
2. If it is 0 or wrong, correct the media server's file metadata or try another known-good file.
3. Increase [the extra delay](Devices-UPnP-Player-Settings#delay-between-playing-in-ms) if the player starts slowly.
4. Avoid overlapping requests to the same UPnP Player.
5. Remember that this app does not receive actual player completion feedback.

**Confirm the improvement:** several manual tests finish in a sensible order. Exact synchronization still depends on the destination, network, and metadata.

If a waiting card never completes after another request starts, the newer request may have cleared its timer. Homey may eventually time out that waiting card.

## Folder playback stops or repeats unexpectedly

1. Select **Play this folder**, not a navigation-only folder entry.
2. Use a folder containing direct files; nested folders are not gathered recursively.
3. Reselect the folder if the media server rebuilt its library IDs.
4. Start with **Normal**, not a random mode.
5. Review [the current random-mode edge cases](Devices-UPnP-Player-Flowcards-Actions-Start-a-UPnP-folder#timing-and-current-edge-cases).

**Confirm the fix:** a small ordered test selects every intended file once. A working URL-forwarding route is still required for folder cards to play those files on a destination.

## Play or Previous does not work

![A saved Advanced Flow connecting UPnP Player pause and stop triggers to Sonos pause actions](images/ump-advanced-flow-pause-stop-light.png)

*The saved Flow shows that pause and stop events can have separate destination actions. They do not prove that the app can confirm a speaker's playback feedback.*

Start an actual file or folder through a Flow before using Play. There is no saved current file to resume on a fresh player.

Previous has a capability-name mismatch in the current source; do not rely on it. Use a specific file-selection action instead.

Stopping this app only stops its timers. Use your destination app's own controls if the physical sound must stop.

## Still need help?

Share the app version, Homey model, media-server software, destination app, selected card, and the step that failed. Say whether a direct URL output appeared. Avoid posting private file URLs or credentials.

- [Community topic](https://community.homey.app/t/43450)
- [GitHub issues](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer/issues)
