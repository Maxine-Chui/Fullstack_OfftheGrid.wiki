## Functional Component Hierarchy

* Root
   * App
      * NavBar
      * MainPage
      * Footer

## NavBar
   * Components:
       * SessionButtonsContainer + SessionButtons 
         * State: session
       * **Note**: All other components are rendered inside of MainPage

## Posts

PostIndexContainer + PostIndex

* Route: /#/dashboard
* State: posts, users
* Components:
  * PostIndexItem
    * State: posts[:id], users[:id], ui
  * CommentsContainer + Comments
    * State: posts, comments, users
    * Components:
      * CommentItem
        * State: posts[:id], users[:id], comments[:id], ui
      * Likes
        * State: posts[:id], users[:id], ui
  

ProfileIndexContainer + PostIndex

* Route: /#/users/:userId
* State: posts, users
* Components:
  * PostIndexItem
    * State: posts[:id], users[:id], ui

PostShowContainer + PostShow

* Route: /#/posts/:postId
* State: posts[:id], users[:id], ui
* Components:
  * CommentsContainer + Comments
    * State: posts, comments, users
    * Components:
      * CommentItem
        * State: posts[:id], users[:id], comments[:id], ui
      * Likes
        * State: posts[:id], users[:id], ui

PostFormContainer + PostForm

* Route: /#/posts/new
* State: errors.postForm

## Session

* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login

## UsersSearch (bonus)

UserSearchIndexContainer + UserSearchIndex
* Route: /#/
* State: ui
* Components:
  * UserSearchIndexItem
    * State: none (will be made with separate ajax)

