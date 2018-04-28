The scanner is processing the [ID3v2](http://id3.org/) information in UTF-8 of an audio file.
The following fields are extracted:
- Title
- Subtitle
- Artist
- Album Artist
- Composer
- Album
- Genre
- Year
- Disc Number
- Track Number
- Bitrate (kBit/s)
- Attached Picture (covers)
- <abbr title="International Standard Recording Code">ISRC</abbr><sup>[[1](https://en.wikipedia.org/wiki/International_Standard_Recording_Code)][[2](http://isrc.ifpi.org)]</sup>
- Copyright

## What is the Album Artist?
During the scan the following logic is stored in the database:
* if album artist is maintained in track, it is stored for the album
* if multiple album artists are maintained in the tracks, "Various Artists" ist stored

During the display of the album cover art view, the following logic applies:
* check if an album artist (including "Various") is stored for the album => display as album artist
* if no album artist exists, load all artists from the tracks of the album
* if all the same artists => display as album artist
* if there is more than one artist => display "various" as album artist

## Cover Art
* The cover from the folder of the audio file is searched in the following sequence:<br>
`cover.jpg` –> `cover.png` –> `folder.jpg` –> `folder.png`
* If no folder image is found, ID3 tags are searched for included cover arts.