## `GET /Catalog/GetMakes`
Made a request to extract all the vehicle manufacturer for the activated catalog.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
### Usage
``` http
GET /Catalog/GetMakes?Token={YOUR_TOKEN}
```

## `GET /Catalog/GetMakesByYear`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Year.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
### Usage
``` http
GET /Catalog/GetMakesByYear?Token={TOKEN}&year={Year}
```

## `GET /Catalog/GetMakesByModel`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Model.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
### Usage
``` http
GET /Catalog/GetMakesByModel?Token={TOKEN}&model={MODEL}
```

## `GET /Catalog/GetMakesByYearAndModel`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Make
- <span style="color:#569cd6">String</span> `Model`: Vehicle Model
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