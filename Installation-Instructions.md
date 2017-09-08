**Audio Player** is best installed via the [Nextcloud App Store](https://apps.nextcloud.com/app/audioplayer "Audio Player – Nextcloud App Store") or the [ownCloud Marketplace](https://marketplace.owncloud.com/apps/audioplayer "Audio Player – ownCloud Marketplace").  
Go to the Apps page of your cloud, select the Multimedia category, and enable the **Audio Player** app.

## Manual Installation
### Installing from Git

- On command-line (CLI) of your cloud go to the `/apps` folder and enter the following command:  
  `git clone https://github.com/rello/audioplayer.git`
- Activate the Audio Player app on the Apps page of your cloud or enter the following command:  
  `./occ app:enable [-g|--groups GROUPS] audioplayer`
- To update the app to the latest development build go to the `/apps/audioplayer` folder and enter the following command:  
  `git pull --rebase origin master` followed by the command:  
  `./occ upgrade` in the root of your cloud.

_To be continued …_

### Installing from Archive

_To be continued …_

## Known Issues
1. Audio Player does not work or may not work correctly if one of the following apps activated:  
    * [Folder Player](https://github.com/biosonic/folderplayer)
    * [MP3 Player](https://github.com/libasys/audios) (resp. Audios)
    * [Music](https://github.com/owncloud/music)
2. Audio Player does not work or may not work correctly with the following browsers:
    * Microsoft Internet Explorer
    * Microsoft Edge
    * Opera
3. Mobile browsers may be restricted in functionality and handling.
4. Due to performance limitations of the interface, the following types of external storage are not recommended:
    * WebDAV
5. Display of metadata in Share Player and correct display of the page do not work if the shared file is not yet scanned or excluded from scanning by Audio Player. (See [Specific Media Folder – Exclude Selection](https://github.com/rello/audioplayer/wiki/specific-media-folder#exclude-selection).)
6. If a newly sorted playlist is played, it can lead to an incorrect marking of the track being played after navigating in different lists. This affects only the display because the originally started playlist continues to play in the appropriate order.