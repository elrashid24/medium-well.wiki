## users
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `firstname`       | string    | not null, indexed         |
| `lastname`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |  
| `profilepic`           | string    |null optional |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## stories 

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `author_id`         | integer   | not null, indexed, foreign|
| `title`           | string    | not null, indexed         |
| `body`            | string    | not null, indexed         |
| `story_pic`       | string    | null optional       |      
| `publish_date`    | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## comments
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `author_id`         | integer   | not null, indexed, foreign|
| `story_id`        | integer   | not null, indexed, foreign|
| `title`           | string    | not null, indexed         |
| `body`            | string    | not null, indexed         |      
| `publish_date`    | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## follows 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `follower_id`         | integer   | not null, indexed, foreign|
| `followee_id`         | integer   | not null, indexed, foreign|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## claps
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `clapper_id`         | integer   | not null, indexed, foreign|
| `story_id`        | integer   | not null, indexed, foreign|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
