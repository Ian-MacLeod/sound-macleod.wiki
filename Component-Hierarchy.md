# React Component Hierarchy with Wireframes

## Functional Component Hierarchy
* Root
  * App
    * Header
    * Main
    * Footer

## Header
* Header
  * Components
    * SessionButtonsContainer + SessionButtons
      * State: session

Note: Inside App
## SongPlayer
* SongPlayerContainer + SongPlayer
  * State: currentSong
 
Note: All other components are rendered inside Main
## Songs
* SongIndexContainer + SongIndex
  * Route: /#/ and /#/users/:userId/songs
  * State: songs, users
  * Components:
    * SongIndexItem

* SongSearchIndexContainer + SongSearchIndex
  * Route: /#/search
  * State: songs, users, filteredSongIds
  * Components:
    * SongSearchIndexItem

* SongShowContainer + SongShow
  * Route: /#/songs/:songId
  * State: songs[:id], users[:id]
  * Components:
    * CommentIndexContainer + CommentIndex
      * State: comments
      * Components:
        * CommentIndexItem

* SongFormContainer + SongForm
  * Route: /#/songs/new and /#/songs/:songId/edit
  * State: errors.songForm

# Session
* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login

# Users
* UserSearchIndexContainer + UserSearchIndex
  * Route /#/search
  * State: users, filteredUserIds
  * Components:
    * UserSearchIndexItem

* UserShowContainer + UserShow
  * Route: /#/users/:userId
  * State: users[:id], songs
  * Components:
    * SongIndexContainer + SongIndex
      * State: songs, users[:id]
      * Components:
        * SongIndexItem
  