# Media player widget

[Home](Home) > [Devices](Devices) > [UPnP Player](Devices-UPnP-Player) > Media player widget

The Media player dashboard widget browses and controls a selected UPnP Player. It is available on compatible Homey dashboards.

## Configure the widget

Choose these settings when adding or editing the widget:

| Setting | Purpose | Default |
| --- | --- | --- |
| Player | The UPnP Player shown by the widget. | None until selected |
| Layout | Compact or Large presentation. | Compact |
| Library | Show a toggle button or keep the library always open. | Toggle button |
| Items per page | Number of library entries loaded per page. | 50 |
| Volume step (%) | Volume change made by the widget's volume controls. | 5 |

Use **Player** to select the correct UPnP library. The library browser and playback state belong to that UPnP Player.

## Controls

The widget can browse folders, play selected files or folders, play or pause, move through playlist items, change shuffle and repeat, and adjust volume where the selected player supports those actions.

The widget does not turn a media-server browser into a direct physical-speaker connection. It controls the UPnP Player's playlist state and sends URLs or playback requests according to the app's normal behavior.

## Next steps

- [Browse the UPnP Player](Devices-UPnP-Player)
- [Choose a destination for a Flow](Examples)
- [Configure reusable speaker groups](App-Settings)
