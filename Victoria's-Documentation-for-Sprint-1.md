# Tori's User Story: As a user, I can go to a genre and see movie recommendations. 
For this sprint, I took on the following tasks:
* As a developer, I will use .netcore for frontend
* As a developer, I will implement a functional nav bar
* As a developer, I will map out what the landing page will look like
* As a developer, I will have topics be clickable that lead to a different page


As a group we decided my tasks were going to be more focused on the frontend look of our website. I will explain the expectations and things we discussed as a group regarding the task. To begin, I will start by describing my first task.



***


## As a developer, I will use .netcore for frontend
Before we started working on this project, we all had to figure out what language we wanted to use. We settled on using ASP.NET Core for the creation of our website. We decided this task was important for me because we wanted to have a consistent design choice among us. Since I was in charge of the initial set up of our pages, it was important I had a good understanding of netcore. Hence, I was in charge of looking up the documentation and following the guidelines. I found the following website to be helpful with my navigation:
`https://learn.microsoft.com/en-us/aspnet/core/?view=aspnetcore-8.0`



***


## As a developer, I will implement a functional nav bar
Our project is a demake of Reddit so we wanted our website to look as close as possible. So for this task, we wanted to implement a nav bar that was similar to Reddit's navbar. That means we wanted our name with icon, search bar, create icon, and account icon in this upper nav bar. So to start, I will explain some styling choices that were made. These choices can be find in our <style> brackets located at the top of _Layout.cshtml
```
    .navbar-nav .nav-link {
        transition: background-color 0.3s ease, color 0.3s ease, border-radius 0.3s ease;
        padding: 8px 16px; 
    }
```
This class dealt with the hovering effect for our buttons located in the nav bar. The transition uses variables that are made in the next class; but to describe it, when we hover over the button a background color will appear while changing the text color and having a rounded shape circling the button. Also padding was added for a more button-like appearance.
```
        .navbar-nav .nav-link:hover {
            background-color: #f0f0f0; 
            color: #0056b3; 
            border-radius: 20px; 
        }
```
This class has our variables used during transition for hover. Our background-color is light gray, color is blue, and the border-radius means rounded corners are added. 
```
    .navbar-brand {
        font-weight: bold;
        font-size: 1.5rem;
        font-family: 'Arial Rounded MT', sans-serif;
    }
```
This class dealt with having our website name stand out. We did this by having a custom style for just RRRedit where we made it bold, increased its size, and changed its font. Now the next classes deal with the positioning of the nav bar.
```
    .navbar {
        z-index: 1050; 
        position: relative;
    }
```
This class ensures that our nav bar will stay in front of other elements on our pages. The higher the z-index the more it will stay ahead of other elements. Then the position relative ensured it stayed on top. 


Next, we can get into the actual creation of the nav bar. First, we wrapped this inside a <nav> element because that makes it easier to keep track. We gave the nav element the following class.
```
 <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
```
This was in charge of setting general navbar styling, making it collapsible depending on the screen size, applying a light color scheme, having a border at the bottom, creating a shadow effect, and adding a gap at the bottom margin.  
```
     <div class="container-fluid">
         <!-- RRRedit logo button-->
         <a class="navbar-brand d-flex align-items-center" asp-area="" asp-controller="Home" asp-action="Index">
             <i class="bi bi-film" style="margin-right: 5px;"></i> RRReddit
         </a>
```
Next, we add a container-fluid div to ensure that the nav bar stretched to fill our window. In here, we first add our website brand with its logo. We apply Bootstrap classes to vertically align this icon with the website name. The <i> refers to the icon we selected to be attached to our brand name. Finally, we use asp-area, asp-controller, and asp-action attributes to direct the user to the home page whenever our brand is clicked. 
```
         <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target=".navbar-collapse" aria-controls="navbarSupportedContent"
                 aria-expanded="false" aria-label="Toggle navigation">
             <span class="navbar-toggler-icon"></span>
         </button>
```
This next part is the button that will appear when the window is shrunk. This button is a drop-down menu with the following things inside. 
```
         <div class="navbar-collapse collapse d-sm-inline-flex justify-content-between w-100">
```
This will handle the collapsible menu layout. Everything inside this div will include the elements placed inside the drop-down menu. Keep in mind, this will only appear when the window shrinks. 
```
             <form class="d-flex mx-auto" role="search" method="GET" action="/search">
                 <input class="form-control" type="search" placeholder="Search RRReddit" aria-label="Search">
             </form>
```
To match Reddit, we want to create a centered search bar. We use <form> for submitting of a user's input. We get this centered horizontally using d-flex and mx-auto classes. Then we add the role="search" to indicate that the form is used for searching purposes. Then we include a placeholder text to help indicate the purpose for users. Next, we move onto our right aligned buttons.  
```
             <ul class="navbar-nav ml-auto">
                 <li class="nav-item">
                     <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">
                         <i class="bi bi-plus-lg"></i> Create
                         <!-- will be changed to match Coby code-->
                     </a>
                 </li>
```
This button is for creation of posts. It is currently just a placeholder for now until later sprints implement it. For now, it maps to our privacy page. It uses our custom nav-link class as well as applying a dark color to text. The icon used is a plus symbol. 
```
                 <li class="nav-item">
                     <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">
                         <i class="bi bi-person-circle"></i> Account
                     </a>
                 </li>
             </ul>


         </div>
     </div>
 </nav>
```
This is the second button located at the right of our nav bar. This button uses our custom nav-link class as well as applying a dark color to text. It also maps to our privacy page for now. The icon used is a person symbol. Now moving on, we also have the sidebar creation in the layout page. This sidebar was made for the following task.


