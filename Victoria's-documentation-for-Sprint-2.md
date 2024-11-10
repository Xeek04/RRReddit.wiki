
# Tori's User Story: As a user, I can join a subreddit.
This sprint I had the following tasks:
* As a developer, I will use a model class for the subreddit pages
* As a developer, I will have the explore page linked to each subreddit page via cards 
* As a developer, I will implement a functional join button on the subreddit pages and explore page
* As a developer, I will implement toast notification to notify the user that they joined/left a subreddit
* As a user, I can see what subreddits I joined on my account page
* As a developer, I will link the creating post function to each subreddit page (shared)

I have accomplished these tasks and will describe them in this documentation. Some tasks like the joining functionality and toast notifications will be inside of other task's individual documentation parts. I will include frontend/backend for each task. They will be headers that fall under the umbrella of that task. If that was confusing let me explain a little farther, the task "As a developer, I will have the explore page linked to each subreddit page via cards" will have two headers under it called "Frontend:" and "Backend:" but it will also have headers under it for the tasks "functional join button" and "toast notifications". These tasks are under this main task because they were used inside this umbrella. Hence if you want to see those two tasks independently you must go inside the main task first.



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
     var email = HttpContext.Session.GetString("UserEmail");
     var name = email.Split('@')[0];

     if (string.IsNullOrEmpty(email))
     {
         return Json(new { message = "User not logged in." });
     }

     var user = await _users.Find(u => u.UserName == name).FirstOrDefaultAsync();

     if (user == null)
     {
         return Json(new { message = "User not found." });
     }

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
This piece refers to the MongoDB collection storing user data that has subreddits attached. We first find the specific user that is logged in by taking in their email. Then we want to split that email by @ and save the front part which signals their username. Then we place a simple if statement for double checking the user is logged in properly. If so, then we move on to actually finding the user in our database using the name variable we created. We also place another if statement for checking that if the user is not found in our database. Using this, we then fetch the user's subreddits field as a single string. This is a string by design choice of saving subreddits as a single string in the database. Next, we want to handle if that string is empty or null. We do that by applying the built-in function .IsNullOrEmpty to our string. If this returns true, then we pass in our default message. If not, we move on to splitting our string into an array. Our single string in the database is saved using commas so that will be our splitting point for our array. Finally, after acquiring this array we want to return it as a JSON object. 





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


### Frontend: 
Let's first discuss some styling choices we made. These classes will go at the top of our file inside of <style> in our head span. 
```
body {
    background-color: #f6f7f8;
}
```
We want the background color to be white, so we use the Hex value to accomplish this.
```
.subreddit-header {
    background-color: #0079d3; 
    color: white;
    padding: 20px;
    margin-left: 110px;
}
```
We want our header to stand out, so we make the background color blue with white text. We also want to make it visually pleasing, so we add padding to the edges. Finally, we must shift left a little to account for the left sidebar. By shift left I mean that that element will be starting from the left-hand side of the screen shifted left by 100px. 
```
.subreddit-title {
    font-size: 2.5rem;
    font-weight: bold;
}
```
This class focuses on the text inside of our header. We want this text to be big, so we increase its size and weight. 
```
.create-post-button {
    margin-top: 10px;
}
```
This is how we positioned the create button. 
```
.join-button {
    margin-top: 10px;
    margin-left: 30px; 
}
```
This is how we positioned the join button. We also shifted it left a little to make some space between the two buttons. 
```
/* changine between join and joined */
.joined {
    background-color: #28a745 !important;
    color: white !important;
}
```
This class is how our button will toggle between join and joined. We will update the inner text of the button during our function, but this class will handle the color change. We want it to change to green when it is joined, and the text will be changed to white for better appearance. 
```
.main-content {
    display: flex;
    justify-content: space-between;
    margin-left: 100px; 
}
```
This class handles flexibility while ensuring a good spacing in our elements. We also must shift left to account for the sidebar.  
```
.content-area {
    flex: 0 0 65%;
    padding: 20px;
}
```
This class is used for our placeholder cards specifically its display.
```
.card {
    background-color: white;
    border: none;
    margin-bottom: 15px;
    padding: 20px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
}
```
This class is also used with the placeholder cards. It also deals with the display by changing the appearance of our boxes. 
```
.sidebar {
    flex: 0 0 30%;
    background-color: white;
    padding: 20px;
    box-shadow: 0px 4px 8px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
    margin-left: 20px;
    height: 400px; /*if want more in sidebar, update this*/
}
```
This is where our right most sidebar is handled. 
```
.sidebar h5 {
    font-weight: bold;
    color: #333; 
}
```
Our header texts in the sidebar should be bold and black in color. 
```
.sidebar p {
    font-size: 0.9rem;
}
```
Our texts in sidebar will be of this size. 

