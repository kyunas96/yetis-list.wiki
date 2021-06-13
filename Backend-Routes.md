# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users`-returns the user information for displayed playlists
* `POST /api/users`-sign up
* `GET /api/users/:id`-get a specified user

### `session`
* `POST /api/session/`-log in
* `DELETE /api/session`-log out

### `playlists`
* `GET /api/playlist`-returns relevant playlist (filtered by data/params)
* `GET /api/playlist/:id`-returns a playlist
* `POST /api/playlists`-creates a playlist
* `PATCH /api/playlists/:id`-edit a playlist
* `DELETE /api/playlists/:id`-remove a playlist

### `likes`
* `POST /api/likes`-like a playlist
* `DELETE /api/likes/:id`-unlike a playlist