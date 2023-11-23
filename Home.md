## Introduction
The NetCom web API was developed to facilitate exchanges between a Wordpress infrastructure serving as a user interface and the server powered by a .Net application which takes care of business logic. This approach was designed so that if a technology change were to occur at the user interface level, the business logic and relationships with data would not be refactored.

## Points d'accès (Endpoints)
The API is made public by requesting the web service via the url https://netcomapi.com/. This URL is protected by a firewall to limit access to authorized access. If you wish to use this functionality, you will need to send us a static IP to be able to consult the web API without problem.

## How to use it
The parts serching process is made in cascade. In that way, you can't search for a parts if you don't know the partnumber or the vehicle and the category that the part correspond to.

For an applicative search, Wu rocommande the fallowing steps:
1. [Get Years](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Years-List#get-cataloggetyears)
2. [Get Makes By Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Makes-List#get-cataloggetmakesbyyear)
3. [Get Models By Make and Year](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Vehicle-Models-List#get-cataloggetmodelsbymakeandyear)
4. [Get all Step 2](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Get-Categories#get-cataloggetallstep2)
5. [Search for parts](https://github.com/git-partsmotive/NetComAPIDocumentations/wiki/Search-for-parts#post-cataloggetmergedpartspricesandfilters)
