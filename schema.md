## Database Schema

**users**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, indexed         |
| username        | string    | not null, indexed, unique |
| firstname       | string    | not null                  |
| lastname        | string    | not null,                 |
| email           | string    | not null, indexed, unique |
| pro_pic_url     | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

**questions**

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed              |
| body            | text      | not null,                      |
| author_id       | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* author_id references users

**answers**

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed              |
| body            | text      | not null                       |
| question_id     | integer   | not null indexed, foreign_key  |
| author_id       | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* author_id references users

**comments**

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed              |
| body            | text      | not null                       |
| answer_id       | integer   | not null indexed, foreign_key  |
| author_id       | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* answer_id should be replaced with columns for a polymorphic association and a commentable module
* author_id references users

**topics**

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed              |
| name            | string    | not null                       |
| description     | text      | not null                       |
| num_followers   | integer   | not null                       |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

**topics/questions join table**

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed              |
| topic_id        | integer   | not null indexed, foreign_key  |
| question_id     | integer   | not null indexed, foreign_key  |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

**topics/users join table**

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed              |
| topic_id        | integer   | not null indexed, foreign_key  |
| question_id     | integer   | not null indexed, foreign_key  |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* will need to add join table for like bonus, as well as a like row for anything that is likeable
