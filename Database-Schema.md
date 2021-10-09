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
+ index on `username`
+ index on `email`
+ index on `session_token`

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

## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | text          | not null                       |
| `rating`        | integer       | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `recipe_id`     | integer       | not null, indexed, foreign_key |
| `created_at`    | integer       | not null                       |
| `updated_at`    | integer       | not null                       |
+ index on `user_id`
+ `user_id` references `users`
+ index on `recipe_id`
+ `recipe_id` references `recipes`
+ index on [`id`, `user_id`]
+ index on [`id`, `recipe_id`]
+ unique on [`recipe_id`, `user_id`]

## `favorites`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `user_id`       | integer       | not null, foreign_key |
| `recipe_id`     | integer       | not null, foreign_key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
+ index on `user_id`
+ `user_id` references `users`
+ index on `recipe_id`
+ `recipe_id` references `recipes`
+ uniqueness on [`user_id`, `recipe_id`]