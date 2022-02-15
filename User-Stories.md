


# Games 
 
## Read
* As a user, I can navigate to a page that displays all the currently available games on the website so I can keep up with recent trends.
### Acceptance Criteria:
* There should be a nav link to the /games page.
* Games should be displayed separately and link to pages that display their description and review data.

## Create (BONUS)
* As a logged in user, I can submit games to be added to the website by an administrator so I can complete the sites collection of good games.
### Acceptance Criteria:
* There will be a submissions button on the nav bar taking logged in users to a /submissions page.
* The submissions page will feature the option to request a game to be added to the GoodGames catalog.
* If the user is not logged in, they will be redirected to the login/sign-up page.
* The submit form will have options for the Name and the user's Review of the game.
* The submit form should indicate what information is necessary.
* Upon successful submission the user will be redirected to the /submissions page.
* The user will see their submission update on the submissions page. 
* Upon invalid submission the submission form will re-render with error messages
* An invalid submission is defined as a missing game name value. 

## Update (BONUS)
* As a logged in user, I can update any of my game submission forms via the /submissions page. 
### Acceptance Criteria:
* There will be an update submission button on your submissions page allowing logged in users to update previous game submissions.
* The edit form will have options for the Name and an option user Review of the game.
* The edit form should indicate what information is necessary.
* Upon successful submission of the users edit they will be redirected to the /submissions page.
* Upon invalid submission the user page will re-render with error messages.
* An invalid submission is defined as a missing game name value. 

## Delete (BONUS)
* As a logged in user, I can delete any of my game submission forms via the /submissions page.
### Acceptance Criteria:
* There will be a submission button on the top where the user can view all their submissions.
* The submissions page has a delete button on any created submission.
* Upon successful deletion the game will no longer be in the submissions page.

![WF_GGames_MainPageNoLogin](https://user-images.githubusercontent.com/32913497/153645556-6f7bc8e2-7da0-46a0-a4ff-d29cce979465.png)

# GameShelf

## Read
* As a logged in user I want to be able to view a custom collection of my games, to see currently what I am playing and what I want to play.
### Acceptance Criteria
* As a logged in user, I can access and view my game shelf through the GameShelf nav button on the left.
* I can view my older collections by accessing a link on the left side of the screen.

## Create
* As a logged in user I want to be able to create a collection of video games to meet my current mood.
### Acceptance Criteria
* As a logged in user, I can create my game shelf collection through the GameShelf nav bars Plus Button located next to 
* I can view and press the create collection button the top nav bar of the collections page.

## Update / Delete
* As a logged in user I want to be able to edit and update my GameShelves to keep an accurate collection of the games I own and am interested in.

### Acceptance Criteria
* As a logged in user, I can access and edit my GameShelf collection.
* Access a collection to edit from the left bar.
* Once collection is being displayed you can click an edit button that will display delete buttons next to each name.

![WF_GGames_MainPageLogin](https://user-images.githubusercontent.com/32913497/153654576-8d95eac6-739c-4f22-8e5c-fa2f1917c4e9.png)

# Reviews
## Read 
* As a logged in user, I want to be able to navigate to games and view their reviews so I can keep up with current trends in gaming.
### Acceptance Criteria
* Splash page will display a collection of games ready to be selected, each with their own reviews section.
## Create
* As a logged in user, I want to be able to post reviews on games to give feedback on what I think of the current title.
### Acceptance Criteria
* As a user I can click on any game in the Good Games collection and view reviews for that title.
* As a logged in user I can access and create my own reviews through the add review button next to reviews on the games page.
* When add review button gets selected a modal containing a form will pop up displaying the section for adding my own review.
* As a logged in user I can save my review by selecting the save button at the bottom of the review form.
* Submitting the form will seamlessly add my review to the review section once I hit save.
## Update / Delete
* As a logged in user I want to be able to edit and update my Reviews to keep my public opinions current  and up to date.
### Acceptance Criteria
* As a logged in user, I can access and edit my reviews.
* Once collection is being displayed you can click an edit button that will display delete buttons next to each name.
* Once my review is being displayed you can click the edit icon (pencil) in the top right of the review box.
* Once my review is being edited the edit button will transform into a save button and a delete button to the right of the save button.

![WF_GGames_GamesPage](https://user-images.githubusercontent.com/32913497/153638494-b4bbdd6b-c2c8-412d-a3c4-31c6a87f037c.png)
# Sign-up
* As an unregistered and unauthorized user I want to be able to create an account through a sign-up form. 
### Acceptance Criteria
* I would like to be able to enter a username, password, confirmed password and email. 
* Upon entering valid information and pressing submit my account is created and I am redirected to "/games" displaying the pages game collection. 
* Upon entering invalid information and pressing submit my form is prefilled with my prior information and I am shown error messages detailing what fields are invalid.

# Log In
* As a registered and unauthorized user I want to be able to log into the website using my credentials. 
### Acceptance Criteria
* I can enter my username and password into a log in form. 
* Upon entering correct credentials I am redirected to the "/games" page displaying the pages game collection. 
* Upon entering incorrect credentials the form is pre filled with my prior information and am displayed error messages detailing the incorrect information entered. 

# Log Out
* As a logged in user I want to be able to logout through a button featured on the nav bar. 
### Acceptance Criteria
* While logged in a log-out button appears on the nav bar regardless of what page I am on.
