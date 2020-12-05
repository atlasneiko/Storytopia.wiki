# Postgres Database Schema

## `users`

| column name       | data type | details                            |
| :---------------- | :-------: | :--------------------------------- |
| `id`              |  integer  | null: false, primary key           |
| `username`        |  string   | null: false, unique: true, indexed |
| `email`           |  string   | null: false, unique: true, indexed |
| `password_digest` |  string   | null: false                        |
| `session_token`   |  string   | null: false, unique                |
| `created_at`      | datetime  | null: false                        |
| `updated_at`      | datetime  | null: false                        |

- index on username, `unique: true`
- index on session_token, `unique: true`

## `stories`

| column name  | data type | details                           |
| :----------- | :-------: | :-------------------------------- |
| `id`         |  integer  | null: false, primary key          |
| `user_id`    |  integer  | null: false, indexed, foreign key |
| `title`      |  string   | null:false                        |
| `subtitle`   |  string   |                                   |
| `body`       |   text    | null: false                       |
| `created_at` | datetime  | null: false                       |
| `updated_at` | datetime  | null: false                       |

- `user_id` references to `users`(author)
- index on `user_id`

## `claps`

| column name  | data type | details                           |
| :----------- | :-------: | :-------------------------------- |
| `id`         |  integer  | null: false, primary key          |
| `user_id`    |  integer  | null: false, indexed, foreign key |
| `article_id` |  integer  | null: false, indexed, foreign key |
| `clap_count` |  integer  | null: false, default: 1           |
| `created_at` | datetime  | null: false                       |
| `updated_at` | datetime  | null: false                       |

- `user_id` references to users(`authors`)
- `story_id` references to story or comment
- `index` on [`user_id`, `article_id`], `unique: true`

## `comments`

| column name  | data type | details                           |
| :----------- | :-------: | :-------------------------------- |
| `id`         |  integer  | null: false, primary key          |
| `user_id`    |  integer  | null: false, indexed, foreign key |
| `story_id`   |  integer  | null: false, indexed, foreign key |
| `body`       |   text    | null: false,                      |
| `created_at` | datetime  | null: false                       |
| `updated_at` | datetime  | null: false                       |

- index on `user_id`, `story_id`
- `user_id` references to `users`
- `story_id` references to `stories`

## `followings`

| column name   | data type | details                          |
| :------------ | :-------: | :------------------------------- |
| `id`          |  integer  | null: false, primary key         |
| `follower_id` |  integer  | null:false, indexed, foreign key |
| `followee_id` |  integer  | null:false, indexed, foreign key |
| `created_at`  | datetime  | null: false                      |
| `updated_at`  | datetime  | null: false                      |

- `follower_id`, `followee_id` references to `users`
- index on `follower_id`, `followee_id`
- index on `[follower_id, followee_id]`, `unique: true`
