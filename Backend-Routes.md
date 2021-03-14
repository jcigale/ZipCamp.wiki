## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `sessions`
* `POST /api/session` - login 
* `POST /api/session` - logout

### `spots`
* `GET /api/spots` - returns relevant spots
* `GET /api/spots/:id` - returns specific spot
* `POST /api/spots` - creates a spot listing
* `PATCH /api/spots/:id` - edits a spot listing
* `DELETE /api/spots/:id` - deletes a spot listing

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



