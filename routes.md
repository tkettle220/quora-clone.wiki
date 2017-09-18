# Routes

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - sign in
+ `DELETE /api/session` - sign out


### `questions`
+ `GET /api/questions` - returns relevant questions (filtered by `data`/`params`)
   + params will affect whether questions are returned by searching with keywords, or returned to populate a user's feed based on user's session token
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id` - edit a question
+ `DELETE /api/questions/:id` - remove a question

### `answers`
+ `GET /api/answers/:id` - returns answer
+ `POST /api/answers` - creates an answer
+ `PATCH /api/answers/:id` - edit an answer
+ `DELETE /api/answers/:id` - remove an answer

*should I nest answers under questions? What is the reason for nesting?

### `comments`
+ `GET /api/comments/:id` - returns comment
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

*note: I'm unsure, do I need the get request for comments?  Unless I have a detailed comment view, if I'm always showing comments with questions, couldn't I return both the relevant question and the relevant comment data in the get request for questions, or is it better to keep these separate? Similar question for the answers routes

### `topics`
+ `GET /api/topics` - returns relevant topics (filtered by `data`/`params`)
+ `GET /api/topics/:id` - returns topic
+ `POST /api/topics` - creates a topic
+ `PATCH /api/topics/:id` - edit a topic
+ `DELETE /api/topics/:id` - remove a topic


### `likes`
+ `POST /api/questions` - like a question
+ `DELETE /api/questions` - unlike a question

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - question feed, homepage
+ `/search_results` - question result page
+ `/users/:userId` - user profile
+ `/questions/new` - create a question
+ `/questions/:questionId` - question show
+ `/questions/:questionId/edit` - update a question
+ `/answers/new` - create an answer
+ `/answers/:answerId` - answer show
+ `/answers/:answerId/edit` - update an answer 
+ `/topics/new` - create a topic
+ `/topics/:topicId` - topic show
+ `/topics/:topicId/edit` - update an answer 