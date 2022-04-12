# Database Schema

## Users
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `email `          | string    | not null, unique      |
| `username`        | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null, unique      |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* index on `email, unique: true`
* index on `session_token, unique: true`

## Tracks
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `artist`          | string    | not null              |
| `title`           | string    | not null, indexed     |
| `genre`           | string    |                       |
| `uploader_id`     | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* `uploader_id` references `users`
* index on `title`
* index on `uploader_id`

## Comments
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `body`            | string    | not null              |
| `commenter_id`    | integer   | not null, indexed, foreign key|
| `track_id`        | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* `commenter_id` references `users`
* `track_id` references `tracks`
* index on `commenter_id`
* index on `track_id`
