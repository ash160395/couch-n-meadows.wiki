## Login Module


***

### interface descriptions

**User**

* login(token)
* logout(token)
* getProfile(token)
* editProfile(token,params)
* addProfile(token,params)
* addFollower(User)
* getFollowers(User)
* getPosts(User)
* addPost(Post)
* editPost(Post)
* deletePost(Post)


***

**Mentor** extends User

***

**Learner** extends User

***

**Follower** extends User