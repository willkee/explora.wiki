[Database Schema (Link to dbdiagram.io)](https://dbdiagram.io/d/62229b2b54f9ad109a61a537)

![Database Schema](https://github.com/willkee/explora/blob/main/frontend/public/images/updated-schema-3-11-2022.png)

## users

| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| username       | varchar(50)   | not null, unique      |
| email          | varchar(255)  | not null, unique      |
| hashedPassword | binary string | not null              |
| createdAt      | timestamp     | not null              |
| updatedAt      | timestamp     | not null              |

## questions

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| ownerId     | integer      | not null, foreign key |
| title       | varchar(255) | not null              |
| description | text         |                       |
| createdAt   | timestamp    | not null              |
| updatedAt   | timestamp    | not null              |

* ownerId references users table

## answers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| questionId  | integer   | not null, foreign key |
| answer      | text      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* userId references users table
* questionId references questions tables

## upvotes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| answerId    | integer   | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |


* userId references users table
* answerId references answers tables