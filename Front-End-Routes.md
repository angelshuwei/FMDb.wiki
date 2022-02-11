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

* GET /

# /movies

This page displays all movies in database 

Route to page:

* GET /movies

# /movies/:movieId

This page displays the movie's description and all the reviews for a particular movie

Route to page:

* GET /movies/:movieId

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

# /users/:userId/reviews/:reviewId/edit

This page displays a form for editing an existing review for a particular movie

Route to page:

* GET /users/:userId/reviews/:reviewId/edit
Routes from page:

* PUT /users/:userId/reviews/:reviewId

# /users/:userId/reviews/:reviewId/delete

This page displays a review with a delete button

Route to page:

* GET /users/:userId/reviews/:reviewId/delete
Routes from page:

* DELETE /users/:userId/reviews/:reviewId

# /users/:userId/collections

This page displays all the collections a user has 

Route to page:

* GET /users/:userId/collections

Routes from page:

* POST /users/:userId/collection/new

# /users/:userId/collections/:collectionId

This page displays all the movies of a particular collection 

Route to page:

* GET /users/:userId/collections/:collectionId

Routes from page:

* POST /users/:userId/collections/:


