Generic information about basestations, sensors
===============================================

Usage
-----
Read all details about *Gigaset elements* basestation and sensors.
Additionally some details about "intrusion detection" are presented here (?)

URL
---
https://api.gigaset-elements.com/api/v1/me/basestations

Response
--------
````
[
    {
        "status":"online",
        "version":"bas-001.000.038",
        "endnodes":[
            {
                "status":"offline",
                "position_status":"unknown",
                "battery":{
                    "state":"ok"
                },
                "ts_button":0,
                "friendly_name":"adm",
                "latest_version":"004800001025000001011200",
                "fw_version":"004800001025000001011200",
                "firmware_status":"up_to_date",
                "type":"ds02",
                "id":"00--------"    // sensor id
            },
            {
                "status":"online",
                "position_status":"open",
                "battery":{
                    "state":"ok"
                },
                "ts_button":0,
                "friendly_name":"balkon",
                "latest_version":"004800001025000001011200",
                "fw_version":"004800001025000002011200",        
                "firmware_status":"up_to_date",
                "type":"ws02",
                "id":"00--------"    // sensor id
            },
            {
                "status":"online",
                "battery":{
                    "state":"ok"
                },
                "friendly_name":"przedpok\u00f3j",
                "latest_version":"00370000102500000100421400",
                "fw_version":"00370000102500000100421400",
                "firmware_status":"up_to_date",
                "type":"ps02",
                "id":"02--------"    // sensor id
            },
            {
                "status":"offline",
                "friendly_name":"siren",
                "latest_version":"00160000102500000001000701",
                "fw_version":"0016000010250000000100070d",
                "firmware_status":"up_to_date",
                "type":"is01",
                "id":"02--------"    // sensor id
            },
            {
                "status":"online",
                "position_status":"closed",
                "battery":{
                    "state":"ok"
                },
                "ts_button":1429849177620,
                "friendly_name":"wej\u015bciowe",
                "latest_version":"004800001025000001011200",
                "fw_version":"004800001025000001011200",
                "firmware_status":"up_to_date",
                "type":"ds02",
                "id":"02--------"
            }
        ],
        "friendly_name":"home",
        "latest_version":"bas-001.000.038",
        "fw_outdated":false,
        "intrusion_settings":{
            "active_mode":"home",
            "modes":[
                {
                    "home":{
                        "sirens_on":false
                    }
                },
                {
                    "away":{
                        "sirens_on":true
                    }
                },
                {
                    "custom":{
                        "settings":[
                            {
                                "behaviors":{
                                    "forcedentry":"notify",
                                    "open":"notify",
                                    "prealert":"notify"
                                },
                                "endnode_id":"02--------"
                            },
                        {
                            "behaviors":{
                                "forcedentry":"ignore",
                                "open":"ignore",
                                "prealert":"ignore"
                            },
                            "endnode_id":"00--------"
                        },
                        {
                            "behaviors":{
                                "movement":"ignore"
                            },
                            "endnode_id":"02--------"
                        },
                        {
                            "behaviors":{
                                "tilt":"ignore",
                                "open":"ignore"
                            },
                            "endnode_id":"00--------"
                        }
                    ],
                    "sirens_on":false
                }
            }
        ]
    },
    "updates_available":false,
    "sensors":[
        {
            "status":"offline",
            "position_status":"unknown",
            "battery":{
                "state":"ok"
            },
            "ts_button":0,
            "friendly_name":"adm",
            "latest_version":"004800001025000001011200",
            "fw_version":"004800001025000001011200",
            "firmware_status":"up_to_date",
            "type":"ds02",
            "id":"00--------"    // sensor id
        },
        {
            "status":"online",
            "position_status":"open",
            "battery":{
                "state":"ok"
            },
            "ts_button":0,
            "friendly_name":"balkon",
            "latest_version":"004800001025000001011200",
            "fw_version":"004800001025000002011200",
            "firmware_status":"up_to_date",
            "type":"ws02",
            "id":"00--------"    // sensor id
        },
        {
            "status":"online",
            "battery":{
                "state":"ok"
            },
            "friendly_name":"przedpok\u00f3j",
            "latest_version":"00370000102500000100421400",
            "fw_version":"00370000102500000100421400",
            "firmware_status":"up_to_date",
            "type":"ps02",
            "id":"02--------"    // sensor id
        },
        {
            "status":"offline",
            "friendly_name":"siren",
            "latest_version":"00160000102500000001000701",
            "fw_version":"0016000010250000000100070d",
            "firmware_status":"up_to_date",
            "type":"is01",
            "id":"02--------"    // sensor id
        },
        {
            "status":"online",
            "position_status":"closed",
            "battery":{
                "state":"ok"
            },
            "ts_button":1429849177620,
            "friendly_name":"wej\u015bciowe",
            "latest_version":"004800001025000001011200",
            "fw_version":"004800001025000001011200",
            "firmware_status":"up_to_date",
            "type":"ds02",
            "id":"02--------"    // sensor id
        }
    ],
    "firmware_status":"up_to_date",
    "id":"EE------------------------------"    // basestation id
}
]
````

Response variants
-----------------
* door open
````
"position_status":"open"
````

* door closed
````
"position_status":"closed"
````

* probably open
````
"position_status":"probably_open"
````

* unknown position
````
"position_status":"unknown"
````

* low battery warning
````
"battery":{
    "state":"critical"
}
````

* sensor firmware update available
````
"firmware_status": "ready_to_install"
````

Issues
------
* there is no difference between ````endnodes```` and ````sensors```` node.