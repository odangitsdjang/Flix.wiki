# Database Schema

users
------
| column_name     | data type | details                      |
|-----------------|-----------|------------------------------|
| id              | integer   | not null, primary key        |
| username        | string    | not null, indexed            |
| firstname       | string    |                              |
| lastname        | string    |                              |
| status          | string    |                              |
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
* index on `[:follower_id, :followed_id], unique: true`
* both these foreign keys reference users

refer to https://www.railstutorial.org/book/following_users if I need outside help

pix 
------
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| caption     | string    |                                |
| author_id   | integer   | not null, indexed, foreign key |
| image_url   | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `author_id` references users

likes 
------
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| pix_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references users
* `pix_id` references pix
* index on `[:pix_id, :user_id], unique: true`