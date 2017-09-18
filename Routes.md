users
------
| column_name     | data type | details                      |
|-----------------|-----------|------------------------------|
| id              | integer   | not null, primary key        |
| username        | string    | not null, indexed            |
| email           | string    | not null, indexed, unique    |
| img_url         | string    | not null (will have default) |
| password_digest | string    | not null                     |
| session_token   | string    | not null, indexed, unique    |
| created_at      | datetime  | not null                     |
| updated_at      | datetime  | not null                     |
|                 |           |                              |

following
------
| column name | data type | details                            |
|-------------|-----------|------------------------------------|
| id          | integer   | not null, primary key              |
| follower_id | integer   | not null, indexed, foreign key     |
| followed_id | integer   | not null, indexed, foreign key     |
| created_at  | datetime  | not null                           |
| updated_at  | datetime  | not null                           |

[:follower_id, :followed_id], unique: true

refer to https://www.railstutorial.org/book/following_users if I need outside help

pix 
------

