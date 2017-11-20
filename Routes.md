## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up

### session

* POST /api/session - log in
* DELETE /api/session - log out

### posts

* GET /api/posts - returns relevant posts (filtered by data/params/current_user)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

### likes

* POST /api/likes - like a post
* DELETE /api/likes - unlike a post

### comments

* POST /api/comments - comment on a post
* DELETE /api/comments - delete comment on a post
* GET /api/comments - returns relevant comments

### follows

* GET /api/follows - returns relevant followers
* POST /api/follows - follow a user
* DELETE /api/follows - unfollow a user

## Frontend Routes

* /login
* /signup
* /feed - photo feed, homepage
* /users/:userId - user profile
* /post/new - create a post
* /posts/:postId - post show
* /posts/:postId/edit - update a post