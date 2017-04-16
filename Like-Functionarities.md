## Actions
#### From `Recipe` - instance methods
- `void countLikes(ountCallback callback)` - Get the count of likes
- `void like()` - Like the recipe by the current user
- `void unlike()` - Unlike the recipe by the current user

###### Need to reimplment followings
- `List<Like> likes()` - List of Likes. Get each user from Like.
- `boolean doesUserLikeRecipe()` - Does current usre like this recipe?
- `boolean boolean toggleLike()` - Toggle Like state for current user
