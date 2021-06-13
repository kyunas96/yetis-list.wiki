# Backend Routes

## HTML
* `GET /` `StaticPage`

## API Endpoints

### `users`
* `GET /api/users`-returns the user information for displayed playlists
* `POST /api/users`-sign up
* `GET /api/users/:id`-get a specified user

### `session`
* `POST /api/session/`-log in
* `DELETE /api/session`-log out

### `playlists`
* `GET /api/playlists`-returns relevant playlist (filtered by data/params)
* `GET /api/playlists/:playlistId`-returns a playlist
* `POST /api/playlists`-creates a playlist
* `PATCH /api/playlists/:playlistId`-edit a playlist
* `DELETE /api/playlists/:playlistId`-remove a playlist

### `likes`
* `POST /api/likes`-like a playlist
* `DELETE /api/likes/:id`-unlike a playlist

### `comments`
* `GET /api/playlists/:playlistId/comments`-returns comments for a playlist
* `POST /api/playlists/:playlistId/comments`-posts comments to a playlist
* `PATCH /api/playlists/:playlistId/comments/:commentId`-edit a comment on a playlist
* `DELETE /api/playlists/:playlistId/comments/:commentId`-remove a comment on a playlist