Also important to note that we have a class for our toast notifications as well. 
```
.toast-container {
    position: fixed;
    top: 70px; 
    right: 20px;
    z-index: 1055; 
}
```
This class handles our toast container. We want our notifications to be at the top right of our screen. Preferably between the nav bar and the subreddit header. We also attach a high index value to ensure that our toast is in front of other elements on the page. 



Now moving on to our body. We will have to make our header, placeholder cards, sidebar, and toasts. To start, how header container is given below.
```
<div class="subreddit-header">
    <div class="container">
        <h1 class="subreddit-title">r/Action</h1>

        <button class="btn btn-light create-post-button">Create Post</button>
        <button class="btn btn-light join-button" id="joinButton">Join</button>

    </div>
</div>
```
This is where we provide the title of our subreddit which is r/Action. We also place our two buttons inside here. Our buttons use simple Bootstrap styling. When creating the rest of the subreddits, ensure that the title is changed to match the page being created.


The next two boxes of code will be placed inside a div with the class main-content like so `<div class="container mt-4 main-content">`. This applies that shift left needed while also using some Bootstrap styling. First we have our placeholder cards below.
```
<div class="content-area">
    <div class="card">
        <h5>Post 1</h5>
        <p>action action action</p>
    </div>

    <div class="card">
        <h5>Post 2</h5>
        <p>Placeholder example</p>
    </div>

    <div class="card">
        <h5>Post 3</h5>
        <p>Placeholder example</p>
    </div>
</div>
```
These are simply made cards that just showcase the idea we have planned for our website. Coby has updated this code to dynamically create these cards whenever the create button is activated. The last element inside of main-content is our right-hand sidebar.
```
<div class="sidebar">
    <h5>About Community</h5>
    <p>
        Join the Action community for discussions about adrenaline-fueled films.
        Explore the world of high-risk stunts, intense battles, and heart-pounding excitement.
    </p>

    <hr>

    <h5>Rules</h5>
    <ul>
        <li>Only praise stunts that defy physics; anything realistic will be politely ignored.</li>
        <li>Spoilers must be handled like a ticking time bomb—diffuse them with a spoiler warning.</li>
        <li>Explosions in the movie? Your post needs to match that energy—make it exciting!</li>
        <li>Follow general subreddit rules</li>
    </ul>

</div>
```
This is also a simple element that gives general information about the subreddit. We first want to describe what movies can be expected inside this genre. Then we added some fun rules in the form of lists that tie with this genre. When creating the rest of the subreddit pages, these texts will need to be altered to match the current genre. 

### Toast implementation Frontend
Finally, we have our toast container. 
```
<div class="toast-container">
    <!-- join notification -->
    <div id="toastJoin" class="toast align-items-center text-white bg-success border-0" role="alert" aria-live="assertive" aria-atomic="true">
        <div class="d-flex">
            <div class="toast-body">
                You have joined the Action subreddit!
            </div>
            <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Close"></button>
        </div>
    </div>

    <!-- leave notification -->
    <div id="toastLeave" class="toast align-items-center text-white bg-danger border-0" role="alert" aria-live="assertive" aria-atomic="true">
        <div class="d-flex">
            <div class="toast-body">
                You have left the Action subreddit.
            </div>
            <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Close"></button>
        </div>
    </div>
</div>
```
As you can see what have a toast notification for joining and leaving. They are structured almost identically besides having separate ids, different text, and background color. The bg-success for joining will appear as green while the bg-danger for leaving will appear as red. These notifications use Bootstrap styling for a better appearance. The calling of the notifications will be handled in our functions script. 



