# User Story 1: User Registration
I would like to register for MyFace account with a username and password of my choosing.


### Priority: High
### Risk: High
### Core Feature
### Story Points: 5

***

### Task Breakdown
* Create database with a table for user accounts
* Create registration page
* Create form with fields for username and password
* If taken, print "username taken" on the form
* If not taken, add a new account to the database accounts table using the entered username, and a hash of the password, and redirect user to login page


***


### Acceptance Test
1. Navigate to registration page
2. Enter a username and password into the form and submit
2. Ensure that a database entry has been added for the account and verify that the username and password is correct