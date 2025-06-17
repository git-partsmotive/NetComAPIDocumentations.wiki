## `GET /PartGroup/GetParentContainersByMembershipID`

Returns all top-level (root) containers associated with the given membership.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageId` (optional, default = "EN")

### Usage
```http
GET /PartGroup/GetParentContainersByMembershipID?Token={{TOKEN}}&LanguageId=EN
```

### Response
```json
[
  {
    "ContainerId": 1,
    "ContainerName": "Top Level",
    "ChildsContainers": [],
    "ChildsPartGroups": []
  },
  ...
]
```

---

## `GET /PartGroup/GetParentContainerByApplicationAndContainerID`

Returns a container and its child structure based on the selected year, make, model, and parent container.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Int</span> `year`
- <span style="color:#569cd6">String</span> `make`
- <span style="color:#569cd6">String</span> `model`
- <span style="color:#569cd6">Int</span> `parentContainerID`
- <span style="color:#569cd6">String</span> `LanguageId` (optional)

### Usage
```http
GET /PartGroup/GetParentContainerByApplicationAndContainerID?Token={{TOKEN}}&year=2024&make=Toyota&model=Camry&parentContainerID=10
```

### Response
```json
{
  "ContainerId": 10,
  "ContainerName": "Brakes",
  "ChildsContainers": [...],
  "ChildsPartGroups": [...]
}
```

---

## `GET /PartGroup/GetPartGroupsByContainerIdAndApplication`

Returns all part groups for a specific container and vehicle context (YMM).

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">Int</span> `containerID`
- <span style="color:#569cd6">Int</span> `year`
- <span style="color:#569cd6">String</span> `make`
- <span style="color:#569cd6">String</span> `model`
- <span style="color:#569cd6">String</span> `LanguageId` (optional)

### Usage
```http
GET /PartGroup/GetPartGroupsByContainerIdAndApplication?Token={{TOKEN}}&containerID=101&year=2024&make=Ford&model=F-150
```

### Response
```json
[
  {
    "PartGroupID": 5,
    "PartGroupName": "Brake Pads",
    "PartGroupType": "PartTypeManufacturer",
    "ChildsItems": [...]
  },
  ...
]
```

---

## `POST /PartGroup/GetPartGroupContainerByContainerID`

Returns a part group container with its child groups and metadata.

### Parameter
- <span style="color:#569cd6">Int</span> `ContainerId`
- <span style="color:#569cd6">String</span> `ClientId`
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageCode`
- <span style="color:#4ec9ae">List</span> `PriceRequestParameters`

### Usage
```json
{
  "Token": "{{TOKEN}}",
  "ContainerId": 101,
  "ClientId": "webapp-123",
  "LanguageCode": "EN",
  "PriceRequestParameters": [
    {
      "CustomerNumber": "CUST001",
      "Region": "US"
    }
  ]
}
```

### Response
```json
{
  "ContainerId": 101,
  "ChildsContainers": [...],
  "ChildsPartGroups": [...]
}
```

---

## `POST /PartGroup/GetPartGroupContainerByContainerIDAndScope`

Same as the above but includes a `Scope` parameter to filter the result.

### Response
Same structure as above, filtered by scope.

---

## `POST /PartGroup/GetPartGroupContainers`

Returns all part group containers by scope.

### Response
```json
[
  {
    "ContainerId": 1,
    "ContainerName": "Group A",
    "ChildsPartGroups": [...]
  },
  ...
]
```

---

## `GET /PartGroup/GetAllPartGroup`

Returns all part groups for a given membership.

### Response
```json
[
  {
    "PartGroupID": 100,
    "PartGroupName": "Filters",
    "PartGroupItems": [...]
  },
  ...
]
```

---

## `GET /PartGroup/GetPartGroupByPartGroupID`

Returns the full details of a specific part group.

### Response
```json
{
  "PartGroupID": 100,
  "PartGroupName": "Brake Components",
  "PartGroupItems": [...]
}
```

---

## `GET /PartGroup/GetPartGroupByPartGroupTypeName`

Returns all part groups for a specific type name.

### Response
Same as `GetAllPartGroup`, filtered by type name.

---

## `GET /PartGroup/GetAllPartTypeGroup`

Returns all possible part group types (e.g., Manufacturer, PartType).

