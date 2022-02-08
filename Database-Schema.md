## User
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null                  |
| password    | string    | not null                  |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on email, unique: true

## Movie
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      |                       |
| releaseDate | text      |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## Collection
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* userId references users table

## CollectionMovie (join table)
* id
* movieId
* collectionId
* created_at
* updated_at

## Review
* id
* content
* rating
* userId
* movieId
* created_at
* updated_at

## WatchStatus
* id
* movieId
* status
* created_at
* updated_at


questions:
- is password a string data type?
- is multiline text a text data type?
- what is releaseDate datatype?
one user can have many collections; many collections belong to one user
## bonus (TBD. ignore for now)
* likes
* comments