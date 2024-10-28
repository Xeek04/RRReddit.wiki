
# Tori's User Story: As a user, I can join a subreddit.

## Task: As a user, I can see what subreddits I joined on my account page.
Coby has made the account page, and I have gone in and added a "View Joined Subreddits" button. This button fetches from the database what subreddits are under the user and will print it to a model in this view.
The two files I used for this task are Privacy.cshtml and HomeController.cs
Privacy.cshtml focuses on the frontend while HomeController.cs focuses on the backend.


### Frontend:
The first thing we want to do for accomplishing this task is creating a button called "View Joined Subreddits".
As the name applies, pressing this button should display a model that shows what subreddits a user has joined. 
To tackle creating the button we have the following code. 
```
<button class="btn btn-light subreddit-button" data-bs-toggle="modal" data-bs-target="#subredditsModal" id="fetchSubreddits">
    View Joined Subreddits
</button>
```
This button uses Bootstrap classes for consistent styling. Once we have our button to trigger the model, our next step is creating our model. 

Below is how we decided to set up our subredditsModal. The goal for this model is to populate dynamically with the joined subreddit names.
```
<div class="modal fade" id="subredditsModal" tabindex="-1" aria-labelledby="subredditsModalLabel" aria-hidden="true">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="subredditsModalLabel">Joined Subreddits</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
            </div>
            <div class="modal-body">
                <ul id="subredditsList" class="list-group">
                    <!-- code in javaScript will insert list items here -->
                </ul>
            </div>
        </div>
    </div>
</div>
```
We decided to use a simple design using Bootstrap that would also include a Bootstrap-styled list. The functions at the bottom of our page will populate this model where we indicated. 

Let's look at the first function.
```
var joinedSubreddits = [];

document.getElementById('fetchSubreddits').addEventListener('click', function () {
    fetch('/Home/GetSubreddits') 
        .then(response => response.json())
        .then(data => {
            
            joinedSubreddits = data;

            updateSubredditList();
        })
        .catch(error => console.error('Error fetching subreddits:', error));
});
```
We want to first create a variable for saving our user's joined subreddits called joinedSubreddits. To populate this array we will have to get the data from our database. We do this using AJAX to connect to our database and take the information we need. We use an event listener for our button that will call the following function. First, we will fetch our controller using its route and pull out its response which is the data we want as JSON. Then we are able to put that data into our local variable. Next, we want to update our model using this data. We do this using the function updateSubredditList() which is below:
```
function updateSubredditList() {
    var subredditsList = document.getElementById('subredditsList');
    subredditsList.innerHTML = ''; 

    // Dynamically create list items based on the array
    joinedSubreddits.forEach(function (subreddit) {
        var listItem = document.createElement('li');
        listItem.textContent = subreddit;
        listItem.classList.add('list-group-item'); //adds Bootstrap styling
        subredditsList.appendChild(listItem);
    });
}
```
This function deals with dynamically updating the list of subreddits in our modal. We first want to get where we will be inserting this list which is done by the variable subredditsList using the ID of the same name. We then clear any existing list and start population. We use a forEach loop on our data stored in joinedSubreddits. We have to create a new element 'li' for each list element we add. Then update the new list item with its respective name and add some Bootstrap styling to it. Finally, we want to append our new document element to the correct position of subredditsList. This will dynamically create list items based on our array. 


***


### Backend:
As you can see in our function created for the eventListener of 'fetchSubreddits' we use the path /Home/GetSubreddits. This refers to a function used in our HomeController.cs

```
[HttpGet]
public async Task<IActionResult> GetSubreddits()
{
    var user = await _users.Find(_ => true).FirstOrDefaultAsync();
    var subredditsString = user.Subreddits;

    if (string.IsNullOrEmpty(subredditsString))
    {
        subredditsString = "Your not apart of any yet... Join some Subreddits!!";
    }

    var subredditList = subredditsString.Split(", ").ToList();

    return Json(subredditList);
}
```
This function involves retrieving the subreddits field for the user from the database, converting the comma-separated Subreddits string into an array format, and returning that array as a JSON object. It also handles if no subreddits are joined then a default message is given. The first step is noting that the variable _users is defined as
```
private readonly IMongoCollection<DatabaseUser>? _users;
```
This piece refers to the MongoDB collection storing user data that has subreddits attached. Using this, we first fetch the user's subreddits field as a single string. This is a string by design choice of saving subreddits as a single string in the database. Next, we want to handle if that string is empty or null. We do that by applying the built-in function .IsNullOrEmpty to our string. If this returns true, then we pass in our default message. If not, we move on to splitting our string into an array. Our single string in the database is saved using commas so that will be our splitting point for our array. Finally, after acquiring this array we want to return it as a JSON object. 





***
***



## Task: As a developer, I will use a model class for the subreddit pages.
We have a total of 9 subreddits so there are 9 files that needed to be created. To quickly list them:
* Action.cshtml
* Comedy.cshtml
* Drama.cshtml
* Fantasy.cshtml
* Horror.cshtml
* Mystery.cshtml
* Romance.cshtml
* ScienceFiction.cshtml
* Thriller.cshtml

The pages will be called in our _Layout.cshtml and Explore.cshtml views. The calling of the subreddit pages are handled by functions in the HomeController.cs . To describe the creation of these files I will walk through the steps taken for our Action subreddit. Then these steps can be applied to the rest of the subreddits with minor tweaks. 

# Frontend: 
Let's first discuss some styling choices we made. 

