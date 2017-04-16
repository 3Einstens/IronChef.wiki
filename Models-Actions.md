
# Models/Actions 
## Recipe Model
### Like actions
#### From `Recipe` - instance methods
- `void countLikes(ountCallback callback)` - Get the count of likes
- `void like()` - Like the recipe by the current user
- `void unlike()` - Unlike the recipe by the current user
- `void doesUserLikeRecipe(CallBack)` - Does current usre like this recipe?
- `void queryLikes(FindCallback<ParseUser> callback)` - Query all ParseUsers who like this Recipe.

### Challenge actions
- `void getOwnChallenge(GetCallback<Challenge> callback)` - to get Challenge mdoel. If challege is null, nothing match
- `void countChallenges(CountCallback callback)` - Get the count of challenges which are associated with this recipe
- `void addChallenge(Challenge value)` - Add Challenge
- `void removeChallenge(Challenge value)` - Remove Challenge
- `void queryChallenges(FindCallback<Challenge> callback)` - Query all Challenges which are associated with this Recipe.

## Challenge Model
- `getState()` - obtain state of challenge 0 - accpted, 1 - challenge completed.