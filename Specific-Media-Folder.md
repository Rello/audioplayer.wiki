## Music folder

In Nextcloud **Personal settings → Audio Player**, set **Search for audio files in** to your music folder. Leave it empty to scan all your Nextcloud files.

Run **Scan for audio files** in Audio Player after adding music. Changing the folder limits future scans; it does not remove previously indexed tracks.

## Exclude folders

Create an empty `.noaudio` file in each folder you want to exclude. Exclusions do not automatically apply to subfolders: add the file to each one.

Enable **Show hidden files** in Files to see `.noaudio`. Ensure the filename has no `.txt` suffix.

To rebuild an existing library with new folder or exclusion settings, reset and scan again. **Reset also deletes your Audio Player playlists and playback statistics; your music files remain.**

## External storage

Audio Player can only index files already known to Nextcloud. See [External storage](External-Storage) if files are missing.
