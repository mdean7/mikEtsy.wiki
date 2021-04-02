# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
`GET /api/users `- returns the user information of displayed listings 
`POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `product_listings`
* `GET /api/listings` - returns relevant listings (filtered by data/params)
* `GET /api/listings/:id` - returns product listings
* `POST /api/listings` - creates a product listing
* `PATCH /api/listings/:id` - edit a product listing
* `DELETE /api/listings/:id` - remove a product listing

### `reviews`
* `GET /api/reviews/:id` - returns reviews
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

