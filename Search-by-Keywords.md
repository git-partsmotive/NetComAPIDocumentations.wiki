## POST /SmartBar/GetSearchContextFromKeyword
Retrieves contextual search results based on a given keyword.
This endpoint analyzes the keyword and identifies relevant manufacturers, part types, and parts.
It is used internally by the Smart Search Bar to provide search suggestions and part lookup results.


### 🔧 Parameters
|Name |Type |Description |
|---|---|---|
|`Keyword`|`String`|The search query (part number, model name, manufacturer name, or free keyword).|
|`ShopID`|`Integer`| Bypass ShopID connection token (used when requesting pricing and stock from specific integrations)|
|`ForeignToken`|`String`| Bypass integration connection token (used when requesting pricing and stock from specific integrations)|
|`AgentID`|`String`| B2B Agent ID (used when requesting pricing and stock from specific integrations)|
|`CustomerID`|`String`| Unique user id identifier (used when requesting pricing and stock from specific integrations)|

### 🔍 Use Case 1 — Search by Part Number

This example demonstrates how to search for a specific part number.
When a part number is found, the response includes the matching part details and metadata.

```shell
curl --location 'netcomapi.com/SmartBar/GetSearchContextFromKeyword' \
--header 'Content-Type: application/json' \
--data '{
    "Keyword": "PR12085",
    "CustomerID": "1--63b6e9bf3908c",
    "Token": "{{TOKEN}}",
}'
```
#### ✅ Example Response
```json
{
    "manufacturerPartTypesInfos": [],
    "termsFound": [
        {
            "terms": [
                "PR12085"
            ],
            "entriesFound": [
                {
                    "cacheValue": "PR12085",
                    "cacheSearchValue": "pr12085",
                    "cacheType": 5,
                    "cacheTypeName": "PartNumber"
                }
            ],
            "exactFit": true
        },
        {
            "terms": [
                "PR12085"
            ],
            "entriesFound": [
                {
                    "cacheValue": "PR12085",
                    "cacheSearchValue": "PR12085",
                    "cacheType": 6,
                    "cacheTypeName": "NonApplicativeKeyWord"
                }
            ],
            "exactFit": true
        }
    ],
    "partResult": {
        "partCount": 1,
        "partsAndPrices": [
            {
                "lineID": 1,
                "supplierCode": null,
                "lineCode": null,
                "partNumber": "PR12085",
                "make": null,
                "model": null,
                "year": 0,
                "fitsOn": [],
                "companyInfos": [],
                "providerInfos": [],
                "subApplicationIDs": [],
                "partSubApplication": {
                    "basePartSubApplication": null,
                    "asset": null,
                    "bedConfig": null,
                    "bodyConfig": null,
                    "brakeConfig": null,
                    "driveTypeConfig": null,
                    "engineConfig": null,
                    "fuelDeliveryConfig": null,
                    "ignitionConfig": null,
                    "note": null,
                    "position": null,
                    "qualifiers": null,
                    "region": null,
                    "springConfig": null,
                    "steeringConfig": null,
                    "subModel": null,
                    "transmissionConfig": null,
                    "wheelBaseConfig": null
                },
                "partSubApplications": [],
                "waranty": null,
                "vehicleIds": null,
                "partDescriptions": null,
                "alternateLineCode": null,
                "partType": "Disc Brake Rotor",
                "mfrLabel": "Prologix Coated Rotor",
                "manufacturerName": "Agna Brakes",
                "note": null,
                "qualText": null,
                "logoURL": "https://netcomstorage.com/storage/logo/agnabrakes.jpg",
                "noteLang": null,
                "subApplicationID": 1000001,
                "catalogSortOrder": null,
                "subLineCode": null,
                "regionName": null,
                "qty": 0,
                "displayOrder": null,
                "partUrls": [
                    "https://netcomstorage.com/images/netcom/medium/agna brakes/cr12085-ang-p04.webp",
                    "https://netcomstorage.com/images/netcom/medium/agna brakes/cr12085-bot-p01.webp",
                    "https://netcomstorage.com/images/netcom/medium/agna brakes/cr12085-top-p01.webp"
                ],
                "partThumbnail": "https://netcomstorage.com/images/netcom/medium/agna brakes/cr12085-ang-p04.webp",
                "position": null,
                "engLiter": null,
                "engCC": null,
                "engcid": null,
                "engCylinders": null,
                "engBlockType": null,
                "engBoreIn": null,
                "engBoreMetric": null,
                "engStrokeIn": null,
                "engStrokeMetric": null,
                "subModelName": null,
                "assetItemOrder": 0,
                "assetName": null,
                "assetItemRef": null,
                "assetPath": null,
                "attributes": [],
                "tireInfos": [],
                "wheelInfos": [],
                "springAttributes": []
            }
        ],
        "criterias": {
            "bedConfigs": [],
            "bodyMfrConfig": [],
            "bodyStyleConfig": [],
            "brakeConfigs": [],
            "driveTypes": [],
            "engineConfigs": [],
            "engineLegacy": null,
            "positions": [],
            "springTypeConfigs": [],
            "steeringConfigs": [],
            "subModels": [],
            "transmissionConfigs": [],
            "vehicleTypes": null,
            "wheelbaseConfigs": []
        }
    }
}
```

