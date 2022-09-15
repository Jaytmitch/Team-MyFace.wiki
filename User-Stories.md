# User Story 1: User Registration
I would like to register for MyFace account with a username and password of my choosing.


### Priority: High
### Risk: High
### Core Feature
### Story Points: 5

### Task Breakdown
* Create database with a table for user accounts
* Create registration page
* Create form with fields for username and password
* If taken, print "username taken" on the form
* If not taken, add a new account to the database accounts table using the entered username, and a hash of the password, and redirect user to login page

### Acceptance Test
1. Navigate to registration page
2. Enter a username and password into the form and submit
2. Ensure that a database entry has been added for the account and verify that the username and password is correct

***

# User Story 2: Login and Logout
After I register for a MyFace account, I would be able to log in and log out.

### Priority: High
### Risk: Medium
### Core Feature
### Story Points: 4
### Sub Stories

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
