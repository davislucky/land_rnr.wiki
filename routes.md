# API Endpoints

## `users`
+ `GET /api/users/:id` - returns info for user show pages for bookers and hosts
+ `POST /api/users` - sign up
+ `DELETE /api/users/:id` - deleting profile

## `session`
+ `GET /api/session` - restore a session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## `listings`
+ `GET /api/listings` - returns an index of listings filtered by `data`/`params`
+ `GET /api/listings/:id` - returns specific listing by its id
+ `POST /api/listings` - creates a listing
+ `DELETE /api/listings/:id` - deletes a listing
+ `PATCH /api/listings/:id` - edits a listing

## `bookings`
+ `GET /api/bookings/:id` - returns specific booking by its id if it belongs to current user
+ `GET /api/bookings/:user_id` - returns all bookings made by current user
+ `POST /api/bookings` - creates a booking
+ `DELETE /api/bookings/:id` - deletes a booking
+ `PATCH /api/bookings/:id` - edits a booking

## `reviews`
+ `GET /api/reviews/:listing_id` - returns all reviews for a specific listing
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edits a review
+ `DELETE /api/reviews/:id` - deletes a review

