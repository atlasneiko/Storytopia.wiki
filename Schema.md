# Storytopia

## user

| column_name       | data type | details                            |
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

## story

| column_name  | data type | details                           |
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

## Claps

| column_name  | data type | details                           |
| :----------- | :-------: | :-------------------------------- |
| `id`         |  integer  | null: false, primar_key           |
| `user_id`    |  integer  | null: false, indexed, foreign_key |
| `article_id` |  integer  | null: false, indexed, foreign_key |
| `clap_count` |  integer  | null: false, default: 1           |
| `created_at` | datetime  | null: false                       |
| `updated_at` | datetime  | null: false                       |

- `user_id` references to users(`authors`)
- `story_id` references to story or comment
- `index` on [`user_id`, `article_id`], `unique: true`

## comments

| column_name  | data type | details                           |
| :----------- | :-------: | :-------------------------------- |
| `id`         |  integer  | null: false, primar_key           |
| `user_id`    |  integer  | null: false, indexed, foreign_key |
| `story_id`   |  integer  | null: false, indexed, foreign_key |
| `body`       |   text    | null: false,                      |
| `created_at` | datetime  | null: false                       |
| `updated_at` | datetime  | null: false                       |

- index on `user_id`, `story_id`
- `user_id` references to `users`
- `story_id` references to `stories`

## followings

| column_name   | data type | details                          |
| :------------ | :-------: | :------------------------------- |
| `id`          |  integer  | null: false, primar_key          |
| `follower_id` |  integer  | null:false, indexed, foreign_key |
| `followee_id` |  integer  | null:false, indexed, foreign_key |
| `created_at`  | datetime  | null: false                      |
| `updated_at`  | datetime  | null: false                      |

- `follower_id`, `followee_id` references to `users`
- index on `follower_id`, `followee_id`
- index on `[follower_id, followee_id]`, `unique: true`
