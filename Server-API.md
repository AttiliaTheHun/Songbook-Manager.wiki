Following is the complete list of API routes the web server as given provides for interaction. They are all accessible at `http(s)://your-server-address.your-domain/api/x` where `x` naturally means the target endpoint.
# /data/version-timestamp/
Returns the `version_timestamp`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version-timestamp.php)
# /data/index/ [GET]
Returns the songbook index. 

Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/index.php)
# /data/download/ [GET]
Sends a data file (`.zip`) generated based on the request index. If no request index is provided, the server will respond with a data file of the whole songbook. 

Required permission: `READ`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/download.php)
# /data/upload/ [POST]
Updates stored songbook data based on the request index. The script is expecting a `.zip` which contains the request index under `index.json`. If no such index is found, no action is taken.

Required permission: `WRITE`. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/data/version.php)
# /resources/download/ [GET]
Returns a `resources.zip` file. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/resources/download.php)
# /scripts/download/
Returns a `scripts.zip` file. [Source code](https://github.com/AttiliaTheHun/Songbook-Manager/blob/master/web/api/scripts/download.php)



