## users
| column        | data type | details                   |
| ------------- | --------- | ------------------------- |
| `id`            | bigint    | not null, primary key     |
| `name`          | string    | null                      |
| `phone`         | bigint    | not null, indexed, unique |
| `session_token` | string    | not null, indexed, unique |

## forms
| column  | data type | details                        |
| ------- | --------- | ------------------------------ |
| id      | bigint    | not null, primary key          |
| name    | string    | not null, unique               |
| pin     | string    |                                |
| user_id | bigint    | not null, indexed, foreign key |

## questions
| column      | data type | details                        |
| ----------- | --------- | ------------------------------ |
| id          | bigint    | not null, primary key          |
| prompt      | string    | not null                       |
| description | string    |                                |
| type        | string    | not null                       |
| form_id     | bigint    | not null, indexed, foreign key |

## responses

| column      | data type | details                        |
| ----------- | --------- | ------------------------------ |
| id          | bigint    | not null, primary key          |
| response    | string    |                                |
| form_id     | bigint    | not null, indexed, foreign key |
| question_id | bigint    | not null, indexed, foreign key |

