# Music Url Converter integration

[Home](Home) · [Examples](Examples)

Music Url Converter is an optional destination for a selected UPnP sound.
Universal Media Player returns a URL; the converter plays it on Homey's
supported built-in speaker.

## Set up and test

1. Add a [Media Server](Getting-Started) and verify one short audio file.
2. Follow [Music Url Converter's first-sound setup](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound).
3. Use [Play on Homey's own speaker](Examples#play-on-homeys-own-speaker).
4. Connect the media action's direct **Url** output to **Play URL** with
   **Finish** off on the source action.

Check the destination's [formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits).
A selected UPnP URL does not guarantee a compatible response.
Direct outputs avoid the current URL-trigger filter limitation, and
split-MP3 completion is not an end-of-track confirmation.
