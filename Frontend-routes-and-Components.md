* `/signup`
   * `SessionFrom`
* `/login`
   * `SessionFrom`
* `/newsfeed`
   * `PostIndex`
      * `PostIndexItem`
* `/users/:userId`
   * `Profile (name, image, age)`
   * `PostIndex (all of user's posts)`
      * `PostIndexItem (each post)`
         * `PostIndexItemComments (all comments of post)`
* `/posts/new`
   * `PostForm`
* `/post/:postId/edit`
   * `PostForm`