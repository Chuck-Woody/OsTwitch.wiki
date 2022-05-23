# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed channels and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `follows`
+ `GET /api/user/:user_id/follows` - returns an index of the users followed_channels
+ `POST /api/follows` - follow a channel
+ `DELETE /api/follows` - unfollow a channel

### `channels`
+ `GET /api/channels` - returns an index of all of the channels
+ `PATCH /api/channels/:id` - updates aspects of a user's channel

