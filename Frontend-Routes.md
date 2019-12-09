* Root
    * App
        * NavBar
        * (main component goes here)
        * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
    * Splash
* /login
    * SessionForm
* /signup
     * SessionForm
* /search
    * TopDestinations
* /users/:userId
    * HostStatus
    * ProfileComponent
    * SpotComponent
    * ReviewsIndex
        * ReviewsIndexItem
* /friends
    * FriendsIndex
        * FriendIndexItem
* /bookings
    * MyBookingIndex
        * MyBookingIndexItem
    * CreateBooking
        * CreateBookingItem
    * MyBookingRequests
        * MyBookingRequestsItem
* /events
    * EventsIndex
        * EventsIndexItem
* /discussions
    * DiscussionsIndex
        * DiscussionsIndexItem
* /travelers looking
    * TravelersLookingIndexItem
        * TraverlersLookingIndexItem