Following is the complete list of API routes the web server as given provides for interaction. They are all accessible at `http(s)://your-server-address.your-domain/api/x` where `x` naturally means the target endpoint.

# /data/version-timestamp/ [GET]
Returns the `version_timestamp`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version-timestamp.php)

# /data/index/ [GET]
Returns the songbook index. 

Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/index.php)

# /data/download/ [GET]
Sends a data file (`.zip`) generated based on the request index. If no request index is provided, the server will respond with a data file of the whole songbook. 

Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/download.php)

# /data/upload/ [POST]
Updates stored songbook data based on the request index. The script is expecting a `.zip` which contains the request index under `index.json`. If no such index is found, no action is taken. On success [HTTP 201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) is returned.

Required permission: `WRITE`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version.php)

# /resources/download/ [GET]
Returns a `resources.zip` file. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/resources/download.php)

[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/resources/download.php)

# /backup/backup/ [POST]
Creates a complete backup of the songbook. Returns [HTTP 201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) code with "Backup created under '$filename'" message upon success.

Required permission: `BACKUP`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/backup/backup.php)

# /backup/restore/ [GET]
// TODO

Required permission: `RESTORE`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/backup/restore.php)

# /backup/backups/ [GET]
Lists all available backups and their date of creation. The output may look like this 
```json
{ "complete": ["complete_backup_0.zip December 29 2002 22:16:23"],
  "inverse": [
      "inverse_backup_0.zip May 02 2005 12:03:32"
      "inverse_backup_1.zip May 09 2005 15:15:13"        
  ]
}
```

[Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/backup/backups.php)

# /admin/freeze-token/ [POST]
Freezes specified authentication tokens. Such tokens can no longer be used for authentication and lose all their previous permissions. The endpoint expects a request simillar to this: 
```json
{ "freeze": [0, 7, 8] }
```
The numbers signify indices of the tokens in the `tokens.json` file on the server. The `/admin/tokens/` endpoint returns tokens in the order corresponding to this indexing. On success [HTTP 201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201) is returned.

Required permission: `MANAGE_TOKENS`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/admin/freeze-token.php)

# /admin/create-token/ [POST]
// TODO

Required permission: `MANAGE_TOKENS`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/admin/create-token.php)

# /admin/tokens/ [GET]
Lists the available authentication tokens. The output is ordered the same way the tokens are stored at the server and preserves token indices. An example response may look like this: 
```json
["Jimbo's token 2008/12/23 11100",
 "Karen's token frozen 2006/4/15 10000",
 "Admin token 2008/12/20 11111"]
```
First comes the token name and if the token is frozen, `"frozen"` is noted. Then comes the token creation date and finally the token permissions as a bitmap. Permissions are ordered from least important (`READ`) to most important (`MANAGE_TOKENS`) where `1` means the permission is granted and `0` means it does not exist for this token.

Required permission: `MANAGE_TOKENS`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/admin/freeze-token.php)



