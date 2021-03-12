# Users

###  Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /users/signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

###  Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /users/login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /users/signup and /users/login 
pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /users/signup or /users/login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the homepage.
      * So that I can easily log out to keep my information secure.

# Shows

### Finding Shows
* As a logged in or logged out user, I want to be able to find a show by title.
  * When I am on any page:
    * I can use the nav-search bar to search for a specific show.
      * So that I can see the show information, a trailer, and reviews.

# ShowShelves

### Create ShowShelves
* As a logged in user, I want to be able to create new ShowShelves.
  * When I'm on the /showshelves page:
    * I can name and submit a new ShowShelf.
      * So that I can store shows in an organized fashion.

### Adding to ShowShelves
* As a logged in user, I want to be able to add to a ShowShelf.
  * When I am on any /show/:id(\\d+) page, the /showShelves/:id(\d+) page, or the / page:
    * I can use the dropdown selection to select a specific shelf.
      * So that I can add the show to the desired shelf.

### Updating ShowShelves
* As a logged in user, I want to edit my shelves through the ShowShelf page and the button located on all show pages.
  * When I'm on the /showShelves/:id(\d+) pages:
    * I can click edit to make permanent changes to any of my saved shows.
      * So that I can fix any errors to my shelf choices.
  * When I'm on the /show/:id(\\d+) page:
    * I can move or delete shows between shelves.
      * So that I can keep my shelves up-to-date.

### Deleting ShowShelves
* As a logged in user, I want to delete my shelves through the ShowShelf page
  * When I'm on the  /showshelves edit page:
    * I can delete using the appropriate button.
      * So that I can keep my shelves library free of clutter.

# Reviews

### Reviewing Shows
* As a logged in user, I want to be able to review a show.
  * When I am on /shows/:id(\d+) page:
    * I can click "Write a Review" to post a review of the show.
      * So that the world can know my opinion.
* As a logged out user, I want to be able to see a show's reviews.
  * When I am on /shows/:id(\d+) page:
    * I can scroll down and view reviews.
      * So that I can decide whether or not the show is worth viewing.

### Rating Shows
* As a logged in user, I want to be able to rate a show.
  * When I am on /shows/:id(\d+) page:
    * I can click the desired amount of stars.
      * So that I can help other users determine if they want to watch something.
* As a logged out user, I want to be able to see a show's average rating
  * When I am on /shows/:id(\d+) page:
    * I can view the rating underneath the show's picture.
      * So that I can decide whether or not the show is worth viewing.















