# `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, unique, indexed |
| `email`           | string        | not null, unique, indexed |
| `bio`             | text          |                           |
| `joined_date`     | date          |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |