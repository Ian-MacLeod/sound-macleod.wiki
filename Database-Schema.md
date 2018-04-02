## Users
column name | data type | details
--- | --- | ---
id | int | primary key, not null
username | string | not null, indexed, unique
profile_picture_url | string | 
password_digest | string | not null
session_token | string | not null, indexed, unique

## Tracks
column name | data type | details
--- | --- | ---
id | int | primary key, not null
title | string | indexed, not null
user_id | int | foreign key (references users), not null, indexed
blob_url | string | not null

## Comments
column name | data type | details
--- | --- | ---
id | int | primary key, not null
user_id | int | foreign key (references users), not null, indexed
track_id | int | foreign key (references tracks), not null, indexed
body | text | 

## Likes
column name | data type | details
--- | --- | ---
id | int | primary key, not null
track_id | int | foreign key (references tracks), not null, indexed, part of a unique combination index with user_id
user_id | int | foreign key (references users), not null, indexed, part of a unique combination index with track_id

## Playlists
column name | data type | details
--- | --- | ---
id | int | primary key, not null
title | string | not null, indexed
user_id | id | not null, indexed

## PlaylistMembership
column name | data type | details
--- | --- | ---
id | int | primary key, not null
track_id | int | foreign key (references tracks), not null, indexed, part of a unique combination index with playlist_id
playlist_id | int | foreign key (references playlists), not null, indexed, part of a unique combination index with track_id
ord | int | not null