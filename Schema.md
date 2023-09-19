# Database Schema
## `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :comments`
* `has_many :trails`
* `has_many :saved_trails`

## `comments`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `body`      | string    | not null                       |
| `trail_id`  | integer   | not null, indexed, foreign_key |
| `author_id` | integer   | not null, indexed, foreign_key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `author_id` references `users`
* indexed on `author_id`
* `belongs_to :author`
* `trail_id` references `trails`
* indexed on `trail_id`
* `belongs_to :trail`

## `trails`
| Column Name | Data Type       | Details                          |
|-------------|-----------------|----------------------------------|
| `id`          | bigint          | not null, primary key          |
| `trail_name`  | string          | not null                       |
| `description` | string          | not null                       |
| `photo`       | ImageObject     | not null                       |
| `map`         | MapCategoryType | not null                       |
| `park_id`     | integer         | not null, indexed, foreign_key |
| `created_at`  | datetime        | not null                       |
| `updated_at`  | datetime        | not null                       |
* `has_many :comment`
* `has_many :like`
* `belongs_to :park`

## `likes`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | bigint    | not null, indexed, foreign_key |
| `trail_id`    | bigint    | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `belongs_to :user`
* `belongs_to :trail`

## `parks`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `park_name`   | string    | not null              |
| `park_area`   | float     | not null              |
| `lat`         | float     | not null              |
| `lng`         | float     | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* `has_many :trail`
