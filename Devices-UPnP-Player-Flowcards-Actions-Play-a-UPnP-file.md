# Play a UPnP file: Advanced Flow action

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > Play a UPnP file

**Purpose:** provide a selected file's address and details directly to Advanced Flow. The formatted label is **Playing [file] and finish ([finish])**.

## Arguments

| Argument | What to choose |
| --- | --- |
| Device | Your Media Server. |
| File | A real file selected from its browsable library. |
| Finish | Leave unchecked when the next card needs the URL to start playback. |

## Output tags

| Tag | Meaning |
| --- | --- |
| **Url** | Current file address, as text. Connect this to the destination's URL argument. |
| **Duration** | Server-reported duration, as a number in milliseconds; 0 if missing or unreadable. |
| **Name** | Library file name, as text. |

## Finish changes when outputs arrive

- **Unchecked:** outputs are returned immediately after the app selects the file. Use this for a direct connection to a player card.
- **Checked:** the action waits for the reported duration plus the extra delay before returning outputs. This is an estimated wait, not speaker feedback.

If you connect a destination after the card with **Finish** checked, that destination only receives the URL after the wait. It will start late, not play during the wait. A waiting setup requires a separate, already working forwarding route to start the destination immediately.

Starting another file or stopping the player clears the finish timer. A waiting card may then remain unfinished until Homey times it out.

## Recommended example

1. Add this card to **Then** in Advanced Flow.
2. Choose your Media Server and one short file.
3. Uncheck **Finish**.
4. Connect the success path to your player app's URL action.
5. Drag this card's **Url** tag into that action's URL field.
6. Connect its error path to a notification or another visible error handler.

**Expected result:** the action exposes the file address immediately, and the destination starts the sound. No separate **Url trigger** Flow is needed.

See [the complete example](Examples#play-one-file-with-advanced-flow).
