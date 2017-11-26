# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |   
| `score`           | string    | not null, default: 0      |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `[:username], unique: true`

## `tasks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, unique               |
| `level_set_id`       | integer   | indexed, foreign key           |
| `order`              | integer   |                                |
| `fxn_name`           | string    | not null                       |
| `description`        | string    | not null                       |
| `example`            | string    | not null                       |
| `time_limit`         | integer   | not null                       |
| `output_type`        | string    | not null                       |
| `output_description` | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `level_set_id` references `level_sets`  

## `user_solutions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, foreign key          |
| `task_id`            | integer   | not null, foreign key          |
| `mode`               | string    | not null                       |
| `user_input`         | text      | not null                       |
| `completed`          | boolean   | not null                       |
| `score`              | integer   | not null, default: 0           |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `user_id` references `users`  
+ `task_id` references `tasks`  

## `inputs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `task_id`            | string    | not null, indexed, foreign key |
| `order`              | integer   | not null                       |
| `input name`         | string    | not null                       |
| `type`               | string    | not null                       |
| `constraints`        | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `task_id` references `tasks`  

## `tests`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `task_id`         | integer   | not null, indexed, foreign key |
| `order`           | integer   | not null                       |
| `output`          | string    | not null                       |
| `hidden`          | boolean   | not null, default: false       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ `task_id` references `tasks`  

## `test_inputs`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `test_id`         | integer   | not null, indexed, foreign key |
| `order`           | integer   | not null                       |
| `value`           | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ `test_id` references `tests`  

## `level_sets`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `order`              | integer   | not null                       |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `user_task_completion`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `task_id`            | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `mode`               | string    | not null                        |
| `chars`              | integer   |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `task_id` references `tasks`  
+ `user_id` references `users`  

## `bots`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `task_id`            | integer   | not null, indexed, foreign key |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `order`              | integer   | not null                       |
| `time`               | integer   | not null                       |
| `wins`               | integer   | not null, default: 0           |
| `losses`             | integer   | not null, default: 0           |
| `ties`               | integer   | not null, default: 0           |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `task_id` references `tasks`  


## `user_bot_completion`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `bot_id`             | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `time`               | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `bot_id` references `bots`  
+ `user_id` references `users`  

## `head_to_head`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user1_id`           | integer   | not null, indexed, foreign key |
| `user2_id`           | integer   | not null, indexed, foreign key |
| `task_id`            | integer   | not null, foreign key          |
| `user1_time`         | integer   |                                |
| `user2_time`         | integer   |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       | 
+ `user_id1` references `users`  
+ `user_id2` references `users`  
+ `task_id` references `tasks` 
