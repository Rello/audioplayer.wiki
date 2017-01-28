The main activities can be performed from occ:
*  e.g. resetting the library for all users 
*  e.g. starting a global rescan e.g. in case of app version upgrades
<br><br>

`occ audioplayer:scan [options] [--] [< user_id >]…`

Arguments:<br>
`user_id` scan all audio files of the given user(s)

Options:<br>
`--all` scan all audio files of all known users<br>
`--debug` run the scan in debug mode (memory usage!)

<br>
`occ audioplayer:reset [options] [--] [< user_id >]…`

Arguments:<br>
`user_id` reset the whole library of the given user(s)

Options:<br>
`--all` reset the whole library of all known users

### Examples:
`sudo -u www-data php occ audioplayer:scan username --debug`<br>
`sudo -u www-data php occ audioplayer:scan username1 username2`<br>
`sudo -u www-data php occ audioplayer:scan all`<br>
`sudo -u www-data php occ audioplayer:reset --all`