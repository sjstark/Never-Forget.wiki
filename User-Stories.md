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
   * User will find a `Demo` button that will have a prefilled login for access to the website.
* What if I come to the website and have not created an account?
   * User will see a `Sign up` button in the navigation bar of the page.
   * `Sign Up` button will be highlighted/accented to stand out from the rest of the nav bar.
* What if I come to the website and am not logged in?
   * User will see a `Log In` button in the nav bar of the front splash page in order to log in to existing accounts.
* What if I come to the website and I've previously logged in during my current browsing session?
   * The website will store session IDs in the cookies of the website in order to have logins persist.
   * Users will be routed directly to their tasks list rather than the splash page.
* How long should the session token last?
   * The session token should expire 1 day after creation to protect the user's content.

### Acceptance Criteria
1. **Given** that I'm a logged-out user
   * **When** I'm on the `/` route
   * **Then** there will be a navigation bar with login, demo, and sign up buttons

2. **Given** that I'm a logged-in user
   * **When** I navigate to the `/` route
   * **Then** I will be redirected to a task list showing my tasks at the `/app` route.

## Login

As **an existing user that's not logged in**, I want to **be directed to a login page**, so that I can **log in to my account**.

### Questions

- Will the user be instructed to enter a email address to log in?
  - A user will be instructed to enter a valid email address and a password
- What if a user enters incorrect credentials?
  - A user will be notified that their credentials were not valid
- What if a user submits the log in form with empty fields?
  - A user will be notified of the error and be asked to provide valid inputs
- What route will be used for the login page?
  - A user will log in via the `/login` route
- Where should the user be redirected after successfully logging in?
  - A user will be redirected to the `/app` route, the homepage
- Will the user login use session-based or token-based authentication?
  - The application will use session-based authentication

### Acceptance Criteria

1. Given that I'm an existing user
   - When I'm on the /login route
   - Then there will be a log in form with an email/username field and a password field, as well as a submit button
2. When I try to log in with incorrect credentials
   - Then I will be notified if one or more fields are not valid via an error message at the top of the form
3. When I try to log in with one or more empty fields
   - Then I will be instructed to provide valid inputs via an error message at the top of the form
4. When I try to log in with valid credentials and submit the form by clicking the "Log in" button
   - Then I will be redirected to the `/app` route – i.e. the homepage
5. Given that I'm a logged in user
   - When I click refresh on the homepage (`/app` route)
   - Then I will remain logged in

## Signup

As a **a new user that's not registered**, I want to **be directed to a signup page**, so that I can **create an account**.

### Question:
* What info are we collecting from the user?
   * Sign up form will require firstName, lastName, email, username, password
* Where should the user be redirected after sign-up?
   * The  Home Page/Task Page (`/app` route)
* What happens if the user has signed up previously?
   * A prompt is given that user with email/username already exists
* What are the password requirements?
   * Min 8 character length with Lower/Uppercase letters and at least one number.
* What if I failed a creation attempt?
   * The user's filled out fields will keep the placeholder values that they previously submitted.
   * The user will be notified which field has an error with appropriate error messages.

### Acceptance Criteria:
* **Given** that I’m a new user
   * **When** I click sign-up
   * **Then** I will be prompted to enter info on form or check out Demo.
* **When** I click on the submit button.
   * **Then** redirected to `/app` route
* **When** trying to fill out the form existing user and press submit button
   * **Then** at the bottom of the form I will see a red message “User already exists”
* **When** created password doesn’t meet specified requirements 
   * **Then** user will see an error message “Not a valid password” will be displayed

## Demo User

As a **potential new user**, I want to **login without supplying my personal information**, so that I can **preview the features of the website**.

### Questions
* What will happen when I click on the demo user button?
   * User will be routed to the login page with the values pre-filled with the login credentials for `Demo User`
* What will the demo user see when they log in?
   * The demo user's account will see an example of a task list with all functional features
   * The demo user's account will have a list for work and personal.

### Acceptance Criteria
1. **Given** that I'm not logged in
   * **When** I click the `Demo` link in the nav bar
   * **Then** I will be rerouted to the `/login` path with the login form filled in for a demo user account

2. **Given** I've selected to login as a demo user
   * **When** I click login
   * **Then** I will be redirected to the `/app` route with the contents of a demo user shown.

## Logout

As a **logged in user**, I want to **log out of my account**, so that I can **remove access to my account details – including my tasks – to other users on the device**.

### Questions

- How will a user be able to log out?
  - A user will be able to access a log out button on the navigation bar at the top of the page
