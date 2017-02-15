The main activities can be performed from occ:
*  resetting the music library for one user
*  resetting the music library for all users
*  initial search for audio files for one user
*  initial search for audio files for all users
*  starting a global rescan e.g. in case of:
  *  app version upgrades
  *  changed audio files (tags, cover)

---

`occ audioplayer:scan [options] [--] [< user_id >]…`

Arguments:<br>
`user_id` scan all audio files of the given user(s)

Options:<br>
`--all` scan all audio files of all known users<br>
`--debug` run the scan in debug mode (memory usage!)

---

`occ audioplayer:reset [options] [--] [< user_id >]…`

Arguments:<br>
`user_id` reset the whole library of the given user(s)

Options:<br>
`--all` reset the whole library of all known users

## Examples
`sudo -u www-data php occ audioplayer:scan username --debug`<br>
`sudo -u www-data php occ audioplayer:scan username1 username2`<br>
`sudo -u www-data php occ audioplayer:scan --all`<br>
`sudo -u www-data php occ audioplayer:reset --all`