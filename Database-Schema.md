Schema for PostgreSQL using Sequelize ORM

![Schema Image](./pyp-db-schema.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`hashedPassword` | binary string | not null
`email` | string | unique

* Sequelize `belongsToMany` `Quests` through `Users_Quests` as `UsersQuests` association

## `Pet`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`name` | string | unique, not null
`age` | integer | unique, not null
`petType` | string | unique, not null
`imgURL` | string | unique, not null
`energy` | integer | unique, not null
`social` | integer | unique, not null
`behaved` | integer | unique, not null
`size` | integer | unique, not null
`env` | integer | unique, not null
`description` | text | nullable

* Sequelize `belongsToMany` `Quests` through `Quests_Categories` as `CategoriesQuests` association

## `Messaging`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`senderId` | integer | not null, foreign key
`recieverId` | integer | not null, foreign key
`message` | string | not null


* Sequelize `belongsToMany` `Categories` through `Quests_Categories` as `QuestsCategories` association
* Sequelize `belongsToMany` `Users` through `Users_Quests` as `QuestsUsers` association
* Sequelize `belongsToMany` `SubQuests` through `Quests_SubQuests` as `QuestsSubQuests` association

## `petFavPet`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`fvFrompetId` | integer | not null, foreign key
`fvTopetId` | integer | not null, foreign key


* Sequelize `belongsToMany` `Quests` through `Quests_SubQuests` as `QuestsSubQuests` association


