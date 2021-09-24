### HTML
- `GET /StaticPagesController#root`

## API Endpoints

### Users
- `GET /api/users` - Returns information for the user profile
- `POST /api/users` - Sign up

### Session
- `POST /api/session` - Log in
- `DELETE /api/session` - Log out

### recipes
- `GET /api/recipes` - Get all recipes
- `GET /api/recipes/:recipe_id` - Get recipe
- `POST /api/recipes` - Create a new recipe
- `PATCH /api/recipes/:recipe_id` - Edit an existing recipe if it belongs to current user
- `DELETE /api/recipes/:recipe_id` - Delete an existing recipe if it belongs to current user

### comments
- `GET /api/comments` - Get all comments for a recipe
- `POST /api/comments` - Create new comment 
- `PATCH /api/comments/:comment_id` - Edit existing comment
- `DELETE /api/comments/:comment_id` - Delete existing comment

### ratings
- `GET /api/ratings` - Get all ratings for a recipe
- `POST /api/ratings` - Create a new rating
- `PATCH /api/ratings/:rating_id` - Edit an existing rating
- `DELETE /api/ratings/:rating_id` - Delete existing rating