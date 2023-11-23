
## `POST /Catalog/GetPartInfos`
Extract the parts informations from the Aces and PIES Database. This call is normaly use to create a product file page.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `ManufacturerName`
- <span style="color:#569cd6">String</span> `PartTypeName`
- <span style="color:#569cd6">String</span> `PartNumber`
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
    "ManufacturerName": "Bremsen",
    "PartTypeName": "Disc Brake Pad Set",
    "PartNumber": "BCD1281",
    "CustomerID": "1--655f72ab09a44",
    "ShopID": 1,
    "ForeignToken": "",
    "AgentID": "",
    "Token": "ZDM1YTY4YzItYzZkOS00MjA5LTlkMDYtZmYzYWRjMTBlMDFmNW5EQ0QhNGROTg=="
}
```

### Response
``` json
{
    "piesInfos": {
        "partTypeName": "Disc Brake Pad Set",
        "manufacturerName": "Bremsen",
        "id": 0,
        "partNumber": "BCD1281",
        "manufacturerID": null,
        "partTypeID": null,
        "baseItemNumber": null,
        "isHazardous": false,
        "gtin": null,
        "gtinQualifier": null,
        "brandAAIAID": null,
        "brandLabel": null,
        "subBrandAAIAID": null,
        "subBrandLabel": null,
        "isaces": false,
        "itemQuantitySize": null,
        "itemUOMCode": null,
        "itemUOMDesc": null,
        "itemUOMLabel": null,
        "qtyPerApplication": null,
        "qtyPerApplicationUOMCode": null,
        "qtyPerApplicationUOMDesc": null,
        "qtyPerApplicationUOMLabel": null,
        "ilAvailableDate": null,
        "availableDate": null,
        "minOrderQty": 0,
        "minOrderQtyUOMCode": null,
        "minOrderQtyUOMDesc": null,
        "minOrderQtyUOMLabel": null,
        "manufacturerGroupCode": null,
        "manufacturerSubGroupCode": null,
        "productCategoryCode": null,
        "unspscCode": null,
        "vmrsCode": null,
        "manufacturerLogo": "https:\/\/netcomapi.com\/ManufacturerImages\/Bremsen",
        "assets": [
            {
                "id": 0,
                "fK_PartID": 0,
                "fileName": null,
                "assetID": null,
                "assetType": "Photo - Primary",
                "fileType": ".jpg",
                "representation": null,
                "fileSize": null,
                "resolution": null,
                "colorMode": null,
                "background": null,
                "orientationView": null,
                "assetHeight": 0,
                "assetWidth": 0,
                "assetDimensionUOM": null,
                "assetDimensionUOMDesc": null,
                "assetDimensionUOMLabel": null,
                "additionalInfo": null,
                "detailsDescription": null,
                "filePath": "https:\/\/netcomstorage.com\/images\/otto\/medium\/Bremsen\/BCD1281_P04.webp",
                "uri": "https:\/\/netcomstorage.com\/images\/otto\/medium\/Bremsen\/BCD1281_P04.webp",
                "fileDateModified": null,
                "effectiveDate": null,
                "expirationDate": null,
                "countryCode": null,
                "languageCode": null,
                "languageDesc": null
            }
        ],
        "partAttributes": [],
        "descriptions": [],
        "interchanges": [],
        "kits": [],
        "priceSheet": [],
        "packages": [],
        "expi": [],
        "relatedKeyWord": null,
        "lineCode": null
    },
    "basePartInfo": {
        "partCount": 1,
        "partsAndPrices": [
            {
                "lineID": null,
                "supplierCode": null,
                "lineCode": null,
                "partNumber": "BCD1281",
                "make": null,
                "model": null,
                "year": 0,
                "fitsOn": null,
                "companyInfos": [
                    {
                        "source": "Pi\u00e8ces D'Auto Iberville Transbec 2022-11-07",
                        "lineCode": "BRPADBCD",
                        "productCode": "BCD1281",
                        "description": "BREMSEN Ceramic Brake Pads Slotted & Chamfered (Hardware Included) 17-11 HON Odyssey, 11-09 Pilot, 13-07 Acura MDX, 13-10",
                        "inventoryInfos": [
                            {
                                "locationID": 2,
                                "locationCode": null,
                                "locationName": "Pi\u00e8ces d'auto Iberville",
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
                                "price": 21.83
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
                        "lineID": 1,
                        "alternateNumbers": null,
                        "connectionLabel": "Transbec 2022-11-07",
                        "ottoIdentifier": "50",
                        "environmentalFees": 0,
                        "brandName": null,
                        "regularSellingPrice": null,
                        "qtyStep": 1
                    }
                ],
                "providerInfos": [],
                "subApplicationIDs": [
                    1000000
                ],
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
                "partDescriptions": {
                    "title": null,
                    "mainDescription": null,
                    "featureAndBenefits": []
                },
                "partType": "Disc Brake Pad Set",
                "mfrLabel": "Bremsen Soelution Ceramic",
                "manufacturerName": "Bremsen",
                "note": null,
                "qualText": null,
                "logoURL": "https:\/\/netcomstorage.com\/storage\/logo\/bremsen.jpg",
                "noteLang": null,
                "subApplicationID": 1000000,
                "catalogSortOrder": null,
                "subLineCode": null,
                "regionName": null,
                "qty": 0,
                "displayOrder": null,
                "partUrls": [
                    "https:\/\/netcomstorage.com\/images\/otto\/medium\/Bremsen\/BCD1281_P04.webp"
                ],
                "partThumbnail": "https:\/\/netcomstorage.com\/images\/otto\/medium\/Bremsen\/BCD1281_P04.webp",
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
                "assetItemOrder": null,
                "assetName": null,
                "assetItemRef": null,
                "assetPath": null,
                "attributes": [],
                "tireInfos": [],
                "wheelInfos": [],
                "springAttributes": []
            }
        ],
        "criterias": null
    },
    "applicativeSearchResult": null
}
```