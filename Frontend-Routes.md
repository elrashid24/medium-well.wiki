## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `StoryIndex`
    + `StoryIndexItem`
+ `/authors/:authorId`
  + `ProfileComponent`
  + `StoryIndex`
    + `StoryIndexItem`
+ `/stories/new`
  + `StoryForm`
+ `/stories/:storyId`
  + `StoryShow`
+ `/stories/:storyId/edit`
  + `StoryForm`
+ `/stories/comments/new`
    + `CommentForm`
+ `/stories/comments/commentId`
    + `CommentShow`
+ `/stories/comments/commentId/edit`
    + `CommentShow`