## `GET /settings/GetPartGroupContainers`

Returns all top-level (root) containers associated with the given membership.

### Parameter
|Name |Type |Description |
|---|---|---|
|`Token`|`String`|The search query (part number, model name, manufacturer name, or free keyword).|
|`Scope`|`Integer`|Defines the maximum depth level the API will traverse when searching for child containers. (0 = Root, 1 = Brake, 2 = Friction, etc.) (Max: 8, but not recommended) |
|`LanguageCode`|`String`|(Optional) Filter the metadata by language. Display everything if not specify|

### Usage
```shell
curl --location 'netcomapi.com/Settings/GetPartGroupContainers' \
--header 'Content-Type: application/json' \
--data '{
    "Scope": 1,
    "Token": "{{TOKEN}}",
}'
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

## `POST /settings/GetPartGroupContainerByContainerIDAndScope`

Returns a part group container with its child groups and metadata.

### Parameter
|Name |Type |Description |
|---|---|---|
|`Token`|`String`|The search query (part number, model name, manufacturer name, or free keyword).|
|`Scope`|`Integer`|Defines the maximum depth level the API will traverse when searching for child containers. (0 = Root, 1 = Brake, 2 = Friction, etc.) |
|`ContainerId`|`String`|Container Id to look up.|
|`LanguageCode`|`String`|(Optional) Filter the metadata by language. Display everything if not specify|

### Usage
```shell
curl --location 'netcomapi.com/Settings/GetPartGroupContainerByContainerIDAndScope' \
--header 'Content-Type: application/json' \
--data '{
    "ContainerID": 619,
    "CustomerID": "4124RND579",
    "Scope": 1,
    "Token": "{TOKEN}"
}'
```

### Response
```json
{
    "containerId": 101,
    "containerName": "brakes",
    "containerImageUrl": "https:\/\/netcomstorage.com\/Image\/no-image.webp",
    "parentContainerID": null,
    "parentContainer": null,
    "priority": 4,
    "startDate": null,
    "endDate": null,
    "state": "Active",
    "childsContainers": [...],
    "childsPartGroups": [...],
    "metaData": [...]
}
```
---

## `GET /settings/GetPartGroupByPartGroupID`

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

## `GET /settings/GetPartGroupByPartGroupTypeName`

Returns all part groups for a specific type name.

### Response
Same as `GetAllPartGroup`, filtered by type name.

---
## `POST /settings/SavePartGroup`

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
POST /settings/SavePartGroup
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

## `POST /settings/DeletePartGroup`

Deletes a part group by ID.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroup`
  - <span style="color:#569cd6">Int</span> `PartGroupID`
- <span style="color:#569cd6">String</span> `Token`

### Usage
```json
POST /settings/DeletePartGroup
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

## `POST /settings/SavePartGroupContainer`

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
POST /settings/SavePartGroupContainer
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

## `POST /settings/SavePartGroupContainerMetaData`

Saves localized metadata for a part group container.

### Response
```json
{
  "Status": "Saved"
}
```

---

## `GET /settings/GetPartGroupContainerStates`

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

## `POST /settings/DeleteGroupContainerByID`

Deletes a group container and its contents.

### Response
```json
"Success"
```