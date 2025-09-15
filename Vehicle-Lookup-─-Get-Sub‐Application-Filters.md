## `GET /Catalog/GetSubApplicationFiltersByModelMakeYear`
Retrieve a list of available vehicle configurations for a given combination of year, make and model (a vehicle).

Unlike the regular methods used to select a vehicle (Get Years, Get Makes and Get Models), this method returns all distinct configurations according to the way it has been set-up for the membership. It is up the the membership to decide which set of vehicle configurations is relevant and must be involved in the vehicle identification process.   

In the response below there are three vehicle configurations available for a given 2010 Honda Civic: the `SubModel`, the `EngineConfig` and the `SpringType`. In order to build the relations between all three and allow filtration in Step 1, the integrator must use the VehicleIDs as the link between the available vehicle configurations. Per example, only the `SpringType` with the value [U/K] will match the `SubModel` with the value [EX-L], because of the given VehicleIDS value [16].   

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `YearID`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
### Usage
``` http
GET /Catalog/GetSubApplicationFiltersByModelMakeYear?Model={MODEL}&Make={MAKE}&YearID={YEARID}&Token={TOKEN}
```

### Response
``` json
{
    "subApplication": [
        {
            "name": "SubModel",
            "priority": 1,
            "options": [
                {
                    "subModelName": "DX",
                    "vehicleIDs": [
                        1,
                        7
                    ],
                    "label": "DX",
                    "regionNames": [
                        "United States",
                        "Canada"
                    ]
                },
                {
                    "subModelName": "DX-G",
                    "vehicleIDs": [
                        9
                    ],
                    "label": "DX-G",
                    "regionNames": [
                        "Canada"
                    ]
                },
                {
                    "subModelName": "EX",
                    "vehicleIDs": [
                        2,
                        8
                    ],
                    "label": "EX",
                    "regionNames": [
                        "United States",
                        "Canada"
                    ]
                },
                {
                    "subModelName": "EX-L",
                    "vehicleIDs": [
                        16,
                        18,
                        19
                    ],
                    "label": "EX-L",
                    "regionNames": [
                        "Mexico",
                        "United States",
                        "Canada"
                    ]
                },
                {
                    "subModelName": "GX",
                    "vehicleIDs": [
                        3
                    ],
                    "label": "GX",
                    "regionNames": [
                        "United States"
                    ]
                },
                {
                    "subModelName": "Hybrid",
                    "vehicleIDs": [
                        4,
                        10,
                        20
                    ],
                    "label": "Hybrid",
                    "regionNames": [
                        "United States",
                        "Canada",
                        "Mexico"
                    ]
                },
                {
                    "subModelName": "Hybrid-L",
                    "vehicleIDs": [
                        14,
                        15
                    ],
                    "label": "Hybrid-L",
                    "regionNames": [
                        "Canada",
                        "United States"
                    ]
                },
                {
                    "subModelName": "LX",
                    "vehicleIDs": [
                        5,
                        11
                    ],
                    "label": "LX",
                    "regionNames": [
                        "United States",
                        "Canada"
                    ]
                },
                {
                    "subModelName": "LX-S",
                    "vehicleIDs": [
                        17
                    ],
                    "label": "LX-S",
                    "regionNames": [
                        "United States"
                    ]
                },
                {
                    "subModelName": "Si",
                    "vehicleIDs": [
                        6,
                        12,
                        21
                    ],
                    "label": "Si",
                    "regionNames": [
                        "United States",
                        "Canada",
                        "Mexico"
                    ]
                },
                {
                    "subModelName": "Sport",
                    "vehicleIDs": [
                        13
                    ],
                    "label": "Sport",
                    "regionNames": [
                        "Canada"
                    ]
                }
            ]
        },
        {
            "name": "EngineConfig",
            "priority": 2,
            "options": [
                {
                    "cc": "1339",
                    "liter": "1.3",
                    "cid": "-",
                    "cylinders": "4",
                    "blockType": "L",
                    "engBoreIn": "2.87",
                    "engBoreMetric": "73.0",
                    "engStrokeIn": "3.15",
                    "engStrokeMetric": "80.0",
                    "aspiration": "Naturally Aspirated",
                    "cylinderHeadType": "SOHC",
                    "engineDesignation": "LDA2",
                    "engineVersion": "VTEC",
                    "engineVIN": "-",
                    "valvesPerEngine": "8",
                    "mfrName": "Honda",
                    "fuelDeliveryTypeName": "FI",
                    "fuelDeliverySubTypeName": "MFI",
                    "fuelSystemControlTypeName": "Electronic",
                    "fuelSystemDesignName": "PGM-FI",
                    "vehicleIDs": [
                        14,
                        15,
                        20,
                        10,
                        4
                    ],
                    "label": "L4 1.3L VIN [-]",
                    "regionNames": [
                        "Canada",
                        "United States",
                        "Mexico"
                    ]
                },
                {
                    "cc": "1799",
                    "liter": "1.8",
                    "cid": "-",
                    "cylinders": "4",
                    "blockType": "L",
                    "engBoreIn": "3.19",
                    "engBoreMetric": "81.0",
                    "engStrokeIn": "3.44",
                    "engStrokeMetric": "87.3",
                    "aspiration": "Naturally Aspirated",
                    "cylinderHeadType": "SOHC",
                    "engineDesignation": "R18A1",
                    "engineVersion": "i-VTEC",
                    "engineVIN": "-",
                    "valvesPerEngine": "16",
                    "mfrName": "Honda",
                    "fuelDeliveryTypeName": "FI",
                    "fuelDeliverySubTypeName": "MFI",
                    "fuelSystemControlTypeName": "Electronic",
                    "fuelSystemDesignName": "PGM-FI",
                    "vehicleIDs": [
                        13,
                        16,
                        17,
                        18,
                        19,
                        11,
                        9,
                        8,
                        7,
                        5,
                        2,
                        1
                    ],
                    "label": "L4 1.8L VIN [-] R18A1 i-VTEC Injection:PGM-FI FI Electronic",
                    "regionNames": [
                        "Canada",
                        "Mexico",
                        "United States"
                    ]
                },
                {
                    "cc": "1799",
                    "liter": "1.8",
                    "cid": "-",
                    "cylinders": "4",
                    "blockType": "L",
                    "engBoreIn": "3.19",
                    "engBoreMetric": "81.0",
                    "engStrokeIn": "3.44",
                    "engStrokeMetric": "87.3",
                    "aspiration": "Naturally Aspirated",
                    "cylinderHeadType": "SOHC",
                    "engineDesignation": "R18A1-62",
                    "engineVersion": "N/A",
                    "engineVIN": "-",
                    "valvesPerEngine": "16",
                    "mfrName": "Honda",
                    "fuelDeliveryTypeName": "FI",
                    "fuelDeliverySubTypeName": "MPI",
                    "fuelSystemControlTypeName": "N/A",
                    "fuelSystemDesignName": "N/A",
                    "vehicleIDs": [
                        16
                    ],
                    "label": "L4 1.8L VIN [-] R18A1-62 Injection: FI ",
                    "regionNames": [
                        "Mexico"
                    ]
                },
                {
                    "cc": "1799",
                    "liter": "1.8",
                    "cid": "-",
                    "cylinders": "4",
                    "blockType": "L",
                    "engBoreIn": "3.19",
                    "engBoreMetric": "81.0",
                    "engStrokeIn": "3.44",
                    "engStrokeMetric": "87.3",
                    "aspiration": "Naturally Aspirated",
                    "cylinderHeadType": "SOHC",
                    "engineDesignation": "R18A4",
                    "engineVersion": "i-VTEC",
                    "engineVIN": "-",
                    "valvesPerEngine": "16",
                    "mfrName": "Honda",
                    "fuelDeliveryTypeName": "FI",
                    "fuelDeliverySubTypeName": "MFI",
                    "fuelSystemControlTypeName": "Electronic",
                    "fuelSystemDesignName": "PGM-FI",
                    "vehicleIDs": [
                        3
                    ],
                    "label": "L4 1.8L VIN [-] R18A4 i-VTEC Injection:PGM-FI FI Electronic",
                    "regionNames": [
                        "United States"
                    ]
                },
                {
                    "cc": "1998",
                    "liter": "2.0",
                    "cid": "122",
                    "cylinders": "4",
                    "blockType": "L",
                    "engBoreIn": "3.39",
                    "engBoreMetric": "86.0",
                    "engStrokeIn": "3.39",
                    "engStrokeMetric": "86.0",
                    "aspiration": "Naturally Aspirated",
                    "cylinderHeadType": "DOHC",
                    "engineDesignation": "K20Z3",
                    "engineVersion": "i-VTEC",
                    "engineVIN": "-",
                    "valvesPerEngine": "16",
                    "mfrName": "Honda",
                    "fuelDeliveryTypeName": "FI",
                    "fuelDeliverySubTypeName": "MFI",
                    "fuelSystemControlTypeName": "Electronic",
                    "fuelSystemDesignName": "PGM-FI",
                    "vehicleIDs": [
                        21,
                        12,
                        6
                    ],
                    "label": "L4 2.0L VIN [-]",
                    "regionNames": [
                        "Mexico",
                        "Canada",
                        "United States"
                    ]
                }
            ]
        },
        {
            "name": "SpringType",
            "priority": 3,
            "options": [
                {
                    "frontSpringTypeName": "Coil",
                    "rearSpringTypeName": "Coil",
                    "vehicleIDs": [
                        1,
                        2,
                        3,
                        4,
                        5,
                        6,
                        7,
                        8,
                        9,
                        10,
                        11,
                        12,
                        13,
                        14,
                        15,
                        17,
                        18,
                        19,
                        20,
                        21
                    ],
                    "label": "Coil",
                    "regionNames": [
                        "United States",
                        "Canada",
                        "Mexico"
                    ]
                },
                {
                    "frontSpringTypeName": "U/K",
                    "rearSpringTypeName": "U/K",
                    "vehicleIDs": [
                        16
                    ],
                    "label": "U/K",
                    "regionNames": [
                        "Mexico"
                    ]
                }
            ]
        }
    ]
}
```
## What comes next?
[Make a search using the search filters](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Search-Result#post-cataloggetmergedpartspricesandfiltersforsubapplication)