
## `POST /Catalog/GetPartByInterchangePartNumberAndBrandName`
Retrieve a specific part and its pricing and fitment details using an interchange part number and brand name.
This method allows you to retrieve a matching part from the catalog, even if it's known under different branding or part numbers, and provides filtering and enriched part metadata.
Parameter

   - <span style="color:#569cd6">String</span> Token: Token assigned to the user to access a Membership

   - <span style="color:#569cd6">String</span> InterchangePartNumber: Interchange or cross-reference part number

   - <span style="color:#569cd6">String</span> BrandName: Brand or manufacturer associated with the part

   - <span style="color:#569cd6">String</span> ClientID: Optional ID identifying the client application

   - <span style="color:#569cd6">String</span> ForeignToken: Optional external integration token

   - <span style="color:#4ec9ae">List</span> of PriceRequestParameter: Optional pricing context (e.g., customer level, region)

   - <span style="color:#569cd6">String</span> LanguageCode: ISO language code for localized descriptions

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