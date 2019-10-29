**User**

| column name       | data type | details                   |   |   |
|-------------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `username`        | string    | not null, indexed, unique |   |   |
| `email`           | string    | not null, index, unique   |   |   |
| `password_digest` | string    | not null                  |   |   |
| `session_token`   | string    | not null, indexed, unique |   |   |

* author_id references user

**Comment**

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| `id`        | integer   | not null, primary key |   |   |
| `author_id` | integer   | not null, indexed     |   |   |
| `body`      | text      | not null              |   |   |
| `post_id    | integer   | not null              |   |   |
|             |           |                       |   |   |

* belong_to posts

**Posts**

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| `id`        | integer   | not null, primary key |   |   |
| `title`     | string    | not null, indexed     |   |   |
| `body`      | text      | not null              |   |   |
| `game_id`   | integer   | not null              |   |   |
|             |           |                       |   |   |

* belongs_to game

**Game**

| column name   | data type | details               |   |   |
|---------------|-----------|-----------------------|---|---|
| `id`          | integer   | not null, primary key |   |   |
| `title`       | string    | not null, indexed     |   |   |
| `description` | text      | not null              |   |   |
|               |           |                       |   |   |
|               |           |                       |   |   |

**Shop**

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| `id`        | integer   | not null, primary key |   |   |
| `game_id`   | integer   | not null              |   |   |
| `price`     | float     | not null              |   |   |
|             |           |                       |   |   |
|             |           |                       |   |   |

belongs to game