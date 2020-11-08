Schema for PostgreSQL using Sequelize ORM
<br>
[Base dbdiagram.io Schema](https://dbdiagram.io/d/5f9754c53a78976d7b794266)

## `Session`

|**column name**|**data type**|**details**|
|-|-|-|
|`sid`|varchar(36)|not null, indexed, primary key|
|`expires`|datetime||
|`data`|text||
|createdAt|datetime|not null|
|updatedAt|datetime|not null|

## `Users`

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
* Sequelize `hasMany` `List` association\
   * Through `Lists.userId`

## `Tasks`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`createdBy`|integer|not null, indexed, foreign key|
|`title`|string|not null|
|`isComplete`|boolean|not null, indexed, default false|
|`listId`|integer|not null, indexed, default 1, foreign key|
|`dueDate`|datetime|default null|
|`startDate`|datetime|default null|
|`repeats`|integer|default null|
|`estimate`|datetime|default null|
|`assignedTo`|integer|default null, foreign key|
|`locationId`|integer|default null, foreign key|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* index on `createdBy`
* index on `isComplete`
* index on `listId`
* Sequelize `belongsTo` `Users` association
  * Through `Tasks.createBy`
  * Through `Tasks.assignedTo`
* Sequelize `hasMany` `Notes` association
* Sequelize `hasMany` `Tags` association
  * Through `TagsForTasks.taskId`
* Sequelize `belongsTo` `Lists` association
* Sequelize `belongsTo` `Locations` association

## `Notes`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`description`|string|not null|
|`taskId`|integer|not null, foreign key|
|`createdBy`|integer|not null, foreign key|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `Tasks` association
* Sequelize `belongsTo` `Users` association


## `TagsForTasks`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`taskId`|integer|not null, foreign key|
|`tagId`|integer|not null, foreign key|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `Tasks` association
* Sequelize `belongsTo` `Tags` association

## `Tags`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`tagName`|string|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `hasMany` `Tasks` association
  * Through `TagsForTasks.tagId`

## `Lists`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `hasMany` `Tasks` association

## `Locations`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|string|not null, unique|
|`address`|string|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `hasMany` `Tasks` association
