## `User`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null                  |
| password    | string.binary | not null,                   |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `email, unique: true`

## `Movie`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      |                       |
| releaseDate | text      |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `Collection`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `userId` references `user` table

## `CollectionMovie `(join table)
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| movieId      | integer   | not null, foreign key |
| collectionId | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
* `movieId` references `movie` table
* `collectionId` references `collection` table

## Review
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      | not null              |
| rating      | integer   | not null              |
| userId      | integer   | not null, foreign key |
| movieId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `userId` references `user `table
* `movieId` references `movie `table

## `WatchStatus`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| status      | text      | not null              |
| movieId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `movieId` references `movie` table

questions:
- what is password datatype? string? 
- is multiline text a text data type? (i.e. review.content and movie.description
- what is movie.releaseDate datatype?
- what is review.rating datatype?
- watchstatus.status should be text datatype? should we allow null??
- one user can have many collections; many collections belong to one user

## bonus (TBD. ignore for now)
* likes
* comments