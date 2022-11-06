# Welcome to the BoardGameGeek API wiki!


![imageedit_1_6077642940](https://user-images.githubusercontent.com/89822682/200003481-33ab08b9-63c8-4c6f-b490-3acfea582deb.png)

In the training module you will get an introduction to the Boardgamegeek.com (BGG) API.

## Requirements:

* The text editor Visual Studio.  Can be downloaded here: https://visualstudio.microsoft.com/downloads/

* A basic understanding of C#, HTML, CSS and JavaScript.

* Familiarity with ASP.NET Core MVC applications


## BGG Training Module Overview

This training module will cover what an API is and how they can be used to enhance your MVC app. The API we will be focusing on is from Boardgamegeek.com.  Boardgamegeek.com is a community based website for all things board game.  Users can create a profile and log their own game collection, share it with others, participate in live discussion forums, read reviews and much more. 
For this module you will download a shell MVC app and follow a step by step guide to implementing the BGG API in the app.  There are two areas you will focus on in particular.  One being using the API to bring in the "Hot List" from Boardgamegeek.com which is a list of trending games that is updated daily.  The second area will be Bringing is BGG users collections by using a search function that you will add to your app.

## Learning Outcomes

* The student will gain a better understanding of what an API is and demonstrate that knowledge.

* The student will be able to use an HTML XML parser to get a desired output from the XML.

* The student will understand how to use the BGG API to query the BGG database for information on users collections of “Things” from BGG and use their app to search those collections by user name. 

* The student will understand how to use the BGG API to access the "Hot List" of trending boardgames and display it in their app.


## Intro to API's
Application Program interfaces, more commonly known as API's are a way for different apps to to communicate with each other via a set of definitions and protocols. As an example, one of the most commonly used API's is the Google Maps API.  Apps like Zillow, Uber and Lyft all use the Google Maps API to bring in map information to work within their own apps and enhance the users experience.
API's also offer a level of security because the data on the application users device is never fully exposed and that is the same for the server the API is accessing. Data is transferred in small packets that share only what is necessary.
The value of API's has become apparent and in many cases comprise are large amount of business' revenue. 

## Getting started
* [Download the starting application here.](https://github.com/freelancer09/BGGToolsMVC-starter)
* Open Visual Studio.
* Open the downloaded application. 

## Creating a model to store a "Thing".

The BGG API allows access to a broad spectrum of board game information.  In this module focus the focus will be on just two of the many accessible parts of BGG.  We will start with the game objects themselves.

The BGG database contains objects that represent physical games.  They refer to these objects as "Things".  Things can include, board games, expansions, accessories, video games, books and periodicals. BGG users can create their own collections of board games and store them as things in the BGG database.

Begin by editing Models/Thing.cs.  This is some of the information available to us in the API. We will only be using part of what is offered in this demonstration. Use the following code for the Thing model:
    
```csharp
namespace BGGToolsMvC.Models
{
    public class Thing
    {
        public int ThingId { get; set; }

        public string Name { get; set; }

        public string YearPublished { get; set; }

        public string Thumbnail { get; set; }

        public string Image { get; set; }

        public string Description { get; set; }

        public int MinPlayers { get; set; }

        public int MaxPlayers { get; set; }

        public int MinPlayTime { get; set; }
        
        public int MaxPlayTime { get; set; }

        public int MinAge { get; set; }
    }
}            
```

## Creating a Hot List page

On BGG, the Hot List displays the top 50 trending games for the day. Using the API, we will create a table on our page to display this information.

In our program, all API calls are handled in the HomeController and then handed off to the view. In Controllers/HomeController.cs we will add a const to make referring to the API URL easier going forward. All API calls are started at this URL with any additional call information appended.

```csharp
        public class HomeController : Controller
        {
            private IWebHostEnvironment Environment;

            const string BGG_API_URL = "https://api.geekdo.com/xmlapi2/";
```

Further down in Controllers/HomeController.cs we will modify the HotList() function.

```csharp
        public IActionResult HotList()
        {
            List<Thing> things = new List<Thing>();

            XmlDocument doc = new XmlDocument();
            doc.Load(string.Concat(BGG_API_URL, "hot"));

            foreach (XmlNode node in doc.SelectNodes("/items/item"))
            {
                string year = "N/A";
                if (node["yearpublished"] != null)
                    year = node["yearpublished"].GetAttribute("value");
                
                things.Add(new Thing
                {
                    ThingId = int.Parse(node.Attributes["id"].InnerText),
                    Name = node["name"].GetAttribute("value"),
                    YearPublished = year
                });
            }
            return View(things);
        }
```

This function creates a list of type THING to store our hot list and sends it to the view. First the API URL for [the hot list](https://api.geekdo.com/xmlapi2/hot) is loaded into a XmlDocument object. You can visit the URL in your web browser to see how the information is stored. We then loop through all nodes in the XmlDocument to add them to our list of THING, checking for problematic null values. 

Next we will create our Views/Home/HotList.cshtml

```HTML+Razor
@using BGGToolsMvC.Models
@model IEnumerable<Thing>

<h1>Hot List</h1>
<table class="table table-hover table-responsive">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Published</th>
    </tr>
    @foreach (Thing thing in Model)
    {
        <tr>
            <td>@thing.ThingId</td>
            <td>@thing.Name</td>
            <td>@thing.YearPublished</td>
        </tr>
    }
</table>
```

This code loads the list of THING we sent to the view from the HomeController using @model allowing us to access any attribute by calling @thing. We loop through the list and create a HTML table.

At this point you should be able to run the program and navigate to the Hot List page. It should look similar to this:

![image](https://user-images.githubusercontent.com/77300086/200150788-5f1cc87e-ad7e-4c7b-98e8-5cf1570ec1d9.png)

   
## Creating the views for your application

The view will be how the application displays the model once the API has pulled in the data from BGG.  Add a new view to you Views/Home folder and name the view Thing.cshtml.  Paste the following code in Thing.cshtml:

```
@using BGGToolsMvC.Models
@model Thing
@{
    ViewData["Title"] = Model.Name;
}

<header class="jumbotron">
    <h1>@Model.Name</h1> (@Model.YearPublished)
</header>

<hr />

<div class="row">
    <div class="col-md-4 border">
        @Model.MinPlayers - @Model.MaxPlayers Players
    </div>
    <div class="col-md-4 border">
        @Model.MinPlayTime - @Model.MaxPlayTime Min
    </div>
    <div class="col-md-4 border">
        Age: @Model.MinAge +
    </div>
</div>
<div class="row">
    <div class="col-md-4 border">
        <img src="@Model.Image" class="img-fluid" />
    </div>
    <div class="col-md-8 border">
        @Model.Description
    </div>
</div>  
```

We will create a second view for the "HotList" games.  This will be displayed in a tabled list.
Add another view to your Views/Home folder and name it HotList.cshtml.  Paste the following code into the view:

```
@using BGGToolsMvC.Models
@model IEnumerable<Thing>
@{
    ViewData["Title"] = "Hot List";
}

<header class="jumbotron">
    <h1>@ViewData["Title"]</h1>
</header>
<table class="table table-hover table-responsive">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Published</th>
    </tr>
    @foreach (Thing thing in Model)
    {
        <tr>
            <td><a asp-area="" asp-controller="Home" asp-action="Thing" asp-route-id="@thing.ThingId">@thing.ThingId</a></td>
            <td>@thing.Name</td>
            <td>@thing.YearPublished</td>
        </tr>
    }
</table>
```

Finally we will create a Collection View to display users collections when they are retrieved form BGG.
Add another view to your Views/Home folder and name it CollectionView.cshtml.  Paste the following code in the view:

```
@using BGGToolsMvC.Models
@model IEnumerable<Thing>
@{
    ViewData["Title"] = "Collection";
}

<form asp-controller="Home" asp-action="CollectionView" method="get" class="form-inline">
    <div class="form-group">
        <label class="sr-only" for="userName">User Name</label>
        <input class="form-control" id="userName" name="userName" placeholder="Username"/>
    </div>
    <button type="submit" class="btn btn-primary">View</button>
</form>

<hr />

@if (Model != null)
{
    @if (ViewBag.ErrorMessage != null)
    {
        <div class="alert alert-danger">@ViewBag.ErrorMessage</div>
    }
    @if (ViewBag.ErrorMessage == null)
    {
        ViewData["Title"] = ViewBag.UserName;

        <header class="jumbotron">
            <h1>@ViewBag.UserName</h1>
        </header>
        <table class="table table-hover table-responsive">
            <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Published</th>
            </tr>

            @foreach (Thing thing in Model)
            {
                <tr>
                    <td><a asp-area="" asp-controller="Home" asp-action="Thing" asp-route-id="@thing.ThingId">@thing.ThingId</a></td>
                    <td>@thing.Name</td>
                    <td>@thing.YearPublished</td>
                </tr>
            }
        </table>
    }
}
```

This last view will also have the search bar for the user to search BGG usernames and view their collections.
