To play all audio formats supported by Audio Player, it can be necessary to add unknown formats to ownCloud/Nextcloud. The formats `.m4a` and `.m4b` were added in ownCloud/Nextcloud 9.1.0.

## Add Custom Mimetypes
By default ownCloud/Nextcloud is distributed with `resources/config/mimetypemapping.dist.json`. Do not modify this file, as it will be replaced when ownCloud/Nextcloud is updated. Instead, create your own `config/mimetypemapping.json` file with your custom aliases.  

After that you have to update the table `*PREFIX*mimetypes` with the newly added MIME types and correct the file mappings in the table `*PREFIX*filecache`.

To do this, please run the following occ commands:<br>
`./occ maintenance:mimetype:update-db --repair-filecache` <br>
`./occ maintenance:mimetype:update-js`.

## Format and content of mimetypemapping.json
> {
> "m4a": ["audio/mp4"],
> "m4b": ["audio/mp4"],
> "mp3": ["audio/mpeg"],
> "ogg": ["audio/ogg"],
> "wav": ["audio/wav"]
> }

Not yet supported by Audio Player:
> "m3u": ["audio/mpegurl"],
> "m3u8": ["audio/mpegurl"],
> "flac": ["audio/flac"],