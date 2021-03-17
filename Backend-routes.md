## HTML

***

* `GET / StaticPagesController#root`


## API Endpoints

***

### `users`

* `Get api/users`  - returns the user's posts
* `POST api/users` - create a user

### `session`

* `POST api/session` -login
* `DELETE api/session` -logout

### `posts`

* `GET /api/posts` -returns relevent posts using params
* `POST /api/posts` -create a new post
* `PATCH /api/posts/:Id` -edits the specified post
* `DELETE /api/posts/:Id` -deletes the specified post

### `likes` 

* `POST api/likes` - like a post or comment
* `DELETE api/likes` - delete a like from a post or comment

### `friends`

* `POST api/friends` -request a friend
* `DELETE api/friends` -unfriend/decline request