First let's note important variables to be created.
* var joinButton = document.getElementById("joinButton");
* var toastJoin = new bootstrap.Toast(document.getElementById("toastJoin"));
* var toastLeave = new bootstrap.Toast(document.getElementById("toastLeave"));
* var subredditName = "r/Action"; 
* var userSubreddits = []; 
We want to be able to easily reference the join button and toast elements. We can do this by getting the element Id and saving it to a variable. Then to make our life easier we want to save our subredditName inside a variable. This is beneficial for when you need to make all the other subreddit pages. You will just have to update this one variable. Finally, we create an empty array that will hold the subreddits the user decides to join. 


Our first function will handle fetching the initial list of joined subreddits from the database.
```
function fetchJoinedSubreddits() {
    fetch('/Home/GetJoinedSubreddits')
        .then(response => response.json())
        .then(data => {
            userSubreddits = (data[0] === "Your not apart of any yet... Join some Subreddits!!") ? [] : data;
            updateButtonState(); 
        })
        .catch(error => console.error('Error fetching subreddits:', error));
}
```
This function calls the HomeController's function GetJoinedSubreddits. The response of that function will be a JSON element that we will save. We then use a ternary operator to easily decide what to do if the list is empty. To explain, if the first element in the data list is the default "empty" string than our UserSubreddits will take in an empty list. If that statement reads as false, then our variable will take in the data collected from the response. Our next step is updating the button states to properly match if the user is joined. We do this by calling the following function.
```
function updateButtonState() {
    if (userSubreddits.includes(subredditName)) {
        joinButton.textContent = 'Joined';
        joinButton.classList.add("joined");
    } else {
        joinButton.textContent = 'Join';
        joinButton.classList.remove("joined");
    }
}
```
### As a developer, I will implement a functional join button.
**_I added this header to make it easier for navigation. If you just got here, the function above and below this deals with creating a functional join button. These functions along with what will be called in the HomeController are key to joining/leaving functionality of subreddits._**

This function will read if our local variable contains the subredditName. If we get back true than we want to update the join button. We change the text to 'Joined' simply using a built-in function and then we add our class .joined from our styling section in head. If the if-else statement returns false than we update the text to 'Join' and take off the .joined class. Our next step is handling when the join button is activated. We do this using the following function.
```
joinButton.addEventListener('click', function () {
    var action = userSubreddits.includes(subredditName) ? 'unjoin' : 'join';

    console.log("Initial subreddits list:", userSubreddits);

    if (action === 'join') {
        userSubreddits.push(subredditName);
        console.log(`Added ${subredditName} to list`);
    } else {
        userSubreddits = userSubreddits.filter(sub => sub !== subredditName);
        console.log(`Removed ${subredditName} from list`);
    }

    console.log("Final subreddits list:", userSubreddits);

    updateButtonState();
    showToast(action === 'join'); 

    saveSubreddits(action);
});
```
This EventListener deals with adding and removing subreddits from our local list. To be clear it is not the EventListener specifically handling this but instead the function created inside the EventListener. To start, first we want to know what action is being called into play. We accomplish this using a ternary operator to read if the subreddit is inside the list then we want to unjoin, if it is not then we want to join. Console logs are not necessary to the logic here, but it helped me understand things during debugging. Next we use an if-else statement to update the local list. If our action turns out to be join than we simply push our subreddit into the array. If it is unjoin then we need to filter out the subreddit from our array. We now must update our button state to reflect what the user just did. We also want to show our toast depending on the action. If our action was join than true will be passed else false. Once our local list is updated, we then want to save it into our database using the function saveSubreddits.
```
function saveSubreddits() {
    const updatedSubredditsString = userSubreddits.length > 0 ? userSubreddits.join(', ') : "Your not apart of any yet... Join some Subreddits!!";

    fetch('/Home/UpdateSubredditStatus', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ updatedSubreddits: updatedSubredditsString })
    })
        .then(response => response.json())
        .then(data => {
            console.log("Updated subreddits:", data);
            
        })
        .catch(error => console.error('Error saving subreddits:', error));
}
```
To start we use another ternary operator to easily handle an empty case. If the length of our list is greater than zero than that means we have elements that need to get joined by commas into a single string. If that is false then we have a no joined subreddits, so we want to pass our default message. We use the function in our HomeController called UpdateSubredditStatus that is a post method. We send it our freshly made variable that will be stringified using JSON. The variable updatedSubreddits is from our UserModel that is a class to handle incoming request for the controllers that handle updating subreddits. If all goes well, we included a console log to show what got pushed into the database. Our last function is handling calling toast.
```
function showToast(joined) {
    if (joined) {
        toastJoin.show();
    } else {
        toastLeave.show();
    }
}
```
### Toast implementation Backend
This is a simple function that displays the proper toast function. The joined parameter is passed from the joinButton.addEventListener which involves reading the action. Basically, if joined is true then we use our previous created toastJoin variable and attach .show() which is a function used with toast. That does what it says and shows the toast. If showToast is called and is passed false, then that means we want to show the leaving notification. Also note that this script `<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>` is needed for Bootstrap toast functionality. 



