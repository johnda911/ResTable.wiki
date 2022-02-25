# Schema
## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed         |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `updated_at`      | datetime      | not null                  |
| `created_at`      | datetime      | not null                  |

- index on `username`, unique: true
- index on `email`, unique: true
- index on `session_token`, unique: true
- `has_many` `reservations`
- `has_many` `comments`
- `has_many` `saved_restaurants`
- `has_many` `commented_restaurants`

## `restaurants`
| **column name**   | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed     |
| `address`         | string        | not null              |
| `description`     | text          | not null, limit: 280  |
| `phone`           | string        | not null              |
| `cuisine`         | string        | not null              |
| `expense`         | integer       |                       |
| `neighborhood`    | string        |                       |
| `operation_hours` | string        |                       |
| `dining_style`    | string        |                       |
| `dress_code`      | string        |                       |
| `parking_details` | string        |                       |
| `payment_options` | string        |                       |
| `updated_at`      | datetime      | not null              |
| `created_at`      | datetime      | not null              |

- index on `name`
- `has_many` `users`
- `has_many` `commenters`
- `has_many` `reservations`

## `reservations`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `date`          | datetime      | not null              |
| `time`          | datetime      | not null              |
| `party_size`    | integer       | not null              |
| `phone`         | string        | not null              |
| `restaurant_id` | integer       | not null, foreign key |
| `user_id`       | integer       | not null, foreign key |
| `updated_at`    | datetime      | not null              |
| `created_at`    | datetime      | not null              |

- index on `restaurant_id`
- index on `user_id`
- `belongs_to` `user`
- `belongs_to` `restaurant`

## `comments`
| **column name**   | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | integer       | not null, primary key |
| `body`            | text          | not null, limit: 280  |
| `food_rating`     | integer       | not null              |
| `service_rating`  | integer       | not null              |
| `ambience_rating` | integer       | not null              |
| `value_rating`    | integer       | not null              |
| `restaurant_id`   | integer       | not null, foreign key |
| `user_id`         | integer       | not null, foreign key |
| `updated_at`      | datetime      | not null              |
| `created_at`      | datetime      | not null              |

- index on `restaurant_id`
- index on `user_id`
- `belongs_to` `user`
- `belongs_to` `restaurant`
- `has_many` `commented_users`

## `favorites`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `restaurant_id` | integer       | not null, foreign key |
| `user_id`       | integer       | not null, foreign key |
| `updated_at`    | datetime      | not null              |
| `created_at`    | datetime      | not null              |

- index on `restaurant_id`
- index on `user_id`
- `belongs_to` `user`
- `belongs_to` `restaurant`
- this is a joins table

