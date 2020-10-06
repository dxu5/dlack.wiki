# Postgres Database Schema

## `Users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `user_img`        |  string   | not null                  |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `Availabilities Joins Table`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `channel_id` |  integer  | not null, foreign_key          |
| `user_id`    |  integer  | not null, foreign_key          |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- user_id (foreign key) is connected to users
- channel_id (foreign key) is connected to channels
- index on `user_id, unique: true`
- index on `channel_id, unique: true`

## `Messages`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `body`       |  text     | not null                       |
| `author_id`  |  integer  | not null, indexed, foreign key |
| `messageable_id`  |  integer  | not null, indexed, foreign key |
| `messageable_type`  |  string  | not null                 |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `author_id` references `users`
- `messageable_type` is targeted towards `Channel`(Bonus)
- `messageable_id` references `Channel`(Bonus)

## `Channels`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `title`      |  string   | not null                       |
| `is_private` |  boolean  | not null, default false        |
| `is_dm`      |  boolean  | not null, default false        |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- Will be related to availabilities via associations
- Will have many available users that can access each channel
- Polymorphic associations will be present from messages table type
