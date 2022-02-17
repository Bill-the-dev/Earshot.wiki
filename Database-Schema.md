## `users` 

| **column name**   | **data type** | **detail**                    |
|-------------------|---------------|-------------------------------|
| `id`              | integer       | null: false, primary key      |
| `username`        | string        | null: false, unique, index    |
| `email`           | string        | null: false, unique, index    |
| `name`            | string        |                               |
| `dob`             | date          |                               |
| `avatar`          | text          |                               |
| `password_digest` | string        | null: false                   |
| `session_token`   | string        | null: false, unique, index    |
| `created_at`      | datetime      | null: false                   |
| `updated_at`      | datetime      | null: false                   |
|                   |               |                               |
|                   |               |                               |

  - `has_many` include: `songs_liked`, `albums_liked`, `artists_followed`, `playlists_followed`, `playlists`
  - TBD: 
    - Combine `playlists_followed` and `playlists`?
    - How are media files (art and sound) stored as external refs?
    - `dob` overkill here? Explicit will not be included.


## `songs`

| **column name** | **data type** | **detail**                      |
|-----------------|---------------|---------------------------------|
| `id`            | integer       | null: false, primary key        |
| `title`         | string        | null: false, index              |
| `artist_id`     | string        | null: false, index, foreign key |
| `created_at`    | datetime      | null: false                     |
| `updated_at`    | datetime      | null: false                     |
|                 |               |                                 |
|                 |               |                                 |


## `albums`

| **column name** | **data type** | **detail**                      |
|-----------------|---------------|---------------------------------|
| `id`            | integer       | null: false, primary key        |
| `album_name`    | string        | null: false, unique, index      |
| `artist_id`     | integer       | null: false, index, foreign key |
| `album_art`     | text          | null: false                     |
| `created_at`    | datetime      | null: false                     |
| `updated_at`    | datetime      | null: false                     |
|                 |               |                                 |
|                 |               |                                 |


## `genres`

| **column name** | **data type** | **detail**                 |
|-----------------|---------------|----------------------------|
| `id`            | integer       | null: false, primary key   |
| `genre`         | string        | null: false, unique, index |
| `created_at`    | datetime      | null: false                |
| `updated_at`    | datetime      | null: false                |
|                 |               |                            |
|                 |               |                            |


## `playlists`

| **column name** | **data type** | **detail**                 |
|-----------------|---------------|----------------------------|
| `id`            | integer       | null: false, primary key   |
| `title`         | string        | null: false, unique, index |
| `playlist_art`  | text          | null: false                |
| `user_id`       | integer       | null: false, foreign key   |
| `genre_id`      | integer       | null: false, foreign key   |
|                 |               |                            |
|                 |               |                            |

