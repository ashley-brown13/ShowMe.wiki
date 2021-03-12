# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Ratings
* A logged in user may add their rating to a show without causing a refresh/redirect.
  * POST /api/shows/:id/ratings

# ShowShelves
* A logged in user may add new shows to their ShowShelves without causing a refresh/redirect.
  * POST /api/showshelves/:id(\\d+)

# Reviews
* A logged in user may edit or delete a review of a show that they have previously posted without causing a refresh/redirect.
 * DELETE /api/reviews/:id(\\d+)
 * PATCH /api/reviews/:id(\\d+)




