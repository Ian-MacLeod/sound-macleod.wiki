## Functional Component Hierarchy
* `Root`
  * `App`
    * `Header`
    * `Main`
    * `Footer`

## Header
* `Header`
  * Components
    * `SessionButtonsContainer` + `SessionButtons`
      * State: session

Note: `TrackPlayerContainer` is inside `App`
## TrackPlayer
* `TrackPlayerContainer` + `TrackPlayer`
  * State: currentTrack, tracks[:id]

[[https://github.com/Ian-MacLeod/sound-macleod/blob/master/blob/page-skeleton.png]]

 
Note: All other components are rendered inside `Main`
## Tracks
* `TrackIndexContainer` + `TrackIndex`
  * Route: `/#/tracks` and `/#/users/:userId`
  * State: tracks, users
  * Components:
    * `TrackIndexItem`

* `TrackSearchIndexContainer` + `TrackSearchIndex`
  * Route: `/#/search` and `/#/search/tracks`
  * State: tracks, users, ui.filteredTrackIds
  * Components:
    * `TrackSearchIndexItem`

[[https://github.com/Ian-MacLeod/sound-macleod/blob/master/blob/track-index-page.png]]

* `TrackShowContainer` + `TrackShow`
  * Route: `/#/tracks/:trackId`
  * State: tracks[:id], users[:id]
  * Components:
    * `CommentFormContainer` + `CommentForm`
      * State: errors.commentForm
    * `CommentIndexContainer` + `CommentIndex`
      * State: comments
      * Components:
        * `CommentIndexItem`

[[https://github.com/Ian-MacLeod/sound-macleod/blob/master/blob/track-detail-page.png]]

* `TrackFormContainer` + `TrackForm`
  * Route: `/#/tracks/new` and `/#/tracks/:trackId/edit`
  * State: errors.trackForm

[[https://github.com/Ian-MacLeod/sound-macleod/blob/master/blob/track-form-page.png]]

# Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: errors.login

[[https://github.com/Ian-MacLeod/sound-macleod/blob/master/blob/session-page.png]]

# Users
* `UserSearchIndexContainer` + `UserSearchIndex`
  * Route `/#/search` and `/#/search/users
  * State: users, ui.filteredUserIds
  * Components:
    * `UserSearchIndexItem`

* `UserShowContainer` + `UserShow`
  * Route: /#/users/:userId
  * State: users[:id], tracks
  * Components:
    * `TrackIndexContainer` + `TrackIndex`
      * State: tracks, users[:id]
      * Components:
        * `TrackIndexItem`

[[https://github.com/Ian-MacLeod/sound-macleod/blob/master/blob/profile-page.png]]
  