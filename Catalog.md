## Introduction
The NetCom web API was developed to facilitate exchanges between a Wordpress infrastructure serving as a user interface and the server powered by a .Net application which takes care of business logic. This approach was designed so that if a technology change were to occur at the user interface level, the business logic and relationships with data would not be refactored.

## Points d'accès (Endpoints)
The API is made public by requesting the web service via the url https://netcomapi.com/. This URL is protected by a firewall to limit access to authorized access. If you wish to use this functionality, you will need to send us a static IP to be able to consult the web API without problem.
***
### Get Vehicle Years List
#### `GET /Catalog/GetYears`
Made a request to extract all the vehicle years for the activated catalog.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
##### Usage
``` http
GET /Catalog/GetYears?Token={YOUR_TOKEN}
```

#### `GET /Catalog/GetYearsByMake`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Make.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Make
##### Usage
``` http
GET /Catalog/GetYearsByMake?Token={TOKEN}&make={MAKE}
```

#### `GET /Catalog/GetYearsByModel`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
##### Usage
``` http
GET /Catalog/GetYearsByModel?Token={TOKEN}&model={MODEL}
```

#### `GET /Catalog/GetYearsByMakeAndModel`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Make
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
##### Usage
``` http
GET /Catalog/GetYearsByMakeAndModel?Token={TOKEN}&make={MAKE}&model={MODEL}
```
##### Response
``` json
[
    {
        "yearID": 2015
    }
]
```
***
### Get Vehicle Makes List
#### `GET /Catalog/GetMakes`
Made a request to extract all the vehicle manufacturer for the activated catalog.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
##### Usage
``` http
GET /Catalog/GetMakes?Token={YOUR_TOKEN}
```

#### `GET /Catalog/GetMakesByYear`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Year.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
##### Usage
``` http
GET /Catalog/GetMakesByYear?Token={TOKEN}&year={Year}
```

#### `GET /Catalog/GetMakesByModel`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Model.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
##### Usage
``` http
GET /Catalog/GetMakesByModel?Token={TOKEN}&model={MODEL}
```

#### `GET /Catalog/GetMakesByYearAndModel`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Make
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
##### Usage
``` http
GET /Catalog/GetMakesByYearAndModel?Token={TOKEN}&year={YEAR}&model={MODEL}
```
##### Response
``` json
[
    {
        "makeName": "Acura"
    },
]
```
***
### Get Vehicle Models List
#### `GET /Catalog/GetModels`
Made a request to extract all the vehicle models for the activated catalog.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
##### Usage
``` http
GET /Catalog/GetModels?Token={YOUR_TOKEN}
```

#### `GET /Catalog/GetModelsByYear`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Year.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
##### Usage
``` http
GET /Catalog/GetModelsByYear?Token={TOKEN}&year={Year}
```

#### `GET /Catalog/GetModelsByMake`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Manufacturer.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
##### Usage
``` http
GET /Catalog/GetModelsByMake?Token={TOKEN}&model={MODEL}
```

#### `GET /Catalog/GetModelsByMakeAndYear`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Make
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
##### Usage
``` http
GET /Catalog/GetModelsByMakeAndYear?Token={TOKEN}&make={MAKE}&model={MODEL}
```
##### Response
``` json
[
    {
        "modelName": "Accord"
    },
]
```
***
### Get Vehicle Sub-Applications Filters
#### `GET /Catalog/GetSubApplicationFiltersByModelMakeYear`
Made a request to guet a list of sub application vehicle properties.

Unlike the year/make/model method, this method returns all submodel filters previously saved in the membership configuration depending on the order and its activation state. This also involves manual processing for filtering the aftermath. 

In the response example below made on a 2010 Honda Civic, the response return contains 3 distinct option fields: `SubModel`, `EngineConfig` and `SpringType`. If in the `SubModel` selector, a user chooses an option with the property `vehicleIDs`: `1` and `7`, it will be necessary to remove the option which does not includes the corresponding value in `EngineConfig` and `SpringType` to ensure ideal comfort and avoid impossible combinations.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `YearID`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
##### Usage
``` http
GET /Catalog/GetSubApplicationFiltersByModelMakeYear?Model={MODEL}&Make={MAKE}&YearID={YEARID}&Token={TOKEN}
```

