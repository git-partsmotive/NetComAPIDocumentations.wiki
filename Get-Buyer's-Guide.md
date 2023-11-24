## `GET /Catalog/GetBuyersGuideInfos`
Retrieve the entire vehicle coverage on which the part fits.

Please note that you may be experiencing latency with this method as the information being returned can be significant.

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
    "Token": {{TOKEN}}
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