## `GET /Catalog/GetYears`
Made a request to extract all the vehicle years for the activated catalog.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
### Usage
``` http
GET /Catalog/GetYears?Token={YOUR_TOKEN}
```

## `GET /Catalog/GetYearsByMake`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Make.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Make
### Usage
``` http
GET /Catalog/GetYearsByMake?Token={TOKEN}&make={MAKE}
```

## `GET /Catalog/GetYearsByModel`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
### Usage
``` http
GET /Catalog/GetYearsByModel?Token={TOKEN}&model={MODEL}
```

## `GET /Catalog/GetYearsByMakeAndModel`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Make
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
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