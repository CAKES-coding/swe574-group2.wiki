According to [Activity Stream 2.0](https://www.w3.org/TR/activitystreams-core/) all activities need to have some properties. We will have a basic model of activities, using the best practices. A simple activity will include;
1. Actor: Indicates the owner of the activity. `Who made this activity?`
2. Object: Indicates the direct object/target of the activity. `What did the actor interacted directly with?`
3. Activity: Indicates the action of the activity. `How did the actor interacted with the object?`

### Example
"John added a movie to his wishlist"
- The actor is John, actor type is Person.
- The object is movie, objet summary is movie name.
- The activity type is like.

### Example 1 json-ld
```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Martin added an article to his blog",
  "type": "Add",
  "published": "2015-02-10T15:04:55Z",
  "actor": {
   "type": "Person",
   "id": "http://www.test.example/martin",
   "name": "Martin Smith",
   "url": "http://example.org/martin",
   "image": {
     "type": "Link",
     "href": "http://example.org/martin/image.jpg",
     "mediaType": "image/jpeg"
   }
  },
  "object" : {
   "id": "http://www.test.example/blog/abc123/xyz",
   "type": "Article",
   "url": "http://example.org/blog/2011/02/entry",
   "name": "Why I love Activity Streams"
  },
  "target" : {
   "id": "http://example.org/blog/",
   "type": "OrderedCollection",
   "name": "Martin's Blog"
  }
}
```
### Example 2 json-ld
```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Joshua followed Prof. Turan",
  "type": "Follow",
  "published": "2021-11-21T16:01:50Z",
  "actor": {
   "type": "Person",
   "id": "http://www.wikode.com/user/1234",
   "name": "Joshua Stone",
   "url": "http://www.wikode.com/user/1234",
  },
  "object" : {
   "id": "http://www.wikode.com/user/5678",
   "type": "Person",
   "url": "http://www.wikode.com/user/5678",
   "name": "Prof. Sinan Turan"
  }
}
```

### Web Annotation Example json-ld
```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://wikode.com/tag/123", // id of the tag
  "type": "Annotation",
  "via": "https://www.wikidata.org/wiki/Q84263196",
  "body": [
    {
      "type": "TextualBody",
      "purpose": "tagging",
      "value": "covid"
    }
  ],
  "target": {
    "source": "http://wikode.com/article/123",
    "selector": {
      "type": "TextPositionSelector",
      "start": 32,
      "end": 76
    }
  }
}
```
### Possible activities of Wikode
* View article
* Tag article
* Tag a piece of article
* Follow user
* View user
* Upvote a tag
* Downvote a tag

**Below projections are filtered from all possibilities in regard of possible actions in the project.**

## 1- Actor
Possible objects: User.

An actor _must_ have a **type**, one of the below:
* Person: Any user will have this type.

An actor might have some properties.
* name: The name of the user.
* id/url: The profile URL of the user within Wikode.

## 2- Object
Possible objects: Tag, Article, User.

An object _must_ have a **type**, one of the below:
* Article: Any article object will have this type.
* Profile: Any user object will have this type.

An object might have some properties, depending on its type.
* content: If a partial piece is tagged, the content should be the piece.
* name: Any followed/viewed user name, viewed/tagged article title, up/downvoted tag name etc.
* id/url: The profile URL of the article/profile within Wikode.

## 3- Activity
Possible activities: View, Follow, Upvote, Downvote, Unfollow.
An activity _must_ have a **type**, one of the below:
* Follow
* Unfollow
* View
* Like: Upvote
* Dislike: Downvote
