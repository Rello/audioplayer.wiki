## Metadata

Audio Player reads embedded metadata during scanning: title, subtitle, artist, album artist, composer, album, genre, year, disc and track numbers, ISRC, and copyright. It also reads duration and bitrate.

If the title is missing, the filename is used. Scan again after changing file metadata.

## Album artist

An embedded album artist takes priority. Conflicting album artists are grouped as **Various Artists**. If no album artist is stored, the album view uses the track artists; multiple artists are shown as **various**.

## Cover art

The scanner checks the track folder for images in this order:

1. `cover.jpg`, `Cover.jpg`, `cover.jpeg`, `Cover.jpeg`, `cover.png`, `Cover.png`
2. The same extensions and capitalization for `folder` / `Folder`
3. The same extensions and capitalization for `front` / `Front`

The first matching image is used. If none exists, Audio Player uses embedded artwork.
