**HTML**

* `GET / StaticPagesController#root`

   

**API Endpoints**

`users`

* `GET /api/users/:user_id` - returns a user's profile page
* `POST /api/users` - sign up

`session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

`businesses`

* `GET /api/businesses` - shows all the businesses
* `GET /api/businesses/:id` - shows a business
* `POST /api/businesses` - creates a business

`reviews`

* `GET /api/businesses/:business_id/reviews` - shows all the reviews for a specific business
* `POST /api/businesses/:business_id/reviews` - creates a review
* `PATCH /api/businesses/:business_id/reviews/:review_id` - edits a review
* `DELETE /api/businesses/:business_id/reviews/:review_id` - removes a review