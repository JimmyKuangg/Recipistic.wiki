## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
+ index on `username`, `unique: true`
+ index on `email`, `unique: true`
+ index on `session_token`, `unique: true`

## `recipes`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `body`          | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
+ index on `user_id`
+ `user_id` references `users`

## `ingredients`
| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------| 
| `id`            | integer       | not null, primary key         |
| `item`          | string        | not null                      |
| `description`   | string        | not null                      |
| `recipe_id`     | integer       | not null, indexed,foreign key |
| `created_at`    | datetime      | not null                      |
| `updated_at`    | datetime      | not null                      | 
+ index on `recipe_id`
+ `recipe_id` references `recipes`

## `steps` 
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `description`   | string        | not null                       |
| `recipe_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
+ index on `recipe_id`
+ `recipe_id` references `recipes`

## `ratings`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `rating`        | integer       | not null, indexed              |
| `user_id`       | integer       | not null, indexed, foreign key |
| `recipe_id`     | integer       | not null, indexed, foreign_key |
| `created_at`    | integer       | not null                       |
| `updated_at`    | integer       | not null                       |
+ index on `user_id`
+ `user_id` references `users`
+ index on `recipe_id`
+ `recipe_id` references `recipes`
+ index on [`id`, `user_id`], `unique: true`
+ index on [`id`, `recipe_id`], `unique: true`

## `comments`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | text          | not null                       |
| `user_id`       | integer       | not null, indexed, foreign_key |
| `recipe_id`     | integer       | not null, indexed, foreign_key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |   
+ index on `user_id`
+ `user_id` references `users`
+ index on `recipe_id`
+ `recipe_id` references `recipes`