### Response
```json
[
  "Manufacturer",
  "PartType",
  "PartTypeManufacturer"
]
```

---
## `POST /PartGroup/SavePartGroup`

Creates or updates a part group and its items.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroup`
  - <span style="color:#569cd6">Int</span> `PartGroupID`
  - <span style="color:#569cd6">String</span> `PartGroupName`
  - <span style="color:#569cd6">String</span> `PartGroupTypeName`
  - <span style="color:#569cd6">String</span> `PartGroupImageUrl`
  - <span style="color:#569cd6">Int</span> `Priority` (optional)
  - <span style="color:#569cd6">Int</span> `ParentContainerID` (optional)
  - <span style="color:#4ec9ae">List</span> of `PartGroupItems` (optional)
- <span style="color:#569cd6">String</span> `Token`

### Usage
```json
POST /PartGroup/SavePartGroup
{
  "Token": "{{TOKEN}}",
  "PartGroup": {
    "PartGroupID": 0,
    "PartGroupName": "Engine Filters",
    "PartGroupTypeName": "PartTypeManufacturer",
    "PartGroupImageUrl": "https://cdn.example.com/images/filters.png",
    "Priority": 2,
    "ParentContainerID": 5,
    "PartGroupItems": [
      {
        "PartTypeId": 10,
        "ManufacturerId": 20
      }
    ]
  }
}
```

### Response
```json
{
  "PartGroupID": 123,
  "Status": "Saved"
}
```

---

## `POST /PartGroup/DeletePartGroup`

Deletes a part group by ID.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroup`
  - <span style="color:#569cd6">Int</span> `PartGroupID`
- <span style="color:#569cd6">String</span> `Token`

### Usage
```json
POST /PartGroup/DeletePartGroup
{
  "Token": "{{TOKEN}}",
  "PartGroup": {
    "PartGroupID": 123
  }
}
```

### Response
```json
"Success"
```

---

## `POST /PartGroup/SavePartGroupContainer`

Creates or updates a container and its associated metadata.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroupContainer`
  - <span style="color:#569cd6">Int</span> `ContainerId`
  - <span style="color:#569cd6">String</span> `ContainerName`
  - <span style="color:#569cd6">String</span> `ContainerImageUrl`
  - <span style="color:#569cd6">Int</span> `ParentContainerID` (optional)
  - <span style="color:#569cd6">DateTime</span> `StartDate` (optional)
  - <span style="color:#569cd6">DateTime</span> `EndDate` (optional)
  - <span style="color:#569cd6">String</span> `State`
  - <span style="color:#569cd6">Int</span> `Priority` (optional)
  - <span style="color:#4ec9ae">List</span> of `MetaDataDTOs` (optional)
    - <span style="color:#569cd6">String</span> `MetaDataKey`
    - <span style="color:#569cd6">String</span> `LanguageCode`
    - <span style="color:#569cd6">String</span> `MetaData`
- <span style="color:#569cd6">String</span> `Token`

### Usage
```json
POST /PartGroup/SavePartGroupContainer
{
  "Token": "{{TOKEN}}",
  "PartGroupContainer": {
    "ContainerId": 0,
    "ContainerName": "Brake System",
    "ContainerImageUrl": "https://cdn.example.com/images/brake.png",
    "ParentContainerID": 1,
    "StartDate": "2025-01-01T00:00:00Z",
    "EndDate": null,
    "State": "Active",
    "Priority": 1,
    "MetaDataDTOs": [
      {
        "MetaDataKey": "title",
        "LanguageCode": "EN",
        "MetaData": "Braking System"
      }
    ]
  }
}
```

### Response
```json
{
  "ContainerId": 42,
  "Status": "Saved"
}
```
```json
{
  "ContainerId": 99,
  "Status": "Saved"
}
```

---

## `POST /PartGroup/SavePartGroupContainerMetaData`

Saves localized metadata for a part group container.

### Response
```json
{
  "Status": "Saved"
}
```

---

## `GET /PartGroup/GetPartGroupContainerStates`

Returns valid state values for containers (e.g., Active, Draft).

### Response
```json
[
  "Active",
  "Inactive",
  "Draft"
]
```

---

## `POST /PartGroup/DeleteGroupContainerByID`

Deletes a group container and its contents.

### Response
```json
"Success"
```