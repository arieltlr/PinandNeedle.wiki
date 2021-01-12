## Users

|   Column Name   | Data Type | Details                                                            |
|-----------------|-----------|--------------------------------------------------------------------|
| id         | int       | Not null. Index, primary key                                       |
| email           | string    | Not null, index, unique, validate email type with helper method    |
| password_digest | string    | Not null                                                           |
| session_token   | string    | Not null, index, unique                                            |
| first_name      | string    | Null ok                                                            |
| last_name       | string    | Null ok                                                            |
| username        | string    | Not null, index, unique, defaults to string before the @ of email. |
| about           | string    | Null ok, 160 char limit                                            |
| gender          | string    | limit 1. Options: male, female, non-binary                         |
| created_at      | timestamp |                                                                    |
| updated_at      | timestamp |                                                                    |

Associations 
* A user optionally has many boards
* A user has many settings
* A user has many pins and pins have many users. There is a joins table below to allow this. 

## Settings

| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id | int       | Not null, index, primary key |
| user_id     | int       | Not null, index, foreign key |
| location    | string    | Not null, index              |
| country     | string    | Not null                     |
| language    | string    | Not null                     |
| board_id.   | int       | Index, foreign key           |
| created_at  | timestamp |                              |
| updated_at  | timestamp |                              |

Associations
* settings belong to the user

## Pins

| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id      | int       | Not null, index, primary key |
| pin_url     | string    | Not null, index              |
| created_at  | timestamp |                              |
| updated_at  | timestamp |                              |

Associations
* Pins have many boards and boards have many pins. Joins table below.
* Pins may have many users and users have many pins. Joins table below.

## Boards

| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id    | int       | Not null, index, primary key  |
| user_id     | int       | Not null, unique, foreign key |
| board_name  | string    | Not null, index               |
| created_at  | timestamp |                               |
| updated_at  | timestamp |                               |

Associations - 
* A board belongs to a user
* A board has many pins and pins have many boards. Joins table below. 

## Joins Table - users_pins 

| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| user_id     | int       | Not null, index |
| pin_id      | int       | Not null, index |
| created_at  | timestamp |                 |
| updated_at  | timestamp |                 |

This is a joins table that facilitates a many-to-many relationship between pins and users.

## Joins Table - boards_pins

| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | int.      | Not null, index, primary key |
| pin_id      | int       | Not null, index |
| board_id    | int       | Not null, index |
| created_at  | timestamp |                 |
| updated_at  | timestamp |                 |

This is a joins table that facilitates a many-to-many relationship between boards and pins

## Follows

| Column Name     | Data Type | Details                      |
|-----------------|-----------|------------------------------|
| id | int       | Not null, index, primary key |
| user_id         | int       | Not null, index, foreign key |
| follower_id     | int       | Not null, index, foreign key |
| created_at      | timestamp |                              |
| updated_at      | timestamp |                              |

Associations
* Follows table represents many-to-many relationship between users who follow other users, and users who have many followers

