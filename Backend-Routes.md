## HTML
  * `GET /` `StaticPagesController#root`
## API Endpoints 
### `users`
  * `GET /api/users` - returns user information of subscriptions
  * `POST /api/users` - sign up
### `session`
  * `POST /api/session` - login 
  * `DELETE /api/session` - logout 
### `videos`
  * `GET /api/videos` - returns relevant videos
  * `GET /api/videos/:id` - returns video 
  * `POST /api/videos` - creates video
  * `PATCH /api/videos/:id` - edit a video info (title, description)
  * `DELETE /api/video/:id` - remove a video
### `comments`
  * `GET /api/comments` - returns relevant comments
  * `GET /api/comments/:id` - returns comment 
  * `POST /api/comments` - creates comment
  * `PATCH /api/comments/:id` - edit a comment
  * `DELETE /api/comments/:id` - remove a comment
### `likes`
  * `POST /api/likes` - like a video 
  * `DELETE /api/likes/:id` - unlike a video
