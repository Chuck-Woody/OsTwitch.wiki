# Postgres Database Schema

## `users`
| **column name** | **data type** | **details**          |
|-----------------|-----------|--------------------------|
| id              | integer   | not null, primary key    |
| username        | string    | not null,indexed,unique  |
| email           | string    | not null,indexed,unique  |
| session_token   | string    | not null, indexed,unique |
| password_digest | string    | not null                 |
| category        | string    | not null                 |
| updated_at      | dateTime  | not null                 |
| updated_at      | dateTime  | not null                 |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many followers`
+ `has_many follows`
+ `has_many subscribers`
+ `has_many subscriptions`
+ `has_many vods`
  
## `VODS`
| **column name** | **data type** | **details**                  |
|-----------------|---------------|------------------------------|
| id              | integer       | not null, primary key        |
| title           | string        | not_null                     |
| description     | string        | not null,                    |
| views           | integer       | not null                     |
| created_at      | dateTime      | not null                     |
| updated_at      | dateTime      | not null                     |
| user_id         | integer       | not null,indexed,foreign key |

+ `user_id` references `users`
+ index on `user_id`
+ `belongs_to user`

  
## `followers`
| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | not null, primary key         |
| user_id         | integer       | not null,indexed,foreign key  |
| follower_id     | integer       | not null,indexed, foreign key |
| created_at      | dateTime      | not null                      |
| updated_at      | dateTime      | not null                      |

+ `user_id` references `users`  
+ `follower_id` references `users`
+ index on `[:follower_id, :user_id]`
+ `belongs_to user`
+ `has_many followed_users`

## `subscribers`
| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | not null, primary key         |
| user_id         | integer       | not null,indexed,foreign key  |
| subscriber_id   | integer       | not null,indexed, foreign key |
| created_at      | dateTime      | not null                      |
| updated_at      | dateTime      | not null                      |

+ `user_id` references `users`  
+ `subscriber_id` references `users`
+ index on `[:subscriber_id, :user_id]`
+ `belongs_to user`
+ `has_many subscribed_users`
