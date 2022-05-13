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

### `videos`
+ `GET /api/vods` - returns relevant vods 
+ `GET /api/vods/:id` - returns a specific vod
+ `POST /api/vods` - creates a vod
+ `PATCH /api/vods/:id` - edit a vod (title and description)
+ `DELETE /api/vod/:id` - remove a vod

### `follow`
+ `GET /api/follows` - show a users followers (filtered by the user_id in params)
+ `POST /api/follows` - follow a user
+ `DELETE /api/follows/:id` - unfollow a user

### `subscribe`
+ `GET /api/subscribe` - show a users subscribers (filtered by the user_id in params)
+ `POST /api/subscribe` - subscribe to a user
+ `DELETE /api/subscribe/:id` - unsubscribe from a user

