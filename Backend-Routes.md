**HTML**

* `GET / StaticPagesController#root`

   

**API Endpoints**

`users`

* `GET /api/users/:user_id` - returns a user's profile page
* `POST /api/users` - sign up

`session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

`companies`

* `GET /api/companies` - shows all the companies
* `GET /api/companies/:id` - shows a company
* `POST /api/companies` - creates a company

`reviews`

* `GET /api/companies/:company_id/reviews` - shows all the reviews for a specific company
* `POST /api/companies/:company_id/reviews` - creates a review
* `PATCH /api/companies/:company_id/reviews/:review_id` - edits a review
* `DELETE /api/companies/:company_id/reviews/:review_id` - removes a review