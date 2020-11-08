The Never Forget API is organized around REST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:
* [Users](#Users)
* [Tasks](#Tasks)
* [Lists](#Lists)
* [Stats](#Stats)

---

# Users
Endpoints for the `Users` resource:

* [Log In - `POST /users/login`](#Log-In)
* [Sign Up - `POST /users/signup`](#Sign-Up)
* [Demo - `POST /users/demo`](#Demo-Login)
* [Log Out - `POST /users/logout`](#Logout)


## Log In
Logs in an existing user
`POST /users/login`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`email`| `string` | `email` of the user logging in | required |
|`password`| `string` | `password` of the user logging in | required |

### Returns
Upon success, logs in current user by storing user's database id in an encrypted session cookie and redirects the user to the `/app` frontend route. On failure, it routes to `/users/login` and displays errors.

## Sign Up
Registers use in database
`POST /users/signup`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`firstName`| `string` | `firstName` of the user logging in | required |
|`lastName`| `string` | `lastName` of the user logging in | required |
|`email`| `string` | `email` of the user logging in | required |
|`username`| `string` | `username` of the user logging in | required |
|`password`| `string` | `password` of the user logging in | required |

### Returns
Upon success, registers current user and creates a database entry for user with information and `hashedPassword`. Redirects user to `/app` front end route. On failure, it routes to `/users/signup` and displays errors.

## Demo Login
Logs user in as demo user immediately
`GET /users/demo`

### Body Parameters

_No Required Parameters_


### Returns
Logs user in as demo user. Redirects user to `/app` front end route.

## Logout
Logs user out from session
`POST /users/logout`

### Body Parameters

_No Required Parameters_


### Returns
Logs user out by deleting the auth token from the session cookie. Redirects user to `/` front end route.

---

# Tasks

Endpoints for the `Tasks` resource:

* [Get All - `GET /tasks`](#Get-All-Tasks)
* [Create New - `POST /tasks`](#Create-New-Task)
* [Get Task by ID - `GET /tasks/:id`](#Get-Task-by-ID)
* [Fully Update Task - `PUT /tasks/:id`](#Fully-Update-Task)
* [Update Part of Task - `PATCH /tasks/:id`](#Updated-One-Property-of-a-Task)
* [Delete a Task - `DELETE /tasks/:id`](#Delete-Task)
* [Search - `GET /tasks/search?includes={}&excludes={}`](#Search)

## Get All Tasks
Gets a list of all tasks the logged in user has access to
`GET /tasks`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns a JSON object with key `allTasks`. `allTasks` contains an array of [Task Objects](#Task-Object)

## Create New Task
Creates a task for logged in user
`POST /tasks`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the task created | required |
|`listId`| `integer` | `listId` of the list the task belongs to |  |
|`estimate`| `integer` | `estimate` of time required to complete task |  |
|`dueDate`| `datetime` | `dueDate` for the task completion |  |
|`createdBy`| `integer` | `userId` of the user creating task | required, value taken from user's session |

### Returns
Upon success, saves a task to the database and returns saved task as a [Task Object](#Task-Object)

## Get Task by ID
Retrieve a task by the taskId
`GET /tasks/:id`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns the found task as a [Task Object](#Task-Object)

## Fully Update Task
Updates every property of a task
`PUT /tasks/:id`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the task created | required |
|`listId`| `integer` | `listId` of the list the task belongs to |  |
|`estimate`| `integer` | `estimate` of time required to complete task |  |
|`dueDate`| `datetime` | `dueDate` for the task completion |  |
|`createdBy`| `integer` | `userId` of the user creating task | required, value taken from user's session |

### Returns
Upon success, updates the given task and returns saved task as a [Task Object](#Task-Object)

## Update One Property of a Task
Updates a single property of a task
`PATCH /tasks/:id`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the task created |  |
|`listId`| `integer` | `listId` of the list the task belongs to |  |
|`estimate`| `integer` | `estimate` of time required to complete task |  |
|`dueDate`| `datetime` | `dueDate` for the task completion |  |
|`createdBy`| `integer` | `userId` of the user creating task | required, value taken from user's session |

### Returns
Upon success, updates only the properties provided for a given task and returns saved task as a [Task Object](#Task-Object)

## Delete Task
Delete a task with a provided id
`DELETE /tasks/:id`

### Body Parameters

_No Required Parameters_


### Returns
Deletes the provided task. Sends error if fails.

## Search
Search for tasks with given parameters
`GET /tasks/search?includes={}&excludes={}`

### Body Parameters

_No Required Parameters on body_
`includes` in query is an URI encoded string of search terms to exclude
`excludes` in query is an URI encoded string of search terms to exclude


### Returns
Upon success, returns a JSON object with key `allTasks`. `allTasks` contains an array of [Task Objects](#Task-Object)

---

# Lists

Endpoints for the `Lists` resource:

* [Get All - `GET /lists`](#Get-All-Lists)
* [Create New - `POST /lists`](#Create-New-List)
* [Get List by ID - `GET /lists/:id`](#Get-List-by-ID)
* [Fully Update List - `PUT /lists/:id`](#Fully-Update-List)
* [Delete a List - `DELETE /lists/:id`](#Delete-List)

## Get All Lists
Receive all lists that current logged in user has access to
`GET /lists`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns a JSON object with key `allLists`. `allLists` contains an array of [List Objects](#List-Object)

## Create New List
Creates a list for logged in user
`POST /lists`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the list created | required |
|`userId`| `integer` | `userId` of the user creating list | required, value taken from user's session |

### Returns
Upon success, saves a list to the database and returns saved list as a [List Object](#List-Object)

## Get List by ID
Retrieve a list by the listId
`GET /lists/:id`

### Body Parameters

_No Required Parameters_

### Returns
Upon success, returns the found list as a [List Object](#List-Object)

## Fully Update List
Updates every property of a list
`PUT /lists/:id`

### Body Parameters

|Parameter|Type|Description|Notes|
|---------|----|-----------|-----|
|`title`| `string` | `title` of the list created | required |
|`userId`| `integer` | `userId` of the user creating list | required, value taken from user's session |

### Returns
Upon success, updates the given list and returns saved list as a [List Object](#List-Object)

## Delete List
Delete a list with a provided id
`DELETE /lists/:id`

### Body Parameters

_No Required Parameters_


### Returns
Deletes the provided list as well as _ALL_ tasks associated to list. Sends error if fails.

---

# Stats

Endpoints for the `Stats` resource:

* [Number of Tasks Created - `GET /stats/tasks-created`](#Number-of-Tasks-Created)

## Number of Tasks Created
Get the number of tasks created by Never Forget
`GET /stats/tasks-created`

### Body Parameters

_No Required Parameters_


### Returns
Returns a [JSON object with properties for shields.io formatting](#Tasks-Created-Object)


---
# Objects

## Task Object
```
{
  "id": 12,
  "title": "Example task title",
  "estimate": 30,
  "dueDate": "2020-11-14 13:11:04.299-05",
  "isComplete": false,
  "createdBy": 1,
  "listId": 2,
}
```

## List Object
```
{
  "id": 15,
  "title": "Personal",
  "userId": 4,
}
```

## Tasks Created Object

```
{
  "schemaVersion":1,
  "label":"Tasks Created",
  "message":55,
  "labelColor":"#8125B9",
  "color":"#CDBFEA"}
```
