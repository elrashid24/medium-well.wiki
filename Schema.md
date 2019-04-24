Schema 

## users_table 

| column_name     | data_type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary_key, not null |
| first_name      | string    | not null              |
| last_name       | string    | not null              |
| email           | string    | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null              |
| created_at      | datetime  | not null              |
| upodated_at     | datetime  | not null              |
| profile_pic     | string    | not null                    |

## stories_table 

| column_name  | data_type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary_key, not null |
| title        | string    | not null              |
| body         | text      | not null              |
| user_id      | integer   | foreign_key, not null |
| publish_date | datetime  | not null              |
| article_pic  | string    | optional image url    |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## comments_table

| column_name  | data_type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary_key, not null |
| user_id      | integer   | foreign_key, not null |
| atricle_id   | integer   | foreign_key, not null |
| body         | text      | not null              |
| publish_date | datetime  | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## follows_table

| column_name  | data_type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary_key, not null |
| follower_id  | integer   | not null              |
| my_follow_id | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## likes_table 

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary_key, not null |
| user_id     | integer   | foreign_key, not null |
| article_id  | integer   | foreign_key, not null |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
