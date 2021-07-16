# Database Schema

## users

 Column Name   |   Data Type   |    Details 
-------------  | ------------- | -------------
id             | int           | not null, primary key
legalName      | varchar       | not null
userName       | varchar       | not null, unique
email          | varchar       | not null, unique
picture        | varchar       | 
hashedPassword | varchar       | not null

* UNIQUE index on [`user_name`, `email`]

## bookings

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
toyId         | text          | not null
userId        | varchar       | 
startDate     | int           | 
endDate       | int           | not null

* `tagsId` references `tags` Table
* `toyId` references `toys` Table
* `userId` references `users` Table

## toys 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
userId        | varchar       | not null
description   | varchar       | not null
make          | int           | not null
model         | int           | not null
type          | int           | not null
level         | int           | not null
price         | int           | not null
reviews       | int           | not null

* `userId` references `users` Table

## reviews 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
commentLikes  | int           | not null
postId        | int           | not null

* `userId` references `users` Table

## images

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
id            | int           | not null, primary key
id            | int           | not null, primary key
name          | varchar       | not null, unique 

* `postId` references `posts` Table

## manyTags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
tagId         | int           | not null 
postId        | int           | not null

* `postId` references `posts` Table
* `tagId` references `users` Table
