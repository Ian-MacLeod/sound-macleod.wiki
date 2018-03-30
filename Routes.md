# Sound MacLeod Routes

## Frontend Routes
* `/tracks` - most played tracks, home page
* `/login`
* `/signup`
* `/users/:userId` - user profile
* `/tracks/new` - create a track
* `/tracks/:trackId/edit` - edit a track
* `/tracks/:trackId` - track show page
* `/search/:query` - search results
* `/search/:entity/:query` - search results for entity

note: comments will be displayed and created on the track show page

## Api endpoints
### `users`
* `GET /api/users/:user_id`
* `GET /api/users` - for search page, filtered by data/params
* `POST /api/users`
### `session`
* `POST /session`
* `DELETE /session`
### `tracks`
* `GET /tracks` - for search and home page, filtered by data/params
* `GET /tracks/:track_id`
* `POST /tracks`
* `PATCH /track/:track_id`
* `DELETE /track/:track_id`
### `comments`
* `POST /comments`
* `DELETE /comments/:comment_id`

note: `comments` does not include a `GET` route because they will be included in the `GET /tracks/:track_id` and `GET /users/:user_id` routes