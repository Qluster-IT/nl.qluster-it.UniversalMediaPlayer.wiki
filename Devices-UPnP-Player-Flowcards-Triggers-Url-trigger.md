# Url trigger

[Home](Home) > [Devices](Devices) > [UPnP Player](Devices-UPnP-Player) > [Flowcards](Devices-UPnP-Player-Flowcards) > [Triggers](Devices-UPnP-Player-Flowcards-Triggers) > Url trigger

**Purpose:** provide the selected file's address when a file is requested or a playlist advances. Its formatted label is **Url changed**.

## Input

Choose the UPnP Player device whose library you use.

## Output tags

| Tag | Meaning |
| --- | --- |
| **Url** | The media server's current file address, as text. |
| **Duration** | Duration reported by the server, as a number in milliseconds. Missing or unreadable duration becomes 0. |
| **Name** | The file's library name, as text. |

An output **tag**, also called a token, is a value you can drag into another card's field.

## Behavior and limitation

The playlist manager attempts this event before setting its next timer. It does not mean a speaker actually started playing.

The current listener expects an additional identifier that is not a configurable argument of this card. Trigger-based forwarding may not run. [Use the direct-output action](Devices-UPnP-Player-Flowcards-Actions-Play-a-UPnP-file) for the first test.

## Intended connection

**When:** this UPnP Player's **Url trigger**.<br>
**Then:** your destination app's play-from-URL action, with **Url** connected to its URL field.

The older developer screenshot in [the examples](Examples#older-trigger-based-flows) shows this connection. Treat it as a historical setup, not a workaround for the current filter issue.
