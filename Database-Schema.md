Database Schema

 js
# Database Schema

## users
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | int       | not null, primary key |
| `email `          | str       | not null, unique      |
| `name`            | str       | not null              |
| `password_digest` | str       | not null              |
| `session_token`   | str       | not null, unique      |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* index on `email, unique: true`
* index on `session_token, unique: true`