## `users`
| column name       | data type  | details                   |
| ----------------- |:----------:| --------------------------|
| `id`              | integer    | not null, primary key     |
| `username`        | string     | not null, indexed, unique |
| `password_digest` | string     | not null                  |
| `session_token`   | string     | not null, indexed, unique |
| `email_address`   | string     | not null, unique          |
| `image_url`       | string     |                           |
| `zip_code`        | integer    | not null                  |
| `is_coach`        | boolean    |                           |
| `coaching_rate`   | integer    |                           |
| `is_verified`     | boolean    |                           |
| `user_description`| text       |                           |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `coach_id`, unique: true


## `sports`
| column name   | data type  | details               |
| ------------- |:----------:| ----------------------|
| `id`          | integer    | not null, primary key |
| `sport_name`  | string     | not null, indexed     |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |

## `coaches` 
| column name   | data type | details                        |
| ------------- |:---------:| -------------------------------|
| `id`          | integer   | not null, primary key          |
| `coach_id`    | integer   | not null, indexed, foreign key |
| `sport_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `coach_id`
* `coach_id` references `users`
* index on `sport_id` 
* `sport_id` references `sports`

## `players` 
| column name   | data type | details                        |
| ------------- |:---------:| -------------------------------|
| `id`          | integer   | not null, primary key          |
| `player_id`   | integer   | not null, indexed, foreign key |
| `sport_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `player_id`
* `player_id` references `users`
* index on `sport_id` 
* `sport_id` references `sports`

## `reviews`
| column name   | data type  | details               |
| --------------|:----------:| ----------------------|
| `id`          | integer    | not null, primary key |
| `body`        | text       | not null              |
| `rating`      | integer    | not null              |
| `author_id`   | integer    | not null, indexed     |
| `sport_id`    | integer    | not null, indexed     |
| `coach_id`    | integer    | not null, indexed     |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |

* index on `author_id` 
* `author_id` references `users`
* index on `coach_id`
* `coach_id` references `users`
* index on `sport_id`
* `sport_id` references `sports`


## `coaching sessions`
| column name   | data type | details               |
| ------------- |:---------:| ----------------------|
| `id`          | integer   | not null, primary key |
| `sport_id`    | integer   | not null, indexed     |
| `coach_id`    | integer   | not null, indexed     | 
| `player_id`   | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `sport_id`
* `sport_id` references 'sports'
* index on `coach_id`
* `coach_id` references `users`
* index on `author_id` 
* `author_id` references `users`
