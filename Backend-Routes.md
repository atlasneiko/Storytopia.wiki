# Backend Routes

# HTML

- `GET /StaticPagesController#root`

# API Endpoints

## `users`

- `GET /api/users/feed` -returns all users on feed
- `POST /api/users` - sign up
- `GET /api/users/:id` - returns the profile of the user, matching currUser and id to render extra information.
- `PATCH /api/users/:id` - update profile

## `session`

- `POST /api/session` - log in
- `DELETE /api/session` -log out

## `stories`

- `GET /api/stories` - return 10 newest stories to the feed
- `GET /api/stories/:id` - returns the story
- `POST /api/stories` - creates a story
- `PATCH /api/stories/:id` - edits a story
- `DELETE /api/stories/:id` - deletes a story

## `claps`

- `POST /api/claps` -initialize the clap when the user click the story. The clap count will be default to 0
- `PATCH /api/claps/:clap_id` - update the clap count with +1/-1 based on the data

## `comments`

- `POST /api/comments` - creates a comment
- `PATCH /api/comments/:id` - update a comment
- `GET /api/comments` - request all of the comments belongs to the story
- `DELETE /api/comments/:id` - delete the comment if the id matches the author id of the story

## `followings`

- `POST /api/followings` - follow an user
- `DELETE /api/followings/:following_id` - unfollow an user