***



### Backend:
As you can see in our functions we use two paths:
* /Home/GetJoinedSubreddits
* /Home/UpdateSubredditStatus
These refer to functions that are created in our HomeController.cs

The first function to cover is GetJoinedSubreddits. Keep in mind we are using the instantiated variables `private readonly IMongoCollection<DatabaseUser>? _subreddits;` and `_subreddits = mongoDatabase.Database?.GetCollection<DatabaseUser>("subreddits");`
```
        [HttpGet]
        public async Task<IActionResult> GetJoinedSubreddits()
        {
            var email = HttpContext.Session.GetString("UserEmail");
            var name = email.Split('@')[0];

            if (string.IsNullOrEmpty(email))
            {
                return Json(new { message = "User not logged in." });
            }

            var user = await _users.Find(u => u.UserName == name).FirstOrDefaultAsync();

            if (user == null)
            {
                return Json(new { message = "User not found." });
            }

            var subredditsString = user?.Subreddits ?? "";

            return Json(subredditsString.Split(", ").ToList());
        }
```
This function is used for getting the joined subreddits under a user. We first get the user by using a .Find call that we explained before. We than create a variable for storing the string collected from the database under the user's subreddits. Finally, we return a JSON object of that string being split by commas and made into a list. The next function is the UpdateSubredditStatus that handles taking in our local list, converting it to a string, and pushing it into the subreddits field.
```
[HttpPost]
public async Task<IActionResult> UpdateSubredditStatus([FromBody] UpdateSubredditRequest request)
{
    Console.WriteLine($"Received request to update subreddits: {request.UpdatedSubreddits}");

    var email = HttpContext.Session.GetString("UserEmail");
    var name = email.Split('@')[0];

    if (string.IsNullOrEmpty(email))
    {
        return Json(new { message = "User not logged in." });
    }

    var user = await _users.Find(u => u.UserName == name).FirstOrDefaultAsync();

    if (user == null)
    {
        Console.WriteLine("User not found");
        return BadRequest(new { success = false, message = "User not found" });
    }

    var currentSubredditsString = user.Subreddits ?? "Your not apart of any yet... Join some Subreddits!!";
    Console.WriteLine($"Current subreddits in database: {currentSubredditsString}");

    var currentSubredditsList = currentSubredditsString == "Your not apart of any yet... Join some Subreddits!!"
                                ? new List<string>()
                                : currentSubredditsString.Split(", ").ToList();

    var updatedSubredditsList = request.UpdatedSubreddits.Split(", ").Where(s => !string.IsNullOrEmpty(s)).ToList();
    Console.WriteLine($"Updated subreddits list to save: {string.Join(", ", updatedSubredditsList)}");

    if (currentSubredditsList.SequenceEqual(updatedSubredditsList))
    {
        Console.WriteLine("No changes detected, skipping database update");
        return Json(new { success = true, message = "No changes made" });
    }

    var updateFilter = Builders<DatabaseUser>.Filter.Eq(u => u.Id, user.Id);
    var updateDefinition = Builders<DatabaseUser>.Update.Set(u => u.Subreddits, string.Join(", ", updatedSubredditsList));

    var updateResult = await _users.UpdateOneAsync(updateFilter, updateDefinition);
    if (updateResult.ModifiedCount > 0)
    {
        Console.WriteLine($"Successfully updated subreddits to: {string.Join(", ", updatedSubredditsList)}");
        return Json(new { success = true, message = "Subreddits updated successfully" });
    }
    else
    {
        Console.WriteLine("Database update failed");
        return BadRequest(new { success = false, message = "Database update failed" });
    }
}
```
Let's note that the console logs in this function are purely for debugging purposes. There is a lot going on in this function, so it helped me see the logic behind everything. To start, first we want to fetch the user like we have been doing. If the user is null than we want to be given an error. Next, we can put the data collected into the variable currentSubredditsString. We will either have a string of subreddits or the default message string. If the current string is the default message than we account for that by initializing the list as empty. Carrying on, we now update the list based on the incoming request. We want to handle if the lists are the same then there is nothing to update. We return early and pass a success. If not, then that means the lists are different, so we want to update the user's subreddits field in the database. To accomplish this, we instantiate and use three variables for updating. Finally, if we modified then our if statement will return true and if not, we will get a false, update failed message. 




