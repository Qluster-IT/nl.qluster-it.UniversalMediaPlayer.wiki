# Media player

[Home](Home) > [Widgets](Widgets) > Media player

The Media player dashboard widget browses and controls a selected player. It is available on compatible Homey dashboards.

## Configure the widget

Choose these settings when adding or editing the widget:

| Setting | Purpose | Default |
| --- | --- | --- |
| Player | The Media Server or Playback Device shown by the widget. | None until selected |
| Layout | Compact or Large presentation. | Compact |
| Library | Show a toggle button or keep the library always open. | Toggle button |
| Items per page | Number of library entries loaded per page. | 50 |
| Volume step (%) | Volume change made by the widget's volume controls. | 5 |

Use **Player** to select the correct Media Server or Playback Device source. The library browser and playback state belong to that selected player.

## Controls

The widget can browse folders, play selected files or folders, play or pause, move through playlist items, change shuffle and repeat, adjust volume, show artwork, switch supported inputs, and manage Sonos groups where the selected player supports those actions. The widget can also show a spectrum visualizer: No, Light, Normal, or Detailed.

The Detailed visualizer is intended for fast devices, Light for older tablets, and Normal is the default.

The widget does not turn a media-server browser into a direct physical-speaker connection. It controls the selected player's playlist state and sends URLs or playback requests according to the app's normal behavior.

## Next steps

- [Browse the Media Server](Devices-Media-Server)
- [Choose a destination for a Flow](Examples)
- [Configure reusable speaker groups](App-Settings)
