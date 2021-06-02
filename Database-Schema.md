## Schema

## `users`
| column name     | data type      | details               |
|-----------------|----------------|-----------------------|
| id              | int            | PRIMARY KEY, NOT NULL |
| username        | varchar        | NOT NULL, UNIQUE      |
| full_name       | varchar        | NOT NULL              |
| hashed_password | hashedPassword | NOT NULL              |
| profile_photo   | varchar        |                       |
| created_at      | timestamp      | NOT NULL              |

## `hikes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | PRIMARY KEY, NOT NULL |
| location    | varchar   | NOT NULL              |
| description | text      | NOT NULL              |
| user_id     | int       | NOT NULL              |
| state_id    | int       | NOT NULL              |
| created_at  | timestamp | NOT NULL              |
- `user_id` references `id` in the `users` table
- `state_id` references `id` in the `states` table

## `routes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | PRIMARY KEY, NOT NULL |
| map_info    | varchar   | NOT NULL              |
| description | text      | NOT NULL              |
| user_id     | int       | NOT NULL              |
- `user_id` references `id` in the `users` table

## `states`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | PRIMARY KEY, NOT NULL |
| name        | varchar   | NOT NULL              |
