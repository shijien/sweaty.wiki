## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed comments/exercises/friends/goals/basic information 
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `exercises`
+ `GET /api/exercises` - returns relevant exercises (filtered by `data`/`params`)
+ `GET /api/exercises/:id` - returns exercises
+ `POST /api/:user_id/exercises` - creates a exercises
+ `PATCH /api/:user_id/exercises/:id` - edit a exercises
+ `DELETE /api/exercises/:id` - remove a exercises

### `goals`
+ `GET /api/:user_id/goals` - returns all goals for user
+ `GET /api/goals/:id` - returns run
+ `POST /api/goals` - creates a run
+ `PATCH /api/goals/:id` - edit a run
+ `DELETE /api/goals/:id` - remove a run

### `comments`
+ `GET /api/comments` - returns relevant comments (filtered by `data`/`params`)
+ `GET /api/comments/:id` - returns comment
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `cheers`
+ `POST /api/exercises/:exercises_id/cheers` - cheers a run
+ `DELETE /api/exercises/:exercises_id/cheers` - uncheer a run