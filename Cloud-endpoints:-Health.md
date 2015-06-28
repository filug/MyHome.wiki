URL
===
    
    https://api.gigaset-elements.com/api/v2/me/health

Response
========

OK
--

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

Intrusion
---------

    {
        "endnodes": {
            "total": 5, "ok": 5
        }, 
        "basestations": {
            "total": 1, "ok": 0
        }, 
        "system_health": "red", 
        "status_msg_id": "system_intrusion", 
        "updates_available": false, 
        "sensors": {"total": 5, "ok": 5}
    }

Update available (for the sensor)
---------------------------------

    {
        "endnodes": {
            "total": 5, "ok": 4
    }, 
    "basestations": {
        "total": 1, "ok": 1
    }, 
    "system_health": "orange", 
    "status_msg_id": "firmware_update_available", 
    "updates_available": true, 
    "sensors": {
        "total": 5, "ok": 4}
    }

One of the sensor is offline
----------------------------

````
{
    "endnodes": {
        "total": 5, "ok": 3
    }, 
    "basestations": {
        "total": 1, "ok": 1
    }, 
    "system_health": "red", 
    "status_msg_id": "endnode_offline", 
    "updates_available": true, 
    "sensors": {
        "total": 5, "ok": 3
    }
}
````