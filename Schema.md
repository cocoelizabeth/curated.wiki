# Database Schema

## `users`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`                |  integer  | not null, primary key     
| `email `            |   string  | not null, indexed, unique ||
| `password_digest`   |   string  | not null                  |
| `session_token`     |   string  | not null, indexed, unique |
| `age `              |   integer |  |
| `gender `           |   string  |  |
| `location `         |   string  |                   |
| `username `         |   string  | indexed, unique |
| `first_name`        |   string  |                  |
| `last_name `        |   string  |                   |
| `profile_photo_url` |   string  |                           |
| `about `            |   string  |                           |
| `created_at `       |    date   | not null                  |
| `updated_at `       |    date   | not null                  |
*  has_many: `collections`, foreign_key: `user_id`
*  has_many: `ideas`, through: `user_id`, source: `ideas`
* `has_many: followers, foreign_key: user_id`
* `has_many: followings, foreign_key: user_id`
* **polymorphic association for followed topic?**

## `collections`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`              |  integer  | not null, primary key     |
| `title `          |   string  | not null, indexed         |
| `description`     |   string  |                           |
| `private`         |  boolean  | not null                  |
| `created at`      |    date   | not null                  |
| `updated at `     |   date    | not null                  |
| `user_id `        |  integer  | not null, indexed, foreign key |
| `topic_id `       |  integer  | not null, foreign key     |
*  belongs_to: `user`, foreign_key: `user_id`
* `belongs_to: topic, foreign_key: topic_id`
* `has_many: ideas, foreign_key: collection_id`
* **has many followers - polymorphic association??**


## `ideas`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`              |  integer  | not null, primary key     |
| `source_url `     |   string  |not null |
| `title `          |   string  | |
| `collection_id`   |   string  | not null, indexed, foreign key                  |

* `belongs_to: collection, foreign_key: collection_id`
* `has_one: original_user, through: collection_id, source: curator_id`
* `has_many: ideas, foreign_key: collection_id`
* **has many saves - polymorphic association??**
* **has many topics - polymorphic association??**  through joins table association with boards? topic_ids **
* **has many related_ideas.. through: topics? - polymorphic association??**

## `topics`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`              |  integer  | not null, primary key     |
| `name`            |   string  | not null, indexed, unique |

* **has many collections - polymorphic association??**
* **has many ideas - polymorphic association??**


## `ideas_collections_joins`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`              |  integer  | not null, primary key     |
| `idea_id `        |   integer  |not null, indexed, foreign_key |
| `title `          |   string  | |
| `collection_id`   |   string  | not null, indexed, foreign key                  |

* `belongs_to: collection, foreign_key: collection_id`
* `has_one: original_user, through: collection_id, source: curator_id`
* `has_many: ideas, foreign_key: collection_id`
* **has many saves - polymorphic association??**
* **has many topics - polymorphic association??**
* **has many related_ideas.. through: topics? - polymorphic association??**




