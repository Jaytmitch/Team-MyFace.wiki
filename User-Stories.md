# User Story 1: User Registration
I would like to register for MyFace account with a username and password of my choosing.

### Priority: High
### Risk: High
### Core Feature
### Story Points: 5

### Task Breakdown:
* Create database with a table for user accounts
* Create registration page
* Create form with fields for username and password
* If taken, print "username taken" on the form
* If not taken, add a new account to the database accounts table using the entered username, and a hash of the password, and redirect user to login page

### Acceptance Test:
1. Navigate to registration page
2. Enter a username and password into the form and submit
3. Ensure that a database entry has been added for the account and verify that the username and password is correct

# User Story 2: Login and Logout
After I register for a MyFace account, I would be able to log in and log out.

### Priority: High
### Risk: Medium
### Core Feature
### Story Points: 4

### Task breakdown:
* Create space for new user to input login information for account
* Create location for user login input
* Create space for user login information
* Create submit button for user after login information is inputted
* Login information will be compared to database
* Login will be accepted if username and password matches
* Login will be denied and throw an error if the input information doesn't match any set within the database
* Create logout option for user

### Acceptance test:
1. If the user hasn't created an account for the platform, then they will be prompted to create a new account
2. If the user provides correct login information, then they will be brought to the main menu
3. If the user provides incorrect login information, then they will be prompted to enter the correct login information, and or create a new account in order to log in
4. If the user wants to log out of their account, then they will click on the logout button

# User Story 3: Post a Status
As a MyFace user, I should be able to post a status update so that my friends can see what I am up to. 

### Priority: High
### Risk: Medium
### Core Feature
### Story points: 5 
### Sub Stories: 

As a MyFace user, I would like the character limit to be less than 300 characters, giving ample space to allow posts to be concise but not lengthy. 
### Task Breakdown: 
* Create button to make a post
* Create textbox to input post text
* Apply backend conditions for the user to only be allowed to type 300 characters 
* Add an error message if post exceeds 300 characters 
* Create button to publish the post 
* Add tweet to profile database and feed 

### Acceptance Test: 
1. Register a user account for MyFace
2. Click the textbox labeled “Post a Status”
3. Enter text into the “Post a Status” textbox 
4. Click the submit button to submit the post 
5. Find the most recent post on a users page at the top of the users feed
6. Log out of MyFace 

# User Story 4: Add a Friend
As a MyFace user, I would like to be able to add other users’ accounts as friends to see their timelines

### Priority: High
### Risk: Medium
### Core Feature
### Story Points: 5

### Task Breakdown:
* Create a friends table in the database
* Create an “add a friend” form on the timeline page with a submit button
* When a username is entered into the form and the submit button is clicked, a post should be created on the timeline associated with the username
* The post should print the username of the sender and have an “accept” and “reject” button
* If the “accept” button is clicked, the two users should become friends and added to the friends table, and the friend request post should display “You became friends with [username]”
* If the “reject” button is clicked, the friend request post should be deleted

### Acceptance Test:
1. Login to MyFace with two existing accounts
2. Navigate to the first account’s timeline page, enter a username into the “add a friend” form, and click submit
3. Navigate to the second account’s timeline page and check for a friend request post from the first account
4. If the friend request post exists, click accept
5. Ensure that a database entry has been added to the friends table with the usernames of both accounts

# User Story 5: Like a Post
As a MyFace user, I would like the ability to like other users' posts, so my friends are able to see what I like, and the original poster knows I like what they’re up too. 

### Priority: High 
### Risk: Medium 
### Core Feature
### Story Points: 4

### Task Breakdown:
* Create button for liking a post 
* Create a limitation where clicking the like button increments the like counter by one, but clicking again decrements the like counter by one. 
* Notifies other users within the feed when I like a post. 

### Acceptance Test:
1. Login to MyFace account 
2. Click the like button located on a post within the feed
3. Post like count increments by one
4. Click the like button located on the same post again
5. Post like count decrements by one
6. Log out of MyFace account

# User Story 6: Share a Post
As a MyFace user, I would like to be able to share a friends post. 

### Priority: Low
### Risk: High
### Core Feature
### Story Points: 2

### Task Breakdown:
* Create button for sharing another user’s post
* When the share button is clicked, the post should be posted to the sharing user’s timeline
* The original poster should be marked as the author of the shared post

### Acceptance Test:
1. Navigate to another user’s timeline page
2. Click the share button on one of the user’s posts
3. Navigate to your own timeline page
4. Ensure that the shared post has appeared on your timeline
