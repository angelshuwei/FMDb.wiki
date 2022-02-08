## User
* id
* username
* password
* email
* created_at
* updated_at

## Movie
* id
* name
* description
* releaseDate
* created_at
* updated_at

## Collection
* id
* name
* userId
* created_at
* updated_at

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

one user can have many collections; many collections belong to one user
## bonus (TBD. ignore for now)
* likes
* comments