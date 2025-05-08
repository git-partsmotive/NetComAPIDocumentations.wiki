## `POST /Catalog/GetPartsByPartNumber`
Retrieve the list of available parts and filtration for a given part number. 

Please note that the data you'll be getting from this method will have no relation with the vehicle coverage.  
### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LineCode`: Code asigned for a Part Manufacturer and a Part type (optional)
- <span style="color:#569cd6">String</span> `PartNumber`
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (used when requesting pricing and stock from specific integrations)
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
Retrieve the list of available parts and filtration for a given part number sequence. 

Please note that the data you'll be getting from this method will have no relation with the vehicle coverage. This method should only be used when providing at least 5 characters as the parameter.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LineCode`: Code asign for a Part Manufacturer and a Parttype (optional)
- <span style="color:#569cd6">String</span> `PartNumber`
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (used when requesting pricing and stock from specific integrations)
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
Retrieve the list of available parts and filtration for a given product selection. 

Please note that the parts and the filtration are linked together using the "subApplicationID" property. It is up to you, the integrator, to build the dynamic relations between the available filters in order to narrow the search result as desired.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Year`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
- <span style="color:#4ec9ae">List</span> of `Selection`: 
    - <span style="color:#569cd6">String</span> `Manufacturer`: Part Manufacturer
    - <span style="color:#569cd6">String</span> `PartTerminology`: Part Type
    - <span style="color:#569cd6">String</span> `SubCategory`: Subcategory
    - <span style="color:#569cd6">String</span> `Category`: Category
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (used when requesting pricing and stock from specific integrations)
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
    ...
    ],
    "ShopID": 1,
    "CustomerID": "1--655f72ab09a44",
    "ForeignToken": "",
    "AgentID": "",
    "Token": {{Token}}
}
```

## `POST /Catalog/GetMergedPartsPricesAndFiltersForSubApplication`
Quite similar to the previous method above, this method also handles the sub-application filtration. In order to retrieve the list of values for the [Sub Application Filters], please refer to the following methods: (https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Sub%E2%80%90Applications-Filters#get-cataloggetsubapplicationfiltersbymodelmakeyear).

Please note that it is not required to provide a value for each and every filters listed below. Simply use the desired ones and the API act accordingly. 

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Year`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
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
- <span style="color:#569cd6">Integer</span> `ShopID`: Bypass ShopID connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `ForeignToken`: Bypass integration connection token (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `AgentID`: B2B Agent ID (used when requesting pricing and stock from specific integrations)
- <span style="color:#569cd6">String</span> `CustomerID`: Unique user id identifier (used when requesting pricing and stock from specific integrations)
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
        ...
    ],
    "SubModel": [],
    "BodyConfig": [],
    "BrakeConfig": [],
    "DriveType":[],
    "EngineConfig":[],
    "SpringType": [],
    "SteeringConfig": [],
    "TransmissionBaseConfig": [
        {
            "transmissionTypeName": "Transaxle",
            "transmissionControlTypeName": "Automatic",
            "transmissionNumSpeeds": "6"
        }
    ],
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

##POST /Catalog/GetPartByInterchangePartNumberAndBrandName
Retrieve a specific part and its pricing and fitment details using an interchange part number and brand name.
This method allows you to retrieve a matching part from the catalog, even if it's known under different branding or part numbers, and provides filtering and enriched part metadata.
Parameter

    <span style="color:#569cd6">String</span> Token: Token assigned to the user to access a Membership

    <span style="color:#569cd6">String</span> InterchangePartNumber: Interchange or cross-reference part number

    <span style="color:#569cd6">String</span> BrandName: Brand or manufacturer associated with the part

    <span style="color:#569cd6">String</span> ClientID: Optional ID identifying the client application

    <span style="color:#569cd6">String</span> ForeignToken: Optional external integration token

    <span style="color:#4ec9ae">List</span> of PriceRequestParameter: Optional pricing context (e.g., customer level, region)

    <span style="color:#569cd6">String</span> LanguageCode: ISO language code for localized descriptions

```
POST /Catalog/GetPartByInterchangePartNumberAndBrandName
Accept: application/json
Content-Type: application/json

{
  "Token": "{{TOKEN}}",
  "InterchangePartNumber": "12345X",
  "BrandName": "Bosch",
  "ClientID": "webapp-123",
  "ForeignToken": "",
  "PriceRequestParameter": [
    {
      "CustomerNumber": "123456",
      "Region": "US"
    }
  ],
  "LanguageCode": "en"
}
```
```
{
  "partsAndPrices": [
    {
      "partNumber": "12345X",
      "manufacturerName": "Bosch",
      "partType": "Brake Pad Set",
      "logoURL": "https://netcomstorage.com/logo/bosch.jpg",
      "companyInfos": [...],
      "fitsOn": [...],
      "partAttributes": [...],
      "warranty": "12 months",
      ...
    }
  ],
  "filters": [
    {
      "familyName": "Position",
      "condition": "BaseFilter",
      "detail": [
        {
          "attributes": [
            {
              "attributeName": "Position",
              "attributeValue": "Front"
            }
          ],
          "partCount": 5
        }
      ]
    }
  ],
  "partCount": 1,
  "pageCount": 1,
  "vehicleConfigFilters": {
    ...
  }
}
```