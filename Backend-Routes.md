# HTML
* GET / StaticPagesController#root

# API Endpoints
## users
* **GET** **/api/users/:id** - returns the users profile containing information about their hosting availability or travel bookings, as well as relevant information.
* **POST /api/users** - sign up

# session
* **POST /api/session** - log in
* **DELETE /api/session** - log out

# spots
* **GET /api/spots** - returns relevant spots sorted by proximity to location.
* **GET /api/spots/:id** - returns specific spot in the world.

# bookings
* **POST /api/bookings** - create a new booking request
* **DELETE /api/bookings/:booking_id** - delete a booking request
* **PATCH /api/bookings/:id** - update a current booking request