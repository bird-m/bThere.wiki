## `users`
| column        | data type | details                   |note|
| ------------- | --------- | ------------------------- |------------------------- |
| `id`            | bigint    | not null, primary key     ||
| `name`          | string    | null                      ||
| `phone`         | bigint    | not null, indexed, unique |would like to use phone + OTP in place of email/password|
| `session_token` | string    | not null, indexed, unique ||

- index on `phone, unique: true`
- index on `session_token, unique: true`
- `has_many forms`

## `forms`
| column  | data type | details                        |
| ------- | --------- | ------------------------------ |
| `id`      | bigint    | not null, primary key          |
| `name`    | string    | not null, unique               |
| `pin`     | string    |                                |
| `user_id` | bigint    | not null, indexed, foreign key |

- `has_many questions`
- `has_many responses`
- `belongs_to user`

## `questions`
| column      | data type | details                        |
| ----------- | --------- | ------------------------------ |
| `id`          | bigint    | not null, primary key          |
| `prompt`      | string    | not null                       |
| `description` | string    |                                |
| `type`        | string    | not null                       |
| `required`     | boolean    | not null |
| `form_id`     | bigint    | not null, indexed, foreign key |

- `has_many options`
- `belongs_to form`

## `responses`

| column      | data type | details                        |
| ----------- | --------- | ------------------------------ |
| `id`          | bigint    | not null, primary key          |
| `response`    | string    |                                |
| `form_id`     | bigint    | not null, indexed, foreign key |
| `question_id` | bigint    | not null, indexed, foreign key |

- `belongs to form`
- `belongs to question`