#### 💡 Notes

- This use case is ideal for direct part lookups (e.g., "PR12085", "12345A", etc.).
- When an exact match is found, the exactFit flag is set to true.
- `partResult.partsAndPrices` includes enriched data like manufacturer, type, media URLs, price and inventories.

### 🔍 Use Case 2 — Search by Keywords

When searching by descriptive terms (e.g., “Civic brake pads”),
the API attempts to identify manufacturers, vehicle models, and part types related to the terms.

```shell
curl --location 'netcomapi.com/SmartBar/GetSearchContextFromKeyword' \
--header 'Content-Type: application/json' \
--data '{
    "Keyword": "Civic brake pads",
    "CustomerID": "1--63b6e9bf3908c",
    "Token": "{{TOKEN}}",
}'
```
#### ✅ Example Response
```json
{
    "manufacturerPartTypesInfos": [
        {
            "categoryName": "Accessories",
            "subCategoryName": "Functional Fluid, Lubricant, Grease (including Additives)",
            "partTypeName": "Brake Fluid",
            "manufacturerName": "Wagner Brake",
            "manufacturerLogo": "https://netcomstorage.com/storage/logo/wagnerbrake.jpg",
            "partTypeImage": "https://netcomstorage.com/images/netcom/medium/no-image.webp",
            "haveApplicativeData": false,
            "haveNonApplicativeData": true
        },
        [ ... ]
    ],
    "termsFound": [
        {
            "terms": [
                "Civic"
            ],
            "entriesFound": [
                {
                    "cacheValue": "Civic",
                    "cacheSearchValue": "civic",
                    "cacheType": 1,
                    "cacheTypeName": "Model"
                }
            ],
            "exactFit": true
        },
        {
            "terms": [
                "brake"
            ],
            "entriesFound": [
                {
                    "cacheValue": "Brake Cleaner",
                    "cacheSearchValue": "brakecleaner",
                    "cacheType": 3,
                    "cacheTypeName": "PartType"
                },
                [ ... ]
            ],
            "exactFit": false
        },
        {
            "terms": [
                "pads"
            ],
            "entriesFound": [
                {
                    "cacheValue": "pads",
                    "cacheSearchValue": "pads",
                    "cacheType": 6,
                    "cacheTypeName": "NonApplicativeKeyWord"
                }
            ],
            "exactFit": true
        }
    ],
    "partResult": {
        "partCount": 0,
        "partsAndPrices": [],
        "criterias": {
            "bedConfigs": [],
            "bodyMfrConfig": [],
            "bodyStyleConfig": [],
            "brakeConfigs": [],
            "driveTypes": [],
            "engineConfigs": [],
            "engineLegacy": null,
            "positions": [],
            "springTypeConfigs": [],
            "steeringConfigs": [],
            "subModels": [],
            "transmissionConfigs": [],
            "vehicleTypes": null,
            "wheelbaseConfigs": []
        }
    }
}
```

#### ⚠️ Important Notes
> **Semantic Limitation:**\
> When searching by descriptive text or multiple terms, the API performs a syntactic match rather than a semantic one.\
> This means the response might include broader or extra manufacturer/part type results than expected.\
> Future versions of the API may include semantic search enhancements.

### 🧩 Typical Use Cases

|Scenario	|Example	 |Description|
|---- |-----| --- |
|Direct part number lookup | `PR12085` | Returns a single matching part with pricing and stock info. |
|Vehicle + part type search | `Civic brake pads` | Returns matching manufacturers and categories related to the vehicle and part type. |
|Manufacturer search | `Wagner rotors` | Returns parts associated with the specified manufacturer and type. |
|Generic keyword search | `brake fluid` | Returns all part types and brands matching the description. |


### 🧠 What’s Next?

Depending on the type of search, the next steps may vary:

- Part Number Search:\
When the keyword matches a part number, the method provides enough information to display the product in the [Search Result](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Search-Result) UI and allow the user to add it directly to the cart.

- Vehicle Information Search:\
When the keyword refers to a vehicle, you may need to perform additional API calls to let the user complete their selection for the vehicle’s [Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Vehicle-Lookup-%E2%94%80-Get-Years), [Make](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Vehicle-Lookup-%E2%94%80-Get-Makes) and [Model](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Vehicle-Lookup-%E2%94%80-Get-Models).

- Manufacturer or Generic Keyword Search:\
In cases where the search targets a manufacturer name or a generic part type, the response contains enough data to display a product listing similar to the [Product Selection](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Product-Selection) UI.