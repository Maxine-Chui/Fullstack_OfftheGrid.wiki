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
       **Note**: All other components are rendered inside of MainPage

## Posts

PostIndexContainer + PostIndex

* Route: /#/dashboard
* State: posts, users
* Components:
  * PostIndexItem
    * State: posts[:id], users[:id], ui

ProfileIndexContainer + PostIndex

* Route: /#/users/:userId
* State: posts, users
* Components:
  * PostIndexItem
    * State: posts[:id], users[:id], ui

PostShowContainer + PostShow

Route: /#/posts/:postId
State: posts[:id], users[:id], ui

PostFormContainer + PostForm

Route: /#/chirps/new
State:errors.chirpForm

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

