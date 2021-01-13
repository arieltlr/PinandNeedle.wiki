## HTML
* `GET/` `StatisPagesController#root`

## API Endpoint
### `users`
* `GET /api/users` - returns users for user search
* `GET /api/users/:id` - returns user information for pins/profile
* `POST /api/users` - creates a new user in the database
* `PATCH /api/user/:id` - updates information about the user
* `DELETE /api/users/:id` - deletes a user from the database

**Nested `users` routes:**
* `GET /api/users/:id/boards` - returns all boards saved by the wildcard user
* `GET /api/users/:id/boards/:id` - returns a specific board saved by the wildcard user


### `pins`
* `GET /api/pins` - returns all pins (for the feed)
* `GET /api/pins/:id` - returns a specific pin
* `POST /api/pins` - creates a new pin
* `PATCH /api/pins/:id` - updates information about the pin
* `DELETE /api/pins/:id` - deletes a pin from the database

### `boards`
* `POST /api/boards/:id` - creates a new board
* `PATCH /api/board/:id` - updates information about the board (name, description, cover photo)
* `DELETE /api/boards/:id` - deletes a board from the database

### `follows`
* `GET /api/follows` - returns all users who the `current_user` follows, and users who are following the `current_user`
* `POST /api/follows/:id` - creates a new follow 
* `DELETE /api/follows/:id` - unfollows by deleting this follow relationship from the follow table

### `session`
* `POST /api/session` - login (create session)
* `DELETE /api/session` - logout (delete session)


Note: When user info is fetched, I want to load `current_user`'s boards
Note: I think that the board nested under user is the only nested route I need. Pins stand alone but have a `user_id` attached to them. 