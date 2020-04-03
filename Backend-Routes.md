### HTML

* `GET /` `StaticPagesController#root`
  * Discover feed (if logged in)
  * Login/Signup form (if logged out)

### API Endpoints

### `users`
  * `GET /api/users`
    * users index
  * `GET /api/users/:id`
    * show user's profile
  * `DELETE /api/users/:id`
    * delete user
  * `PATCH /api/users/:id`
    * update user
  * `POST /api/users`
    * create user


### `session`
  * `DELETE /api/session`
    * user logs out of session
  * `POST /api/session`
    * user logs in creating new session

### `boards`
  * `GET /api/boards`
    * board index
  * `GET /api/boards/:id`
    * show board
  * `DELETE /api/boards/:id`
    * delete board
  * `PATCH /api/boards/:id`
    * update board
  * `POST /api/boards`
    * create board

### `pins`
  * `GET /api/pins`
    * pins index
  * `GET /api/pins/:id`
    * show pin
  * `DELETE /api/pins/:id`
    * delete pin
  * `PATCH /api/pins/:id`
    * update pin
  * `POST /api/pins`
    * create pin