##### Response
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
***
### Retrieve the category tree
#### `GET /Catalog/GetCategoriesSubCategoriesPartTypesManufacturerByApplication`
Retrieves a complete list of all possible combinations of category, subcategory, part type and manufacturer based on the AIA and PCDB structure based on a given vehicle.

It is the responsibility of the integrator to reconstruct the tree as desired.

Category > Subcategory > PartType > Manufacturer

Manufacturer > PartType

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
##### Usage
``` http
GET /Catalog/GetCategoriesSubCategoriesPartTypesManufacturerByApplication?Token={TOKEN}&make={MAKE}&model={MODEL}&year={YEAR}
```

##### Response
``` json
[
    ...
    {
        "manufacturer": "Eibach Springs",
        "category": "Suspension",
        "subCategory": "Alignment",
        "partTerminology": "Alignment Cam Bolt Kit",
        "logoURL": "https://netcomstorage.com/storage/logo/eibachsprings.jpg"
    },
    ...
]
```

#### `GET /Catalog/GetAllStep2`
The query is similar to the precedant query, but giving more flexibility.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
- <span style="color:#4ec9ae">Enum</span> [`True` or `False`] `ShowNA`: Display or not the Non-Applicative Part Types.
##### Usage
``` http
GET /Catalog/GetAllStep2?Make={MAKE}&Model={MODEL}&Year={YEAR}&ShowNA={SHOWNA}&Token={TOKEN}
```

##### Response
``` json
[
    ...
    {
        "manufacturer": "Covercraft",
        "category": "Accessories",
        "subCategory": "Appearance Products",
        "partTerminology": "Car Cover",
        "logoURL": "https:\/\/netcomstorage.com\/storage\/logo\/covercraft.jpg",
        "type": "Applicative"
    },
    ...
]
```
***
### Search for parts
#### `POST /Catalog/GetMergedPartsPricesAndFilters`
Extract a list of all the Parts and filters matching your search parameters. 

Parts and filters are linked by the "subApplicationID" property. It is up to the integrator to be able to write the necessary code to be able to dynamically filter the parts according to this property.

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Year`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
- <span style="color:#4ec9ae">List</span> of `Selection`: 
    - <span style="color:#569cd6">String</span> `Manufacturer`: Part Manufacturer
    - <span style="color:#569cd6">String</span> `PartTerminology`: Part Type
    - <span style="color:#569cd6">String</span> `SubCategory`: Subcategory
    - <span style="color:#569cd6">String</span> `Category`: Category
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (Used when requesting price from integration)
##### Usage
``` http
POST http://172.16.3.6/Catalog/GetMergedPartsPricesAndFilters
	Accept: application/json
	Content-Type: application/json
{
    "Make": "Acura",
    "Model": "MDX",
    "Year": 2010,
    "Selection": [
        {
            "Manufacturer": "ACDelco",
            "PartTerminology": "Disc Brake Pad Set",
            "SubCategory": "Disc Pads and Brake Shoes",
            "Category": "Brake",
            "isNA": ""
        }
    ],
    "ShopID": 1,
    "CustomerID": "1--655f72ab09a44",
    "ForeignToken": "",
    "AgentID": "",
    "Token": {{Token}}
}
```

#### `POST /Catalog/GetMergedPartsPricesAndFiltersForSubApplication`
Similar to the previous method and include the sub-application filter. You can get the information to fill the filter with the [Sub Application Filter](#get-vehicle-sub-applications-filters) method.

Please, note that every values of the filters is not required. 

##### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Year`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
- <span style="color:#4ec9ae">List</span> of `Selection`: 
    - <span style="color:#569cd6">String</span> `Manufacturer`: Part Manufacturer
    - <span style="color:#569cd6">String</span> `PartTerminology`: Part Type
    - <span style="color:#569cd6">String</span> `SubCategory`: Subcategory
    - <span style="color:#569cd6">String</span> `Category`: Category
