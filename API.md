Following is list of the API routes and explanation of their significance.
# /data/version.php
Gives the `version_timestamp`. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version.php)
# /data/hash.php
Gives SHA-256 hash of the remote `data.zip` file. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/hash.php)
# /data/index.php
Gives the songbook index. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/index.php)
# /data/download.php
Sends a data file generated based on the request index. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/download.php)
# /data/upload.php
Updates stored songbook data based on the request index. Required permission: `WRITE`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version.php)
# /resources/download.php
Sends a `resources.zip` zip. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/resources/download.php)
# /resources/version.php
Gives the resources `version_timestamp`. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/resources/download.php)
# /scripts/download.php
Sends a `scripts.zip` zip. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/scripts/download.php)
# /scripts/version.php
Gives the scripts `version_timestamp`. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/scripts/version.php)
# /keys.php
[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/keys.php)
# /song-data.php
[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/song-data.php)
# /backup.php
[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/backup.php)
# /restore.php
[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/restore.php)
# /list-backups.php
[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/list-backups.php)


