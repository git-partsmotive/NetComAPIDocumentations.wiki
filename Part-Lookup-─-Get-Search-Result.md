## `POST /Catalog/GetPartsByPartNumber`
Extract a list of all the Parts and filters by Part Number. This method doesn't support applicative data.

All filter or part informations relative to vehicule attributs will not be return.
### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LineCode`: Code asign for a Part Manufacturer and a Parttype (optional)
- <span style="color:#569cd6">String</span> `PartNumber`
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (Used when requesting price from integration)
### Usage
``` http
POST /Catalog/GetPartsByPartNumber
	Accept: application/json
	Content-Type: application/json
{
    "LineCode": "",
    "PartNumber": "wl10010",
    "ShopID": 1,
    "CustomerID": "1--655f72ab09a44",
    "ForeignToken": "",
    "Token": {{TOKEN}}
}
```

## `POST /Catalog/GetPartsByPartNumberContains`
Extract a list of all the Parts and filters by Part Number. This method doesn't support applicative data.

All filter or part informations relative to vehicule attributs will not be return.

We do not recommend this method for searches less than 5 characters long.
### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LineCode`: Code asign for a Part Manufacturer and a Parttype (optional)
- <span style="color:#569cd6">String</span> `PartNumber`
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (Used when requesting price from specifics integration)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (Used when requesting price from integration)
### Usage
``` http
POST /Catalog/GetPartsByPartNumberContains
	Accept: application/json
	Content-Type: application/json
{
    "LineCode": "",
    "PartNumber": "wl10010",
    "ShopID": 1,
    "CustomerID": "1--655f72ab09a44",
    "ForeignToken": "",
    "Token": {{TOKEN}}
}
```
## `POST /Catalog/GetMergedPartsPricesAndFilters`
Extract a list of all the Parts and filters matching your search parameters. 

Parts and filters are linked by the "subApplicationID" property. It is up to the integrator to be able to write the necessary code to be able to dynamically filter the parts according to this property.

### Parameter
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
### Usage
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

## `POST /Catalog/GetMergedPartsPricesAndFiltersForSubApplication`
Similar to the previous method and include the sub-application filter. You can get the information to fill the filter with the [Sub Application Filter](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Sub%E2%80%90Applications-Filters#get-cataloggetsubapplicationfiltersbymodelmakeyear) method.

Please, note that every values of the filters is not required. 

### Parameter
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
### Usage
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

### Response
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