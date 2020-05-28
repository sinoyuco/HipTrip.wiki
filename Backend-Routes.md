## Users
* `GET api/users/id` - getting information about a specific user. (user profile - bonus).
* `POST api/users/` - creating a user.
* `PATCH api/users/id` - updating the profile/information of a user.
* `DELETE api/users/id` - deleting a user profile.

## Bookings
* `GET api/users/user_id/bookings/id` - getting information about a specific booking of a user.
* `GET api/users/user_id/bookings` - getting info about all bookings of the user.
* `POST api/bookings/` - creating a booking.
* `PATCH api/bookings/id` - updating a booking.
* `DELETE api/bookings/id` - deleting a booking.

## Spots
* `GET api/spots` - getting filtered locations through search functionality.
* `GET api/spots/id` - getting information about a specific location. (spot's profile page).

## Reviews
* `GET api/spots/spot_id/reviews` - getting all reviews for a spot.
* `POST api/spots/spot_id/reviews` - creating a review for a spot.
* `DELETE api/spots/spot_id/reviews` - deleting a review for a spot.
* `PATCH api/spots/spot_id/reviews` - updating a review for a spot.

## Sessions
* `POST api/session` - Logging in.
* `DELETE api/session` - Logging out.




