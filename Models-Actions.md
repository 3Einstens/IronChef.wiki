
# Models/Actions 
## Recipe Model
### Like actions
#### From `Recipe` - instance methods
- `void countLikes(ountCallback callback)` - Get the count of likes
- `void like()` - Like the recipe by the current user
- `void unlike()` - Unlike the recipe by the current user

###### Need to reimplment followings
- `List<Like> likes()` - List of Likes. Get each user from Like.
- `boolean doesUserLikeRecipe()` - Does current usre like this recipe?
- `boolean boolean toggleLike()` - Toggle Like state for current user

### Challenge actions
- `void getOwnChallenge(GetCallback<Challenge> callback)` - to get Challenge mdoel. If challege is null, nothing match

## Challenge Model
- `getState()` - obtain state of challenge 0 - accpted, 1 - challenge completed.