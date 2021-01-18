## `users`

|   Column Name   | Data Type | Details                                                            |
|-----------------|-----------|--------------------------------------------------------------------|
| `id`         | int       | Not null. Index, primary key                                       |
| `email`           | string    | Not null, index, unique, validate email type with helper method    |
| `password_digest` | string    | Not null                                                           |
| `session_token`   | string    | Not null, index, unique                                            |
| `first_name`     | string    | Null ok                                                            |
| `last_name`       | string    | Null ok                                                            |
| `username`        | string    | Not null, index, unique, defaults to string before the @ of email. |
| `about`           | string    | Null ok, 160 char limit                                            |
| `gender`          | string    | limit 1. Options: male, female, non-binary                         |
| `location`    | string    | index              |
| `country`     | string    | Not null                     |
| `language`    | string    | Not null                     |
| `created_at`      | timestamp |                                                                    |
| `updated_at`      | timestamp |                                                                    |

Note
* `user_id` and `session_token` is a unique combination of two columns

Associations 
* A user optionally has many boards
* A user has many pins 


## `pins`

| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`      | int       | Not null, index, primary key |
| `pin_url`     | string    | Not null, index              |
| `description` | string    | limit 500                    |
| `user_id`     | int       | index, foreign_key
| `created_at`  | timestamp |                              |
| `updated_at`  | timestamp |                              |

Note
* description is limited in DB to 500 character, but the preview only shows first 50 characters
* `id` and `user_id` is a unique combination of two columns

Associations
* Pin belongs to a user
* Pins have many boards and boards have many pins. Joins table below.
* Pins may have many users and users have many pins. Joins table below.

## `boards`

| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| `id`    | int       | Not null, index, primary key  |
| `user_id`    | int       | Not null, unique, foreign key |
| `board_name`  | string    | Not null, index               |
| `description` | string    | limit 500                    |
| `created_at`  | timestamp |                               |
| `updated_at`  | timestamp |                               |

Note
* description is limited in DB to 500 character, but the preview only shows first 50 characters
* `id` and `user_id` is a unique combination of two columns

Associations
* A board belongs to a user
* A board has many pins and pins have many boards. Joins table below. 


## Joins Table - `boards_pins`

| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| `id`          | int       | Not null, index, primary key |
| `pin_id`      | int       | Not null, index |
| `board_id`    | int       | Not null, index |
| `created_at`  | timestamp |                 |
| `updated_at`  | timestamp |                 |

Note
* This is a joins table that facilitates a many-to-many relationship between boards and pins
* The same pin can be added to a board more than once. Bonus feature might be to alert the user if they are adding a duplicate pin

## `follows`

| Column Name     | Data Type | Details                      |
|-----------------|-----------|------------------------------|
| `id` | int       | Not null, index, primary key |
| `user_id`         | int       | Not null, index, foreign key |
| `follower_id`     | int       | Not null, index, foreign key |
| `created_at`      | timestamp |                              |
| `updated_at`      | timestamp |                              |

Note
* `follower_id` and `user_id` is a unique combination of two columns

Associations
* Follows table represents many-to-many relationship between users who follow other users, and users who have many followers

