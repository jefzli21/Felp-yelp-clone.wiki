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

# Businesses

| column    | data type | details                   |
|-----------|-----------|---------------------------|
| id        | bigint    | not null, primary key     |
| biz_name  | string    | not null, indexed, unique |
| longitude | bigint    | not null                  |
| latitude  | bigint    | not null                  |

* index on business name, unique: true

# Reviews

| column  | data type | details                   |
|---------|-----------|---------------------------|
| id      | bigint    | not null, primary key     |
| review  | string    | not null, indexed, unique |
| user_id | bigint    | not null, indexed, unique |
| biz_id  | bigint    | not null, indexed, unique |

* index on reviews
