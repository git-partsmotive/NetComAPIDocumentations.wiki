## Introduction
The NetCom Web API was developed to allow exchange between a the NetCom UI/UX ─ Frontend (based on the Wordpress infrastructure) and the NetCom Server ─ Backend (powered by a .Net application); which both are taking care of handling/managing the NetCom business logic. This approach was designed so that if technology changes were to occur at the user interface level, the business logic and relationships with the data would not be impacted.

**## Endpoints**
The API is made public through the following URL: https://netcomapi.com/. This URL is protected by a firewall to limit its access to authorized users only. If you wish to communicate with the NetCom API, you will first need to provide a static IP address for NetCom to grant you access.

**## How to use it**
Browsing for parts using the NetCom API can be viewed as a "cascade" process. Basically, any search must be initiated with a key identifier such as: the part number or a base vehicle attribute (year, make or model). Following that, you will need to specify a product selection in order to retrieve a search result that match your selection. Such selection can be: a brand (considering you're searching by part number) or a combination of brands and part types (considering you're searching for a specific vehicle). 

That's what we call an "applicative search" and for this we recommend soliciting the following methods:
1. [Get Years](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Years-List#get-cataloggetyears)
2. [Get Makes By Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Makes-List#get-cataloggetmakesbyyear)
3. [Get Models By Make and Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Models-List#get-cataloggetmodelsbymakeandyear)
4. [Get all Step 2](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Categories#get-cataloggetallstep2)
5. [Search for parts](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Search-for-parts#post-cataloggetmergedpartspricesandfilters)
