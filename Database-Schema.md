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
+ `has_many followed channels`
+ `has_one channel`

  
## `channels`
| **column name**      | **data type** | **details**                  |
|----------------------|---------------|------------------------------|
| id                   |   integer     | not null, primary key        |
| channel_name         |   string      | not null                     |
| channel_description  |   string      |                              |
| follower_count       |   integer     |                              |
| created_at           |   dateTime    | not null                     |
| updated_at           |   dateTime    | not null                     |
| owner_id             |   integer     | not null,indexed,foreign key |

+ index on `owner_id, unique: true`
+ `has_many follows`
+ `has_many followers`
+ `belongs_to owner`

## `follows`
| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | not null, primary key         |
| channel_id      | integer       | not null,indexed,foreign key  |
| follower_id     | integer       | not null,indexed, foreign key |
| created_at      | dateTime      | not null                      |
| updated_at      | dateTime      | not null                      |

+ `channel_id` references `users`  
+ `follower_id` references `users`
+ `belongs_to :channel_followed`
+ `belongs_to :follower`

## `vods`
| **column name** | **data type** | **details**                   |
|-----------------|---------------|-------------------------------|
| id              | integer       | not null, primary key         |
| channel_id      | integer       | not null,indexed,foreign key  |
| title           | string        | not null                      |
| category        | string        | not null                      |
| created_at      | dateTime      | not null                      |
| updated_at      | dateTime      | not null                      |

+ `channel_id` references `users`  
+ `belongs_to :channel`


