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
| `zip_code`        | string     | not null                  |
| `phone_number`    | string     | unique                    |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true

## `coaches`
| column name        | data type  | details                   |
| ------------------ |:----------:| --------------------------|
| `id`               | integer    | not null, primary key     |
| `first_name`       | string     | not null                  |
| `last_name`        | string     | not null                  |
| `image_url`        | string     |                           |
| `zip_code`         | string     | not null                  |
| `coach_description`| text       | not null                  |
| `created_at`       | datetime   | not null                  |
| `updated_at`       | datetime   | not null                  |


## `sports`
| column name   | data type  | details               |
| ------------- |:----------:| ----------------------|
| `id`          | integer    | not null, primary key |
| `sport`       | string     | not null, indexed     |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |


## `session_details` 
| column name    | data type | details                        |
| -------------- |:---------:| -------------------------------|
| `id`           | integer   | not null, primary key          |
| `coach_id`     | integer   | not null, indexed, foreign key |
| `sport_id`     | integer   | not null, indexed, foreign key |
| `duration`     | integer   | not null, indexed              |
| `frequency`    | integer   | not null, indexed              |
| `coaching_rate`| integer   | not null                       |
| `elite_coach`  | boolean   |                                |
| `equipment`    | boolean   |                                |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `coach_id`
* `coach_id` references `coaches`
* index on `sport_id` 
* `sport_id` references `sports`
* index on `duration`
* index on `frequency`
* index on `coach_type`


## `reviews`
| column name              | data type  | details               |
| ---------------__--------|:----------:| ----------------------|
| `id`                     | integer    | not null, primary key |
| `body`                   | text       | not null              |
| `rating`                 | integer    | not null              |
| `user_id`                | integer    | not null, indexed     |
| `sport_id`               | integer    | not null, indexed     |
| `coach_id`               | integer    | not null, indexed     |
| `coaching_session_id`    | integer    | not null, indexed     |
| `created_at`             | datetime   | not null              |
| `updated_at`             | datetime   | not null              |

* index on `user_id` 
* `user_id` references `users`
* index on `coach_id`
* `coach_id` references `coaches`
* index on `sport_id`
* `sport_id` references `sports`
* index on `coaching_session_id`
* `coaching_session_id` references `coaching_session`


## `coaching_sessions`
| column name   | data type | details               |
| ------------- |:---------:| ----------------------|
| `id`          | integer   | not null, primary key |
| `sport_id`    | integer   | not null, indexed     |
| `coach_id`    | integer   | not null, indexed     | 
| `user_id`     | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `sport_id`
* `sport_id` references `sports`
* index on `coach_id`
* `coach_id` references `coaches`
* index on `user_id` 
* `user_id` references `users`


## `interested_sports` (extra) 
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

