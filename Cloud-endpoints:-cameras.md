Information about *Gigaset elements* cameras
============================================

Usage
-----
Get connection status, configuration details about *Gigaset elements* cameras.

URL
---
https://api.gigaset-elements.com/api/v1/me/cameras

Response
--------
````
[ 
    {
        "id":"7C2F80------",     // camera MAC address
        "friendly_name":"Dom",
        "status":"offline",
        "settings":{
            "nightmode":"auto",
            "mic":"on",
            "tz":"Europe/Berlin",
            "connection":"cable",
            "quality":"HD"
    },
    "version":"1.10 (build 20140802)",
    "firmware_status":"up_to_date",
    "motion_detection":{
        "status":"on",
        "zones":[
            { 
                "left":0,
                "right":639,
                "top":2,
                "bottom":479,
                "left_normalized":0.0,
                "right_normalized":1.0,
                "top_normalized":0.0041753653444676405,
                "bottom_normalized":1.0
            }
        ],
        "zones_min_range":{
            "width":122,
            "height":33,
            "width_normalized":0.19092331768388107,
            "height_normalized":0.06889352818371608
        }
    },
    "wifi_ssid":null,
    "_id":"7C2F80------"},    // camera MAC address
    
    {...2nd camera details...}

]
````

Issues
------
* ````settings:connection```` is always ````cable```` even when camera is connected via *WiFi*.
* ````wifi_ssid```` is always ````null````.