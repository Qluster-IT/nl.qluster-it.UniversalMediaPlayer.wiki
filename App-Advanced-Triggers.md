# Advanced Triggers integration

[Home](Home) · [Google Services](App-Google-Services)

Advanced Triggers is an optional way to send shared announcement requests
to a receiving Flow. The historical announcement examples combine queued
requests, media sounds and speech; they are not a built-in media-player queue.

## Set up and test

1. Make [a single direct media URL output](Examples#play-one-file-with-advanced-flow)
   and the [Google Services sequence](App-Google-Services) work first.
2. Set up [one Advanced Triggers receiver](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Getting-Started)
   and use a harmless request to start that workflow.
3. Run [its Sequential test](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Examples#run-requests-one-after-another)
   before trying several announcements.

The queue waits on Homey's Flow promises, not the real speaker.
Read [the firmware and timing caveats](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Execution-and-Debounce).
Use the current direct-output route rather than assuming the historical
trigger route works; don't treat generated duration as playback feedback.
