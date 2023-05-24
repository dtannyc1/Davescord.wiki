## HTML

`GET /` for splash page

## API

### `users`

+ `GET /api/users` for index of users `#index`
+ `GET /api/users/:id` for a specific user's information `#show`
+ `POST /api/users` to create a new user `#create`
+ `PATCH /api/users/:id` to update an existing user's information `#update`
+ `DELETE /api/users/:id` to delete an existing user `#destroy`

### `session`

+ `GET /api/session` to restore session `#show`
+ `POST /api/session` to log in `#create`
+ `DELETE /api/session` to log out `#destroy`

### `servers`

+ `GET /api/servers` for index of servers for the logged in user `#index`
+ `GET /api/servers/:id` for a specific server's information `#show`
+ `POST /api/servers` to create a new server `#create`
+ `PATCH /api/servers/:id` to update an existing server `#update`
+ `DELETE /api/servers/:id` to delete an existing server `#destroy`
