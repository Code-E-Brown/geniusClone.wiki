# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like-feel for the user to utilize specific features.

## Login - users can log in with their credentials.
* `POST /api/session`
* `GET /api/session` - used to get user credentials

## Logout - users can log out and delete their session.
# `DELETE /api/session`

## Sign up - users can sign up using their own credentials
* `POST /api/users`

## Songs - users can get a list of songs + song details
* `GET /api/songs`

## Add/edit/delete song - users can add a new song, including details and lyrics. Then can also edit/delete songs they've created.
* `POST /api/songs/add`
* `PUT /api/songs/:id`
* `DELETE /api/songs/:id`




