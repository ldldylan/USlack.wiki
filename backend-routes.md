# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:user_id` - user show page
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `workspaces`
+ `GET /api/workspaces` - returns all workspaces
+ `GET /api/workspaces/:workspace_id` - returns a specific workspace with its channels
+ `POST /api/workspaces` - creates a new workspace
+ `PATCH /api/workspaces/:workspace_id` - edit a workspace

### `channels`
+ `GET /api/workspaces/:workspace_id/channels` - returns all channels in a specific workspace
+ `GET /api/workspaces/:workspace_id/channels/:channel_id` - returns a specific channel with its messages and users
+ `POST /api/workspaces/:workspace_id/channels` - creates a new channel in a specific workspace
+ `PATCH /api/workspaces/:workspace_id/channels/:channel_id` - edit a channel
+ `DELETE /api/workspaces/:workspace_id/channels/:channel_id` - delete a specific channel

### `messages`
+ `GET /api/workspaces/:workspace_id/channels/:channel_id/messages` - returns all messages for the specific channel
+ `POST /api/workspaces/:workspace_id/channels/:channel_id/messages` - creates a message in a specific channel
+ `PATCH /api/workspaces/:workspace_id/channels/:channel_id/messages/:message_id` - edit a message
+ `DELETE /api/workspaces/:workspace_id/channels/:channel_id/messages/:message_id` - deletes a message 