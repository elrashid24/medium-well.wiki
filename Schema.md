## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`       | string    | not null, indexed         |
| `last_name`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |  
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `first_name, unique: true`
+ index on `last_name, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ users have `stories, claps, followers, and followees`

## `stories` 

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `author_id`         | integer   | not null, indexed, foreign|
| `comment_id`         | integer   | foreign|
| `title`           | string    | not null, indexed         |
| `body`            | string    | not null, indexed         |   
| `publish_date`    | string  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `title`
+ index on `body`
+ stories belong to a `user`
+ stories have `claps`
+ stories have `comments`
## `comments`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `author_id`         | integer   | not null, indexed, foreign|
| `story_id`        | integer   | not null, indexed, foreign|
| `body`            | string    | not null, indexed         |      
| `publish_date`    | string  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `author_id`
+ index on `story_id`
+ index on `body`
+ comments belong to a `story` and `user`
+ comments have `claps` and `comments`


## `follows` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `follower_id`         | integer   | not null, indexed, foreign|
| `followee_id`         | integer   | not null, indexed, foreign|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `follower_id`
+ index on `followee_id`


## `claps`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `clapper_id`         | integer   | not null, indexed, foreign|
| `story_id`        | integer   | not null, indexed, foreign|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `clapper_id`
+ index on `story_id`
+ claps belong to a `user`
+ claps belong to a `story`

