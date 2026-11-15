# Google Services integration

[Home](Home) · [Examples](Examples)

The two apps can optionally provide a chime followed by spoken text.
Universal Media Player supplies the media URL and Google Services generates
the speech URL. A compatible destination plays both.

## Set up and test

1. Make [one UPnP file output](Examples#play-one-file-with-advanced-flow) and
   [one Google announcement](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-an-announcement)
   work independently.
2. Follow Google's [sound-before-speech walkthrough](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-a-sound-before-speech).
3. Route the media action's direct **Url** to the player, allow the test delay,
   then start Google's speech route.
4. Listen for the short chime followed by one sentence and adjust spacing.

See [the timing limitations](Server-Compatibility-and-Timing). Waiting
conditions use estimated durations, not verified speaker feedback.
A new request can replace an existing timer, so test overlapping requests
before relying on the sequence.
