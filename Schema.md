### `users`

| column name  | data type | details |
| ------------ | --------- | ------- |
| id | integer  | primary key, not null |
| username | string | not null, unique, index |

### `boards`

| column name  | data type | details |
| ------------ | --------- | ------- |
| id | integer  | primary key, not null |
| board_name | string | not null, unique, index |

### `pins`

| column name  | data type | details |
| ------------ | --------- | ------- |
| id | integer  | primary key, not null |
| title | string | not null, unique, index |