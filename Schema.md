## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null,                 |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
| `playlist_id`     | string        |                           |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- associations

## `songs`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |
| `artist_id`     | integer       | not null, indexed     |
| `album_id`      | integer       | not null, indexed     |
| `playlist_id`   | integer       |                       |

- indexed on artist_id
- indexed on album_id
- belongs to artist
- belongs to album
- belongs to playlist

## `Albums`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |
| `artist_id`     | integer       | not null, indexed     |

- indexed on artist_id
- belongs to artist

## `Artist`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |

- has many songs
- has many albums

## `Playlist`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |
| `user_id`       | integer       | not null              |

- belongs to user
- has many songs