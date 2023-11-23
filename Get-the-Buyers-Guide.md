## `GET /Catalog/GetBuyersGuideInfos`
Returns a list of all vehicles on which the part can be installed. 

This method can be slow depending on the number of possible applications.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `ManufacturerName`
- <span style="color:#569cd6">String</span> `PartNumber`

### Usage
``` http
GET /Catalog/GetBuyersGuideInfos
{
    "LineCode": "",
    "PartNumber": "wl10010",
    "ShopID": 1,
    "CustomerID": "1--655f72ab09a44",
    "ForeignToken": "",
    "Token": "ZDM1YTY4YzItYzZkOS00MjA5LTlkMDYtZmYzYWRjMTBlMDFmNW5EQ0QhNGROTg=="
}
```

### Response
``` json
[
    {
        "make": "Acura",
        "model": "ILX",
        "years": "2016 - 2022",
        "yearsList": null,
        "engines": [
            {
                "engineType": null
            }
            ...
        ],
        "subModel": null,
        "position": null
    },
    ...
]
```