# Schema
## users
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed         |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |

- index on `username`, unique: true
- index on `email`, unique: true
- index on `session_token`, unique: true
- has_many `reservations`
- has_many `comments`
- has_many `saved_restaurants`
- has_many `commented_restaurants`

## restaurants
id, name, location, description, contact,
 

## reservations


## comments
id, rating,  

