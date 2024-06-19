## `GET /Catalog/GetJobsByApplication`

Retrieve the list of jobs that could fit for a specific vehicle.

Please note that you may be experiencing latency with this method as the information being returned can be significant.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Integer</span> `Year`
- <span style="color:#569cd6">String</span> `Make`
- <span style="color:#569cd6">String</span> `Model`

### Usage
``` http
GET /Catalog/GetJobsByApplication?Make=Honda&Model=Civic&Year=2010&Token={{Token}}
```

### Response
``` json
[
    {
        "jobID": 0,
        "jobName": "A/C Compressor Kit - Basic Kit",
        "jobImage": null,
        "jobDetail": [
            {
                "manufacturerName": "Four Seasons",
                "categoryName": "HVAC",
                "subCategoryName": "A/C Clutch and Compressor",
                "partTypeName": "A/C Compressor",
                "manufacturerLogoURL": "https://netcomapi.com/ManufacturerImages/Four Seasons",
                "partTypeImage": "https://netcomstorage.com/storage/logo/fourseasons.jpg",
                "isApplicative": true,
                "isNonApplicative": false
            },
           ...
        ]
    },
    ...
]
```

## `GET /Settings/GetJobsByMemebershipID`

Retrieve all existing jobs independently of the vehicule. It's usage must be limited to un-applicative search or for configuration page.

Please note that you may be experiencing latency with this method as the information being returned can be significant.

### Parameter
- <span style="color:#569cd6">String</span> `Token`

### Usage
``` http
GET /Settings/GetJobsByMemebershipID?Token={{Token}}
```

### Response
``` json
[
    {
        "jobID": 0,
        "jobName": "A/C Compressor Kit - Basic Kit",
        "jobImage": null,
        "jobDetail": [
            {
                "manufacturerName": "Four Seasons",
                "categoryName": "HVAC",
                "subCategoryName": "A/C Clutch and Compressor",
                "partTypeName": "A/C Compressor",
                "manufacturerLogoURL": "https://netcomapi.com/ManufacturerImages/Four Seasons",
                "partTypeImage": "https://netcomstorage.com/storage/logo/fourseasons.jpg",
                "isApplicative": true,
                "isNonApplicative": false
            },
           ...
        ]
    },
    ...
]
```