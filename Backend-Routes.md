## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - get a user
* `PATCH /api/users/:id/edit` - edit profile

### `sessions`
* `POST /api/session` - login 
* `DELETE /api/session` - logout

### `spots`
* `GET /api/spots` - returns relevant spots
* `GET /api/spots/:id` - returns specific spot

### `reviews`
* `GET /api/reviews` - returns relevant reviews
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - deletes a review

### `bookings`
* `GET /api/bookings` - returns relevant bookings
* `GET /api/bookings/:id` - returns specific bookings
* `POST /api/reviews` - creates a booking
* `PATCH /api/reviews/:id` - edits a booking
* `DELETE /api/reviews/:id` - deletes a booking



