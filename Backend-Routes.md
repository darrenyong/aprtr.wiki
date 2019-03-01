# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`


## API Endpoints
### `users`
| Route             | Details                             |
|-------------------|-------------------------------------|
| `GET /api/users`  | shows all the current user's photos |
| `POST /api/users` | signs up a user                     |
<br>

### `session`
| Route                 | Details       |
|-----------------------|---------------|
| `POST /api/session`   | login a user  |
| `DELETE /api/session` | logout a user |
<br>

### `photos`
| Route                            | Details                     |
|----------------------------------|-----------------------------|
| `GET /api/photos`                | shows **all** photos        |
| `GET /api/photos/:id`            | shows a specific photo      |
| `POST /api/photos`               | creates a photo             |
| `PATCH /api/photos/:id`          | edits a photo               |
| `DELETE /api/photos/:id`         | deletes a photo             |
| `GET /api/users/:user_id/photos` | shows all the user's photos |
<br>

### `albums`
| Route                             | Details                               |
|-----------------------------------|---------------------------------------|
| `GET /api/users/:user_id/albums`  | shows all the user's albums           |
| `GET /api/albums/:id`             | shows the specific album the user has |
| `POST /api/users/:user_id/albums` | creates an album                      |
| `PATCH /api/albums/:id`           | edits an album                        |
| `DELETE /api/albums/:id`          | deletes an album                      |
<br>

### `comments`
| Route                                 | Details                               |
|---------------------------------------|---------------------------------------|
| `POST /api/photos/:photo_id/comments` | creates a new comment                 |
| `PATCH /api/comments/:id`             | edits a user's comment                |
| `DELETE /api/comments/:id`            | deletes a user's comment              |
<br>


### `tags`
| Route                          | Details                               |
|--------------------------------|---------------------------------------|
| `GET /api/users/:user_id/tags` | shows all the user's tags             |
| `POST /api/tags`               | creates a new tag                     |
| `DELETE /api/tags/:id`         | deletes a tag                         |


