## `GET /PartGroup/GetParentContainersByMembershipID`

Returns all top-level (root) containers associated with the given membership.

### Parameter
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageId` (optional, default = "EN")

### Usage
```http
GET /PartGroup/GetParentContainersByMembershipID?Token={{TOKEN}}&LanguageId=EN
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

---

## `POST /PartGroup/GetPartGroupContainerByContainerIDAndScope`

Same as the above but includes a `Scope` parameter to filter the result.

### Parameter
- <span style="color:#569cd6">Int</span> `ContainerId`
- <span style="color:#569cd6">Int</span> `Scope`
- <span style="color:#569cd6">String</span> `ClientId`
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageCode`

---

## `POST /PartGroup/GetPartGroupContainers`

Returns all part group containers by scope.

### Parameter
- <span style="color:#569cd6">Int</span> `Scope`
- <span style="color:#569cd6">String</span> `ClientId`
- <span style="color:#569cd6">String</span> `Token`
- <span style="color:#569cd6">String</span> `LanguageCode`

---

## `GET /PartGroup/GetAllPartGroup`

Returns all part groups for a given membership.

### Parameter
- <span style="color:#569cd6">String</span> `Token`

---

## `GET /PartGroup/GetPartGroupByPartGroupID`

Returns the full details of a specific part group.

### Parameter
- <span style="color:#569cd6">Int</span> `PartGroupID`
- <span style="color:#569cd6">String</span> `Token`

---

## `GET /PartGroup/GetPartGroupByPartGroupTypeName`

Returns all part groups for a specific type name.

### Parameter
- <span style="color:#569cd6">String</span> `PartGroupTypeName`
- <span style="color:#569cd6">String</span> `Token`

---

## `GET /PartGroup/GetAllPartTypeGroup`

Returns all possible part group types (e.g., Manufacturer, PartType).

### Parameter
- <span style="color:#569cd6">String</span> `Token`

---

## `POST /PartGroup/SavePartGroup`

Saves or updates a part group for a given membership.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroup`
- <span style="color:#569cd6">String</span> `Token`

---

## `POST /PartGroup/DeletePartGroup`

Deletes a part group by ID.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroup`
- <span style="color:#569cd6">String</span> `Token`

---

## `POST /PartGroup/SavePartGroupContainer`

Saves a container and its structure.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroupContainer`
- <span style="color:#569cd6">String</span> `Token`

---

## `POST /PartGroup/SavePartGroupContainerMetaData`

Saves localized metadata for a part group container.

### Parameter
- <span style="color:#569cd6">Object</span> `PartGroupContainerMetaData`
- <span style="color:#569cd6">String</span> `Token`

---

## `GET /PartGroup/GetPartGroupContainerStates`

Returns valid state values for containers (e.g., Active, Draft).

### Parameter
- <span style="color:#569cd6">String</span> `Token`

---

## `POST /PartGroup/DeleteGroupContainerByID`

Deletes a group container and its contents.

### Parameter
- <span style="color:#569cd6">Int</span> `ContainerID`
- <span style="color:#569cd6">String</span> `Token`