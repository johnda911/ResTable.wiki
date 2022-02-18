# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed comments, reserved restaurants, and saved restaurants
* `PATCH /api/users` - edit a user profile information

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - returns the user information of displayed comments, reserved restaurants, and saved restaurants
* `PATCH /api/users/:id` - edit a user profile information
* `POST /api/users` - sign up

### `restaurants`
* `GET /api/restaurants` - list our all the restaurants available for reservation based on filtered data
* `GET /api/restaurants/:id` - returns specific restaurant(along with relevant comments)

### `reservations`
* `POST /api/reservations` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation

### `comments`
* `POST /api/comments` - create a restaurant review comment
* `DELETE /api/comments/:id` - delete a restaurant review comment
* `DPATCH /api/comments/:id` - edit a restaurant review comment

### `favorites`
* `POST /api/favorites` - save a restaurant in the user's favorite list
* `DELETE /api/favorites/:id` - cancel a restaurant favorite