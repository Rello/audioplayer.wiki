The scanner is processing the ID3.v2 information in UTF-8 of an audio file.
The following fields are extracted:
* album
* genre
* year
* artist
* band (album artist)
* title
* track_number
* bitrate
* picture
* playtime_string (length)

### What is the album artist?
During the display of the album cover art view, the following logic applies:
* check if an album artist is stored for the album => display as album artist
* if no album artist exists, load all artists from the tracks of the album
* if all the same artists => display as album artist
* if there is more than one artist => display "various" as album artist
