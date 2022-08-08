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
|`playlist_id`      | integer       |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- associations

## `songs`
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
| `id`            | integer       |             |
| `artist_id`     | integer       |             |
| `album_id`      | integer       |             |
| `playlist id`   | integer       |             |

- belongs to artist
- belongs to album
- belongs to playlist

## `Albums`
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
| `id`            | integer       |             |
| `artist_id`     | integer       |             |

- belongs to artist

## `Artist`
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
| `id`            | integer       |             |

- has many songs
- has many albums

## `Playlist`
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
| `id`            | integer       |             |

- belongs to user
- has many songs