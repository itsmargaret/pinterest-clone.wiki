# HTML

* `GET / StaticPagesController#root`

# API Endpoints

## users

* `GET /api/users/:id - returns the user information of displayed pin or board`
* `POST /api/users - sign up`

## session

* `POST /api/session - log in`
* `DELETE /api/session - log out`

## pins

* `GET /api/pins - returns relevant pins (filtered by data/params)`
* `GET /api/pins/:id - returns pin`
* `POST /api/pins - creates a pin`
* `PATCH /api/pins/:id - edit a pin`
* `DELETE /api/pins/:id - remove a pin`

## boards

* `GET /api/boards - returns relevant boards (filtered by data/params)`
* `GET /api/boards/:id - returns board`
* `POST /api/boards - creates a board`
* `PATCH /api/boards/:id - edit a board`
* `DELETE /api/boards/:id - remove a board`

## follows

* `POST /api/users/:user_id/follows - follow a user`
* `DELETE /api/users/:user_id/follows - unfollow a user`

## board follows

* `POST /api/boards/:board_id/follows - follow a user`
* `DELETE /api/boards/:board_id/follows - unfollow a user`