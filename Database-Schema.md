Schema for PostgreSQL using Sequelize ORM

## `Session`

Table used to track existing sessions to aid in user auth restoration.

|**column name**|**data type**|**details**|
|-|-|-|
|`sid`|varchar(36)|not null, indexed, primary key|
|`expires`|datetime||
|`data`|text||
|createdAt|datetime|not null|
|updatedAt|datetime|not null|

## `Users`

Table used to track users and associated credentials

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`firstName`|varchar(50)|not null|
|`lastName`|varchar(50)|not null|
|`email`|varchar(255)|not null, indexed, unique|
|`username`|varchar(50)|not null, indexed, unique|
|`hashedPassword`|binary|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Tasks` association
  * Through `Tasks.createdBy`
* Sequelize `hasMany` `List` association

## `Tasks`

Table used for tracking all tasks on the website.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`createdBy`|integer|not null, foreign key|
|`title`|varchar(100)|not null|
|`isComplete`|boolean|not null, default false|
|`listId`|integer| default null, foreign key|
|`dueDate`|datetime|default null|
|`estimate`|integer|default null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `Users` association
  * Through `Tasks.createBy`
* Sequelize `belongsTo` `Lists` association

## `Lists`

Table used for tracking list titles and who the list belongs to.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|varchar(50)|not null|
|`userId`|integer|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `hasMany` `Tasks` association
* Sequelize `belongsTo` `Users` association

## `Utils`

Table used for handling statistic tracking (i.e. total count of tasks created by the website that includes deleted tasks). Data is stored in a table so it persists even if server restarts.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|varchar(255)|not null|
|`valueStr`|varchar(255)||
|`valueInt`|integer||
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|
