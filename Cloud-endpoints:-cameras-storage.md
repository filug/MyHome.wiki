Information about all stored movies (for one day)
=================================================

Usage
-----

To get information about:
 * timestamp of the movie,
 * links to the stream,
 * image with movie snapshot.


URL
---

https://api.gigaset-elements.com/api/v1/me/cameras/all/recordings/2015-08-09

Response
--------
````
[
    {
        "_id": "7C2F80XXXXXX",
        "clips": [
            {
                "archive_id": "e5fe8XXXXXXXXXXXXXXXXXXXXXXXXXXX",
                "date": "2015-08-09 09:01:55",
                "id": "35XXXXXXX",
                "length": 20,
                "uri": {
                    "file": "...",
                    "m3u8": "...",
                    "rtmp": "...",
                    "rtsp": "...",
                    "thmb": "...",
                    "wmob": "..."
                }
            }
        ],
        "date": "2015-08-09",
        "status": "ok"
    }
]
````

Issues
------

1. ````file```` - "download file" link,
2. ````date```` - local time.
