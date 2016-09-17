To play all audio formats supported by Audio Player, it can be necessary to add unknown formats to ownCloud/Nextcloud. The formats `.m4a` and `.m4b` were added in ownCloud/Nextcloud 9.1.0.

### Add custom aliases

By default ownCloud/Nextcloud is distributed with `resources/config/mimetypealiases.dist.json`. Do not modify this file, as it will be replaced when ownCloud/Nextcloud is updated. Instead, create your own `config/mimetypealiases.json` file with your custom aliases.

After that you have to update the table `*PREFIX*mimetypes` with the newly added MIME types and correct the file mappings in the table `*PREFIX*filecache` with occ command `./occ maintenance:mimetype:update-db --repair-filecache` as well as the `core/js/mimetypelist.js` with command `./occ maintenance:mimetype:update-js`.

### File formats and corresponding MIME types

* `.m4a` – `audio/mp4`
* `.m4b` – `audio/mp4`
* `.mp3` – `audio/mpeg`
* `.ogg` – `audio/ogg`
* `.wav` – `audio/wav`
* `.m3u` – `audio/mpegurl` *¹
* `.m3u8` – `audio/mpegurl` *¹
* `.flac` – `audio/flac` *¹

*¹ Not yet supported by Audio Player.