# Routes
## /users
| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| GET | /id={id} | `id : int` | get user by id |
| POST  | /new | `user : User` | validate given user and save it  |
| PUT | /update | `user : User` | update existing user with the given user |
| DELETE | /id={id} | `id : int` | delete the user with the given id |