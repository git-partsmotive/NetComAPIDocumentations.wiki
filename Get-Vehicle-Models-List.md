## `GET /Catalog/GetModels`
Made a request to extract all the vehicle models for the activated catalog.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
### Usage
``` http
GET /Catalog/GetModels?Token={YOUR_TOKEN}
```

## `GET /Catalog/GetModelsByYear`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Year.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
### Usage
``` http
GET /Catalog/GetModelsByYear?Token={TOKEN}&year={Year}
```

## `GET /Catalog/GetModelsByMake`
Made a request to extract all the vehicle manufacturer for the activated catalog filter by Vehicle Manufacturer.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Manufacturer
### Usage
``` http
GET /Catalog/GetModelsByMake?Token={TOKEN}&model={MODEL}
```

## `GET /Catalog/GetModelsByMakeAndYear`
Made a request to extract all the vehicle years for the activated catalog filter by Vehicle Model.

### Parameter
- <span style="color:#569cd6">String</span> `Token`: Token asign to the User to access a Membership
- <span style="color:#569cd6">String</span> `Make`: Vehicle Make
- <span style="color:#569cd6">Integer</span> `Year`: Vehicle Year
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