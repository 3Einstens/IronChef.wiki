## Actions
#### From `Recipe` - instance methods
- `int countLikes()` - Get the count of likes
- `List<Like> likes()` - List of Likes. Get each user from Like.
- `boolean doesUserLikeRecipe()` - Does current usre like this recipe?
- `boolean boolean toggleLike()` - Toggle Like state for current user
- `void like()` - Like the recipe by the current user
- `void unlike()` - Unlike the recipe by the current user

#### From Like - static methods
- Many static methods. But all actions could be done through Recipe instance.