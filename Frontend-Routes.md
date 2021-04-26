# User-facing routes

## Log in page
### `/login`

This page displays a log in form

Backend routes included: 

- `GET /login`
- `POST /login`

## Sign up page
### `/signup`

This page displays a signup form.

Backend routes included: 

- `GET /signup`
- `POST /signup`

## Homepage
### `/`

This page displays a collection of featured Spots to browse, as well as navigation to the user's profile, and Seek page. The user can click on a featured Spot to be directed to that Spot's page.

Backend routes included: 

- `GET /`
- `GET /Spots`

##Seek
#### '/spots'

This page displays all spots in a table and on a map. The user can categorize these spots based on location, rating, etc, or pick one from the map.

Backend routes included: 

- `GET /Spots/:id`

## Spot Page
### '/spots/:id'

- 'GET /spots/:id'
- 'GET /spots/reviews/:id'
- 'GET /hosts/:id
- 'POST /bookings'

## User Profile
### `/users/:id`

This page displays an individual user's profile, with the ability to edit or delete the profile account page.

Backend routes included: 

- `GET /users/:id`
- `PATCH /users/:id`
- `DELETE /users/:id`