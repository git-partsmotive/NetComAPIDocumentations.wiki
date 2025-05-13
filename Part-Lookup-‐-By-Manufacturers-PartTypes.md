##`GET /Catalog/GetCategoriesSubCategories`

Retrieve all categories, subcategories, part terminologies, and associated manufacturers available to the user's membership.

This method returns a list of catalog entries organized by category, subcategory, part type, and manufacturer. It is typically used to allow users to browse or filter parts by product taxonomy.
Parameters

<span style="color:#569cd6">String</span> Token: The authentication token used to validate the user and retrieve catalog visibility based on membership.

Sample Request

GET /Catalog/GetCategoriesSubCategories?Token={{TOKEN}}
Accept: application/json

Sample Response
```
[
  {
    "manufacturer": "K&N",
    "category": "Accessories",
    "subCategory": "Adhesives, Sealants and Tape",
    "partTerminology": "Adhesive Transfer Tape",
    "logoURL": "https://netcomstorage.com/storage/logo/k&n.jpg"
  },
  {
    "manufacturer": "Dorman",
    "category": "Accessories",
    "subCategory": "Adhesives, Sealants and Tape",
    "partTerminology": "Electrical Tape",
    "logoURL": "https://netcomstorage.com/storage/logo/dorman.jpg"
  }
]
```
Notes

    Only entries where CatalogVisibilityStatusId = 0 are returned.

    If the token is invalid or expired, the response status will be 403 Forbidden.



##`POST /Catalog/GetPartsPricesAndFiltersByManufacturerPartTypes`

Retrieve parts, pricing, and filter metadata based on a selection of part type and manufacturer combinations.

This method is used to return a paginated list of catalog parts for given part type/manufacturer selections. The result includes detailed part data and applicable filters for refining search results.
Parameters

    <span style="color:#4ec9ae">List</span> of Selection:

        <span style="color:#569cd6">String</span> Manufacturer: Name of the manufacturer

        <span style="color:#569cd6">String</span> Category: Optional high-level category name

        <span style="color:#569cd6">String</span> SubCategory: Optional subcategory name

        <span style="color:#569cd6">String</span> PartTerminology: Name of the part type

        <span style="color:#569cd6">String</span> logoURL: Optional logo URL

    <span style="color:#569cd6">String</span> Token: Token assigned to the user to access a Membership

    <span style="color:#569cd6">Integer</span> PageSize: Number of results per page

    <span style="color:#569cd6">Integer</span> PageNumber: Page number to retrieve

    <span style="color:#569cd6">String</span> CustomerID: Optional customer identifier

    <span style="color:#569cd6">String</span> ForeignToken: Optional token for external integration

    <span style="color:#4ec9ae">List</span> of PriceRequestParameter: Optional pricing context (e.g., customer level, region)

    <span style="color:#569cd6">String</span> LanguageCode: Optional ISO code for language-specific descriptions

Sample Request
```
POST /Catalog/GetPartsPricesAndFiltersByManufacturerPartTypes
Accept: application/json
Content-Type: application/json

{
  "Selection": [
    {
      "manufacturer": "Dorman",
      "category": "Brake",
      "subCategory": "Control Modules",
      "partTerminology": "Trailer Brake Control Module Circuit Board",
      "logoURL": "https://netcomstorage.com/storage/logo/dorman.jpg"
    },
    {
      "manufacturer": "Absco",
      "category": "Brake",
      "subCategory": "Disc Pads and Brake Shoes",
      "partTerminology": "Disc Brake Pad Set",
      "logoURL": "https://netcomstorage.com/storage/logo/absco.jpg"
    }
  ],
  "PageSize": 1000,
  "PageNumber": 1,
  "CustomerID": "1",
  "Token": "{{TOKEN}}"
}
```

Sample Response
```
{
  "partsAndPrices": [
    {
      "partNumber": "123456",
      "manufacturerName": "Dorman",
      "partType": "Trailer Brake Control Module Circuit Board",
      "logoURL": "https://netcomstorage.com/storage/logo/dorman.jpg",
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
              "attributeValue": "Rear"
            }
          ],
          "partCount": 12
        }
      ]
    }
  ],
  "partCount": 12,
  "pageCount": 1,
  "vehicleConfigFilters": {
    ...
  }
}
```

Notes

    This endpoint provides filtered, enriched, and localized part data.

    Unauthorized access (invalid token) returns 401 Unauthorized.

    Supports pricing overrides based on CustomerID and PriceRequestParameter.