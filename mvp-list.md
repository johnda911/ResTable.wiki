# MVP List

ResTable, an OpenTable clone, is an online restaurant-reservation service that allows users to make online reservations, read restaurant reviews from diners, and search restaurants nearby.

## 1. Hosting on Heroku(0.5 days)

## 2. Splash/Authentication(2.5 days)
   - Landing page from navigation to the root route will differ between logged in and logged out users
        - Logged in users will see a navbar that has 3 dropdown menu:
            + My Profile
            + My Dining History
            + My Saved Restaurants
            + Sign out
        - logged out users will see a Sign in button on the upper right but still be able to make a reservation on the top of the Landing page and see recommended restaurants right below it.
   - User can sign up for new accounts, sign in to existing accounts, and log out from current user.
   - Users can use a demo login with full access to the site rather than creating a new account.
   - When signing up, users will be asked to provide information to populate their profile that can be edited.

## 3. Reservations(3 days)
   - Users can make reservations on a specific restaurant on the homepage:
        - Users can specify a specific date, time, and party size from a dropdown list, and input Location/Restaurant/Cuisine in a text box.
        - Users can also make a reservation directly on a specific restaurant's profile page. The reservation layout is still the same as the one provided on the home page.
   - When signing in, users will be able to find their upcoming and past reservations for all restaurants through My Profile.
        - On the profile page, users can also cancel their reservations on Upcoming Reservations.
        - On the profile page, users can "Save this Restaurant" or "Write Review" on Past Reservations.

## 4. Search(3 days)
   - Users can search for restaurants from the dropdown list on the main page.
   - Users can filter the search results of restaurants based on different cuisine or different locations.

## 5. Comments and Ratings(2 days)
   - Users can comment on the feedback of a restaurant only after they sign in and booked on that specific restaurant.
        - Logged in users who have made a reservation and dined in a restaurant will see the restaurant in "My Dining History" located in the dropdown menu of the home page. Users can click on "Write Review" which will redirect the user to a review page to:
            + Rate the dinning experience
            + Leave a review message based on the dining experience
            + Upload photos of restaurant dishes, interiors, views etc if they want (Bonus) 
            + Provide the reviews nickname if necessary
   - Users can create, edit, delete their comment/reviews whenever they want.

## 6. Favorites(1 days)
   - Users can save restaurants they like:
        - User can save a specific restaurant when browsing to a specific restaurant profile page.
   - Users can get a whole list of their saved restaurants by choosing "My Saved Restaurants" from the dropdown menu on the navbar of the home page.
        - On "Saved Restaurants", users will be able to click on "Reserve Now" if applicable.
        - Users will also be redirected to the profile page of any specific restaurant in the list of "Saved Restaurants". 

## 7. Production READMEs(0.5 days)