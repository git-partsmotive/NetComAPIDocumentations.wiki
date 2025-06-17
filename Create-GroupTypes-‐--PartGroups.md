
## `GET /PartGroup/GetParentContainersByMembershipID`

Returns all root-level containers associated with the given membership.

> ⚠️ Containers are used to organize related part groups and can include nested containers and part groups based on type, manufacturer, or both.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageId` _(optional, default = "EN")_

### Usage
```http
GET /PartGroup/GetParentContainersByMembershipID?Token={{TOKEN}}&LanguageId=EN
```

---

## `GET /PartGroup/GetParentContainerByApplicationAndContainerID`

Returns a specific container and its children, filtered by vehicle application and parent container ID.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Int</span> `year`
- <span style="color:#569cd6">String</span> `make`
- <span style="color:#569cd6">String</span> `model`
- <span style="color:#569cd6">Int</span> `parentContainerID`
- <span style="color:#569cd6">String</span> `LanguageId` _(optional)_

### Usage
```http
GET /PartGroup/GetParentContainerByApplicationAndContainerID?Token={{TOKEN}}&year=2024&make=Toyota&model=Camry&parentContainerID=10
```

---

## `GET /PartGroup/GetPartGroupsByContainerIdAndApplication`

Returns part groups in a container, filtered by vehicle year, make, and model.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Int</span> `containerID`
- <span style="color:#569cd6">Int</span> `year`
- <span style="color:#569cd6">String</span> `make`
- <span style="color:#569cd6">String</span> `model`
- <span style="color:#569cd6">String</span> `LanguageId` _(optional)_

### Usage
```http
GET /PartGroup/GetPartGroupsByContainerIdAndApplication?Token={{TOKEN}}&containerID=101&year=2023&make=Honda&model=Civic
```

---

## `POST /PartGroup/GetPartGroupContainerByContainerID`

Retrieves a container, its part groups, metadata, and pricing context.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Int</span> `ContainerId`
- <span style="color:#569cd6">String</span> `ClientId`
- <span style="color:#569cd6">String</span> `LanguageCode`
- <span style="color:#4ec9ae">List</span> of `PriceRequestParameter`

### Usage
```json
POST /PartGroup/GetPartGroupContainerByContainerID
{
    "Token": "{{TOKEN}}",
    "ContainerId": 101,
    "ClientId": "webapp-123",
    "LanguageCode": "EN",
    "PriceRequestParameters": [
        {
            "CustomerNumber": "123456",
            "Region": "US"
        }
    ]
}
```

---

## `POST /PartGroup/GetPartGroupContainerByContainerIDAndScope`

Same as above but includes a filter `Scope`.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Int</span> `ContainerId`
- <span style="color:#569cd6">String</span> `Scope`
- <span style="color:#569cd6">String</span> `ClientId`
- <span style="color:#569cd6">String</span> `LanguageCode`

### Usage
```json
POST /PartGroup/GetPartGroupContainerByContainerIDAndScope
{
    "Token": "{{TOKEN}}",
    "ContainerId": 101,
    "Scope": "retail",
    "ClientId": "webapp-123",
    "LanguageCode": "EN"
}
```

---

## `POST /PartGroup/GetPartGroupContainers`

Returns all containers for the given scope.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `Scope`
- <span style="color:#569cd6">String</span> `ClientId`
- <span style="color:#569cd6">String</span> `LanguageCode`

### Usage
```json
POST /PartGroup/GetPartGroupContainers
{
    "Token": "{{TOKEN}}",
    "Scope": "retail",
    "ClientId": "webapp-123",
    "LanguageCode": "EN"
}
```

---

## `GET /PartGroup/GetPartGroupContainerByContainerID`

Same as the POST version but available as a GET.

### Parameter
- <span style="color:#569cd6">Int</span> `ContainerId`
- <span style="color:#569cd6">String</span> `ClientID`
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageCode` _(optional)_

### Usage
```http
GET /PartGroup/GetPartGroupContainerByContainerID?ContainerId=42&ClientID=webapp-123&Token={{TOKEN}}&LanguageCode=EN
```
