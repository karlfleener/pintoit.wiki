### `users`

| column name     | data type | details                 |
| --------------- | --------- | ----------------------- |
| id              | integer   | primary key, not null   |
| username        | string    | not null, unique, index |
| email           | string    | not null, unique, index |
| age             | integer   | not null                |
| password_digest | string    | not null                |
| session_token   | string    | not null, unique, index |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

### `boards`

| column name   | data type | details                 |
| ------------- | --------- | ----------------------- |
| id            | integer   | primary key, not null   |
| title         | string    | not null, unique, index |
| description   | string    |                         |
| creator_id    | integer   | foreign_key, not null, index |
| created_at    | datetime  | not null                |
| updated_at    | datetime  | not null                |

### `pins`

| column name  | data type | details                      |
| ------------ | --------- | ---------------------------- |
| id           | integer   | primary key, not null        |
| title        | string    | not null, index              |
| description  | string    | not null                     |
| link         | string    | not null                     |
| creator_id   | integer   | foreign_key, not null, index |
| created_at   | datetime  | not null                     |
| updated_at   | datetime  | not null                     |

### `board_pins`

| column name  | data type | details                       |
| ------------ | --------- | ----------------------------- |
| id           | integer   | primary key, not null         |
| board_id     | integer   | foreign_key, not null, index  |
| pin_id       | integer   | foreign_key, not null, index  |
| created_at   | datetime  | not null                      |
| updated_at   | datetime  | not null                      |

### `follows`

| column name.     | data type | details                       |
| ---------------- | --------- | ----------------------------- |
| id               | integer   | primary key, not null         |
| follower_id      | integer   | foreign_key, not null, index  |
| followed_id      | integer   | foreign_key, not null, index  |
| followed_type    | integer   | foreign_key, not null         |
| created_at       | datetime  | not null                      |
| updated_at       | datetime  | not null                      |