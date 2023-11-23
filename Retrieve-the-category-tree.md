## `GET /Catalog/GetCategoriesSubCategoriesPartTypesManufacturerByApplication`
Retrieves a complete list of all possible combinations of category, subcategory, part type and manufacturer based on the AIA and PCDB structure based on a given vehicle.

It is the responsibility of the integrator to reconstruct the tree as desired.

Category > Subcategory > PartType > Manufacturer

Manufacturer > PartType

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
### Usage
``` http
GET /Catalog/GetCategoriesSubCategoriesPartTypesManufacturerByApplication?Token={TOKEN}&make={MAKE}&model={MODEL}&year={YEAR}
```

### Response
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

## `GET /Catalog/GetAllStep2`
The query is similar to the precedant query, but giving more flexibility.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
- <span style="color:#4ec9ae">Enum</span> [`True` or `False`] `ShowNA`: Display or not the Non-Applicative Part Types.
### Usage
``` http
GET /Catalog/GetAllStep2?Make={MAKE}&Model={MODEL}&Year={YEAR}&ShowNA={SHOWNA}&Token={TOKEN}
```

### Response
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