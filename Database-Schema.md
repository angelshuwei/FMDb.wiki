## users
* id
* username
* password
* email
* created_at
* updated_at

## movies
* id
* name
* description
* releaseDate
* created_at
* updated_at

## collections
* id
* userId
* created_at
* updated_at

## collections movies (join table)
* id
* movieId
* collectionId
* created_at
* updated_at

## reviews
* id
* content
* userId
* movieId
* created_at
* updated_at

## watch status
* id
* movieId
* status
* created_at
* updated_at

one user can have many collections; many collections belong to one user
## bonus (TBD. ignore for now)
* likes
* comments