- <span style="color:#4ec9ae">List</span> of `SubModel`: 
    - <span style="color:#569cd6">String</span> SubModelName
- <span style="color:#4ec9ae">List</span> of `BodyConfig`: 
    - <span style="color:#569cd6">String</span> BodyNumDoors
    - <span style="color:#569cd6">String</span> BodyTypeName
    - <span style="color:#569cd6">String</span> BedTypeName
    - <span style="color:#569cd6">String</span> BedLengthMetric
    - <span style="color:#569cd6">String</span> WheelBase
    - <span style="color:#569cd6">String</span> WheelBaseMetric
- <span style="color:#4ec9ae">List</span> of `BrakeConfig`: 
    - <span style="color:#569cd6">String</span> FrontBrakeTypeName
    - <span style="color:#569cd6">String</span> RearBrakeTypeName
    - <span style="color:#569cd6">String</span> BrakeABSName
    - <span style="color:#569cd6">String</span> BrakeSystemName
- <span style="color:#4ec9ae">List</span> of `DriveType`: 
    - <span style="color:#569cd6">String</span> DriveTypeName
- <span style="color:#4ec9ae">List</span> of `EngineConfig`: 
    - <span style="color:#569cd6">String</span> CC
    - <span style="color:#569cd6">String</span> Liter
    - <span style="color:#569cd6">String</span> CID
    - <span style="color:#569cd6">String</span> Cylinders
    - <span style="color:#569cd6">String</span> BlockType
    - <span style="color:#569cd6">String</span> EngBoreIn
    - <span style="color:#569cd6">String</span> EngBoreMetric
    - <span style="color:#569cd6">String</span> EngStrokeIn
    - <span style="color:#569cd6">String</span> EngStrokeMetric
    - <span style="color:#569cd6">String</span> Aspiration
    - <span style="color:#569cd6">String</span> CylinderHeadType
    - <span style="color:#569cd6">String</span> EngineDesignation
    - <span style="color:#569cd6">String</span> EngineVersion
    - <span style="color:#569cd6">String</span> EngineVIN
    - <span style="color:#569cd6">String</span> ValvesPerEngine
    - <span style="color:#569cd6">String</span> MfrName
    - <span style="color:#569cd6">String</span> FuelDeliveryTypeName
    - <span style="color:#569cd6">String</span> FuelDeliverySubTypeName
    - <span style="color:#569cd6">String</span> FuelSystemControlTypeName
    - <span style="color:#569cd6">String</span> FuelSystemDesignName
- <span style="color:#4ec9ae">List</span> of `SpringType`: 
    - <span style="color:#569cd6">String</span> FrontSpringTypeName
    - <span style="color:#569cd6">String</span> RearSpringTypeName
- <span style="color:#4ec9ae">List</span> of `SteeringConfig`: 
    - <span style="color:#569cd6">String</span> SteeringTypeName
    - <span style="color:#569cd6">String</span> SteeringSystemName
- <span style="color:#4ec9ae">List</span> of `TransmissionBaseConfig`: 
    - <span style="color:#569cd6">String</span> TransmissionMfrCode
    - <span style="color:#569cd6">String</span> MfrName
    - <span style="color:#569cd6">String</span> ElecControlled
    - <span style="color:#569cd6">String</span> TransmissionNumSpeeds
    - <span style="color:#569cd6">String</span> TransmissionControlTypeName
    - <span style="color:#569cd6">String</span> TransmissionTypeName
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (Used when requesting price from integration)
##### Usage
``` http
POST http://172.16.3.6/Catalog/GetMergedPartsPricesAndFiltersForSubApplication
	Accept: application/json
	Content-Type: application/json
{
    "Make": "Acura",
    "Model": "MDX",
    "Year": 2010,
    "Selection": [
        {
            "Manufacturer": "ACDelco",
            "PartTerminology": "Disc Brake Pad Set",
            "SubCategory": "Disc Pads and Brake Shoes",
            "Category": "Brake",
            "isNA": ""
        }
    ],
    "SubModel": [
        {
            "SubModelName" : "XL"
        }
    ],
    "BodyConfig": [
        {
            "BodyNumDoors": "4",
            "BodyTypeName" : "Crew Cab Pickup"
        }
    ],
    "BrakeConfig": [],
    "DriveType":[],
    "EngineConfig":[],
    "SpringType": [],
    "SteeringConfig": [],
    "TransmissionBaseConfig": [],
    "ShopID": 1,
    "CustomerID": "1--655f72ab09a44",
    "ForeignToken": "",
    "AgentID": "",
    "Token": {{Token}}
}
```

