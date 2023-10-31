# Server lib
The Songbook Manager server library is a collection of embeddable `.php` files with predefined functions. By default configuration, the `/lib` folder is not accessible over HTTP, resulting in [Error 403](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403).
## init_session.php
Loads necessary data for the online preview of the songbook. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/init_session.php)
## lib_action_log.php
API for adding records to the server action log. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_action_log.php)
### func
## lib_auth.php
Library for client authentication. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_auth.php)
### init_auth()
### class Token
## lib_backup_restore.php
Library for backup management. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_backup_restore.php)
## lib_collection.php
Library for collection-related tasks on the server. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_collection.php)
## lib_hash.php
 [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_hash.php)
## lib_index.php
Library for generation and acquisition of the remote songbook index. See [Songbook index](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Songbook-Index/) | [Partial indices](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Partial-Indices/) | [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_index.php)
## lib_save_load.php
Library for resolving save and load requests. See [Save request](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Save-Request/) | [Load request](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Load-Request/) | [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_save_load.php)
## lib_settings.php
Library providing access to the Songbook Manager server settings. See [Settings](https://github.com/AttiliaTheHun/Songbook-Manager/wiki/Server-Settings) | [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_settings.php)
## lib_zip_util.php
Utility library for simplified work with ZIP archives. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/lib/lib_zip_util.php)