# Routes

API Endpoints
------
**`users`**
* `GET /api/users`     - return information on all users: used for searching (BONUS)
* `GET /api/users/:id` - return a specific user's information (visiting a specific profile)
* `POST /api/users`    - create a new user, and return new user's information 

** BONUS **
* `PATCH /api/user/:id`- update current user status/profile pic etc., and return user's new information 

**`pix`**
* `GET /api/pix`       - returns information on all pictures
* `GET /api/pix/:id`   - returns information on a specific picture
* `POST /api/pix`      - create a new picture, and return new picture information
* `DELETE /api/pix/:id` - delete a picture

**`follows`**
* `POST /api/follows`      - Create a new entry in following table, with a follower_id, followed_id
* `DELETE /api/follows/:id` - delete the follow (must give followed_id, follower_id in the ajax request to find the correct :id)

**`session`**
* `POST /api/session`   - log in 
* `DELETE /api/session` - log out