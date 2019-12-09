 # users

col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 fname     | string    |   not null
 lname   | string   | not null
 location_id   | integer   | not null, indexed, unique, foreign key
 email | string     |not null, indexed, unique
 age   | integer   | not null
 gender   | string   | not null
 languages   | string
 occupation   | string
 education   | string
 about_me   | text   | not null
 photo_id   | integer   | not null, indexed, unique, foreign key
 review_id   | integer   | not null, indexed, unique, foreign key
 friend_id   | integer   | not null, indexed, foreign key   
password_digest    |  string       |   not null
session_token    | string    | not null, indexed, unique
created_at   | datetime     |not null
updated_at    | datetime     |not null

* index on fname, lname, unique: true
* index on email, unique: true
* index on location_id, unique: true
* index on photo_id, unique: true
* index on review_id, unique: true
* index on friend_id, unique: true
* index on session_token, unique: true
* location_id is polymorphic and references spots
* photo_id is polymorphic and references photos
* review_id is polymorphic and references reviews
* friend_id is polymorphic and references users

# spots
col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 description     | text    |   not null
 host_id | integer     |not null, indexed, foreign key
 location_id   | integer   | not null, indexed, foreign key
 max_guests   | integer   | not null
 last_minute_requests   | string   | not null
 preferred gender   | string   | not null
 kid_friendly   | string   |not null
 pet_friendly   | string   | not null
 smoking_allowed   | string   | not null
 has_pets   | string   | not null
 has_children   | string   | not null
smoking_at_home   | string   | not null
wheelchair_accessible   | string   | not null
sleeping_arrangements   | text   | not null
more details   | text   |not null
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
 start_date | datetime     |not null, indexed
 end_date | datetime     |not null, indexed
 location_id     | integer    | not null, indexed, foreign key 
created_at   | datetime     |not null
updated_at    | datetime     |not null

* user_id references users
* host_id references users
* location_id references spots

# locations
col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 name   | string   | not null, indexed, unique
 location_id     | integer    |   not null, indexed, foreign key
 host_id    | integer      | not null, indexed, foreign key
 photo_id   |integer   |not null, indexed, foreign key

* location_id references spots
* host_id references users
* photo_id references photos
# photos
col name        | data type           | details  
 ---        |:-------------:| -----:
 id      | integer | not null, primary key
 title   | string   | not null, indexed, unique
 category   | string   | not null
 location_id     | integer    |   not null, indexed, foreign key
 user_id    | integer      | not null, indexed, foreign key
