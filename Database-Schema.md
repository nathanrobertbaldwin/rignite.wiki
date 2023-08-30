## Database Schema

![database](https://github.com/nathanrobertbaldwin/rignite/assets/113254349/7e9546dd-d2a6-4a3b-bf5e-64bc4cc1d256)

## API Routes

## API Docs

1. GET /api/users/ - Query for all users.
2. PUT /api/users/manage - Edit a user.
3. DELETE /api/users/delete - Delete a user.
4. GET /api/users/<int:id> - Query for a user by id and returns that user in a dictionary.

### Auth

1. GET /api/auth/ -  Authenticates a user.
2. POST /api/auth/login - Logs a user in.
3. GET /api/auth/logout - Logs a user out.
4. POST /api/auth/signup - Creates a new user and logs them in.
5. GET /api/auth/unauthorized - Returns unauthorized JSON when flask-login authentication fails.

### Categories

1. GET /api/categories - Get all product categories.
   
### Products

1. GET /api/products/all - Get all products, associated reviews, and associated photos.
2. POST /api/products/new - Create a product description, information, and images.
3. POST /api/products/edit/<int:productId> - Edit a product description, information, and images.

### Orders

1. POST /api/orders/ - Gets all user order details.
2. GET /api/orders/ - Adds a new product order for a user.
3. PUT /api/orders/<string:batchId> - Edits an order for a user.
4. DELETE /api/orders/<string:batchId> - Deletes an order for a user.

### Users

1. GET /api/reviews - Gets all reviews for a user.
2. POST /api/reviews/new - Create a new review for a product.
3. PUT /api/reviews/<int:reviewId> - Edit a review by review id.
4. DELETE /api/reviews/<int:reviewId> - Delete a user review by review id.