
## Users
| column name     | data type       | details  |
| --------------- |:---------------:| -----|
| `id`              |  integer | not null, primary key |
| `username`   | string |   not null, indexed, unique |
| `password_digest` | string    |  not null |
| `session_token`   | string | not null, indexed, unique |
| `email_address`   | string |   not null, indexed, unique |
| `zip_code`   | integer |   not null |
| `coach_id`   | integer | indexed, unique |
| `is_verified`   | bool    | indexed |
| `user_description`   | text | |
| `created_at`   | datetime | not null |
| `updated_at`   | datetime | not null |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `coach_id`, unique: true



## Sports
| column name     | data type       | details  |
| ------------- |:-------------:| -----|
| `id`             |  integer | not null, primary key |
| `sport_name`     | right-aligned | not null, indexed |
| `coach_id`      | integer      |   not null, indexed |
| `player_id` | integer      |    not null, indexed |
| `created_at`   | datetime | not null |
| `updated_at`   | datetime | not null |

* index on `coach_id`
* `coach_id` references `users`
* index on `player_id` 
* `player_id references `users`



## Reviews
| column name | data type  | details               |
| ------------|:----------:| ---------------------|
| `id`          |  integer   | not null, primary key |
| `body`        |  text      | not null              |
| `rating`      |  integer   | not null              |
| `author_id`   |  integer   | not null, indexed     |
| `sport _id`   |  integer   | not null, indexed     |
| `coach_id`    |  integer   | not null, indexed     |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |


* index on `author_id` 
* `author_id` references `users`
* index on `coach_id`
* `coach_id` references `users`
* index on `sport_id`
* `sport_id` references 'sports'



## Coaching Sessions
| column name     | data type       | details  |
| ------------- |:-------------:| -----|
| `id`             |  integer | not null, primary key |
| `sport_id`        |  integer | not null, indexed |
| `coach_id`      | integer |  not null, indexed |
| `player_id`      | integer      |   not null, indexed |
| `created_at`   | datetime | not null |
| `updated_at`   | datetime | not null |* index on `coach_id`
* index on `sport_id`
* `sport_id` references 'sports'
* index on `coach_id`
* `coach_id` references `users`
* index on `author_id` 
* `author_id` references `users`
