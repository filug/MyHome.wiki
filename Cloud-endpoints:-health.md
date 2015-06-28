Information about health endpoint
=================================

Usage
-----
Basic information about system status.

URL
---
https://api.gigaset-elements.com/api/v2/me/health

Response
--------
````
{
    "sensors": {
        "total": 5, "ok": 5
    }, 
    "basestations": {
        "total": 1, "ok": 1
    }, 
    "system_health": "green", 
    "endnodes": {
        "total": 5, "ok": 5
    }, 
    "updates_available": false
}
````

Response variants
-----------------
* "All is good"
````
"system_health": "green", 
````
* Intrusion
````
"system_health": "red", 
"status_msg_id": "system_intrusion", 
````
* Update available (for the sensor)
````
"system_health": "orange", 
"status_msg_id": "firmware_update_available", 
"updates_available": true, 
````
* Sensor is offline
````
"system_health": "red", 
"status_msg_id": "endnode_offline", 
````

Issues
------
* Information about *Gigaset elements camera* are not presented.
* If more than one failure is detected, only one is presented here.