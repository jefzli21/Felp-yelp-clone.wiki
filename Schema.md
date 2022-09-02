# Users

| column          | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* associations, review
* bonus: has_many business

# Businesses

| column    | data type | details                   |
|-----------|-----------|---------------------------|
| id        | bigint    | not null, primary key     |
| biz_name  | string    | not null, indexed, unique |
| longitude | bigint    | not null                  |
| latitude  | bigint    | not null                  |

* index on business name, unique: true
* photo, popular dish, features, locations, hours, amenities, about, questions
* has many reviews
* ratings

# Reviews

| column  | data type | details                   |
|---------|-----------|---------------------------|
| id      | bigint    | not null, primary key     |
| review  | text      | not null, indexed, unique |
| user_id | bigint    | not null, indexed, unique |
| biz_id  | bigint    | not null, indexed, unique |
* ratings

