## Introduction
The NetCom Web API was developed to allow exchange between the NetCom UI/UX's ─ Frontend (based on the Wordpress infrastructure) and the NetCom Server ─ Backend (powered by a .Net application); in which both are involved in handling/managing the NetCom business logic. This approach was designed so that if technology changes were to occur at the user interface level, the business logic and relationships with the data would not be impacted.

## Endpoints
The API is made public through the following URL: https://netcomapi.com/. This URL is protected by a firewall to limit its access to authorized users only. If you wish to communicate with the NetCom API, you will first need to provide a static IP address for NetCom to grant you access.

## How to use it
Browsing for parts using the NetCom API can be viewed as a "cascade" process. Basically, every search must be initiated with a key identifier such as: "the part number" or a "base vehicle selection" (year, make or model). After which you will need to specify a product selection in order to retrieve a search result that match your search criteria. Such selection can be: a "brand" (considering you're searching by part number) or a combination of brands and part types (considering you're searching for a specific vehicle). 

That's what we call an "applicative search" and for this we recommend soliciting the following methods:
1. [Get Years](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Vehicle-Lookup-%E2%94%80-Get-Years)
2. [Get Makes By Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Vehicle-Lookup-%E2%94%80-Get-Makes#get-cataloggetmakesbyyear)
3. [Get Models By Make and Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Vehicle-Lookup-%E2%94%80-Get-Models#get-cataloggetmodelsbymakeandyear)
4. [Get Product Selection](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Product-Selection)
5. [Get Search Result](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Search-Result#post-cataloggetmergedpartspricesandfilters)
