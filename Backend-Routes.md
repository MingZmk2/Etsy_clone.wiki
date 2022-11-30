## HTML
* `GET /` - `StaticPagesController#root`
<br>

## API Endpoints
### `users`
* `GET /api/users/:user_id` - Returns current user profile info
* `POST /api/users` - Sign up new user

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out 

### `products`
* `GET /api/products` - Returns all product listings
* `GET /api/products/:id`- Returns a specific product listing with its details and reviews

### `cart`
* `GET /api/cart` - Returns the user's cart with products added
* `POST /api/cart` - Adds product to the user's cart
* `UPDATE /api/cart/:id` - Update quantity for any product in the user's cart
* `DELETE /api/cart/:id` - Deletes a product in the user's cart

### `reviews`
* `POST /api/reviews` - Create a review for a product
* `PATCH /api/reviews/:id` - Edit a review for a product 
* `DELETE /api/reviews/:id` - Delete a review for a product

### (Bonus) `categories` 
* `GET /api/categories` - Returns all categories 
* `GET /api/categories/:id` - Returns a specific category 

