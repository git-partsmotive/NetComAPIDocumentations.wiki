## `POST /Catalog/GetPartsByGroupTypeID`

Returns a paginated list of parts and pricing for a specific group type.

> ⚠️ This endpoint is useful when retrieving all applicable parts across a group such as a category, part type, or curated product set. It does not require a vehicle context.

### Parameter
- <span style="color:#569cd6">Int</span> `GroupTypeID`
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `CustomerID`
- <span style="color:#569cd6">String</span> `ForeignToken`
- <span style="color:#4ec9ae">List</span> of `PriceRequestParameter`
- <span style="color:#569cd6">String</span> `LanguageCode`
- <span style="color:#569cd6">Int</span> `PageNumber` (optional)
- <span style="color:#569cd6">Int</span> `PageSize` (optional)

### Usage
```json
POST /Catalog/GetPartsByGroupTypeID
{
  "GroupTypeID": 15,
  "Token": "{{TOKEN}}",
  "CustomerID": "cust-001",
  "ForeignToken": "",
  "LanguageCode": "EN",
  "PageNumber": 1,
  "PageSize": 20,
  "PriceRequestParameters": [
    {
      "CustomerNumber": "123456",
      "Region": "US"
    }
  ]
}
```

### Response
```json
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
      "warranty": "12 months"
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

---

## `POST /Catalog/GetPartsByGroupTypeIDAndVehicle`

Returns a list of parts and pricing for a specific group type and vehicle (year/make/model).

> 🚗 Use this endpoint to get fitment-specific results when the vehicle context is known.

### Parameter
- <span style="color:#569cd6">Int</span> `GroupTypeID`
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `CustomerID`
- <span style="color:#569cd6">String</span> `ForeignToken`
- <span style="color:#569cd6">String</span> `LanguageCode`
- <span style="color:#4ec9ae">List</span> of `PriceRequestParameter`
- <span style="color:#569cd6">String</span> `Make`
- <span style="color:#569cd6">String</span> `Model`
- <span style="color:#569cd6">Int</span> `Year`

### Usage
```json
POST /Catalog/GetPartsByGroupTypeIDAndVehicle
{
  "GroupTypeID": 15,
  "Token": "{{TOKEN}}",
  "CustomerID": "cust-001",
  "ForeignToken": "",
  "LanguageCode": "EN",
  "Make": "Toyota",
  "Model": "Camry",
  "Year": 2023,
  "PriceRequestParameters": [
    {
      "CustomerNumber": "123456",
      "Region": "US"
    }
  ]
}
```

### Response
Same as `GetPartsByGroupTypeID` but scoped to the selected vehicle.