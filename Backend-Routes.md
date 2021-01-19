## HTML
* `GET/` `StatisPagesController#root`

## API Endpoint
### `users`
* `GET /api/users` - I won't need this route because there is no index feature for users
* `GET /api/users/:id` - request sent with `userId`. `userId` determined by `ownProps.match.params.userId`. retrieves user information from db.  
* `POST /api/users` - data: `user` info entered on account creation page. Creates a new user in the database.
* `PATCH /api/user/:id` - data: `user`. updates information on the `users` table. 
* `DELETE /api/users/:id` - deletes a user from the database

### `pins`
* `GET /api/pins` - pin index - returns all pins (for the feed)
* `GET /api/pins/:id` - data: `pinId`. Returns a specific pin
* `POST /api/pins` - creates a new pin
* `PATCH /api/pins/:id` - updates information about the pin
* `DELETE /api/pins/:id` - deletes a pin from the database

### `boards`
* `GET /api/board` - data: `userId` - `userId is used to request all boards that belong to that `userId`
* `GET /api/board/id` - data: `boardId`. Board show page. Retrieves data for a specific board 
* `POST /api/boards/:id` - creates a new board
* `PATCH /api/board/:id` - updates information about the board (name, description, cover photo)
* `DELETE /api/boards/:id` - deletes a board from the database

### `follows`
* `POST /api/follows/` - creates a new follow 
* `DELETE /api/follows/:id` - unfollows by deleting this follow relationship from the follow table

### `session`
* `POST /api/session` - login (create session)
* `DELETE /api/session` - logout (delete session)

