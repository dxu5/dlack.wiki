# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `channels`
+ `GET /api/channels/:id` - returns all information about a channel, including users, messages, and userChannels
+ `GET /api/channels` - returns all channels and information associated with them
+ `POST /api/channels` - creates and returns new channel and information associated with it

### `messages`
+ `POST /api/channels/:channel_id/messages` - creates and sends back message to a channel