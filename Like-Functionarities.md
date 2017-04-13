## Actions
#### From `Recipe` - instance methods
- `int countLikes()` - Get the count of likes
- `List<Like> likes()` - List of Likes. Get each user from Like.
- `boolean doesUserLikeRecipe()` - Does current usre like this recipe?
- `boolean boolean toggleLike()` - Toggle Like state for current user

#### From Like - static methods
- `static Like likeRecipe(Recipe recipe)`  - Like the Recipe (for Current User)
- `static void unlikeRecipe(Recipe recipe)` - UnLike the Recipe (for Current User)

NOTE: There are some others. But they might not be used or helper methods for other methods

## ToDo
- Query: Sort Recipes by number of Likes