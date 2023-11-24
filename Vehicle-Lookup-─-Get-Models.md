## `GET /Catalog/GetModels`
Use this method to retrieve the list of available models for the entire vehicle coverage (related to your active brands only).
### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
### Usage
``` http
GET /Catalog/GetModels?Token={YOUR_TOKEN}
```

## `GET /Catalog/GetModelsByYear`
Use this method to retrieve the list of available models for a given year (related to your active brands only).

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
### Usage
``` http
GET /Catalog/GetModelsByYear?Token={TOKEN}&year={Year}
```

## `GET /Catalog/GetModelsByMake`
Use this method to retrieve the list of available models for a given make (related to your active brands only).
### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
### Usage
``` http
GET /Catalog/GetModelsByMake?Token={TOKEN}&model={MODEL}
```

## `GET /Catalog/GetModelsByMakeAndYear`
Use this method to retrieve the list of available models for a given combination of make and year (related to your active brands only).
### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token assigned to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: The make of the vehicle
- <span style="color:#569cd6">Integer</span> `Year`: The year of the vehicle
### Usage
``` http
GET /Catalog/GetModelsByMakeAndYear?Token={TOKEN}&make={MAKE}&model={MODEL}
```
### Response
``` json
[
    {
        "modelName": "Accord"
    },
]
```