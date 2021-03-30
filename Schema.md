# Postgres Database Schema
## `Users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `username`        | string        | not null, indexed, unique
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
## `Videos`
| **column name** | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `uploader_id` | integer   | not null, indexed, foreign key |
| `description` | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on title
* index on uploader_id
* uploader_id references users
## `Comments` 
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `body`         | text      | not null                       |
| `commenter_id` | integer   | not null, indexed, foreign key |
| `video_id`     | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* index on commenter_id
* index on video_id 
* video_id references videos 
* commenter_id references users
## `Likes` 
| **column name** | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `liker_id`    | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on liker_id 
* index on video_id 
* liker_id references users 
* video_id references videos
## `Dislikes` 
| **column name** | **data type** | **details**              |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `disliker_id` | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on disliker_id 
* index on video_id 
* disliker_id references users 
* video_id references videos
