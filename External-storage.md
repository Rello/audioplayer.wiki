A library scan from external storage can cause significant performance implications when using certain SMB connections.

Indications are:

* warning during a library scan

`Attention: Only slow indexing due to server config. See Audio Player wiki on GitHub for details.`

* php errors like

`unable to create pipe Too many open files`
<br><br><br>
 
in these cases, it is advised to install the alternative libsmbclient-php
* Source: https://github.com/eduardok/libsmbclient-php
* Install e.g. on debian: `sudo apt-get install php-smbclient`
<br><br>

Additional information can be found in
https://docs.nextcloud.com/server/11/admin_manual/configuration_files/external_storage/smb.html?highlight=smb