***
***


## As a developer, I will have the explore page linked to each subreddit page via cards.
This page will show all the subreddits in forms of card in a line. Each box will have a functional join button that updates to database. You will also be able to click on the subreddit card and that will open up the respective subreddit page. 

### Frontend:
First, let's go over some styling choices we made. These classes will go at the top of our file inside of <style> in our head span.

```
/* Styles for the explore cards */
.explore-card {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    margin-left: 100px; 
    height: 100%; 
}
```
This class focuses on the layout of the individual cards. We want a noticable border, a box-shadow to appear when hovering, and a set height. We also need to take account of the left sidebar and shift the cards over.  
```
    .explore-card .card-body {
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        color: black;
    }
```
This class focuses on the text that will be inside of the cards. We want the text to fill up the cards and read like regular.
```
.row-cols-1 .col {
    display: flex;
    align-items: stretch;
}
```
This class was added to help responsiveness when adjusting the row. 
```
.explore-card:hover {
    transform: translateY(-5px);
    box-shadow: 0px 4px 15px rgba(0, 0, 0, 0.1);
}
```
This class focuses on how the havering will look. The transform and box-shadow are called in the previous .explore-card class. 
```
.explore-card img {
    width: 100%;
    height: 150px;
    object-fit: cover;
}
```
This class deals with how the image functions inside the card. We want an image towards the tops of our cards. 
```
.join-btn {
    background-color: #0079d3;
    color: white;
    transition: background-color 0.3s ease;
}
```
This class focuses on how the join button will look and how the transition will happen for hover. Our general join button will have a shade of blue with white text.
```
    .join-btn:hover {
        background-color: #0056b3;
    }
```
On hover this class will turn the join button to a darker shade of blue.
```
.joined {
    background-color: #28a745 !important; /* green */
    color: white !important;
}
```
This class is what is responsible for changing the button to 'Joined'. It will change the color and we will change the text in our script.
```
/* Toast container positioning */
.toast-container {
    position: fixed;
    top: 70px; 
    right: 20px;
    z-index: 1055; 
}
```
This class handles our toast container. We want our notifications to be at the top right of our screen. Preferably between the nav bar and the subreddit header. We also attach a high index value to ensure that our toast is in front of other elements on the page.
```
.explore-page-container {
    padding-top: 10px; 
}
```
This class was added to lower our elements a little in order to not overlap our navbar. 


