# Welcome to the BoardGameGeek API Wiki

![imageedit_1_6077642940](https://user-images.githubusercontent.com/89822682/200003481-33ab08b9-63c8-4c6f-b490-3acfea582deb.png)

The following pages contain everything you need to get started with the BGG XML API.

# Introduction to APIs
Application Program Interfaces, more commonly known as APIs, are a way for different apps to to communicate with each other via a set of definitions and protocols. As an example, one of the most commonly used APIs is the Google Maps API.  Apps like Zillow, Uber, and Lyft all use the Google Maps API to bring in map information to work within their own apps and enhance the users experience.
APIs also offer a level of security because the data on the application users device is never fully exposed and that is the same for the server the API is accessing. Data is transferred in small packets that share only what is necessary.
The value of APIs has become apparent and in some cases comprise a large amount of business' revenue.

[Learn more about APIs](https://en.wikipedia.org/wiki/API) 

# Introduction to XPath
XPath (XML Path Language) is an expression language that supports the query of XML documents. It was defined by the World Wide Web Consortium (W3C). It is used to compute values from the context of an XML document and is supported in many programming languages including C# and JavaScript.

[Learn more about XPath](https://www.w3schools.com/xml/xpath_intro.asp)

# Introduction to the BGG XML API
[BoardGameGeek](https://boardgamegeek.com/) (BGG) is a community based website for all things board game. Users can create a profile and log their own game collection, share it with others, participate in live discussion forums, read reviews and much more.

The BGG XML API allows access to a broad spectrum of board game information. The BGG database contains objects that represent physical games. They refer to these objects as "things". ThingTypes include board games, expansions, accessories, video games, books, and periodicals. Queries to the API are returned as XML documents.

[Learn more about the BGG XML API](https://boardgamegeek.com/wiki/page/BGG_XML_API2)

[BGG XML API Terms of Use](https://boardgamegeek.com/wiki/page/XML_API_Terms_of_Use#)

# BGG XML API Syntax

## Root Path
API queries can be made on any of the following domains:
* https://boardgamegeek.com/xmlapi2/
* https://rpggeek.com/xmlapi2/
* https://videogamegeek.com/xmlapi2/
* https://api.geekdo.com/xmlapi2/

## Commands
There are many commands and parameters available but we are only going to highlight a few here. See the official [API wiki](https://boardgamegeek.com/wiki/page/BGG_XML_API2) for a full list.

For all of the parameters mentioned below, the first parameter you list follows a ? (question mark), and each subsequent parameter follows an & (ampersand).

### Thing Items
* Base URL: /xmlapi2/thing?parameters

In the BGG database, any physical, tangible product is called a thing.

| Parameter | Description |
|---|---|
| id=NNN | Specifies the id of the thing(s) to retrieve. To request multiple things with a single query, NNN can specify a comma-delimited list of ids. |
| type=THINGTYPE | Specifies that, regardless of the type of thing asked for by id, the results are filtered by the THINGTYPE(s) specified. Multiple THINGTYPEs can be specified in a comma-delimited list. |

The BGG XML API supports things of the following THINGTYPESs:
* boardgame
* boardgameexpansion
* boardgameaccessory
* videogame
* rpgitem
* rpgissue

### Family Items
* Base URL: /xmlapi2/family?parameters

In the BGG database, more abstract or esoteric concepts are represented by something called a family.

| Parameter | Description |
|---|---|
| id=NNN | Specifies the id of the family to retrieve. To request multiple families with a single query, NNN can specify a comma-delimited list of ids. |
| type=FAMILYTYPE | Specifies that, regardless of the type of family asked for by id, the results are filtered by the FAMILYTPE(s) specified. Multiple FAMILYTYPEs can be specified in a comma-delimited list. |

The BGG XML API supports families of the following FAMILYTYPES:
* rpg
* rpgperiodical
* boardgamefamily

### Users
* Base URL: /xmlapi2/user?parameters

You can request basic public profile information about a user.

| Parameter | Description |
|---|---|
| name=NAME | Specifies the user name (only one user is requestable at a time). |
| hot=1 | Include the user's hot 10 list from their profile. Omitted if empty. |
| top=1 | Include the user's top 10 list from their profile. Omitted if empty. |

### Collection
* Base URL: /xmlapi2/collection?parameters

Request details about a user's collection.

| Parameter | Description |
|---|---|
| username=NAME | Name of the user to request the collection for. |
| subtype=TYPE | Specifies which collection you want to retrieve. TYPE may be boardgame, boardgameexpansion, boardgameaccessory, rpgitem, rpgissue, or videogame; the default is boardgame |
| excludesubtype=TYPE | Specifies which subtype you want to exclude from the results. |

### Hot Items
* Base URL: /xmlapi2/hot?parameter

You can retrieve the list of most active items on the site.

| Parameter | Description |
|---|---|
| type=HOTTYPE | Type of thing you want hot list information for.  |

The BGG XML API supports things of the following HOTTYPESs:
* boardgame
* rpg
* videogame
* boardgameperson
* rpgperson
* boardgamecompany
* rpgcompany
* videogamecompany
# Training Module
For this training module you will download a shell ASP.NET Core MVC app and follow a step by step guide to implement the BGG API in the app.

[Get started here.](https://github.com/freelancer09/BGGToolsMVC/wiki/BGG-API-Training-Module)

# Training Module Assessment

We have provided a 10 question quiz to a assess your understanding of the learning outcomes.

[Take the quiz](https://forms.gle/6vwgsvHYyEoC8pQS9)

# Creators
This training module was created by:
* [Sam Kittendorf](https://github.com/Skitten168)
* [Michael McLaughlin](https://github.com/freelancer09/)
* [James Olszewski](https://github.com/trukhaibit)