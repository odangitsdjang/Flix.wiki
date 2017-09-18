# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * Components
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`
    * Link to `ProfileViewContainer`
    * `Link to HomeIndexContainer LOGO </Link>`
    * `Link to DiscoverIndexContainer Discover </Link>`

## Home
* `HomeIndexContainer` + `HomeIndex` + `PixContainer`
  * Route: `/#/home` - eventually dynamically put this into `/` depending on loggedin or not
  * State: `pix` based on user from `store.session.current_user.id` and who he/she is following
  * Components: 
    * PixIndex
      * State: `pix[:id], users[:id], ui
      * Components:
        * `LikesViewContainer`
        * `CommentsViewContainer`

## Profile
* `ProfileViewContainer` +  `ProfileView` + `PixContainer`
  * Route: `/#/users/:userId`
  * State: `pix`, based on :userId 
  * Components: 
    * PixIndex
      * State: `pix[:id], users[:id], ui
      * Components:
        * `LikesViewContainer`
        * `CommentsViewContainer`

**Note:** We have to show the same pix from two different places so maybe check the history(?) to structure the PixContainer and PixIndex/PixIndexItem

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: /#/login and /#/signup
  * State: `errors.login`

**BONUS** 
## Discover
* `DiscoverIndexContainer` + `DiscoverIndex` + `PixContainer`
  * Route: `/#/discover` - 
  * State: `pix` based on most likes in the server in the past 24 hours
  * Components: 
    * PixIndex
      * State: `pix[:id], users[:id], ui
      * Components:
        * `LikesViewContainer`
        * `CommentsViewContainer`