Now moving on to our body. We will have a total of nine cards. I will walk through the steps of the creation of one. To create the rest is simply copy paste with a tiny bit of change. To start we have our class for the container as a whole. 
```
<div class="container-fluid explore-page-container">
    <div class="container">
        <h1 class="my-4 text-center">Explore Communities</h1>

        <!-- Card Grid for Explore Page -->
        <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
```
This container uses Bootstrap styling and responsiveness. We also apply some of custom class from style. All of the cards will then fall into this container. Hence at the end of implementing your nine cards, you need to include three ending </div> statements. Moving on, let's start with the creation of the first subreddit's card.
```
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Action">
    <div class="card explore-card">
        <img src="https://cdn-icons-png.flaticon.com/512/4081/4081692.png" alt="Action Image">
        <div class="card-body">
            <h5 class="card-title">r/Action</h5>
                <p class="card-text">Explore pulse-pounding films full of intense action, daring stunts, and explosive excitement.</p>

                <span class="btn join-btn w-100" id="joinButton_Action" onclick="toggleJoin(event, 'r/Action')">Join</span>
                
        </div>
    </div>
    </a>
</div>
```
This card is the r/Action genre as can be seen by the various parts that include "Action" text. This card uses Bootstrap styling along with some custom classes we created. Note that there is a call to the HomeController for the asp-"Action". This is a function that will open up the Action subreddit page called Action.cshtml . There is also a visible link included which is actually the image we will use for this card. Then we include the title and a generic sentence for the user to be informed what the subreddit r/Action is about. Finally, we include a join button with a unique id and an onclick action. Keeping the same naming convention for the join id and onclick is important when it comes to our functions in the script. That is all it takes to create one of our cards for the explore page. Now for the creation of the next eight, you must change asp-action, the image, title, body text, and join button parts to match the current subreddit. I will include the rest of the code for the other genres, but the explanation stays the same for the logic. 
```
<!-- genre box 2 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Comedy">
        <div class="card explore-card">
            <img src="https://icon-library.com/images/comedy-icon/comedy-icon-23.jpg" alt="Comedy Image">
            <div class="card-body">
                <h5 class="card-title">r/Comedy</h5>
                <p class="card-text">Join in for lighthearted conversations about films designed to entertain and make you laugh</p>

                <span class="btn join-btn w-100" id="joinButton_Comedy" onclick="toggleJoin(event, 'r/Comedy')">Join</span>
                
            </div>
        </div>
    </a>
</div>

<!-- genre box 3 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Drama">
        <div class="card explore-card">
            <img src="https://cdn4.iconfinder.com/data/icons/school-subjects/256/Theatre-2-512.png" alt="Drama Image">
            <div class="card-body">
                <h5 class="card-title">r/Drama</h5>
                <p class="card-text">Discuss powerful narratives and emotionally rich films that delve into real-life struggles and relationships.</p>

                <span class="btn join-btn w-100" id="joinButton_Drama" onclick="toggleJoin(event, 'r/Drama')">Join</span>

            </div>
        </div>
    </a>
</div>

<!-- genre box 4 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Fantasy">
        <div class="card explore-card">
            <img src="https://static.vecteezy.com/system/resources/previews/000/125/714/original/vector-free-fantasy-icons.jpg" alt="Fantasy Image">
            <div class="card-body">
                <h5 class="card-title">r/Fantasy</h5>
                <p class="card-text">Step into discussions about fantastical worlds, magical creatures, and epic adventures.</p>

                <span class="btn join-btn w-100" id="joinButton_Fantasy" onclick="toggleJoin(event, 'r/Fantasy')">Join</span>

            </div>
        </div>
    </a>
</div>

<!-- genre box 5 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Horror">
        <div class="card explore-card">
            <img src="https://cdn-icons-png.flaticon.com/512/2589/2589413.png" alt="Horror Image">
            <div class="card-body">
                <h5 class="card-title">r/Horror</h5>
                <p class="card-text">Share your thoughts on spine-chilling films that evoke fear, suspense, and the supernatural.</p>

                <span class="btn join-btn w-100" id="joinButton_Horror" onclick="toggleJoin(event, 'r/Horror')">Join</span>

            </div>
        </div>
    </a>
</div>

<!-- genre box 6 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Mystery">
        <div class="card explore-card">
            <img src="https://cdn-icons-png.flaticon.com/512/4114/4114763.png" alt="Mystery Image">
            <div class="card-body">
                <h5 class="card-title">r/Mystery</h5>
                <p class="card-text">Unravel the most complex plots and puzzles in mind-bending mystery films.</p>

                <span class="btn join-btn w-100" id="joinButton_Mystery" onclick="toggleJoin(event, 'r/Mystery')">Join</span>

            </div>
        </div>
    </a>
</div>

<!-- genre box 7 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Romance">
        <div class="card explore-card">
            <img src="https://cdn-icons-png.flaticon.com/512/4283/4283635.png" alt="Romance Image">
            <div class="card-body">
                <h5 class="card-title">r/Romance</h5>
                <p class="card-text">Talk about heartfelt films about love, relationships, and the emotional highs and lows they bring.</p>

                <span class="btn join-btn w-100" id="joinButton_Romance" onclick="toggleJoin(event, 'r/Romance')">Join</span>

            </div>
        </div>
    </a>
</div>

<!-- genre box 8 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="ScienceFiction">
        <div class="card explore-card">
            <img src="https://static.vecteezy.com/system/resources/previews/007/665/778/large_2x/science-fiction-icon-set-free-vector.jpg" alt="Science Fiction Image">
            <div class="card-body">
                <h5 class="card-title">r/Science Fiction</h5>
                <p class="card-text">Explore futuristic worlds, advanced technology, and imaginative concepts that challenge reality.</p>

                <span class="btn join-btn w-100" id="joinButton_ScienceFiction" onclick="toggleJoin(event, 'r/ScienceFiction')">Join</span>

            </div>
        </div>
    </a>
</div>

<!-- genre box 9 -->
<div class="col">
    <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Thriller">
        <div class="card explore-card">
            <img src="https://cdn-icons-png.flaticon.com/512/4114/4114756.png" alt="Thriller Image">
            <div class="card-body">
                <h5 class="card-title">r/Thriller</h5>
                <p class="card-text">Dive into gripping films that keep you guessing with suspenseful plots and intense, edge-of-your-seat moments.</p>

                <span class="btn join-btn w-100" id="joinButton_Thriller" onclick="toggleJoin(event, 'r/Thriller')">Join</span>

            </div>
        </div>
    </a>
</div>
```

