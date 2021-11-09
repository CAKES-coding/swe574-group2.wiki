According to [Activity Stream 2.0](https://www.w3.org/TR/activitystreams-core/) all activities need to have some properties. We will have a basic model of activities, using the best practices. A simple activity will include;
1. Actor: Indicates the owner of the activity. `Who made this activity?`
2. Object: Indicates the direct object/target of the activity. `What did the actor interacted directly with?`
3. Activity: Indicates the action of the activity. `How did the actor interacted with the object?`

### Example
"John added a movie to his wishlist"
- The actor is John, actor type is Person.
- The object is movie, objet summary is movie name.
- The activity type is like.

### Possible activities of Wikode
* Search articles
* Filter article list
* View article
* Tag article
* Tag a piece of article
* Follow user
* View user
* Upvote a tag
* Downvote a tag

**Below projections are filtered from all possibilities in regard of possible actions in the project.**

## 1- Object
Primary base type for the vocabulary.
An object _must_ have a **type**, one of the below:
* content: If a partial piece is tagged, the content should be the piece.
* name: Any followed/viewed user name, viewed/tagged article title, up/downvoted tag name etc.
* url: Any filtered list should be presented with query url.