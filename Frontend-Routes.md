# User-facing routes

## /login
This page displays a log in form
### **Log in page**

* GET /login
* POST /login

## **/signup**
This page displays a signup form.

### **Sign up page**

* GET /signup
* POST /signup

## /
This page displays the ten top reviewed shows, as well as a navigation bar with login/signup or logout buttons. Each show has a rating and showshelves dropdown if it belongs to the currently logged in user. Logged in users can add or update their ratings and showshelves.

* GET /
* POST /shows/:id/ratings
* POST /showshelves
* PUT /showshelves/:id

## /reviews
This page displays a form with which a logged in user can craft a new Review, as well as a navigation bar with login/signup or logout buttons.

* POST /reviews

## /reviews/:id
This page displays individual Reviews with associated ratings, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Review, this page also displays an update and delete button. 
* GET /reviews/:id
* PUT /reviews/:id/
* DELETE /reviews/:id/

## /showshelves
For a logged, in user, this page displays individual showshelves with a delete button, as well as a navigation bar with login/signup or logout buttons
* GET /showshelves
* DELETE /showshelves/:id
