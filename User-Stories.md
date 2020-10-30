| Features |
|----------|
| [1Splashpage](#Splashpage) |
| [2Login](#Login) |
| [3Signup](#Signup) |
| [1Demo User](#Demo-User) |
| [2Logout](#Logout) |
| [3See All Tasks](#See-All-Tasks) |
| [1Task Summary](#Task-Summary) |
| [2Create Task](#Create-Task) |
| [3Edit A Task](#Edit-A-Task) |
| [1Delete A Task](#Delete-A-Task) |
| [2Mark Task As Complete](#Mark-Task-As-Complete) |
| [3Lists](#Lists) |
| [1Lists Summary](#Lists-Summary) |
| [2Search](#Search) |


## Splashpage

As a **user that first comes to the website**, I want to **land on a home page with relevant links**, so that I can **easily find where to go next**.

### Questions
* What if a user has never heard of our website?
   * User will find an about us link that goes to a static '/about-us' route with relevant information.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Login

As a **an existing user that's not logged in**, I want to **be directed to a login page**, so that I can **login to my account**.

### Questions
* What if a user has forgotten their password?
   * A user will find a 'forgot password' button below the login form.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Signup

As a **a new user that's not registered**, I want to **be directed to a signup page**, so that I can **create an account**.

##Question:
  What info are we collecting from the user?
	*Sign up form will require firstName, lastName,email, username, password
##Acceptance Criteria:
	*Given that I’m a new user
	*When I click sign-up
	*Then I will be prompted to enter info on form or check out Demo.
	
##Question:
  Where should the user be redirected after sign-up?
	*The  Home Page/Task Page
##Acceptance Criteria
	*When I click on the submit button.
	*Then redirected to “/” route

##Question:
 What happens if the user has signed up previously?
	*A prompt is given that user already exists
##Acceptance Criteria
	*When trying to fill out the form existing user and press submit button
	*Then at the bottom of the form I will see a red message “User already exists”
##Question:
  What are the password requirements?
	*Min 8 character length with Lower/Uppercase letters and at least one number.
##Acceptance Criteria:
	*When created password doesn’t meet specified requirements 
	*Then user will see an error message “Not a valid password” will be displayed


## Logout

As a **logging out user**, I want to **logged out confirmation page**, so that I can **confirm that I've logged out**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## See All Tasks

As a logged in user, I want to see all of my tasks with dates and relevant information, so that I can prioritize my task list.

#Question:
  *How do I see all tasks with dates and relevant information?
  *From the home page click on All Tasks.
#Acceptance Criteria
  *Given that I’m a logged-in user
  *When I navigate to the “/all-tasks route 
  *Then I will be directed to my task list


## Task Summary

As a **logged in user viewing my task list**, I want to **click on a task**, so that I can **see relevant information about said task**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Create Task

As a **logged in user viewing my task list**, I want to **be able to create a new task**, so that I can **expand my task list**.

### Questions
* What if the same task already exists?
   * User will be notified that there is a similar pre-existing task on their list.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Edit a Task

As a **logged in user viewing my task list**, I want to **be able to edit an existing task**, so that I can **correct any mistakes, or make amendments**.

##Question:
  How does the user edit a task?
	*From all tasks page the user clicks on an individual task to be edited.
##Acceptance Criteria
	*Given the user is on all task page, 
        *When the user clicks an individual task, they are 
 	*Then redirected to the “/edit-page”
##Question 2:
        *What is the user allowed to edit?
	*Task name. Date and time due.
	*Task notes.
##Acceptance Criteria
	*When user is on “/edit-page”
	*Then they are allowed to rename task “/task/edit/:id(\\d+)”
	*When task is edited
	*Then the user clicks on the Update button and is redirected(“/”)
	*When user changes mind to update
	*Then user clicks on Cancel button and is redirected(“/”)


## Delete a Task

As a **logged in user viewing my task list**, I want to **be able to delete, and receive confirmation of deletion**, so that I can **remove tasks and verify they're gone**.

### Questions
* What if a user accidentally deletes the wrong task?
   * A temporary modal will appear in the header of the app with an undo option for the user to revert changes.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Mark Task As Complete

As a **logged in user viewing my task list**, I want to **be able to mark tasks as complete**, so that I can **hide them from my main task list and focus on incomplete tasks**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Lists

As a **logged in user viewing my task list**, I want to **filter my tasks based on lists**, so that I can **manage tasks in an orderly fashion.**

##Question:
  How does a user rename a list?
	*Clicks on the options button to select the rename list.
##Acceptance Criteria
   *Given user is on the home page, when user clicks options button
   *Then option with rename and remove pop up.
   *When the user selects rename.
   *Then a modal pops up allowing user to rename list “/list-name/edit/:id(\\d+)”
   *When edited the user clicks save/update.
   *Then redirected to homepage (“/”)

##Question:
  How does a user remove a list?
	*Clicks on the options button to select remove list.

##Acceptance Criteria
	*Given user is on the home page, when user clicks options button
        *Then option with rename and remove pop up.
        *When the user selects remove.
        *Then a modal pops up prompting user to remove list “/list-name/delete/:id(\\d+)”
        *When the user clicks remove list
        *Then list is removed and user is  redirected to homepage (“/”)
        *When user clicks cancel
        *Then changes have occurred and the user is redirected to the homepage.


## Lists Summary

As a **logged in user viewing my task list**, I want to **have a simple view of the number of tasks left I have to complete versus the number of tasks left I need to complete**, so that I can **know how far into my task list I am and feel good about myself**.

### Questions
* What happens if I click on completed?
   * I will get a list of completed tasks

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

<!--
## Tags

As a **logged in user**, I want to **be able to tag and sort my tasks by a tag name**, so that I can **have additional organization to my task list**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

## Completed vs Incomplete

As a **logged in user**, I want to **be able to tag and sort my tasks by a tag name**, so that I can **have additional organization to my task list**.

### Questions
* What happens if I complete all of my tasks.
   * An on screen effect will appear.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 
--!>

## Search

As a **logged in user**, I want to **be able to search my existing tasks**, so that I can **find tasks based on keywords or phrases**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 

<!--
## Notifications

As a **logged in user**, I want to **be notified when an upcoming task due date is near**, so that I can **be sure that I don't miss or forget a task**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
2. Given this one 
--!>