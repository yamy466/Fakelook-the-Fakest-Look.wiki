The only server with connection to the client side.
Resposible to make requests to all other services.
# Routes
## /posts
> posts managment

| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| GET | /get  | `postId : int` | get post by post id |
| POST  | /post  | `post : Post` | save new post |
| PUT | /put  | `post : Post` | update existing post with the given post |
| DELETE | /delete  | `postId : int` | delete the post with the given id |

 ***

## /auth
> authentication managment
* ### /fakelook
> routes for fakelook authentication managment

| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| POST | /login  | `name : string` `password : string` | login with name and password |
| POST  | /register  | `user : User` | register to fakelook with given user |
| GET | /logout | `userId : int` | update existing post with the given post |
| DELETE | /reset  | `userId : int` `newPassword : string` | replace the password of the user with the given id, with the given new password |

* ### /google
> routes for google authentication managment

| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| POST | /login  | `name : string` `password : string` | login with google authentication service |

* ### /facebook
> routes for facebook authentication managment

| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| POST | /login  | `name : string` `password : string` | login with facebook authentication service |

***

## /users
> users managment

| Type  | Route | Props | Description |
| --- | ---- | ---- | ----- |
| GET | /{id} | `id : int` | get user by id |
| POST  | /new | `user : User` | validate given user and save it  |
| PUT | /update | `user : User` | update existing user with the given user |
| DELETE | /{id} | `id : int` | delete the user with the given id |
