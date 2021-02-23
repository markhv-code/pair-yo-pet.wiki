Schema for PostgreSQL using SQLAlchemy ORM

![Schema Image](./pyp-db-schema.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`hashedPassword` | binary string | not null
`email` | string | not null, unique
`city` | string | not null
`stateAbbr` | string | not null

* SQLAlchemy `One to Many` assocation with `Pets` 
* SQLAlchemy `One to Many` assocation with `Messages` 


## `Pet`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`name` | string | not null
`age` | integer | not null
`petType` | string | not null
`imgURL` | string | not null
`energy` | integer | not null
`social` | integer | not null
`behaved` | integer | not null
`size` | integer | not null
`env` | integer | not null
`description` | text | nullable

* SQLAlchemy `Many to One` association with `User` 
* SQLAlchemy `Many to Many` association with `BestFriends` 

## `Messages`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`senderId` | integer | not null, foreign key
`recieverId` | integer | not null, foreign key
`message` | string | not null
`timestamp` | datetime | not null


* SQLAlchemy `Many to One` association with `Users` with each message connected to exactly two users, one sender and one reciever.  

## `BestFriends`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`frmBPPetId` | integer | not null, foreign key
`ToBFPetId` | integer | not null, foreign key


* SQLAlchemy `Many to Many` association with `Pets`