##### Response
``` json
{
    "partsAndPrices": [
        {
            "lineCode": null,
            "companyInfos": [
                {
                    "source": "Pricing Source Name",
                    "lineCode": "BRPADBCD",
                    "productCode": "085-1816",
                    "description": "Pricing Description",
                    "inventoryInfos": [
                        {
                            "locationID": 2,
                            "locationCode": null,
                            "locationName": "Location Name",
                            "qty": 1,
                            "discontinued": false,
                            "isStocked": false,
                            "stockingStatus": null,
                            "stockingStatusCode": "",
                            "isInStock": true,
                            "priority": null
                        }
                    ],
                    "pricingInfos": [
                        {
                            "priceLevelCode": null,
                            "pricelevelName": "Price",
                            "price": 26.06
                        }
                    ],
                    "netPrice": 59.95,
                    "listPrice": null,
                    "corePrice": 0,
                    "promoPrice": null,
                    "costPrice": null,
                    "lastUpdate": "Live",
                    "isOverWeightOrOverSized": false,
                    "freightCharges": false,
                    "lineID": 55,
                    "alternateNumbers": null,
                    "connectionLabel": "Label",
                    "ottoIdentifier": "50",
                    "environmentalFees": 0,
                    "brandName": null,
                    "regularSellingPrice": null,
                    "qtyStep": 1
                }
            ],
            "providerInfos": [],
            "partNumber": "085-1816",
            "partType": "Disc Brake Pad Set",
            "mfrLabel": null,
            "manufacturerName": "BeckArnley",
            "note": "ASM; Ceramic",
            "qualText": "",
            "logoURL": "https:\/\/netcomstorage.com\/storage\/logo\/beckarnley.jpg",
            "noteLang": "en",
            "subApplicationIDs": [
                1000000
            ],
            "fitsOn": [
                {
                    "subApplicationID": 1000000,
                    "attributeFamilies": []
                }
            ],
            "catalogSortOrder": 0,
            "supplierCode": null,
            "regionName": null,
            "qty": 1,
            "displayOrder": 0,
            "partUrls": [
                "https:\/\/netcomstorage.com\/images\/netcom\/medium?url=HTTP:\/\/WWW.BECKCATALOG.COM\/"
            ],
            "position": "Front",
            "assetItemOrder": null,
            "assetName": null,
            "assetItemRef": null,
            "assetPath": null,
            "partAttributes": [],
            "tireInfos": [],
            "wheelInfos": [],
            "partThumbnail": "https:\/\/netcomstorage.com\/images\/netcom\/medium?url=HTTP:\/\/WWW.BECKCATALOG.COM\/",
            "make": "Acura",
            "model": "MDX",
            "year": 2010,
            "warranty": null,
            "vehicleIds": null,
            "partDescriptions": {
                "title": null,
                "mainDescription": null,
                "featureAndBenefits": []
            },
            "springAttributes": []
        },
        ...
    ],
    "filters": [
        {
            "familyName": "Brand",
            "condition": "BaseFilter",
            "detail": [
                {
                    "subApplicationID": [
                        1000017,
                        1000018,
                        1000019,
                        1000020,
                        1000021
                    ],
                    "partCount": 5,
                    "checked": false,
                    "attributes": [
                        {
                            "attributeName": "Brand",
                            "attributeValue": "ACDelco"
                        }
                    ]
                },
                ...
            ]
        }
        ...
    ]
}
```