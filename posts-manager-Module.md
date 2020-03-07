This module manages the creation, modification, and deletion of posts.


***

interface description

**Post**

* GET /posts/{user-id} -- retrieves all the posts of a user
* GET /posts/{topic-id} -- retrieves all the posts related to a topic
* POST /posts/{user-id}/{topic-id} [payload] -- creates a new post for a user on a particular topic
* PUT /posts/{post-id} [payload] -- modify a post
* DELETE /posts/{post-id} -- removes a post
* GET /posts/{post-id} -- retrieves a post

NOTE: {post-id} should be conjunction of {user-id} and {topic-id}