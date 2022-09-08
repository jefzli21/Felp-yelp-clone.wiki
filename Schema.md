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
* associations: has_many : reviews
* bonus: has_many business

# Businesses

| column    | data type | details                                   |
|-----------|-----------|-------------------------------------------|
| id        | bigint    | not null, primary key                     |
| biz_name  | string    | not null, indexed, unique                 |
| biz_type  | string    | not null                                  |
| address   | text      | not null                                  |
| hours     | string    | not null                                  |
| about     | text      | not null                                  |
| features  | string    | not null                                  |
| owner_id  | bigint    | not null, foreign_key: {to_table: :users} |
| phone     | bigint    | not null                                  |
| longitude | bigint    | not null                                  |
| latitude  | bigint    | not null                                  |



* index on business name, unique: true
* has many reviews
* has many images
* belongs to a user
* ratings, photo, popular dishes, features, locations, hours, amenities, about, questions


# Reviews

| column  | data type | details                   |
|---------|-----------|---------------------------|
| id      | bigint    | not null, primary key     |
| review  | text      | not null, indexed, unique |
| Rating  | bigint    | not null, indexed, unique |
| user_id | bigint    | not null, indexed, unique |
| biz_id  | bigint    | not null, indexed, unique |

* belongs to a business
* belongs to a user
* has many images

