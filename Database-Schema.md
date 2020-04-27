## `users`
| column name       | data type  | details                   |
| ----------------- |:----------:| --------------------------|
| `id`              | integer    | not null, primary key     |
| `first_name`      | string     | not null                  |
| `last_name`       | string     | not null                  |
| `password_digest` | string     | not null                  |
| `session_token`   | string     | not null, indexed, unique |
| `email_address`   | string     | not null, unique          |
| `image_url`       | string     |                           |
| `zip_code`        | integer    | not null                  |
| `user_description`| text       |                           |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `coaches`
| column name       | data type  | details                   |
| ----------------- |:----------:| --------------------------|
| `id`              | integer    | not null, primary key     |
| `first_name`      | string     | not null                  |
| `last_name`       | string     | not null                  |
| `image_url`       | string     | not null                  |
| `zip_code`        | integer    | not null                  |
| `coaching_rate`   | integer    | not null                  |
| `is_verified`     | boolean    |                           |
| `user_description`| text       | not null                  |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |


## `sports`
| column name   | data type  | details               |
| ------------- |:----------:| ----------------------|
| `id`          | integer    | not null, primary key |
| `sport_name`  | string     | not null, indexed     |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |


## `available_coaches` 
| column name   | data type | details                        |
| ------------- |:---------:| -------------------------------|
| `id`          | integer   | not null, primary key          |
| `coach_id`    | integer   | not null, indexed, foreign key |
| `sport_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `coach_id`
* `coach_id` references `coaches`
* index on `sport_id` 
* `sport_id` references `sports`


## `interested_sports` 
| column name   | data type | details                        |
| ------------- |:---------:| -------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `sport_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id`
* `user_id` references `users`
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
* `coach_id` references `coaches`
* index on `sport_id`
* `sport_id` references `sports`


## `coaching sessions`
| column name   | data type | details               |
| ------------- |:---------:| ----------------------|
| `id`          | integer   | not null, primary key |
| `sport_id`    | integer   | not null, indexed     |
| `coach_id`    | integer   | not null, indexed     | 
| `user_id`     | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `sport_id`
* `sport_id` references 'sports'
* index on `coach_id`
* `coach_id` references `coaches`
* index on `user_id` 
* `user_id` references `users`
