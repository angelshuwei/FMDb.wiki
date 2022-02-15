# Navbar

A navbar is displayed across all pages of the app, and contains links to:

* GET /movies
* GET /user/signup
* GET /user/login
* GET /user/logout
* GET /user/:userId/collections
* GET /user/:userId/reviews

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

# /user/signup

This page displays a sign up form

Route to page:

* GET /user/signup
Routes from page:

POST /user/signup

# /user/login

This page displays a log in form

Route to page:

* GET /user/login
Routes from page:

* POST /user/login

# /user/:userId/reviews/:reviewId/edit

This page displays a form for editing an existing review for a particular movie

Route to page:

* GET /user/:userId/reviews/:reviewId/edit
Routes from page:

* PUT /user/:userId/reviews/:reviewId

# /user/:userId/reviews/:reviewId

This page displays a review with a delete button

Route to page:

* GET /user/:userId/reviews/:reviewId
Routes from page:

* DELETE /user/:userId/reviews/:reviewId

# /user/:userId/collections

This page displays all the collections a user has 

Route to page:

* GET /user/:userId/collections

Routes from page:

* POST /user/:userId/collections/new

# /user/:userId/collections/:collectionId

This page displays all the movies of a particular collection 

Route to page:

* GET /user/:userId/collections/:collectionId



