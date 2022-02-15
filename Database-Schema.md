## `Users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique                  |
| password    | string.binary | not null,             |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `email, unique: true`
* index on `username, unique: true`

## `Movies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      |                       |
| director    | string    |                       |
| releaseYear | integer   |                       |
| imageURL    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `Collections`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `userId` references `user` table

## `CollectionMovies`(join table)
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| movieId      | integer   | not null, foreign key |
| collectionId | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
* `movieId` references `movie` table
* `collectionId` references `collection` table

## `Reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      | not null              |
| rating      | integer   | not null              |
| userId      | integer   | not null, foreign key |
| movieId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `userId` references `user` table
* `movieId` references `movie` table

## `WatchStatuses`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| status      | string    |               |
| userID | integer | not null, foreign key|
| movieId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `movieId` references `movie` table

## `GenreMovies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| movieId     | integer   | not null, foreign key|
| genreId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `movieId` references `movie` table
* `genreId` references `genre` table

## `Genres`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## bonus (TBD. ignore for now)
* likes
* comments