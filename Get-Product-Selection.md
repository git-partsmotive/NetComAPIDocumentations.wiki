## `GET /Catalog/GetCategoriesSubCategoriesByApplication`
Retrieves a complete list of all available combinations of categories and subcategories, based on the ACES─PCDB structure for a given vehicle.

Please note that you, as the integrator, will have to build the treeview as desired. 

Category > Subcategory >

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
### Usage
``` http
GET /Catalog/GetCategoriesSubCategoriesByApplication?Token={TOKEN}&make={MAKE}&model={MODEL}&year={YEAR}
```

### Response
``` json
[
    ...
    {
        "category": "Accessories",
        "subCategory": "Cylinder Block Components"
    },
    {
        "category": "Accessories",
        "subCategory": "Interior Accessories"
    },
    {
        "category": "Air and Fuel Delivery",
        "subCategory": "Electrical Connectors"
    },
    {
        "category": "Air and Fuel Delivery",
        "subCategory": "Filters"
    },
    ...
]
```


## `GET /Catalog/GetPartTypeManufacturerByApplicationCategorySubCategory`
Retrieves a complete list of all available combinations of part types and manufacturers, based on the ACES─PCDB structure for a set of category and subcategory, always for a given vehicle.

Please note that you, as the integrator, will have to build the treeview as desired. 

PartType > Manufacturer >

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
- <span style="color:#569cd6">String</span> `Category`: Category
- <span style="color:#569cd6">String</span> `SubCategory`: Subcategory
### Usage
``` http
GET /Catalog/GetPartTypeManufacturerByApplicationCategorySubCategory?Token={TOKEN}&make={MAKE}&model={MODEL}&year={YEAR}&category={CATEGORY}&subcategory={SUBCATEGORY}
```

### Response
``` json
[
    ...
    {
        "partType": "Brake Bleeder Screw",
        "manufacturer": "Carlson"
    },
    {
        "partType": "Brake Hydraulic Hose Lock Clip",
        "manufacturer": "Carlson"
    },
    {
        "partType": "Brake Hydraulic Hose Lock Clip",
        "manufacturer": "Dorman"
    },
    ...
]
```


## `GET /Catalog/GetCategoriesSubCategoriesPartTypesManufacturerByApplication`
Retrieves a complete list of all possible combinations of categories, subcategories, part types and manufacturers, based on the ACES─PCDB structure for a given vehicle or part number.

Please note that you, as the integrator, will have to build the treeview as desired. 

Category > Subcategory > PartType > Manufacturer >

Manufacturer > PartType

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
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
This query is similar to the previous query, but give the integrator more flexibility.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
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