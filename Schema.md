# Database Schema

## `users`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`                |  integer  | not null, primary key     |
| `username `         |   string  | not null, indexed, unique |
| `email `            |   string  | not null, indexed, unique |
| `password_digest`   |   string  | not null                  |
| `first_name`        |   string  | not null                  |
| `last_name `        |   string  | not null                  |
| `session_token`     |   string  | not null, indexed, unique |
| `created_at `       |    date   | not null                  |
| `profile_photo_url` |   string  |                           |
| `location `         |   string  | not null                  |
| `about `            |   string  |                           |

## `collections`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`                |  integer  | not null, primary key     |
| `title `            |   string  | not null, indexed |
| `description`   |   string  |                  |
| `private` |   boolean  |   not null       |
| `created at`        |   date  | not null                  |
| `updated at `        |   date  | not null                  |
| `curator_id `         |   integer  | not null, indexed, foreign key |
| `topic_id `       |    integer   | not null, foreign key                  |

## `ideas`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`                |  integer  | not null, primary key     |
| `source_url `         |   string  | |
| `title `            |   string  | not null, indexed, unique |
| `password_digest`   |   string  | not null                  |
| `first_name`        |   string  | not null                  |
| `last_name `        |   string  | not null                  |
| `session_token`     |   string  | not null, indexed, unique |
| `created_at `       |    date   | not null                  |
| `profile_photo_url` |   string  |                           |
| `location `         |   string  | not null                  |
| `about `            |   string  |                           |
