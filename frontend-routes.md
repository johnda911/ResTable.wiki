# Organization for Frontend Components:
* Root
    * App
        - `NavSidebar`
            + `NavLinks`
        - [Main Component]
        - `Footer`
# Routes
The following routes will be defined in the `App` Component, and will render the components as the `[Main Component]` above. The `NavSideBar` and `footer` components are always rendered for all routes.

**Restaurants' Search**
* `/`
    * `SearchBar`
    * `RestaurantsIndex`
* `/search`
    * `SearchResultIndex`
        - `SearchResultIndexItems`
        - `SearchResultIndexFilters`

**Restaurants' Index**
* `/`
    * `RestaurantsIndex`
    * `RestaurantsIndexItems`

**User's Profile**
* `/users/:userId`
    * `ProfileBanner`
    * `UserInfo`
    * `Reservations` (`/users/:userId/reservations`)
        - `ReservationIndex`
            + `ReservationIndexItems`
    * `Favorites` (`/users/:userId/favorites`)
        - `FavoritesIndex`
            + `FavoritesIndexItems`

**Restaurant's Profile**
* `/restaurants/:restaurantId`
    * `RestaurantInfo`
        - `RestaurantInfoItems`
    * `SaveRestaurant`
    * `MakeReservation`
    * `Comments`
        - `CommentsIndex`
            + `CommentsIndexItems`

**Diner's Comment**
* `/restaurants/:restaurantId/comment`
    * `CreateComment`

# Modals:
* signup
* signin
    * `/login`