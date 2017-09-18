# Routes

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `questions`
+ `GET /api/questions` - returns relevant questions (filtered by `data`/`params`)
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id` - edit a question
+ `DELETE /api/questions/:id` - remove a question


### `likes`
+ `POST /api/questions` - like a question
+ `DELETE /api/questions` - unlike a question

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - chirp feed, homepage
+ `/users/:userId` - user profile
+ `/chirps/new` - create a chirp
+ `/chirps/:chirpId` - chirp show
+ `/chirps/:chirpId/edit` - update a chirp