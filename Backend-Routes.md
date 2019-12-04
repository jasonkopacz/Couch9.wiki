# HTML
* GET / StaticPagesController#root

# API Endpoints
## users
* **GET** **/api/users/:id** - returns the users profile containing information about their hosting availability or travel bookings, as well as relevant information.
* **GET /api/users/:id/reviews** - return the reviews of a specific host.
* **POST /api/users** - sign up

# session
* **POST /api/session** - log in
* **DELETE /api/session** - log out

# spots
* **GET /api/spots** - returns relevant spots sorted by proximity to location.
* **GET /api/spots/:id** - returns specific spot in the world.

# bookings
* **GET /api/bookings** - returns a list of all of your current bookings only if you are logged in.
* **GET /api/bookings/booking_id** - returns information on a specific booking.
* **GET /api/bookings/booking_id/host_id** - returns the host of your bookings profile.
* **GET /api/bookings/booking_id/location_id** - returns the location of your booking.
* **POST /api/bookings** - create a new booking request
* **DELETE /api/bookings/:booking_id** - delete a booking request