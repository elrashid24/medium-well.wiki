Schema 

## Users Table 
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
| profile_pic     | string    |                       |