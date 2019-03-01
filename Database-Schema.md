## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `friend_id`       | integer   | indexed, foreign key      |
| `city`            | string    | not null, indexed         |
| `state`           | string    | not null, indexed         |
| `country`         | string    | not null, indexed         |
| `height`          | integer   | not null, indexed         |
| `weight`          | integer   | not null, indexed         |
| `birthday`        | date      | not null, indexed         |

+ `friend_id` references `users`
+ index on `username, unique: true`
+ index on `friend_id`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ optional `friend_id`


## `exercises`
| column name | data type | details                        |
|:------------|:---------:|:-------------------------------|
| `id`        | integer   | not null, primary key          |
| `map`       | string    | not null                       |
| `name`      | string    | not null                       |
| `exercises_type`        | string    | not null           |
| `location`  | string    | not null                       |
| `distance`  | integer   | not null                       |
| `start_lnt` | float    | not null                       |
| `start_lat` | float    | not null                       |
| `end_lnt`   | float      | not null                       |
| `end_lat`   | float      | not null                       |
| `duration`  | integer   |                                |
| `user_id`   | integer   | not null, indexed, foreign key |
| `done`      | boolean   | not null                       |
| `create_at` | datetime  | not null                       |
| `update_at` | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`
+ index on `type`
+ optional `duration`
+ optional `location`


## `comments`
| column name       | data type | details |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | text      | not null,                      |
| `author_id`       | integer   | not null, indexed, foreign key | 
| `exercise_id`     | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`
+ `exercise_id` references `exercises`
+ index on `exercise_id`
+ index on `author_id`


## `cheers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |         
| `exercise_id`     | integer   | not null, indexed, foreign key |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`
+ `exercise_id` references `runs`
+ index on `[:cheerer_id, :exercise_id], unique: true`


## `goals`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `activity`        | string    | not null,                      |
| `goal_type`       | string    | not null,                      |  
| `goal_target`     | integer   | not null                       |
| `start_time`      | datetime  | not null, indexed                       |
| `end_time`      | datetime  | not null, indexed                       |
| `user_id`        | integer   | not null, indexed, foreign key  |                            |
| `done`      | boolean  | not null boolean                      |
+ `user_id` references `users`
+ index on `done` 
+ index on `start_time` 
+ index on `end_time` 