## As a developer, I will map out what the landing page will look like

This task involved matching the Reddit landing page. So additionally, from the navbar we also wanted to have a sidebar. This task also dealt with putting placeholders in place to showcase what we're expecting our website to look like in the future. Further explanation will be given later. To start, let's go over styling choices made for the sidebar. 
```
<style>
    #sticky-sidebar {
        background-color: rgba(255, 255, 255, 0.85); 
        border-right: 1px solid #d3d3d3; 
        box-shadow: 2px 0 5px rgba(0, 0, 0, 0.1); 
    }
```
We first make a class to style the look of the sidebar. For the background color I went with a transparent background with a slight white tint. For the border, I did a grey border to separate the sidebar from content. Then lastly, I added a shadow. 
```
        #sticky-sidebar .nav-link {
            color: #000; 
            padding: 10px 15px;
            font-weight: 500; 
            border-radius: 4px; 
            transition: background-color 0.3s ease, color 0.3s ease;
        }
```
This class deals with how the links in the sidebar will look. The text color will be black, there is some padding added, font weight, a border, and a transition for hovering.
```
            #sticky-sidebar .nav-link:hover {
                background-color: rgba(0, 0, 0, 0.05); 
                color: #0079d3; 
            }
</style>
```
On hover, apply a gray background while also changing the color text to blue. 
```
 #sticky-sidebar {
     top: 56px; 
     left: 0;
     width: 200px; 
     height: calc(100vh - 56px); 
     z-index: 1000; 
 }
```
This class deals with sidebar positioning. We want it to start a little lower, on the left side, have a width of 200 and a lower z-index score to ensure it stays behind navbar. Height is calculated by subtracting the nav bar height.
```
 .main-content {
     margin-left: 240px; 
     padding-top: 56px; 
 }
```
This class ensures that main content gets shifted left and down to account for the sidebar and navbar. Now let's move onto the creation of the sidebar. 


```
<div id="sticky-sidebar" class="position-fixed">
    <div class="nav flex-column flex-nowrap vh-100 overflow-auto p-2">

        <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Index">
            <i class="bi bi-house-fill"></i> Home
        </a>

        <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Explore">
            <i class="bi bi-search-heart"></i> Explore
        </a>
```
First we give it a unique id and make the sidebar "sticky". this means it stays in a fixed postion as the user scrolls. Then we arrange the sidebar items vertically, prvent wrapping, set the viewport height, allow scrolling inside the sidebar, and add spacing. Then the first two elements we want in our sidebar is Home and explore. These are links that point to their respective page. 
```

        <div class="nav-item dropdown">
            <a class="nav-link dropdown-toggle" href="#" id="communitiesDropdown" role="button" data-bs-toggle="collapse" data-bs-target="#communitiesMenu" aria-expanded="false" aria-controls="communitiesMenu">
                <i class="bi bi-people-fill"></i> Communities
            </a>

            <div class="collapse" id="communitiesMenu">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Action">r/Action</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Comedy">r/Comedy</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Drama">r/Drama</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Fantasy">r/Fantasy</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Horror"> r/Horror </a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Mystery">r/Mystery</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Romance">r/Romance</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="ScienceFiction">r/Science Fiction</a>
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Thriller">r/Thriller</a>

</div>
        </div>
        <hr>
```
Next we want a dropdown menu for communities. We first define it, style it to be clickable, use Bootstrap collapse functionality, and put the content inside of collapse. All the content in here is the subreddit names. Each subreddit points to their respective page using the home controller. 
```

        <div class="nav-item dropdown">
            <a class="nav-link dropdown-toggle" href="#" id="ResourcesDropdown" role="button" data-bs-toggle="collapse" data-bs-target="#resourcesMenu" aria-expanded="false" aria-controls="resourcesMenu">
                <i class="bi bi-info-circle"></i> Resources
            </a>

            <div class="collapse" id="resourcesMenu">
                <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Info">About RRReddit </a>
                <!--
                <a href="#" class="nav-link">Whatever else</a>
                -->
            </div>
        </div>
        <hr>


    </div>
```
Finally we want to do a dropdown for resources. This is set up similar to how communities work. The last part we need to go over is how the homeController is used to open each page. 

## As a developer, I will have topics be clickable that lead to a different page

This task refers to the homeController functions used in the communties drop down menu. The functions are below:

```
public IActionResult Action()
{
    return View();
}

public IActionResult Comedy()
{
    return View();
}

public IActionResult Drama()
{
    return View();
}

public IActionResult Fantasy()
{
    return View();
}

public IActionResult Horror()
{
    return View();
}

public IActionResult Mystery()
{
    return View();
}

public IActionResult Romance()
{
    return View();
}

public IActionResult ScienceFiction()
{
    return View();
}

public IActionResult Thriller()
{
    return View();
}
```

These simply open up the respective view page that has the same name as the function. 




