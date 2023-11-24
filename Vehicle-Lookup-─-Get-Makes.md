## `GET /Catalog/GetMakes`
Use this method to retrieve the list of available makes for the entire vehicle coverage (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
### Usage
``` http
GET /Catalog/GetMakes?Token={YOUR_TOKEN}
```

## `GET /Catalog/GetMakesByYear`
Use this method to retrieve the list of available makes for a given year (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
### Usage
``` http
GET /Catalog/GetMakesByYear?Token={TOKEN}&year={Year}
```

## `GET /Catalog/GetMakesByModel`
Use this method to retrieve the list of available makes for a given model (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
### Usage
``` http
GET /Catalog/GetMakesByModel?Token={TOKEN}&model={MODEL}
```

## `GET /Catalog/GetMakesByYearAndModel`
Use this method to retrieve the list of available makes for a given combination of year and model (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The make of the vehicle
- <span style="color:#569cd6">String</span> `Model`: The model of the vehicle
### Usage
``` http
GET /Catalog/GetMakesByYearAndModel?Token={TOKEN}&year={YEAR}&model={MODEL}
```
### Response
``` json
[
    {
        "makeName": "Acura"
    },
]
```