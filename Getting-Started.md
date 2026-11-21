# Getting started

[Home](Home) > Getting started

## 1. Make a small media library

Enable the UPnP/DLNA media-server service on your network drive, computer, or router. A **NAS** is a network drive: a small computer that stores files for other devices on your home network.

Add one short MP3 file, such as a doorbell sound, to a folder that the media server publishes. Let the server finish scanning it.

Use a normal sound at a comfortable volume, not an alarm you depend on for safety. Test announcements before relying on them.

## 2. Check your network

Homey must reach the media server, and your chosen speaker must reach the file URL. Being on a guest network or a separate isolated network can prevent either connection.

Discovery finds media **servers**, not every UPnP-capable speaker. If your speaker is not listed here, that may be entirely normal.

## 3. Add the library to Homey

1. Install [Universal Media Player](https://homey.app/a/nl.qluster-it.UniversalMediaPlayer/).
2. In Homey, add a device from this app and choose **Media Server**.
3. Select your media server from the discovered list.
4. Give the device a useful name, such as **Music library**.

The current source collects discovery results after about nine seconds. If the list is empty, retry once, then follow [discovery troubleshooting](Troubleshooting#my-media-server-is-not-found).

Version 1.3.0 requires Homey 12.3.0 or newer.

## 4. Prepare the destination

Install the Homey app for the speaker or television you want to use. Find its action that plays a file from a URL. Card names vary between player apps; an audio-clip action may behave differently from full-track playback.

For direct UMP playback, add a **Playback Device** instead. It supports discovered Sonos, compatible Google Cast, and UPnP/DLNA speakers or TVs where the source provides the required transport capabilities.

First check that the destination can play a simple file from your server. Universal Media Player does not convert unsupported audio formats.

## 5. Play one file

Follow [Play one file with Advanced Flow](Examples#play-one-file-with-advanced-flow). Keep **Finish** unchecked so the output URL is available before the destination starts playing.

**Expected result:** Homey finds the selected file, the action provides its **Url**, and your destination player starts the sound.

If nothing plays, check the action's output separately from the destination's playback. This tells you which part needs attention.

## Next steps

- [Browse files and use the Media Server controls](Devices-Media-Server)
- [Adjust the extra waiting time](Devices-Media-Server-Settings)
- [Read every available Flow card](Flows)