Next, we want to include our toast container for our toast notifications. 
```
<div class="toast-container">
    <div id="toastJoin" class="toast align-items-center text-white bg-success border-0" role="alert" aria-live="assertive" aria-atomic="true">
        <div class="d-flex">
            <div class="toast-body" id="toastJoinMessage"></div>
            <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Close"></button>
        </div>
    </div>

    <div id="toastLeave" class="toast align-items-center text-white bg-danger border-0" role="alert" aria-live="assertive" aria-atomic="true">
        <div class="d-flex">
            <div class="toast-body" id="toastLeaveMessage"></div>
            <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Close"></button>
        </div>
    </div>
</div>
```
As you can see what have a toast notification for joining and leaving. They are structured almost identically besides having separate ids, different text ids, and background color. The bg-success for joining will appear as green while the bg-danger for leaving will appear as red. These notifications use Bootstrap styling for a better appearance. The calling of the notifications will be handled in our functions script. The set up for this toast model is almost identical to the set up used for all the subreddit pages with the exception of we will update the text inside the notification during our function calls.


To continue, we want to look at the script part of our file. Let's bring attention to some variables we will be using for our functions.
```
var userSubreddits = []; 
var toastJoin = new bootstrap.Toast(document.getElementById("toastJoin"));
var toastLeave = new bootstrap.Toast(document.getElementById("toastLeave"));
```
We want to update our list locally, so we instantiate an empty list variable. Then to make our life easier we save Toast variables that fetch and instantiate toast objects from our toast ids. Keep in mind, you have to include the script `<script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>` for these toast objects functionality. 

