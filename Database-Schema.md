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

## Likes
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `liker_id`        | integer   | not null, indexed, foreign key|
| `track_id`        | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* `liker_id` references `users`
* `track_id` references `tracks`
* index on `user_id`
* index on `track_id`

## Follows
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `follower_id`     | integer   | not null, indexed, foreign key|
| `user_id`         | integer    | not null, indexed, foreign key|
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* `follower_id` references `users`
* `user_id` references `users`
* index on `follower_id`
* index on `user_id`

