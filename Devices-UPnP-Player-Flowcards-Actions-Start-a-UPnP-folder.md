# Start a UPnP folder

[Home](Home) > [Devices](Devices) > [Media Server](Devices-Media-Server) > [Flowcards](Devices-Media-Server-Flowcards) > [Actions](Devices-Media-Server-Flowcards-Actions) > Start a UPnP folder

**Purpose:** choose a folder and manage a sequence of file requests.

## Arguments

| Argument | What to choose |
| --- | --- |
| Device | Your Media Server. |
| Folder | Enter a library folder and select **Play this folder**. |
| Mode | One of the six modes below. |

There are no direct output tags. Each selected track is supplied through **Url trigger**, subject to the [current trigger-filter limitation](Troubleshooting#my-url-trigger-flow-does-not-run).

## Modes

| Mode | Intended behavior |
| --- | --- |
| **Single** (`single`) | Select the first file once. |
| **Random Single** (`randomsingle`) | Select one random file once. |
| **Normal** (`normal`) | Select each file in server order, once. |
| **Repeat** (`repeat`) | Repeat the ordered folder. |
| **Random** (`randomnormal`) | Select unplayed files in random order, once. |
| **RandomRepeat** (`randomrepeat`) | Continue random selection, repeating the folder. |

The app browses the selected folder's direct files, not a recursive collection of every nested folder. Ordering is the server's returned order, not a guaranteed alphabetical sort.

## Timing and current edge cases

The next-file timer uses the current file's reported duration plus **Delay between playing in ms**. It does not receive an end-of-track signal from the destination.

An empty or unresolved folder cannot produce useful playback. Select a folder containing one known-good file for your first test.

In the current source, exhausted **Random** selection can leave no current file, and **RandomRepeat** resets a different played flag from the one used to select unplayed files. Do not rely on these modes completing or reshuffling correctly; ordered **Normal** and **Repeat** avoid those specific random-selection issues.

Starting another file or folder replaces this player's active selection and timers. The source resolves a folder path again but then browses the originally selected folder ID, so reselect a folder after server library IDs change.

## Intended example

Choose a small **Music** folder and **Normal**. With a working URL-forwarding Flow, each event's **Url** goes to the destination's play-from-URL argument.

The action starting successfully is not proof that the whole folder played. Watch the selected track and test the destination connection separately.