Now, let's go over the first function we created. 
```
document.addEventListener('DOMContentLoaded', function () {
    fetch('/Home/GetJoinedSubreddits')
        .then(response => response.json())
        .then(data => {
            userSubreddits = data[0] === "Your not apart of any yet... Join some Subreddits!!" ? [] : data;
            updateButtonStates(); 
        })
        .catch(error => console.error('Error fetching joined subreddits:', error));
});
```
This function calls the HomeController's function GetJoinedSubreddits. The response of that function will be a JSON element that we will save. We then use a ternary operator to easily decide what to do if the list is empty. To explain, if the first element in the data list is the default "empty" string than our UserSubreddits will take in an empty list. If that statement reads as false, then our variable will take in the data collected from the response. Our next step is updating the button states to properly match if the user is joined. We do this by calling the following function.
```
function updateButtonStates() {
    userSubreddits.forEach(subreddit => {
        var subredditKey = subreddit.split('/')[1]; 
        var button = document.getElementById(`joinButton_${subredditKey}`);
        if (button) {
            button.textContent = "Joined";
            button.classList.add("joined");
        }
    });
}
```
This function will handle updating the explore page join buttons when the list is first fetched from the database. userSubreddits now include our imported list so we can perform .forEach to work with our individual subreddits. Keep in mind how we named our ids for each join button; for example, our join button for action was named 'joinButton_Action'. Hence, we now have to extract the key of just the subreddit name from our list elements. We do this by creating a variable called subredditKey that involves splitting a singular userSubreddit's element into a list by the slash and taking the second element which will be just the key needed. For example, we would extract the key like 'Action' from 'r/Action'. Then we want to have a button variable that will fetch the desired join button's id using our key. Finally, we use an if statement with our button and if we get back true than we want to update the join button. We change the text to 'Joined' simply using a built-in function and then we add our class .joined from our styling section in head. Our next step is handling when the join button is activated after the initial updating of the page is done. We do this using the following function.
```
function toggleJoin(event, subredditName) {
    event.preventDefault();
    var button = event.target;

    if (userSubreddits.includes(subredditName)) {
        userSubreddits = userSubreddits.filter(sub => sub !== subredditName);
        button.textContent = "Join";
        button.classList.remove("joined");
        showToast(false, subredditName);
    } else {
        userSubreddits.push(subredditName);
        button.textContent = "Joined";
        button.classList.add("joined");
        showToast(true, subredditName);
    }

    saveSubreddits();
}
```
This function is called during onclick for each joined button. It handles join and unjoin actions as well as updating the local list. At end we call our function to send our updated list to be saved in database. To start, first we want to know what subreddit's join button is being activated and we do this by using a variable called button that is instantiated to event.target which event is a parameter. Next, we want to handle our second parameter which is subredditName. We will use this parameter during our if-else statement with updating our local list. Hence, we first check if our local list contains the subreddit we are working on. If it does, then that means our action must be unjoining that subreddit. We take it out of our local list by filtering it out. Then we want to update the text back to join and take of the .joined class. Lastly, we want to call the function for showing our toast notification and pass a false Boolean along with the subredditName. If our if statements read false, then that means our local list does not include our targeted subreddit meaning we are joining. We want to update the text to joined and add the class .joined to the button. Lastly, we want to call the function for showing our toast notification and pass a true Boolean along with the subredditName. At the end we call our function for saving our local list into the database. 
```
function saveSubreddits() {
    const updatedSubredditsString = userSubreddits.length > 0 ? userSubreddits.join(', ') : "Your not apart of any yet... Join some Subreddits!!";
    fetch('/Home/UpdateSubredditStatus', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ updatedSubreddits: updatedSubredditsString })
    })
        .then(response => response.json())
        .then(data => console.log("Updated subreddits on server:", data))
        .catch(error => console.error('Error updating subreddits on server:', error));
}
```
To start we use a ternary operator to easily handle an empty case. If the length of our list is greater than zero than that means we have elements that need to get joined by commas into a single string. If that is false then we have no joined subreddits, so we want to pass our default message. We use the function in our HomeController called UpdateSubredditStatus that is a post method. We send it our freshly made variable that will be stringified using JSON. The variable updatedSubreddits is from our UserModel that is a class to handle incoming request for the controllers that handle updating subreddits. If all goes well, we included a console log to show what got pushed into the database. Our last function is handling calling toast.
```
function showToast(joined, subreddit) {
    var message;
    var toastElement;

    if (joined) {
        message = `You have joined ${subreddit} !`;
        toastElement = document.getElementById("toastJoinMessage");
        toastJoin.show();
    } else {
        message = `You have left ${subreddit} .`;
        toastElement = document.getElementById("toastLeaveMessage");
        toastLeave.show();
    }

    //attach message to toast ID
    toastElement.textContent = message;
}
```
This function is set up a little differently than our functions created for the subreddit pages. That is because each message will differ depending on the subreddit being joined or left. To handle this, we will create a message variable that will involve using the parameter subreddit. Also, remember when we called this function, we passed a Boolean for the first parameter joined. If we were trying to show a joining toast then true was passed, if we were calling a leaving toast then false was passed. Which leads us to our if-else statement. If joined was true, then our message should be updated saying joining happened to that specific subreddit. We will use the parameter subreddit to specify that subreddit joined. Then we want to get the specific toast element and additionally show that toast. Then if we are leaving, we similarity want to update the message, gram the toast element, and show toastLeave. Finally at the end we update the text for the toast to be our newly created message. 




***



### Backend:
As you can see in our functions we use two paths:
* /Home/GetJoinedSubreddits
* /Home/UpdateSubredditStatus
These refer to functions that are created in our HomeController.cs
These functions have already been explained in the backend topic under the Task: As a developer, I will use a model class for the subreddit pages. The explanation is the same so navigate to that section using the rightmost sidebar. 



