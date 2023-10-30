Following is the complete list of API routes the web server as given provides for interaction. They are all accessible at `http(s)://your-server-address.your-domain/api/x`.
# /data/version-timestamp/
Returns the `version_timestamp`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version-timestamp.php)
# /data/index/
Returns the songbook index. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/index.php)
# /data/download/
Sends a data file generated based on the request index. Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/download.php)
# /data/upload/
Updates stored songbook data based on the request index. Required permission: `WRITE`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version.php)
# /resources/download/
Returns a `resources.zip` file. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/resources/download.php)
# /scripts/download/
Returns a `scripts.zip` file. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/scripts/download.php)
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