- Where should the user be redirected after successfully logging out?
  - A user will be redirected to the `/` route, the splashpage
- What will happen to the user's session when he/she successfully logs out?
  - The user's session will end when it logs out, therefore its privileges will expire
- What if the user hits the backspace button after successfully logging out?
  - Given that the user's privileges expired after logging out, he/she will be redirected to the `/login` route

### Acceptance Criteria

1. Given that I'm a logged in user
   - When I'm on the `/app` route
   - Then there will be a navigation bar at the top that will include a log out button for the user to click
2. Given that I'm a user that has recently logged out
   - When I try to click the back button to go to the previous page (`/app` route)
   - Then I will be redirected to the `/login` route, as my session expired when I logged out

## See All Tasks

As a logged in user, I want to see all of my tasks with dates and relevant information, so that I can prioritize my task list.

### Question:

* How do I see all tasks with dates and relevant information?
   * From the home page click on All Tasks.
* How will the tasks be organized?
   * The tasks should be ordered by their due date (ascending) by default.
* What if I want to create/edit/delete a task?
   * A [`Create Task`](#Create-Task) feature will be above the task list
   * A [`Edit a Task`](#Edit-a-Task) feature will be available when clicking on a task
   * A [`Delete a Task`](#Delete-a-Task) feature will be available when clicking on a task
* What route will the See All Tasks view live on?
   * The user will be routed to `/app/all` in order to see a list of all tasks.

### Acceptance Criteria

* **Given** that I’m a logged-in user
   * **When** I navigate to the `/app` route 
   * **Then** I will be directed to my task list


## Task Summary

As a **logged in user viewing my task list**, I want to **click on a task**, so that I can **see relevant information about said task**.

### Questions

* Where on the page can I see more information about my tasks?
   * After clicking on a task, task details will appear on the right half of the web page.
* What information will be displayed about a task?
   * Title
   * Due Date
   * Estimate for time to complete
   * List task is in
* What if I want to change something about the task?
   * Editing fields will be available for the task.
* Will the user be redirected?
   * The user should not notice an webpage being redirect, but the URL will query for `/:id` where `req.params.id` is the task id.

### Acceptance Criteria
1. **Given** that I'm logged in
   * **When** I click on a task
   * **Then** I will see details appear to the right for the task. The details will be displayed on the screen for me to edit.

## Create Task

As a **logged in user viewing my task list**, I want to **be able to create a new task**, so that I can **expand my task list**.

### Questions

- Will there be a separate route to create a task, or can they add it right on the home page?
  - A user will be able to create tasks right on the home page (`/app`), or within a list of task
- Will there be a form for a user to input task information?
  - A user will be provided a form at the top of the default view on the home page to create tasks
- What input fields will be on the form for a user to fill out?
  - A user will have the following options on the form, at a minimum:
    - Title,
    - Due date,
    - List, and
    - Estimated time to complete
- Will there be required fields for the user to create the task?
  - Only the task title will be required
- What if a user tries to create a task with the same title?
  - The user will still be able to add a task with the same title
- How will a user create the task after filling out the information?
  - A user will be able to click an "Add Task" button once the title field is filled out
- What will happen to the task after it is created?
  - A user will be able to see the newly-created task in the list that he/she assigned it to, or in the default view if not assigned to a list
- Will the user be redirected after creating a new task?
  - A user will not be redirected, as the task will be displayed on the home page upon creation

### Acceptance Criteria

1. **Given** that I'm a logged in user
   - **When** I'm on the `/app` route
   - **Then** there will be a form with a title and an options field, as well as a submit button
2. **When** I try to create a task without a title
   - **Then** I will see a disabled "Add Task" button
3. **When** I try to create a task with at least a title filled out
   - **Then** I will be able to click an "Add Task" button to create a task
4. **When** I try to create a task with additional properties
   - **Then** I will see option fields to add customization to my task (e.g. due dates, list/category, estimated time to complete)

## Edit a Task

As a **logged in user viewing my task list**, I want to **be able to edit an existing task**, so that I can **correct any mistakes, or make amendments**.

### Question:

* How does the user edit a task?
   * From all tasks page the user clicks on an individual task to be edited.
* What is the user allowed to edit?
   * Task name
   * Date and time due
   * Task notes

### Acceptance Criteria
* **Given** the user is on all task page, 
   * **When** the user clicks an individual task
   * **Then** an edit form with task information will be seen on the right side of the page (`/:id`)
* **When** user is viewing the edit form
   * **Then** they are allowed to rename task 
* **When** task is edited
   * **Then** the user clicks on the Update button and is redirected (`/app` or their previous list view)
* **When** user changes mind to update
   * **Then** user clicks on Cancel button and is redirected (`/app` or their previous list view)

## Delete a Task

As a **logged in user viewing my task list**, I want to **be able to delete, and receive confirmation of deletion**, so that I can **remove tasks and verify they're gone**.

### Questions
* What if a user accidentally deletes the wrong task?
   * A temporary modal or a delete confimation will appear in the header of the app with an undo option for the user to revert changes.
* Where will I be directed once I delete a task?
   * After deleting a task, the user will be redirected back to their task list that they were working in.

### Acceptance Criteria
1. **Given** that I'm a logged in user
   * **When** I click a task
   * **Then** a delete button will appear.

2. **Given** that I'm a logged in user
   * **When** I click the delete button
   * **Then** a delete confirmation will appear, verifying that I want to delete my task.

3. **Given** that I'm a logged in user
   * **When** I confirm my deletion
   * **Then** I will return to looking at my task list with that task removed and deleted.

## Mark Task As Complete

As a **logged in user viewing my task list**, I want to **be able to mark tasks as completed**, so that I can **hide them from my main task list and focus on incomplete tasks**.

### Questions

- How will the user mark a task as completed?
  - A user will be able to first select a task, then there will be a button at the top to mark the selcted task(s) as completed
- What happens to the task once it is marked completed?
  - The task will be removed from the default view (incomplete tasks)
  - The user will also receive a temporary alert saying that task has been completed, along with an "undo" link
- What if a user accidentally marks the task?
  - A user will have the ability to click the "undo" link to undo the last action, and the task will be marked as incomplete
- Will there be required fields for the user to create the task?
  - Only the task title will be required

### Acceptance Criteria

1. Given that I'm a logged in user
   - When I'm viewing a list of incompleted tasks and I select a task
   - Then there will be a an option at the top of the page to mark the task as completed
2. When I mark a task as completed
   - Then I will a notification at the top of the page saying that the task has been completed, along with an "undo" link
3. When I mark a task as completed by accident
   - Then I will be able to click an "undo" link that will undo my last accion, and place the task back in the incomplete section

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


##Lists Summary
As a **logged in user viewing my task list**, I want to **have a simple view of the number of tasks left I have to complete versus the number of tasks left I need to complete**, so that **I can know how far into my task list I am and feel good about myself.**

###Questions
* What happens if a user clicks on their list? 
   * I It will show them their lists along with a sidebar with details about that list. 
* What happens if the user adds, edits, deletes, or completes a task on that list?
   * The list summary div will update the information that it has to include the changes

###Acceptance Criteria
1. Given that I’m a logged in user
   * When I navigate to any list page
   * A side div appears on the right hand side of the screen with the number of tasks incomplete, completed, and the sum of the time estimates for each task
2. Given that I’m a logged in user
   * When I complete, add, edit, or remove a task
   * The list summary automatically updates to factor in all changes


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



##Search
As a **logged in user on any page**, I want to **have a search bar at the top of the page**, so that I can **easily look for tasks and have them appear on the page.**

###Questions
* What happens if a user clicks on the search bar?
   * There will be no auto-complete or special popups. Users will submit their queries when they’re done typing
* What happens when a user submits a query?
   * The website will submit a request to the API, gather all the tasks (from everywhere) that fit that query, and then show those tasks on a page that looks like the inbox, but with just those tasks that match the query. The url should look something like this: /app/#search/query
* What happens if no tasks match the query?
   * No tasks will appear on the page, and instead some text will show up alerting the user that no matches were found.
* What happens if I click on a task that has been queried?
   * The details of that task should appear as detailed in the Tasks section of the user stories. The url should look like this: /app/#search/query/taskId

###Acceptance Criteria
1. Given that I’m a logged in user
   * When I look at the top of any page
   * A search bar should be available for me to submit queries
2. Given that I’m a logged in user
   * When I submit a query
   * All relevant tasks will appear in the task list part of the page
3. Given that I’m a logged in user
   * When I submit a query that matches no tasks
   * Text appears where the tasks usually are saying that we were unable to find any matching tasks


## Notifications

As a **logged in user**, I want to **be notified when an upcoming task due date is near**, so that I can **be sure that I don't miss or forget a task**.

### Questions
* Example?
   * Example.

### Acceptance Criteria
1. Given this
   * This happens
   * And this happens
