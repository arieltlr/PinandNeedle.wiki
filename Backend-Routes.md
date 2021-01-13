## HTML
* `GET/` `StatisPagesController#root`

## API Endpoint
### `users`
* `GET /api/users` - returns users for user search
* `GET /api/users/:id` - returns user information for pins/profile
* `POST /api/users` - creates a new user in the database
* `PATCH /api/user/:id` - updates information about the user
* `DELETE /api/user/:id` - deletes a user from the database

### `pins`
* `GET /api/pins` - returns pins for the feed
* `GET /api/pins/:id` - returns a specific pin
* `POST /api/pins` - creates a new pin
* `PATCH /api/pins/:id` - updates information about the pin
* `DELETE /api/pins/:id` - deletes a pin from the database

### `boards`
* `GET /api/pins/:id` - returns a specific board
* `POST /api/boards/:id` - creates a new board
* `PATCH /api/board/:id` - updates information about the board (name, description, cover photo)
* `DELETE /api/boards/:id` - deletes a board from the database

### `

boards - planning to get board ids with users info. 
