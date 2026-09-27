The separate [Audio Player SONOS add-on](https://github.com/Rello/audioplayer_sonos) sends your selected music to a SONOS speaker and controls playback. The speaker reads files directly from SMB storage; Audio Player does not relay browser audio or AirPlay.

## Setup

1. Enable the SONOS add-on alongside Audio Player.
2. Add the SMB music location to your SONOS music library. The files must also be accessible in Nextcloud.
3. In Nextcloud **Personal settings → Audio Player**, select the SONOS player, enter the **local SMB Path**, and save both settings.

Use the actual SMB location, not the Nextcloud mount name. For example, if `/Party/Album/track.mp3` maps to `qnap/Multimedia/Music/Album/track.mp3`, enter `qnap/Multimedia/Music/`.

## Troubleshooting

Reopen settings to check the saved player and path. In Audio Player, open a track's sidebar and its SONOS tab, then check the **Combined link**. The speaker must be able to read that SMB file.
