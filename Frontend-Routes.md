# User-facing routes

## /users/login
This page displays a log in form
### **Log in page**

* GET /users/login
* POST /users/login

## **/users/signup**
This page displays a signup form.

### **Sign up page**

* GET /users/signup
* POST /users/signup

## /users/demo
Allows a user to login and interact with the site as a demo user.

* POST /users/demo

## /users/logout
This will log a user out of the account they are currently in.

* POST /users/logout

## /
This page displays twelve shows, as well as a navigation bar with login/signup or logout/my showShelves buttons. Each show has a rating option and ShowShelves dropdown if it belongs to the currently logged in user. Logged in users can add their ratings to shows and add their shows to ShowShelves.

* GET /
* GET /showshelves
* POST /showshelves

## /shows/:id(\\d+)
This page displays the information of an individual show with the associated ratings and reviews.
* GET /shows/:id(\\d+)

## /shows/:id(\\d+)/reviews
This page displays a form with which a logged in user can craft a new Review, as well as a navigation bar with login/signup or logout buttons.

* GET /shows/:id(\\d+)/reviews
* POST /shows/:id(\\d+)/reviews

## /reviews/:id(\\d+)
This page displays individual reviews with associated ratings, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Review, this page also displays an update and delete button. 

* GET /reviews/:id(\\d+)
* POST /reviews/:id(\\d+)


## /showshelves
For a logged in user, this page displays a field to add a new showshelf and individual showshelves with associated delete buttons, as well as a navigation bar with login/signup and logout/my showShelves buttons.

* GET /showshelves
* GET /showShelves/:id(\\d+)
* POST /showShelves/:id(\\d+)/shows/:showid(\\d+)

## /search
A logged in or logged out user is able to search for the title of TV show that they would like to access.

* POST /search
