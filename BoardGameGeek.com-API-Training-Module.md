# Welcome to the BoardGameGeek API wiki!


![imageedit_1_6077642940](https://user-images.githubusercontent.com/89822682/200003481-33ab08b9-63c8-4c6f-b490-3acfea582deb.png)

In the training module you will get an introduction to the Boardgamegeek.com (BGG) API.

## Requirements:

* Microsoft Visual Studio.  [Can be downloaded here.](https://visualstudio.microsoft.com/downloads/)

* A basic understanding of C#, HTML, CSS and JavaScript.

* Familiarity with ASP.NET Core MVC applications


## BGG Training Module Overview

This training module will cover what an API is and how they can be used to enhance your ASP.net Core MVC app. The API we will be focusing on is from Boardgamegeek.com.  Boardgamegeek.com is a community based website for all things board game.  Users can create a profile and log their own game collection, share it with others, participate in live discussion forums, read reviews and much more.
 
For this module you will download a shell MVC app and follow a step by step guide to implementing the BGG API in the app.  There are two areas you will focus on in particular.  One being using the API to bring in the hot list from Boardgamegeek.com, which is a list of trending games that is updated daily.  The second area will be bringing in BGG users collections by using a search function that you will add to your app.

## Learning Outcomes

* The student will gain a better understanding of what an API is and demonstrate that knowledge.

* The student will be able to use an HTML XML parser to get a desired output from the XML.

* The student will understand how to use the BGG API to query the BGG database for information on users collections of “things” from BGG and use their app to search those collections by user name. 

* The student will understand how to use the BGG API to access the hot list of trending board games and display it in their app.


## Intro to API's
Application Program interfaces, more commonly known as API's are a way for different apps to to communicate with each other via a set of definitions and protocols. As an example, one of the most commonly used API's is the Google Maps API.  Apps like Zillow, Uber and Lyft all use the Google Maps API to bring in map information to work within their own apps and enhance the users experience.
API's also offer a level of security because the data on the application users device is never fully exposed and that is the same for the server the API is accessing. Data is transferred in small packets that share only what is necessary.
The value of API's has become apparent and in many cases comprise are large amount of business' revenue. 

## Getting started
* [Download the starting application here.](https://github.com/freelancer09/BGGToolsMVC-starter)
* Open Visual Studio.
* Open the downloaded application. 

## Creating a model to store a "thing".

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

## Creating a hot list page

On BGG, the hot list displays the top 50 trending games for the day. Using the API, we will create a table on our page to display this information.

In our program, all API calls are handled in the HomeController and then handed off to the view. In Controllers/HomeController.cs we will add a const to make referring to the API URL easier going forward. All API calls are started at this URL with any additional call information appended.

```csharp
        public class HomeController : Controller
        {
            private IWebHostEnvironment Environment;

            const string BGG_API_URL = "https://api.geekdo.com/xmlapi2/";
```

Further down in Controllers/HomeController.cs we will modify the HotList() method.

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

At this point you should be able to run the program and navigate to the hot list page. It should look similar to this:

![image](https://user-images.githubusercontent.com/77300086/200150788-5f1cc87e-ad7e-4c7b-98e8-5cf1570ec1d9.png) 

## Creating a "thing" detail page

Now that our hot list works, we want to be able to view more information on a specific board game. Return to Controllers/HomeController.cs and modify and code for the Thing() method.

```csharp
        [Route("Home/Thing/{id}")]
        public IActionResult Thing(int id)
        {
            Thing thing = new Thing();

            XmlDocument doc = new XmlDocument();
            doc.Load(string.Concat(BGG_API_URL, "thing?id=", id));

            foreach (XmlNode node in doc.SelectNodes("items/item"))
            {
                thing.ThingId = int.Parse(node.Attributes["id"].InnerText);
                thing.Name = node["name"].GetAttribute("value");
                thing.Description = node["description"].InnerText;
                thing.Thumbnail = node["thumbnail"].InnerText;
                thing.Image = node["image"].InnerText;
                thing.MinPlayers = int.Parse(node["minplayers"].GetAttribute("value"));
                thing.MaxPlayers = int.Parse(node["maxplayers"].GetAttribute("value"));
                thing.MinPlayTime = int.Parse(node["minplaytime"].GetAttribute("value"));
                thing.MaxPlayTime = int.Parse(node["maxplaytime"].GetAttribute("value"));
                thing.MinAge = int.Parse(node["minage"].GetAttribute("value"));

                string year = "N/A";
                if (node["yearpublished"] != null)
                    year = node["yearpublished"].GetAttribute("value");
                thing.YearPublished = year;
            }
            return View(thing);
        }
```

This code should look similar to the code for the HotList() function we added earlier. Instead of a list, this time we are only calling the API for a single thing and sending it to the view. We call the API URL [(example)](https://api.geekdo.com/xmlapi2/thing?id=316554) and load it into a XmlDocument object. We then look through the nodes in the XmlDocument and add the needed information to our thing. Some information from the API is stored inside XML tags while others are stored with XML attributes and requires a different syntax to parse. If you look closely at the example API call you will see the difference. Additionally, we are adding a custom route for this view.

Add the following code for Views/Home/Thing.cshtml.

```HTML+Razor
@using BGGToolsMvC.Models
@model Thing

<h1>@Model.Name</h1> (@Model.YearPublished)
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

Similar to our hot list view, this loads the thing we created in the HomeController and displays the information however we choose using @Model.

We can test the thing detail page by running the application and navigating to /home/thing/316554 in the web browser. The number on the end corresponds to a ThingID in the BGG database.

![image](https://user-images.githubusercontent.com/77300086/200151443-8917d5e6-3baf-41ae-a6d9-2d60c4bd9632.png)

## Creating a collection view page

The final view we will demonstrate is a user collection. Return to Controllers/HomeController.cs and modify the CollectionView() method.

```csharp
        [HttpGet]
        public IActionResult CollectionView(string userName = null)
        {
            if (userName == null)
                return View();
           
            else 
            {
                List<Thing> things = new List<Thing>();

                XmlDocument doc = new XmlDocument();
                doc.Load(string.Concat(BGG_API_URL, "collection?username=", userName));

                if (doc.DocumentElement.Name == "items")
                {
                    foreach (XmlNode node in doc.SelectNodes("/items/item"))
                    {
                        string year = "N/A";
                        if (node["yearpublished"] != null)
                            year = node["yearpublished"].InnerText;

                        things.Add(new Thing
                        {
                            ThingId = int.Parse(node.Attributes["objectid"].InnerText),
                            Name = node["name"].InnerText,
                            YearPublished = year
                        });
                    }
                    ViewBag.UserName = userName;
                }
                else if (doc.DocumentElement.Name == "errors")
                {
                    string errorMessage = null;
                    foreach (XmlNode node in doc.SelectNodes("/errors/error"))
                        errorMessage += node["message"].InnerText + " ";
                    
                    ViewBag.ErrorMessage = errorMessage;
                }
                else if (doc.DocumentElement.Name == "message")
                    ViewBag.ErrorMessage = doc.DocumentElement.InnerText;
                
                return View(things);
            }
        }
```

Our CollectionView API method uses a similar pattern to our hot list and thing detail pages. The main difference is the amount of error checking we must do this time. We are going to use a HTML form in our view to search the user so we prefix the method with [HttpGet]. If no userName is submitted to the page, we can skip call the API. If a userName is sent, we create a list of things and load the XmlDocument using the API syntax. [(example here)](https://api.geekdo.com/xmlapi2/collection?username=freelancermike)

If a user is loaded and has no errors; we loop through the nodes, add them to our thing list, and send the list to the View. If a user is selected that doesn't exist [(example here)](https://api.geekdo.com/xmlapi2/collection?username=nouserhere) we send that error message to our view using the ViewBag. Additionally, sometimes the API needs a moment to cache a users collection and we also check for that error message. 

Add the following code to Views/Home/CollectionView.cshtml

```HTML+Razor
@using BGGToolsMvC.Models
@model IEnumerable<Thing>

<form asp-controller="Home" asp-action="CollectionView" method="get" class="form-inline">
    <div class="form-group">
        <input class="form-control" id="userName" name="userName" placeholder="Username" />
    </div>
    <button type="submit" class="btn btn-primary">View</button>
</form>
<hr />
```

The first half of the code retrieves the list of things we created in HomeController and creates the input form to search for a user. Add this additional code below.

```HTML+Razor
@if (Model != null)
{
    @if (ViewBag.ErrorMessage != null)
    {
        <div class="alert alert-danger">@ViewBag.ErrorMessage</div>
    }
    @if (ViewBag.ErrorMessage == null)
    {
        <h1>@ViewBag.UserName</h1>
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

First we check if a userName was already submitted. If so, we check if a ErrorMessage was returned and display it if so. If there was not an error, we display the returned list of things in a table format similar to our hot list. This time, we turn the ThingID into a URL that links to our thing detail page.

![image](https://user-images.githubusercontent.com/77300086/200152129-ac84f858-2af4-4cc5-8d36-12d836bf5790.png)

![image](https://user-images.githubusercontent.com/77300086/200152137-c59410e1-f59a-4133-9c9d-3ee83619c6f6.png)

Try to modify the hot list page to also link to the thing detail page!