## `GET /Catalog/GetYears`
Use this method to retrieve the list of available years for the entire vehicle coverage (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
### Usage
``` http
GET /Catalog/GetYears?Token={YOUR_TOKEN}
```

## `GET /Catalog/GetYearsByMake`
Use this method to retrieve the list of available years for a given make (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
### Usage
``` http
GET /Catalog/GetYearsByMake?Token={TOKEN}&make={MAKE}
```

## `GET /Catalog/GetYearsByModel`
Use this method to retrieve the list of available years for a given model (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
### Usage
``` http
GET /Catalog/GetYearsByModel?Token={TOKEN}&model={MODEL}
```

## `GET /Catalog/GetYearsByMakeAndModel`
Use this method to retrieve the list of available years for a given combination of make and model (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
### Usage
``` http
GET /Catalog/GetYearsByMakeAndModel?Token={TOKEN}&make={MAKE}&model={MODEL}
```
### Response
``` json
[
    {
        "yearID": 2015
    }
]
```