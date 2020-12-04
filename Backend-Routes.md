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

- `POST /api/claps/:clap_id` - initialize the clap if this is the first time the user like this story, incremental until 50
- `DELETE /api/claps/:clap_id` - decrement the claps and should disable the button at 0

## `comments`

- `POST /api/comments` - creates a comment
- `PATCH /api/comments/:id` - update a comment
- `GET /api/comments/:story_id` - request all of the comment ids belongs to the story
- `GET /api/comments/:comment_id` - request more information for the comment
- `DELETE /api/comments/:id` - delete the comment if the id matches the author id of the story

## `followings`

- `POST /api/followings` - follow an user
- `DELETE /api/followings/:following_id` - unfollow an user
