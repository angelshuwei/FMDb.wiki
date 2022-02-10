# Navbar

A navbar is displayed across all pages of the app, and contains links to:

* GET /movies
* GET /users/signup
* GET /users/login
* GET /users/logout
* GET /users/:userId/collections
* GET /users/:userId/reviews

# /
This is the Cinematch's splash page with info about the site

Route to page:

GET /

# /movies

This page displays all movies in database 

Route to page:

* GET /movies

# /movies/:movieId/reviews

This page displays all the reviews for a particular movie

Route to page:

* GET /movies/:movieId/reviews

# /users/signup

This page displays a sign up form

Route to page:

* GET /users/signup
Routes from page:

POST /users/signup

# /users/login

This page displays a log in form

Route to page:

* GET /users/login
Routes from page:

* POST /users/login

/movies/:movieId/new-review

This page displays a form for creating a new post

Route to page:

* GET /movies/:movieId/new-review
Routes from page:

* POST /movies/:movieId/reviews

