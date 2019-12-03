 # users

col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 username     | string    |   not null, indexed, unique
 email | string     |not null, indexed, unique 
password_digest    |  string       |   not null
session_token    | string    | not null, indexed, unique
created_at   | datetime     |not null
updated_at    | datetime     |not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# spots
col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 description     | text    |   not null
 host_id | integer     |not null, indexed, foreign key 
created_at   | datetime     |not null
updated_at    | datetime     |not null
* host_id references users
*index on host_id

# reviews
col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 author_id     | integer    |   not null, indexed, foreign key
 host_id    | integer      | not null, indexed, foreign key
 body | text     |not null 
created_at   | datetime     |not null
updated_at    | datetime     |not null
* author_id references users
* host_id references users

# bookings
col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 user_id     | integer    |   not null, indexed, foreign key
 host_id    | integer      | not null, indexed, foreign key
 date | datetime     |not null, indexed
 location_id     | integer    | not null, indexed, foreign key 
created_at   | datetime     |not null
updated_at    | datetime     |not null

* user_id references users
* host_id references users
* location_id references spots